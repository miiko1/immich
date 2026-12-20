# immich

[Immich](https://immich.app) photo backup — Dockhand git stack.

- Port: 2283
- Data: `Synology` external volume → `/data` (media), `immich-database` named volume → Postgres data, `model-cache` → ML cache
- Env: `./.env` kept on the host (`UPLOAD_LOCATION`, `DB_DATA_LOCATION`, `IMMICH_VERSION`, `DB_*`)