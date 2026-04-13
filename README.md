# Gitea Deployment

This repository owns the Gitea container that runs on the internal machine and serves the public `/gitea/` path through `NestGate`. Gitea relies on the shared PostgreSQL and Redis services defined in their respective repositories; it does **not** run its own database or cache.

## Deployment notes

- `compose.yaml` starts a single `gitea/gitea:1.23.7` container, mounts the `gitea-data` volume, and exposes ports `3000` (HTTP) and `222` (SSH).
- All secrets and protocol-specific settings are driven through environment variables defined in `.env` (copy `.env.example` and fill in secrets before running).
- `compose.yaml` maps `host.docker.internal` to Docker's `host-gateway`, so runtime proxy settings inside the container can reach services listening on the host machine.
- PostgreSQL and Redis connections reach the shared services at `100.101.7.100:5432` and `100.101.7.100:6379`, respectively. These are topology-specific example values for the current internal machine layout and should be adjusted if the shared services move.
- `GITEA__server__ROOT_URL=https://gate.teraai.cn/gitea/` should be replaced for your own public host or path layout. In the current topology it keeps asset URLs, redirects, and clone endpoints rooted under `/gitea/`.
- Gitea subpath mode depends on both sides being aligned: Gitea needs the `ROOT_URL` above, and NestGate must proxy `/gitea/` with `strip_prefix: true` so `/gitea/...` is forwarded upstream as `/...`.
- `GITEA__server__SSH_PORT=222` is set so displayed SSH clone URLs match the exposed container port. If you do not plan to expose SSH publicly, prefer HTTPS clone URLs or provide separate TCP forwarding for port `222`.
- Redis authentication is required; replace `REPLACE_ME` in `.env` with the real password before starting Gitea.
- To send Gitea's outbound traffic through a proxy running on the host, set `PROXY=http://host.docker.internal:9981` in `.env`. Leaving `PROXY` empty keeps runtime proxying disabled.
- Package and container registry support is enabled via `GITEA__packages__ENABLED=true`.
- The container registry uses the same host root path (`/v2/`), so the gateway must proxy `/v2/` to the Gitea container without adding or stripping the `/gitea/` subpath.
