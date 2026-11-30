# Portainer CE

Docker management UI — the community edition of Portainer. Connects to the Docker daemon through a filtered socket proxy, not a direct socket mount.

Good fit for: visual inspection of containers, logs, volumes, networks; quick restart/exec/stop operations; image management. Less suited as the primary declarative deployment tool — for Git-driven stacks see [Dockhand](../dockhand/) instead.

Project, source, licence and origin: [`UPSTREAM.md`](UPSTREAM.md).

## Architecture

Two services:

| Service | Image | Purpose |
|---------|-------|---------|
| `portainer-app` | `portainer/portainer-ce` | Portainer UI and API |
| `socket-proxy` | `lscr.io/linuxserver/socket-proxy` | Filtered Docker API gateway |

Portainer reaches Docker through `tcp://socket-proxy:2375` (configured via `--host` in the compose `command`). The socket proxy enforces which sections of the Docker API are open — Portainer never sees `/var/run/docker.sock`. [Security Model](#security-model) says what that does not prevent.

## Try it locally

Runs on `http://localhost:9000` without Traefik, DNS or a certificate.

```bash
cp .env.local.example .env.local
docker compose -f docker-compose.local.yml --env-file .env.local up -d
docker compose -f docker-compose.local.yml --env-file .env.local logs app | grep setup_token
# http://localhost:9000 — the token goes into the Setup token field
docker compose -f docker-compose.local.yml --env-file .env.local down
```

## Setup

```bash
# 1. Create .env
cp .env.example .env
# Edit: APP_TRAEFIK_HOST, TZ

# 2. Start (no secrets needed — the first administrator is created in the UI)
docker compose up -d

# 3. Read the setup token, printed once at startup
docker compose logs portainer-app | grep setup_token

# 4. Open the web UI within 5 minutes of first start
# https://<APP_TRAEFIK_HOST>
# Paste the token into "Setup token", then create the administrator. Past those
# five minutes the setup locks until the container restarts — read the token again
```

**The setup token is not optional.** From 2.39.4 a new instance refuses to create the
first administrator without it, and the same token is asked for when restoring Portainer
from a backup — [upstream's FAQ](https://docs.portainer.io/faqs/installing/setup-token)
has the detail. `--no-setup-token` turns the requirement off and this stack does not pass
it: the token is what keeps whoever reaches the port during those five minutes from
claiming the instance.

As shipped: `access-vpn`, `limit-strict`, `headers-standard`, and the deployment's TLS option (`TLS_DEFAULT_OPTION` in `core/traefik/.env`).

## Verify

```bash
docker compose ps                      # Both services should be healthy
docker compose logs socket-proxy       # Watch API calls the proxy handles
```

In the UI: after first-run admin setup, confirm you can list containers, view logs, pull images.

## Security Model

**Portainer can create containers on this host. That is root on this host.** A container it creates can mount `/` and run as root. The socket proxy does not prevent that. Keep it at `access-vpn` and behind its own login.

The proxy keeps the Docker socket out of Portainer's container. Its environment variables in `docker-compose.yml` define which parts of the Docker API are open:

- `CONTAINERS`, `SERVICES`, `NETWORKS`, `VOLUMES`, `IMAGES`, `SYSTEM` — the open sections; on their own, read access
- `POST` — every writing request in the open sections, deleting included; the proxy has no switch for `DELETE` alone
- `EXEC` — running commands in containers
- `ALLOW_START`, `ALLOW_STOP`, `ALLOW_RESTARTS` — start, stop, restart and kill, even with `POST: "0"`

This is a set for a trusted admin UI. If Portainer only needs to read (e.g. monitoring), set `POST`, `EXEC` and the three `ALLOW_*` variables to `"0"`.

## Backup

| | |
|---|---|
| **Database** | Embedded key-value store inside `./volumes/data` — no database server, no dump hook |
| **State** | `./volumes/data` — users, environments, stacks, registries, access policies |
| **Reproducible** | nothing |
| **Quiescing** | **Recommended.** The embedded database is written continuously while the container runs; stop it, or snapshot the filesystem, rather than copying the directory live. |

No database hook. This stack is `source_directories` only, with the container
quiesced.

Portainer also has its own backup function in the UI, which produces a single
encrypted archive. That is the more reliable route for this stack, and it composes
well with borgmatic: write the export to a path the file backup already covers.

**What is lost without it:** the environment definitions and access policies, not
the containers themselves. Everything Portainer manages keeps running while
Portainer is down, which makes this feel less urgent than it is when several
environments are configured.

## First-Login Admin Setup

Portainer enforces a 5-minute window for initial admin creation after first start. If missed, the instance becomes unreachable and must be restarted:

```bash
docker compose restart portainer-app
```

After successful admin creation, set a strong password and enable 2FA in the user settings.

## Known Issues

**Multi-host setups need an extra port exposed.** For [Portainer Edge Agents](../portainer-agent/) to reach this central Portainer, TCP 8000 has to be published on the host — separate from the web UI on 9000/9443 which goes through Traefik. Port 8000 has no TLS and only `EDGE_KEY` as auth, so exposure must be limited.

This compose does not publish 8000 by default. To enable Edge Agents, add to the `portainer-app` service manually:

```yaml
ports:
  - "<your-tailscale-ip>:8000:8000/tcp"
```

Bind to the Tailscale / WireGuard interface only, never `0.0.0.0`.

If you want clean multi-host with no extra public-facing ports, consider [Dockhand + Hawser](../dockhand/) instead — their Edge pattern stays on standard HTTPS 443 via Traefik.

## Open findings

<!-- findings:start — generated by scripts/ci/lifecycle-report.py from upstream-status.json; edit the text around it -->

**Findings in the upstream images** at the pin `2.45.4` — the newest upstream release. Scanned 2026-11-30; counted are findings with a published fix, as CRITICAL · HIGH. They come with the images as upstream publishes them.

| Image | Base system | Libraries | Programs |
|---|---|---|---|
| `lscr.io/linuxserver/socket-proxy:3.4.8` | — | — | — |
| `portainer/portainer-ce:2.45.4` | — | — | 0 · 7 |

<!-- findings:end -->

## Details

- [UPSTREAM.md](UPSTREAM.md) — source, upgrade checklist, useful commands
