# Upstream Reference

- **Last verified:** 2026-11-08 (v0.28.0) — over IPv4: the bootstrap token signed in (`302`), a wrong token refused (`401`), before and after `down`/`up`, the refused client answered `403` (docs/labs/stack-refresh/2026-11-08-results.md)

## Source

- **Image:** https://github.com/obot-platform/obot/pkgs/container/obot
- **GitHub:** https://github.com/obot-platform/obot
- **Docs:** https://docs.obot.ai
- **License:** MIT
- **Use restrictions:** none — https://github.com/obot-platform/obot/blob/main/LICENSE · checked 2026-09-23
- **Edition gating:** none found — the repository is MIT throughout and names no paid tier — https://github.com/obot-platform/obot/blob/main/LICENSE · checked 2026-09-23
- **Commercial model:** no paid edition — https://github.com/obot-platform/obot · checked 2026-09-23
- **Decision facts checked:** 2026-09-23
- **Origin:** US · Obot AI, Inc · non-EU
- **Domain:** AI and local AI
- **Role:** MCP gateway and agent platform — catalogues MCP servers, runs the hosted ones as containers, with an LLM gateway in front

## Project maturity

1 037 stars, pushed 2026-09-22, release v0.26.0 on 2026-09-17. Moving fast: the
image registry holds over 2 000 tags, and the minor version has gone from 0.7 to
0.26 in the time this repository has existed. Treat an upgrade as a change, not
a refresh.

## What we use

- `ghcr.io/obot-platform/obot:v0.28.2`, one container.
- `postgres:18.7-alpine`, which **replaces the PostgreSQL the image bundles**.
- `tecnativa/docker-socket-proxy:3.4`, pinned by digest, between obot and the Docker daemon.

## What we changed and why

| Change | Reason |
|--------|--------|
| A socket proxy instead of `/var/run/docker.sock` on the application | Upstream's own `docker run` mounts the raw socket. The proxy denies exec, swarm, configs and secrets. It does not make the access safe — see the README section on that |
| An external PostgreSQL through `OBOT_SERVER_DSN` | Setting the DSN is what stops `run.sh` starting the bundled PostgreSQL, whose user and password are `obot`/`obot` baked into the image, on the same container as the application |
| `OBOT_SERVER_ENABLE_AUTHENTICATION=true` | **Upstream's default is off.** Without it obot serves everything to whoever reaches the port |
| `OBOT_BOOTSTRAP_TOKEN` from a Docker Secret | Left unset, obot generates one and prints it into the container log, where it stays |
| `user: "1000:1000"` | The image declares `USER 0`. With the DSN set it never needs root — verified below |
| `OBOT_SERVER_DISABLE_UPDATE_CHECK=true` | Upstream checks for new releases on its own |
| `APP_TAG=v0.27.0` | Upstream's documented command uses `:latest` |
| PostgreSQL on `internal: true` | Upstream has no second service to isolate |
| `APP_TRAEFIK_ACCESS=access-vpn` | This stack can start containers on the host |

## Verified on the images (2026-09-23)

Not a host verification: this ran the stack's own files with a throwaway network
and no Traefik router. The socket proxy did reach the real Docker daemon.

- `ops/init.sh` → `docker compose up -d`: obot came up healthy against the
  external PostgreSQL, with `cap_drop: ALL` and `no-new-privileges`.
- **It runs as uid 1000.** The image declares `USER 0`; nothing needed it once
  `OBOT_SERVER_DSN` was set. With root *and* `cap_drop: ALL` it fails instead —
  `mkdir: can't create directory '/data/cache': Permission denied`, because
  dropping `DAC_OVERRIDE` takes away exactly what lets root ignore file
  permissions. Non-root with a correctly owned volume is the working
  combination, not the fallback.
- **The socket proxy carries the real traffic.** Its access log shows obot
  listing, stopping and deleting MCP server containers through it:
  `GET /v1.52/containers/json?all=1&filters=…`,
  `POST /v1.52/containers/…/stop`, `DELETE /v1.52/containers/…?force=1`.
  A read-only allow-list is not an option: `pkg/mcp/docker.go` calls
  `ContainerCreate`, `ContainerRemove`, `ImagePull` and `VolumeCreate`.
- **Authentication is enforced once switched on.** `/api/me`,
  `/api/mcpcatalogs`, `/api/users` and `/api/agents` all answer `401
  unauthorized` without credentials; the bootstrap token as a bearer token
  returns the `bootstrap` user with the `owner` and `admin` groups, and a wrong
  token is refused. Measured at v0.26.0; `/api/agents` belongs to Obot Agent,
  which v0.27.0 removes.
- **The image ships no HTTP client** — no curl, no wget, and busybox is built
  without the wget applet. The health check opens the socket in bash instead.
  The endpoint is `/api/healthz`; `/healthz` and `/health` are 404.
- `client.FromEnv` in `pkg/mcp/docker.go` is why `DOCKER_HOST` is all it takes
  to point obot at the proxy.
- Idle with no MCP server hosted: obot 153 MiB anonymous, PostgreSQL 15 MiB
  plus 204 MiB page cache, the proxy 25 MiB.
- A restart came back healthy.

What a host run still has to establish: the route through `core/traefik`, an
authentication provider configured beyond the bootstrap user, actually hosting
an MCP server end to end, what the containers obot creates are allowed to do,
and a restore from the volumes.

## What reaches the network on its own

`OBOT_SERVER_DISABLE_UPDATE_CHECK` closes the update check. Three content feeds
remain, all on GitHub, all fetched at start:

