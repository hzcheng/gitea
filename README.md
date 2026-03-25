# Gitea Deployment

This repository owns the Gitea container that runs on the internal machine and serves the public `/gitea/` path through `NestGate`. Gitea relies on the shared PostgreSQL and Redis services defined in their respective repositories; it does **not** run its own database or cache.

## Deployment notes

- `compose.yaml` starts a single `gitea/gitea:1.23.7` container, mounts the `gitea-data` volume, and exposes ports `3000` (HTTP) and `222` (SSH).
- All secrets and protocol-specific settings are driven through environment variables defined in `.env` (copy `.env.example` and fill in secrets before running).
- PostgreSQL and Redis connections reach the shared services at `100.101.7.100:5432` and `100.101.7.100:6379`, respectively, so those services must already be available on the same network.
- Gitea must run with `GITEA__server__ROOT_URL=https://gate.teraai.cn/gitea/` when served behind NestGate. This keeps asset URLs, redirects, and clone endpoints rooted under `/gitea/`.
- Redis authentication is required; replace `REPLACE_ME` in `.env` with the real password before starting Gitea.
