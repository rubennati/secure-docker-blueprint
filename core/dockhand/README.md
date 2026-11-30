# Dockhand

Docker management UI with Git-based stack management. Deploy and update Compose stacks by pushing to Git — Dockhand watches the repo and applies changes.

Works best for homelab / small-team setups where stacks are version-controlled in a Git repository instead of configured through a web UI.

Project, source, licence and origin: [`UPSTREAM.md`](UPSTREAM.md).

## Architecture

Three services:

| Service | Image | Purpose |
|---------|-------|---------|
| `dockhand` | `fnsys/dockhand` | Dockhand web UI + Git poller + Compose orchestrator |
| `db` | `postgres:16.16-alpine` | Persistent state (stacks, users, Git repos config) |
| `socket-proxy` | `tecnativa/docker-socket-proxy` | Filtered Docker API access — Dockhand never talks to the Docker socket directly |

Dockhand reaches the Docker daemon via `DOCKER_HOST=tcp://socket-proxy:2375`. The proxy enforces which sections of the API are open (`docker-compose.yml`); [Security Model](#security-model) says what that does not prevent.

## Try it locally

Runs on `http://localhost:3000` without Traefik, DNS or a certificate.

```bash
# Local settings; the secrets ship empty, so fill the ones this stack needs
cp .env.local.example .env.local
printf 'DB_PASSWORD=%s\n' "$(openssl rand -hex 32)" >> .env.local
printf 'ENCRYPTION_KEY=%s\n' "$(openssl rand -base64 32 | tr -d '\n')" >> .env.local

docker compose -f docker-compose.local.yml --env-file .env.local up -d
# http://localhost:3000
docker compose -f docker-compose.local.yml --env-file .env.local down
```

`.env.local` holds plain values, not Docker Secrets — local only.

## Setup

```bash
# 1. Create .env
cp .env.example .env
# Edit: APP_TRAEFIK_HOST, TZ, APP_PUID/APP_PGID

# 2. Generate secrets
mkdir -p .secrets
openssl rand -base64 32 | tr -d '\n' > .secrets/db_pwd.txt
openssl rand -base64 32 | tr -d '\n' > .secrets/encryption_key.txt

# 3. Start
docker compose up -d

# 4. Open the web UI
# https://<APP_TRAEFIK_HOST> (only reachable from the configured access policy)
```

As shipped: `access-vpn`, `limit-standard`, `headers-standard`, and the deployment's TLS option (`TLS_DEFAULT_OPTION` in `core/traefik/.env`). Adjust in `.env` if a different setup is needed.

`ORIGIN` is set to `https://<APP_TRAEFIK_HOST>` in the compose file: the address the
browser uses, which the container behind Traefik cannot see. Passkey sign-in needs it.

## Authentication

A new instance starts **without authentication** — `/api/auth/session` answers
`{"authenticated":false,"authEnabled":false}` (v1.0.57, v1.0.59), the API answers
without a login, and whoever reaches the route manages every connected Docker host.
Turn authentication on at the first start, before adding an environment:

1. *Settings → Authentication → Users → Add user*: the first account, with a password
   from the password manager. Dockhand refuses to turn authentication on while no
   user exists.
2. *Settings → Authentication*: switch *Authentication* on. The next page load asks for
   the login.
3. Second factor, from Dockhand's manual: TOTP under *Profile → Security*, with the
   backup codes kept in the password manager; or a passkey, once an admin allows
   passkey sign-in under *Settings → Authentication*. A passkey replaces the password
   and the TOTP code.

Check, from the operator's network:

```bash
curl -s https://dockhand.example.com/api/auth/session
# {"authenticated":false,"authEnabled":true}
curl -s -o /dev/null -w '%{http_code}\n' https://dockhand.example.com/api/containers
# 401
```

Both were measured on v1.0.59 after the two steps above; before them, the session
answers `authEnabled:false` and the API `200`.

**The access policy is the only gate only while Dockhand shares no network with
another container.** On the stack's own edge network Traefik alone reaches port 3000.
On `proxy-public`, every container on that network reaches Dockhand directly, past
`access-vpn`; with `ntfy.yml`, ntfy does. Turn authentication on before either.

## Adding the local environment

On the first visit, Dockhand asks you to add an environment. For the Docker daemon on the host where Dockhand itself runs, enter:

| Field | Value |
|---|---|
| Name | any label — e.g. `Production` |
| Connection type | `Direct connection` |
| Host | `socket-proxy` |
| Port | `2375` |
| Protocol | `HTTP` |
| Public IP | leave empty |

Dockhand reaches the Docker API through the filtered socket proxy on the internal `dockhand-internal` network. Plain HTTP is safe here because the proxy is never reachable from the host or the internet — only from containers on that network.

Click "Test connection" → should turn green → "Add". The environment appears in the sidebar with full stack management (containers, volumes, networks, Git-based deploys).

## Notifications

*Settings → Notifications → Add channel*, type *Webhooks*, one URL per line. Which
events each environment sends is set per environment.

**ntfy on the same host.** ntfy's publishing router is `access-vpn`; Dockhand calling
the public name from its container arrives from a Docker address and is refused with
`403`. Join Dockhand to ntfy's edge network with the opt-in `ntfy.yml`, after
authentication is on:

```bash
# .env
NTFY_NETWORK=ntfy-edge
COMPOSE_FILE=docker-compose.yml:ntfy.yml
```

and point the channel at the container by name, with the token as ntfy's `auth`
parameter — the base64 of `Bearer tk_…`, without padding:

```bash
printf 'Bearer %s' 'tk_…' | base64 | tr -d '=\n' | tr '+/' '-_'
```

```text
ntfy://ntfy-app:80/<topic>?auth=<the output above>
```

The token belongs to an ntfy user with write access to that topic only
(`monitoring/ntfy/README.md`, Setup). *Test* in the dialog sends a message; it arrived
on v1.0.59 with ntfy v2.38.2, and without `auth` ntfy answered `403`. The URL carries
the token, so it sits in Dockhand's database and in its backups; a token that leaks is
revoked on the ntfy side (`ntfy token remove`).

**ntfy on another host.** `ntfys://ntfy.example.com/<topic>?auth=…` over HTTPS. The
request has to arrive over the VPN — Dockhand's host on the tailnet, and the name
resolving to the ntfy host's tailnet address — or the operator router refuses it.

`TRAEFIK_NETWORK=proxy-public` on both stacks with `ntfy://ntfy-app:80/…` works as
well, but every container on `proxy-public` then reaches Dockhand directly; the
opt-in file limits that to ntfy.

## Verify

```bash
docker compose ps                    # All three services should be healthy
docker compose logs dockhand --tail 50    # Check for startup errors
docker compose logs socket-proxy     # Socket proxy access log
```

Log in to the web UI, add the environment as described above, then add a stack pointing at a Git repo — verify that Dockhand pulls and applies the compose file.

## Security Model

**Dockhand can create containers on this host. That is root on this host.** A container it creates can mount `/` and run as root. The socket proxy does not prevent that, and Dockhand needs this access to deploy stacks. Keep it at `access-vpn` and behind its own login.

The proxy keeps the Docker socket out of Dockhand's container and filters by section of the Docker API:

- **Open:** the sections set to `"1"` in `docker-compose.yml`, among them containers, images, networks, volumes and services.
- **Writing:** `POST: "1"` allows every writing request in the open sections, deleting included. The proxy has no switch for `DELETE` alone. With `POST: "0"`, Dockhand can only read and deploys nothing.
- **`ALLOW_START`, `ALLOW_STOP`, `ALLOW_RESTARTS`:** no further limit here, because `CONTAINERS` and `POST` already allow these requests.
- **Closed:** running commands through `exec`, and for example `secrets`, `configs`, `swarm`, `build` and `plugins`.

To close a section Dockhand does not need, set its variable to `"0"` and run `docker compose up -d`.

## Backup

| | |
|---|---|
| **Database** | PostgreSQL · container `dockhand-db` · database `dockhand` · user `dockhand` |
| **Password** | `.secrets/db_pwd.txt` |
| **State** | `./volumes/postgres` (database) · `./volumes/data` |
| **Reproducible** | nothing |
| **Quiescing** | Not needed. The dump is consistent on its own. |

```yaml
postgresql_databases:
    - name: dockhand
      username: dockhand
      # The server's own client, inside its container (FA-03)
      pg_dump_command: docker exec dockhand-db pg_dump
      pg_restore_command: docker exec -i dockhand-db pg_restore
      psql_command: docker exec -i dockhand-db psql
```

**`.secrets/encryption_key.txt` decrypts what is stored in the database.** A
database restored without the matching key holds rows that cannot be read back.
Back the key up separately from the database and keep a copy off the host — the
two together are what makes the restore work, and keeping them in one place
defeats the point of encrypting at rest.

**Restore order:** database first, then the app.

## Known Issues

None currently documented.

## Open findings

<!-- findings:start — generated by scripts/ci/lifecycle-report.py from upstream-status.json; edit the text around it -->

**Findings in the upstream images** at the pin `v1.0.60` — the newest upstream release. Scanned 2026-11-30; counted are findings with a published fix, as CRITICAL · HIGH. They come with the images as upstream publishes them.

| Image | Base system | Libraries | Programs |
|---|---|---|---|
| `fnsys/dockhand:v1.0.60` | — | — | — |
| `postgres:16.16-alpine` | 0 · 7 | — | 1 · 25 |
| `tecnativa/docker-socket-proxy:3.4@sha256:027f9fa5ee70…` | — | — | — |

<!-- findings:end -->

The PostgreSQL image, `postgres`, carries CVE-2025-68121 (CRITICAL) in `gosu`. **Risk:** gosu opens no network connection, so the affected code is not reached ([reason and details](../../docs/shared-findings.md#gosu)).

## Details

- [UPSTREAM.md](UPSTREAM.md) — source, upgrade checklist, useful commands