| Setting | Default |
|---|---|
| `OBOT_SERVER_DEFAULT_MCPCATALOG_PATH` | `github.com/obot-platform/mcp-catalog` |
| `OBOT_SERVER_DEFAULT_SYSTEM_MCPCATALOG_PATH` | `github.com/obot-platform/system-mcp-catalog` |
| `--default-skill-repo-url` | `github.com/obot-platform/skills` |

They are what the catalogue is made of rather than telemetry, and each can be
pointed at your own repository. Nothing about the installation is sent. A fourth
feed, the hosted-agents catalogue (`--default-hosted-agents-catalog-url`), went
with Hosted Agents in v0.27.0.

Upstream's defaults are on the careful side where it matters most:
`--disallow-localhost-mcp`, `--disallow-private-ipmcp` and
`--disallow-link-local-mcp` all default to **true**, so a hosted MCP server
cannot reach this host's own services unless that is changed.

## Version notes

- Moved to `v0.28.2` on 2026-11-23 (released 2026-11-19), across `v0.28.1`
  (2026-11-13). Fixes the advisories published 2026-11-20: critical
  GHSA-cp2w-pc8v-r54p (a user who renamed themselves to `anonymous` could
  connect to MCP servers they were not granted; needs a signed-in account
  not provisioned through SCIM), high GHSA-jwgp-hqmv-m4p6 (cross-site
  request forgery from another origin on the same site: every other stack
  served under the same parent domain counts, so this reaches the blueprint's
  one-domain layout), high GHSA-gjv5-3gxw-g748 (a user could capture another
  user's OAuth sign-in to a remote MCP server), medium GHSA-89qx-gch8-6rcw
  (URL template values could move a remote MCP server to another host and
  send it the admin-set header values) and medium GHSA-4h4x-wccp-crrx (open
  redirect in the UI's trailing-slash handling; needs no account). Breaking
  (`v0.28.2`): the `vision`, `image-generation` and `text-embedding` default
  model aliases are removed; clients that send one of them as the model
  name in LLM gateway requests switch to a concrete gateway model name
  first. Usernames can no longer be changed through the API; they come from
  the authentication provider or SCIM. `v0.28.1` migrates supported v0.27
  model-provider settings into the LLM gateway and restores the legacy
  provider-specific endpoints (deprecated; use `/api/llm-proxy/v1`).
  Upstream advises existing installations to skip `v0.28.0`; a host already
  on `v0.28.0` reviews every Profile under **LLM Gateway > Profiles** after
  the move (bindings, default-alias references, wildcards) and sets again
  what is not migrated: disabled-model settings, custom display names,
  custom aliases and cost overrides. Database migrations run on start. No
  variable, port or healthcheck changes; the new optional
  `OBOT_SERVER_DISABLE_MCPAUDIT_LOG` is not set here —
  https://github.com/obot-platform/obot/releases/tag/v0.28.2,
  https://github.com/obot-platform/obot/releases/tag/v0.28.1,
  https://github.com/obot-platform/obot/issues/8509,
  https://github.com/obot-platform/obot/security/advisories.
- Moved to `v0.28.0` on 2026-11-08; a new installation
  works at this tag. 0.28.0 routes every model through one LLM gateway (`/api/llm-
  proxy/v1`) and adds Keycloak and OneLogin as authentication providers.
  Upstream warns that existing installations with model providers should wait:
  provider credentials, models, aliases and access policies move to the gateway.
  An existing installation with providers configured reads upstream's migration
  notes before moving.
- Moved to `v0.27.0` on 2026-11-05. Crossing
  `v0.26.2` runs a data migration on start that turns MCP servers exposed by
  access rules into virtual MCP servers (vMCPs); `v0.27.0` rejects MCP connections
  that do not go through a vMCP, removes Obot Agent (`OBOT_ENABLE_AGENTS`, the
  User Impersonation role) and Hosted Agents with their catalogue, and redeploys
  containerised MCP servers once. Init files reach those containers as an archive
  copy, which the socket proxy's `CONTAINERS` and `POST` already allow. Advisories
  fixed: GHSA-57qx-69p6-3w3g and GHSA-x3hf-v55x-jcp6 (high), GHSA-2mfp-9vv3-q737,
  GHSA-r3m3-5rmh-h3fm, GHSA-cv8w-jqg2-jg55 (`v0.27.0`); GHSA-929v-v9hq-5xhr,
  GHSA-xhpw-65qw-wj6m, GHSA-q5wf-87f5-cxgq (`v0.26.1`, `v0.26.2`).
  https://github.com/obot-platform/obot/releases/tag/v0.27.0

## Upgrade checklist

1. Read the release notes — https://github.com/obot-platform/obot/releases,
   and expect behaviour changes at this release cadence
2. Raise `APP_TAG` in `.env` and in `.env.local.example`
3. `docker compose pull && docker compose up -d`
4. `docker compose logs obot-app` — no fatal errors; the health check green
5. Sign in and confirm the MCP servers you host still start
6. Record the result in `Last verified` once it ran behind `core/traefik`

## Diff against upstream

```bash
# Upstream's documented command — raw socket, :latest, bundled PostgreSQL
curl -s https://raw.githubusercontent.com/obot-platform/obot/main/README.md | grep -A12 'docker run'

# What the entrypoint does with OBOT_SERVER_DSN, and every server flag
docker run --rm --entrypoint sh ghcr.io/obot-platform/obot:v0.28.2 -c 'cat "$(command -v run.sh)"'
docker run --rm --entrypoint obot ghcr.io/obot-platform/obot:v0.28.2 server --help
```
