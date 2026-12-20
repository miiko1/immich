# immich

[Immich](https://immich.app) — self-hosted photo & video backup with ML search: mobile apps back
up your camera roll, Immich indexes everything with facial recognition, smart search, and maps,
and serves it all from a Google-Photos-style web UI. Served at **photos.miikonet.net**
(Caddy → `192.168.1.50:2283`). Deployed as a Dockhand git stack on the Docker host
(192.168.1.50). Media lives on the Synology NAS via an external Docker volume.

## Stack

| Service | Image | Notes |
| --- | --- | --- |
| `immich-server` | `ghcr.io/immich-app/immich-server:${IMMICH_VERSION:-release}` | web API + UI; capped at 2.0 CPUs |
| `immich-machine-learning` | `ghcr.io/immich-app/immich-machine-learning:${IMMICH_VERSION:-release}` | smart search / face recognition; CPU model, 1.0 CPU |
| `redis` | `valkey:9` (pinned digest) | cache/queue |
| `database` | `ghcr.io/immich-app/postgres:14-vectorchord…` (pinned digest) | Postgres 14 + vectorchord + pgvector, `--data-checksums`, `shm_size: 128mb` |

Hardware-acceleration hooks (nvenc/quicksync/vaapi for transcoding, cuda/rocm/openvino for ML) are
commented in the compose — this box runs the CPU variants. Live instance runs Immich **v3**
(server reports 3.4.3).

## Architecture

```
Caddy (photos.miikonet.net) ──> 192.168.1.50:2283 ──> immich-server:2283
                                                        ├── redis (valkey:9)      [compose net]
                                                        ├── database (postgres)   [compose net]
                                                        └── immich-machine-learning [compose net]
Media:  ${UPLOAD_LOCATION} (= external volume "Synology", NFS from the NAS) -> /data
DB:     ${DB_DATA_LOCATION} (= named volume immich-database)               -> /var/lib/postgresql/data
ML:     model-cache (named) -> /cache
```

All four services share the default compose network; only the server publishes a port. The ML
service pulls/pushes models through the `model-cache` volume so they survive restarts.

### Ports

- `2283:2283` — web UI (mobile apps point here)

### Volumes

| Volume/Bind | Mount | Notes |
| --- | --- | --- |
| `${UPLOAD_LOCATION}` (external volume `Synology`) | `/data` | photos/videos on the NAS (NFS) — set in `.env` |
| `${DB_DATA_LOCATION}` (named volume `immich-database`) | `/var/lib/postgresql/data` | Postgres data |
| `model-cache` (named) | `/cache` | downloaded ML models |
| `immich-database` (named) | — | declared for the DB volume |

### Environment

Full `./.env` kept on the host (not committed — see `.env.example`):

- `UPLOAD_LOCATION` — media root; here the **external volume name** `Synology` (NFS mount of the
  NAS share, created on the host)
- `DB_DATA_LOCATION` — Postgres data; here the named volume `immich-database`
- `IMMICH_VERSION` — image tag (pinned to `v3` here; `release` = latest)
- `DB_PASSWORD`, `DB_USERNAME`, `DB_DATABASE_NAME` — Postgres creds (password must be
  alphanumeric only)
- plus the standard Immich JWT/SMTP/OAuth vars as configured on the host (optional)

## Prerequisites

- Docker Engine + Compose v2; ~4 GB RAM free (server + ML + DB), SSD recommended for the DB.
- An external Docker volume for media: `docker volume create Synology`, then NFS-mount the NAS
  share into it on the host (this homelab: Synology DS1621+ export). The DB must **not** live on
  a network share.
- Optional: reverse proxy + DNS (`photos.<your-domain>`); the mobile apps want HTTPS.
- Mobile apps: Immich app (iOS/Android) or the `immich-cli` for scripted uploads.

## Setup from scratch

### 1. Directory layout

```
immich/
├── docker-compose.yml   # NOTE: not compose.yaml — pass -f docker-compose.yml if needed
├── .env                 # real values, not committed
└── .env.example
```

### 2. Create volumes and configure `.env`

```bash
docker volume create Synology          # media volume (then NFS-mount the NAS into it)
docker volume create immich-database   # DB volume
cp .env.example .env                   # then set DB_PASSWORD (openssl rand -hex 24)
```

Every variable (`.env.example`):

| Variable | Required | Purpose | Example | Generate with |
| --- | --- | --- | --- | --- |
| `UPLOAD_LOCATION` | yes | media root (external volume name or path) | `Synology` | `docker volume create Synology` |
| `DB_DATA_LOCATION` | yes | Postgres data (named volume) | `immich-database` | `docker volume create immich-database` |
| `IMMICH_VERSION` | no | image tag | `v3` | — |
| `DB_PASSWORD` | yes | Postgres password (alnum only) | 48 hex chars | `openssl rand -hex 24` |
| `DB_USERNAME` | yes | Postgres user | `postgres` | — |
| `DB_DATABASE_NAME` | yes | database name | `immich` | — |
| `TZ` | no | timezone | `Australia/Perth` | — |

### 3. docker-compose.yml

The committed file is the standard Immich compose with these local adaptations: `UPLOAD_LOCATION`
/`DB_DATA_LOCATION` volume indirection, CPU caps (`2.0`/`1.0`), and the `Synology` external
volume declared. Key excerpt:

```yaml
name: immich
services:
  immich-server:
    image: ghcr.io/immich-app/immich-server:${IMMICH_VERSION:-release}
    volumes:
      - ${UPLOAD_LOCATION}:/data
      - /etc/localtime:/etc/localtime:ro
    env_file: [.env]
    ports: ['2283:2283']
    depends_on: [redis, database]
    restart: always
    healthcheck: {disable: false}
    deploy: {resources: {limits: {cpus: "2.0"}}}
  immich-machine-learning:
    image: ghcr.io/immich-app/immich-machine-learning:${IMMICH_VERSION:-release}
    volumes: [model-cache:/cache]
    env_file: [.env]
    restart: always
    healthcheck: {disable: false}
    cpus: "1.0"
  redis:
    image: docker.io/valkey/valkey:9@sha256:c123e371...   # pinned digest in the file
  database:
    image: ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0@sha256:bcf63357...
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_USER: ${DB_USERNAME}
      POSTGRES_DB: ${DB_DATABASE_NAME}
      POSTGRES_INITDB_ARGS: '--data-checksums'
    volumes:
      - ${DB_DATA_LOCATION}:/var/lib/postgresql/data
    shm_size: 128mb
volumes:
  model-cache:
  Synology: {external: true}
  immich-database: {name: immich-database}
```

### 4. Validate and start

```bash
docker compose -f docker-compose.yml config
docker compose -f docker-compose.yml up -d
docker compose -f docker-compose.yml logs -f immich-server
```

First start runs DB migrations and the ML service downloads its models (slow first boot is normal).

## Usage

- **Web UI**: `https://photos.miikonet.net` — create the admin account, then install the Immich
  mobile app and point it at the same URL (API key: Account Settings → API Keys, or log in per
  device).
- **CLI uploads**: `pipx install immich-cli`, then
  `immich login https://photos.miikonet.net --api-key <key>` and `immich upload /path/to/photos`.
- **API** (verified live):

```bash
BASE=https://photos.miikonet.net
curl -s "$BASE/api/server/ping"      # {"res":"pong"} — no auth
curl -s "$BASE/api/server/version"   # {"major":3,...} — no auth
KEY=<api-key>
curl -s -H "x-api-key: $KEY" "$BASE/api/server/about"        # server stats
curl -s -H "Authorization: Bearer $KEY" "$BASE/api/server/statistics"
```

- **Day-2 ops**:

```bash
docker compose -f docker-compose.yml stop && ... start
docker compose -f docker-compose.yml pull && ... up -d   # upgrade (keep server+ML same version)
docker compose -f docker-compose.yml logs -f immich-server
```

## Healthchecks & troubleshooting

- All four services ship healthchecks (`disable: false`); `depends_on` ordering is handled by
  Immich's own retry logic — if the server restart-loops, check DB reachability first.
- **Storage**: media is NFS-mounted from the Synology. If the NAS is down, Immich serves the UI
  but uploads/thumbnails fail — check `docker logs immich_server` for NFS errors before suspecting
  Immich.
- **Search/face recognition not working**: the ML container must be healthy and models downloaded
  (`model-cache` volume); first run after an upgrade re-downloads.
- **DB errors after upgrade**: server and ML images must be the same version; migrations run once
  and won't roll back — keep the DB volume backup.
- **Port 2283 already in use**: change the host side of the mapping and update the proxy/DNS.

## Operations

- **Upgrades**: bump `IMMICH_VERSION` in `.env`, then `docker compose pull && docker compose up
  -d`. Keep server and ML images on the same version. Back up the DB volume and media first.
- **Backup**: media originals live in `UPLOAD_LOCATION` (the NAS volume — back that up at the NAS
  level); Postgres state:

```bash
docker compose -f docker-compose.yml exec -T database pg_dump -U postgres immich > immich-db.dump
```

- **Restore**: fresh `immich-database` volume + `pg_restore`, remount the NAS media volume, start.
  `model-cache` is disposable (re-downloaded).
- **Deploy here**: Dockhand git stack; `.env` stays on the host (env_file_path=.env).