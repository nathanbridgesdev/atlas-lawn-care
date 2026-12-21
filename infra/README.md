# infra

Local development infrastructure, run with Docker Compose. Today that is a
PostgreSQL 19 database; other local dependencies will be added here as the
project grows.

## First-time setup

```sh
cd infra
cp .env.example .env    # then edit .env and set a real password
```

`.env` is git-ignored. Only `.env.example` is committed.

## Start and stop

All commands run from `infra/`:

| Task | Command |
| --- | --- |
| Start in the background | `docker compose up -d` |
| Check status and health | `docker compose ps` |
| Follow the logs | `docker compose logs -f postgres` |
| Open a `psql` shell | `docker compose exec postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'` |
| Stop (keep data) | `docker compose down` |
| Stop and **delete all data** | `docker compose down -v` |

Data lives in the named volume `atlas-postgres-data`, so it survives
`docker compose down` and container restarts. Only `down -v` removes it.

The database listens on `localhost:${POSTGRES_PORT}` (5432 by default), and the
credentials are the ones in `.env`. They are applied only when the volume is
first created: to change them later, either alter the role in `psql` or reset
with `docker compose down -v`.
