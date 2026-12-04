# AGENTS.md

Infra-only repo: Docker Swarm stack + Taskfiles. No application code, no test suite.

## Structure

- `Taskfile.yml` — root tasks; includes `docker`, `utils`, `env`, `nodejs`, `download`, `lint` from `taskfiles/`.
- `taskfiles/` — **Git submodule** (`koromerzhin/taskfiles`). Never fix this repo's problems there: edit the upstream repo, or the change is lost on submodule bump. Clone with `git clone --recursive`.
- `docker-compose.yml` — the stack. Image versions are pinned; bump them here (Renovate/dependabot open PRs).
- `traefik/` — Traefik static config + middlewares (dashboard basic-auth).
- `mariadb_init/`, `dump/`, `letsencrypt/` — bind mounts; `dump/` and `mariadb_init/*.sql` (except `dump.sql`) are gitignored.

## Commands

```sh
npm ci                      # only release-it; lint tools come from npx
task env:init               # .env from .env.example, never overwrites
task env:validate
docker compose config --quiet
task lint:all               # yml + md + action + docker
task deploy                 # redeploy after config changes
task exec                   # full one-shot: swarm, networks, pull, deploy, wait, ls
task exec SQL_FILE=path.sql # same, then import the SQL file into MariaDB
task sql FILE=path.sql      # import any host SQL file (stdin) into MariaDB
task waiting                # wait for the 7 services to be 1/1
task dashboard-password     # rewrites the APR1 hash in traefik/middlewares.yml
```

Task names are **flat** (no `lampy:` prefix): `task dashboard-password`, not `task lampy:dashboard-password`. Comments in `traefik/middlewares.yml` still show the old prefixed form.

## Gotchas

- `.markdownlint.json` disables `MD013` (line length) and `MD041` (CHANGELOG starts at `###`); keep it or `task lint:md` fails on generated files. `lint:action` needs `go` and installs `actionlint` if missing.
- `docker-compose.yml` uses `${PWD}` in bind mounts: run deploy tasks from the repo root.
- Networks `proxylampy` and `serverlampy` are `external: true`: create them with `task create-network` before `task deploy`.
- `.env` is gitignored and must never be committed; only `.env.example` is tracked. `ADVERTISEADDR` may stay empty (auto-detected) or be a real local interface IP.
- CI (`.github/workflows/ci.yml`) fails if `CHANGE_ME` is present in `traefik/middlewares.yml`. Change the password with `task dashboard-password`, then redeploy.
- Traefik's `file` provider has no `watch: true`: a middleware change needs `task deploy`, not a restart.
- Release: `npm run release` (`release-it`) only from `main`; it runs `task lint:all` and updates `CHANGELOG.md`.

## Conventions

- Docs, comments, task descriptions and output messages are in French.
- Keep shell blocks safe: `env:validate` reads `.env` without sourcing it on purpose; do not add `source`/`eval`.
- `taskfiles/` has its own README/CHANGELOG/lint; never document or edit it as part of this repo.
