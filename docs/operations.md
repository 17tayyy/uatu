# Running and operating Uatu

## Operations

The worker also keeps the system healthy:

- `ops.backup`, daily at 03:00 UTC: `pg_dump` into the `backups` volume, 14 kept. They live
  on the same disk as the database, so also back up the container (e.g. Proxmox `vzdump`).
- `ops.health`, every 5 minutes: AIS still arriving (< 15 min), disk > 10% free, last backup
  < 26 h old. Changes are pushed to a phone through [ntfy](https://ntfy.sh) (`NTFY_URL`), as
  are tasks that fail for good (periodic ones only after 3 failures in a row: one network
  blip fixes itself on the next run). A notification that cannot be delivered, often because
  the connection itself is down, is retried on the next check. The twice-daily AIS digest
  also lists the periods with no AIS recorded. With `HEALTHCHECK_URL` (e.g. healthchecks.io) it also pings a
  dead man's switch, which alerts when the worker or the whole machine goes quiet.

Restoring a backup, into an empty database (`--clean` cannot drop PostGIS while tables use it):

```sh
docker compose exec -T worker ls /data/backups
docker compose exec -T worker cat /data/backups/<dump> > uatu.dump
docker compose stop recorder worker
docker compose exec -T db sh -c 'dropdb -U uatu uatu && createdb -U uatu uatu'
docker compose exec -T db pg_restore -U uatu -d uatu --no-owner < uatu.dump
docker compose up -d
```

## Running

```sh
cp .env.example .env    # set AISSTREAM_API_KEY (free at aisstream.io) and POSTGRES_PASSWORD
docker compose up -d --build
docker compose logs -f recorder
```

`migrate` applies pending migrations before `recorder` starts. Postgres is only exposed on
the host's `127.0.0.1`. To reach it from another machine (QGIS, DBeaver...), use an SSH tunnel:
`ssh -L 5432:localhost:5432 <host>`.

```sql
-- Vessels within 2 km of a point, 5 minutes either side of a satellite pass
SELECT DISTINCT p.mmsi, v.name, v.length_m
FROM positions p LEFT JOIN vessels v USING (mmsi)
WHERE ST_DWithin(p.geom, ST_Point(-5.6, 36.0, 4326)::geography, 2000)
  AND p.received_at BETWEEN '2026-10-13 06:25Z' AND '2026-10-13 06:35Z';
```

## Development

Requires [uv](https://docs.astral.sh/uv/) and Docker.

```sh
uv sync
docker compose up -d db
uv run alembic upgrade head
LOG_FORMAT=console uv run uatu-recorder
LOG_FORMAT=console uv run fastapi dev                  # the API (and the dashboard, once built), on :8000

uv run pytest                                          # unit tests
# Integration tests need a migrated database of their own (they assume nothing else in it):
docker compose exec db createdb -U uatu uatu_test
DATABASE_URL=${DATABASE_URL%/uatu}/uatu_test uv run alembic upgrade head
UATU_TEST_DATABASE_URL=${DATABASE_URL%/uatu}/uatu_test uv run pytest
uv run ruff check . && uv run ruff format .
```

The dashboard is in `frontend/`: React, TypeScript and Vite, with TanStack Query for the API's data,
Zustand for what the viewer is looking at and MapLibre GL for the map. Its types are generated from
the API's OpenAPI schema, kept in `frontend/openapi.json` (a test fails when it falls behind):

```sh
cd frontend && npm ci
UATU_API=http://localhost:8000 npm run dev    # on http://localhost:5173, the API proxied
npm run check                                 # types, lint (Biome) and tests (Vitest)
npm run build                                 # into src/uatu/web/static, which FastAPI serves
uv run uatu-web openapi > frontend/openapi.json   # after a change to the API (from the repository)
```

The Docker image builds it in a stage of its own.

Schema changes: edit `models.py`, run `uv run alembic revision --autogenerate -m "..."`,
review the generated file in `migrations/versions/`, then run `uv run alembic upgrade head`.

## Configuration

Environment variables (or `.env`):

| Variable             | Default                               | Notes                                      |
| -------------------- | ------------------------------------- | ------------------------------------------ |
| `AISSTREAM_API_KEY`  | required                              |                                            |
| `DATABASE_URL`       | `postgresql+asyncpg://uatu:uatu@localhost:5432/uatu` | set by docker compose       |
| `ZONES`              | all seven                             | zones the recorder records: `estrecho,alboran,murcia,valencia,cataluna,baleares,canarias` (`uatu/config.py`) |
| `ANALYSIS_ZONES`     | all seven                             | zones the worker and the dashboard analyse; new ones are calibrated one at a time |
| `RAW_ARCHIVE_DIR`    | unset (disabled)                      | `/data/raw` volume in docker compose       |
| `BATCH_SIZE`         | `1000`                                | rows per database transaction              |
| `FLUSH_INTERVAL_S`   | `2`                                   | max wait before writing a partial batch    |
| `QUEUE_MAX`          | `200000`                              | buffered messages before dropping          |
| `STALE_TIMEOUT_S`    | `60`                                  | reconnect if no message arrives for this long |
| `BACKOFF_INITIAL_S` / `BACKOFF_MAX_S` | `1` / `60`           | reconnection backoff                       |
| `STATS_INTERVAL_S`   | `60`                                  |                                            |
| `LOG_LEVEL` / `LOG_FORMAT` | `INFO` / `json`                 | `LOG_FORMAT=console` for local development |
| `CDSE_USERNAME` / `CDSE_PASSWORD` | unset                    | [Copernicus Data Space](https://dataspace.copernicus.eu) account, to download scenes |
| `SAR_BBOX`           | `35.5,-6.5,36.7,-4.5`                 | area for the manual `uatu-sar` commands (`lat_min,lon_min,lat_max,lon_max`) |
| `SAR_DATA_DIR`       | `data/sar`                            | downloaded scenes and outputs              |
| `REDIS_URL`          | `redis://localhost:6379`              | ArdiQ broker, set by docker compose        |
| `SAR_DISCOVER_MINUTES` | `10`                                | how often the worker looks for new scenes  |
| `SAR_LOOKBACK_DAYS`  | `3`                                   | how far back it looks                      |
| `SAR_MIN_COVERAGE`   | `0.1`                                 | skip frames covering less of the zone's sea |
| `SAR_KEEP_SCENES`    | `false`                               | keep products (~1-2 GB each) after processing |
| `NTFY_URL`           | unset                                 | `https://ntfy.sh/<unguessable topic>` for alerts |
| `HEALTHCHECK_URL`    | unset                                 | dead man's switch ping URL                 |
| `BACKUP_DIR` / `BACKUP_KEEP` | `data/backups` / `14`         | `/data/backups` volume in docker compose   |
| `AIS_STALE_MINUTES`  | `15`                                  | alert when no AIS arrives for this long    |
| `MIN_FREE_DISK`      | `0.1`                                 | alert below this fraction of free disk     |
| `WEB_PORT`           | `8000`                                | dashboard port on the host (docker compose) |
| `MAPTILER_KEY`       | unset                                 | satellite imagery on land; else Sentinel-2 cloudless |
| `WEB_CACHE_DIR`      | `data/web-cache`                      | optical chips the dashboard fetched (`webcache` volume) |
| `REPORTS_DIR`        | `data/reports`                        | reports (`reports` volume: written by the worker, read by the dashboard) |
| `DASHBOARD_URL`      | unset                                 | the dashboard's address, to link the weekly report from its notification |
