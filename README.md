# immich

[Immich](https://immich.app) — self-hosted photo & video backup with ML search, served at
**photos.miikonet.net** (Caddy → `192.168.1.50:2283`). Deployed as a Dockhand git stack on the
Docker host (192.168.1.50). Media lives on the Synology NAS via an external Docker volume.

## Stack

| Service | Image | Notes |
| --- | --- | --- |
| `immich-server` | `ghcr.io/immich-app/immich-server:${IMMICH_VERSION:-release}` | web API + UI; capped at 2.0 CPUs |
| `immich-machine-learning` | `ghcr.io/immich-app/immich-machine-learning:${IMMICH_VERSION:-release}` | smart search / face recognition; CPU model, 1.0 CPU |
| `redis` | `valkey:9` (pinned digest) | cache/queue |
| `database` | `ghcr.io/immich-app/postgres:14-vectorchord…` (pinned digest) | Postgres 14 + vectorchord + pgvector, `--data-checksums`, `shm_size: 128mb` |

Hardware-acceleration hooks (nvenc/quicksync/vaapi for transcoding, cuda/rocm/openvino for ML) are
commented in the compose — this box runs the CPU variants.

## Ports

- `2283:2283` — web UI (mobile apps point here)

## Volumes

| Volume/Bind | Mount | Notes |
| --- | --- | --- |
| `${UPLOAD_LOCATION}` (external volume `Synology`) | `/data` | photos/videos on the NAS (NFS) — set in `.env` |
| `${DB_DATA_LOCATION}` | `/var/lib/postgresql/data` | Postgres data dir on the host |
| `model-cache` (named) | `/cache` | downloaded ML models |
| `immich-database` (named) | — | declared for the DB volume |

## Environment

Full `./.env` kept on the host (not committed):

- `UPLOAD_LOCATION` — media root (Synology external volume path)
- `DB_DATA_LOCATION` — Postgres data dir
- `IMMICH_VERSION` — image tag (defaults to `release`)
- `DB_PASSWORD`, `DB_USERNAME`, `DB_DATABASE_NAME` — Postgres creds
- plus the standard Immich JWT/SMTP/OAuth vars as configured on the host

## Deploy

```bash
docker compose up -d
```

Or via Dockhand as a git stack. The compose file is `docker-compose.yml` (not `compose.yaml`).

## Operations & gotchas

- **Storage**: media is NFS-mounted from the Synology (192.168.1.51). If the NAS is down, Immich
  serves the UI but uploads/thumbnails fail — check `docker logs immich_server` for NFS errors
  before suspecting Immich.
- **Upgrades**: bump `IMMICH_VERSION` in `.env`, then `docker compose pull && docker compose up
  -d`. Immich runs DB migrations on server start; back up the `database` bind and `UPLOAD_LOCATION`
  first. Keep server and ML images on the same version.
- **Backup**: `UPLOAD_LOCATION` (originals) + Postgres dump (`pg_dump` inside the `database`
  container) + `model-cache` is disposable (re-downloaded).
- **Health**: all four services ship healthchecks; `depends_on` ordering is handled by Immich's
  own retry logic — if the server restart-loops, check DB reachability first.