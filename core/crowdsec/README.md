# CrowdSec

Threat detection and remediation for the whole stack — the blueprint's reference
implementation of that capability. It reads logs, decides which sources are hostile, and
serves those decisions. Where they are enforced is a separate choice.

**The engine alone blocks nothing.** It detects, it decides, and it hands the decisions to
whatever asks. Without a remediation component attached, CrowdSec is a detector: you get
visibility, and nothing is refused.

Project, source, licence and origin: [`UPSTREAM.md`](UPSTREAM.md).

## Choose your task

| Task | Read |
|---|---|
| First installation | [Core prerequisites](#prerequisites) → [Setup](#setup) → [Verify](#verify) |
| Block requests at Traefik | [Reverse-proxy remediation](#reverse-proxy-remediation--traefik-bouncer-plugin) |
| Block traffic at the host | [Host-firewall remediation](#host-firewall-remediation--nftables-bouncer); a separate, optional host installation |
| Inspect requests with AppSec | [AppSec guide](docs/appsec.md) |
| Migrate an existing installation | [Network migration](#migrating-an-existing-installation), including rollback |
| Operate, diagnose or recover | [Maintenance](#maintenance--monthly-or-as-needed), [community blocklist](#the-community-blocklist--what-you-get-what-you-send), [runbook](docs/runbook.md), [Backup](#backup) |

A new installation starts with Core setup and verification. Then choose the
remediation that fits the [exposure](#choosing); without it the engine does not
block anything. The migration section is for an existing deployment.

---

## Architecture

One core, and two independent remediation points. The core decides; each remediation
component polls the decisions and enforces them in its own place.

```text
                             Internet
                                │
        ┌───────────────────────┼───────────────────────┐
        ▼                       │                       │
┌─────────────────────┐         │        Host-Firewall Remediation
│  host firewall      │         │        drops packets at the configured
│  (nftables)         │         │        public ingress, before anything
└─────────┬───────────┘         │        answers — any port, any protocol
          ▼                     │
┌─────────────────────┐         │        Reverse-Proxy Remediation
│  reverse proxy      │◄────────┘        refuses the HTTP request (403),
│  (Traefik)          │                  sees the URL, can say why
└─────────┬───────────┘
          ▼
     applications

┌─────────────────────────────────────────────────────────────────┐
│  Core — the engine in this directory                            │
│  reads logs · matches scenarios · raises alerts                 │
│  → decisions, served over the Local API (LAPI)                  │
└─────────────────────────────────────────────────────────────────┘
          ▲                              ▲
          └── polled by either, both, or neither ──┘
```

### Core

Runs from this directory, as a container. It performs the whole detection path:

| Part | What it does |
|---|---|
| **Ingestion** | reads the log sources it is given — the reverse proxy's access log, optionally the host's SSH log |
| **Parsers** | turn log lines into structured events |
| **Scenarios** | match patterns over time — brute force, CVE probing, path traversal, aggressive crawling |
| **Alerts** | what a scenario produced |
| **Decisions** | what the alert became after the profiles ran: a ban on a source, with a duration |
| **LAPI** | the Local API that stores decisions and serves them to remediation components |
| **CAPI** | the Central API — optional; contributes signals and receives the community blocklist as ready-made decisions |
| **AllowLists** | exemptions that hold for **every** decision, whatever its origin |

An AllowList is not the same as a parser whitelist. A parser whitelist only affects what
this engine derives from its own logs; community decisions arrive finished and never pass
a parser. To exempt an address regardless of where the decision came from, use an
AllowList.

### Remediation — two independent choices

Neither depends on the other. Pick by what is exposed.

| | Reverse-Proxy Remediation | Host-Firewall Remediation |
|---|---|---|
| Runs | as a plugin inside the reverse proxy | as a host package (`crowdsec-firewall-bouncer`) |
| Lives in | `core/traefik/` — static and dynamic config plus a key | on the host; never in a container |
| Enforces at | the HTTP request, after TLS termination | the kernel, before a connection exists |
| Covers | anything routed through the proxy | any port arriving on the configured public ingress interface |
| Sees | URL, headers, the decrypted request — can explain the refusal | the source address only |
| Protects | public HTTP applications | services that terminate on the host and anything the proxy never handles |
| Needs | LAPI reachable, a bouncer key | the host package, LAPI reachable from the host, an explicit ingress scope |

Both may run together — different enforcement points, different visibility. That is a
choice, not a requirement, and it follows from exposure rather than from any order.

**Management access is excluded structurally.** The host-firewall rules match a configured
public ingress interface, so traffic arriving on a management path cannot match them
whatever the decision list contains. The AllowList is depth behind that, not the guarantee.

### One bouncer option turns remediation off

The reverse-proxy bouncer plugin takes two options whose names look like a pair
and are not. Upstream describes them as:

| Option | Upstream's description |
|---|---|
| `forwardedHeadersTrustedIPs` | "List of IPs of trusted Proxies that are in front of traefik" |
| `clientTrustedIPs` | "List of client IPs to trust, they will bypass any check from the bouncer or cache" |

The first is about whose `X-Forwarded-For` may be believed. The second exempts
those addresses from remediation entirely — a decision for a listed address is
never applied, and the bouncer does not consult its cache or the LAPI for it.

```text
clientTrustedIPs
≠ "trust these proxies for X-Forwarded-For"

=  these clients are exempt from remediation
```

An entry there is a hole in the remediation, sized to whatever the entry covers.
A whole LAN or container subnet listed for convenience removes the reverse-proxy
remediation for everything inside it, and the deployment keeps reporting healthy
while doing so. Upstream's own note suggests it for a LAN or VPN range, which is
the shape most likely to be pasted in without the consequence being obvious.

This blueprint never sets `clientTrustedIPs` and never
`forwardedHeadersCustomName`. It sets `forwardedHeadersTrustedIPs` in one case:
with `TRAEFIK_FORWARDED_PROXY=cloudflare` in `core/traefik/.env`, `render.sh`
writes Cloudflare's published ranges into both middlewares. The plugin then
compares the last `X-Forwarded-For` entry outside those ranges — the client
Cloudflare appended — and a direct client by its connection, because Traefik's
entrypoint deleted that header from a sender outside the ranges. From v1.8.2 the
plugin checks the sender as well, against the same ranges. Without a list, or
with an older plugin, it reads the header from any sender: a custom header such
as `CF-Connecting-IP` would then be taken from any client, since Traefik deletes
only `X-Forwarded-*` and `X-Real-Ip`. A sender whose own address lies inside the ranges (Cloudflare's
egress space `172.64.0.0/13` is; WARP clients are not documented either way) is
compared as the edge (`core/traefik/README.md`, "Behind Cloudflare").
If a source has to be exempt, prefer a CrowdSec AllowList, which is evaluated by
the engine and is visible in `cscli` output, over an exemption that exists only
in proxy configuration — README step 5 is that AllowList.

### Choosing

| Exposure | Relevant remediation |
|---|---|
| Nothing public yet; you want to see what arrives | none — Core alone, as a detector |
| Public HTTP applications behind the reverse proxy | Reverse-Proxy Remediation |
| A service that terminates on the host and is reachable publicly | Host-Firewall Remediation |
| Both of the above | both, enforcing at their own points |

---

## Web Application Security

CrowdSec also offers **AppSec**, which inspects the request itself rather than judging its
sender. In the blueprint's capability model that is a separate capability —
[Web Application Security](../../docs/architecture.md#capabilities-and-reference-implementations)
— for which CrowdSec AppSec is the current reference implementation. It is opt-in and
documented in [`docs/appsec.md`](docs/appsec.md).

---

## Core — setup

This directory's `docker-compose.yml` runs the engine. It collects logs, parses them, runs scenarios, stores decisions.

### Prerequisites

Traefik must write access logs in **JSON format** to a file CrowdSec can read. In the blueprint's `core/traefik/` this is the default — no change needed if you haven't touched Traefik's `.env`.

The `.env` vars that matter:

- Traefik side (`core/traefik/.env`): `TRAEFIK_ACCESSLOG_FORMAT=json` and `TRAEFIK_ACCESSLOG_FILE=/var/log/traefik/access.log`
- CrowdSec side (`core/crowdsec/.env`): `TRAEFIK_LOG_PATH=../traefik/volumes/logs` (relative path — override with absolute if Traefik lives elsewhere)

**Start `core/traefik` first.** It creates `crowdsec-security`, the network this engine
joins as an external one, so starting this stack before that network exists fails
immediately. Traefik joins the same network — that is the path the reverse-proxy remediation
takes to the LAPI on `crowdsec:8080` and to AppSec on `crowdsec:7422`. The engine does
not join `proxy-public`: no application has a reason to reach it. Keep
`CROWDSEC_SECURITY_NETWORK` identical in both `.env` files.

### LAPI port on the host

`docker-compose.yml` publishes no host port. The `firewall-bouncer.yml` overlay adds the
LAPI as `127.0.0.1:${CROWDSEC_LAPI_PORT}`, **8081** by default — enable it with
`COMPOSE_FILE=docker-compose.yml:firewall-bouncer.yml` in `.env` when you set up the
[nftables bouncer](#host-firewall-remediation--nftables-bouncer). What that port is, and
what it is not:

- **Loopback only.** It is bound to `127.0.0.1`, so only the host itself reaches it —
  never the LAN, never the internet.
- **Only for the optional host-firewall bouncer.** The [nftables
  bouncer](#host-firewall-remediation--nftables-bouncer) runs as a package on the host,
  outside Docker: it cannot resolve the Docker name `crowdsec`, and the container has no
  fixed address it could use instead. The loopback port is how it reaches the LAPI.
- **Traefik does not use it.** The reverse-proxy remediation talks to `crowdsec:8080`
  over `crowdsec-security`, as above.
- **Without the firewall bouncer nothing needs it**, so the base file leaves it out and a
  host without the bouncer holds no CrowdSec port at all.
- **8081, not 8080.** `apps/unifi` publishes 8080 for its devices' inform requests, and
  both stacks have to start on one host. Inside the container the LAPI stays on 8080.
  Verified on 2026-11-09: CrowdSec on `127.0.0.1:8081` and UniFi on
  `0.0.0.0:8080` side by side, a bouncer key answered `200` on `/v1/decisions/stream`
  through the loopback port, and the Traefik bouncer kept pulling over the Docker network.

**An existing install** with the firewall bouncer sets
`COMPOSE_FILE=docker-compose.yml:firewall-bouncer.yml` in `.env`, keeps or sets
`CROWDSEC_LAPI_PORT` (8081 to make room for UniFi), runs `docker compose up -d`, points
`api_url` in the bouncer's `crowdsec-firewall-bouncer.yaml.local` at that port and runs
`sudo systemctl restart crowdsec-firewall-bouncer`. Without the bouncer, `docker compose up
-d` alone drops the old loopback port.

A deployment where the engine already runs on `proxy-public` follows
[Migrating an existing installation](#migrating-an-existing-installation) instead of
the setup below.

### Setup

```bash
# 1. Create .env
cp .env.example .env
# Review: TZ, TRAEFIK_LOG_PATH, CROWDSEC_LOG_GID, CROWDSEC_SECURITY_NETWORK
#   CROWDSEC_SECURITY_NETWORK must hold the same value as in core/traefik/.env

# 2. Bring up Traefik first — it creates crowdsec-security
(cd ../traefik && docker compose up -d)

# 3. Start the engine
docker compose up -d

# 4. Both containers on the dedicated network?
docker network inspect "$(grep ^CROWDSEC_SECURITY_NETWORK= .env | cut -d= -f2)" \
  --format '{{range .Containers}}{{.Name}} {{end}}'
# Expected: the Traefik container and crowdsec
```

A fresh install has no migration state: the engine joins `crowdsec-security` on first
start and never joins `proxy-public`. Remediation and AppSec stay off until you enable
them — step 4 finishing means the path exists, not that anything is enforced.

No secrets needed — the engine generates its own internal credentials on first start.

**5. Decide the administrative exemption** — optional, and a decision rather than a
default.

The default whitelist covers RFC1918 and loopback and nothing else. A VPN address is
neither: an administrator's browser producing `403` and `404` responses is what
`http-probing` measures, and on 2026-08-28 that banned the administrator's own address
on both families and closed the management path
([`docs/bugfixes/crowdsec-firewall-bouncer-2026-08-28.md`](../../docs/bugfixes/crowdsec-firewall-bouncer-2026-08-28.md)).
Once remediation is on, the same detection closes the same path again.

The exemption that holds against every decision — local scenarios and community
blocklists alike — is a LAPI AllowList. What it costs: an exempted device is never
banned, a compromised one included. An AllowList is not evidence that a device is
trustworthy; it is the decision to keep that device reachable whatever the engine
concludes about it. That is why the entry is the administrator's devices, each by its
own VPN address, IPv4 and IPv6 where both exist — not the VPN range. The range is
accepted and named for what it is when it appears.

```bash
# .env — the devices, comma-separated; empty means no exemption, by decision
CROWDSEC_ALLOWLIST_ADMIN=100.64.0.7,fd7a:115c:a1e0::1
ops/allowlist.sh apply       # creates the list `admin-devices`, adds what is missing
ops/allowlist.sh status
```

`apply` adds and never removes: an entry taken out of `.env` stays in the engine until
`ops/allowlist.sh remove <value>` — a mistake in `.env` cannot lift an exemption. A value
that is not an address or range stops `apply` before anything is applied.

Verify from the device's side, each family on its own:

```bash
ops/allowlist.sh check 100.64.0.7           # "allowlisted by admin-devices"
ops/allowlist.sh check fd7a:115c:a1e0::1
docker exec crowdsec cscli metrics show acquisition   # the device's requests are still read and parsed:
                                                        # the engine sees it; it only serves no decision against it
```

Measured on 2026-11-08 with the Traefik bouncer: a manual
decision against an exempted address (`cscli decisions add --ip …`) is refused by
`cscli` and never served; one added with `--bypass-allowlist` is served, and the
device received `403` until the decision was deleted. Whether the host-firewall
bouncer follows both is not measured — `firewall-bouncer.md`, "A parser whitelist
is not a universal exclusion".

If the engine ever bans the device anyway, the way back is in
[`docs/runbook.md`](docs/runbook.md#locked-out-over-the-vpn), and it does not need the VPN.

### Verify

**First-boot takes ~5 minutes** before acquisition starts parsing. On startup the container runs `cscli hub update`, installs collections, loads parsers, then begins tailing the log file. During that window `cscli metrics` shows only `Local API Metrics` and `Local API Machines Metrics` — no Acquisition / Parser / Bucket tables. That is normal startup state, not a broken install. Wait about 5 minutes before running the verify commands.

```bash
# 1. Is the engine up?
docker exec crowdsec cscli lapi status
# Expected: "You can successfully interact with Local API (LAPI)"

# 2. Is Traefik's access log being parsed?
docker exec crowdsec cscli metrics show acquisition
# Expected: a row for file:/var/log/traefik/access.log
# with lines_read > 0 and lines_unparsed = 0 (or empty)
```

If both green, Core is running. The `cscli metrics show acquisition` form is preferred over grepping the full `cscli metrics` output — it returns a meaningful "no acquisition source running" message while startup is still in progress, instead of silently empty output.

**If the acquisition table is empty (no row at all) even after the 5-minute startup window**, this is usually not a broken install — two things commonly delay it:

1. **CrowdSec tails from the end of the file, not the beginning** (`Starting tail (offset: 0, whence: 2)` in the engine log). Any Traefik traffic that happened *before* the CrowdSec container started is invisible to it — only new lines written after that point count.
2. **`TRAEFIK_ACCESSLOG_BUFFER`** (default `100` in `core/traefik/.env`) batches access-log writes — on a quiet server, a handful of requests may not be enough to trigger a flush to disk yet.

To force a flush and confirm ingestion actually works, generate enough local traffic directly against Traefik (no DNS needed, works even if the only reachable app uses `access-vpn` and blocks self-curls with 403 — the access-log line is written either way):

```bash
for i in $(seq 1 110); do
  curl -sk -o /dev/null -H "Host: <any-app-domain-with-a-router>" https://127.0.0.1/
done
docker exec crowdsec cscli metrics show acquisition
```

Expect `lines_read`/`lines_parsed` to jump to the request count. A `lines_whitelisted` count equal to `lines_read` is normal here too — the built-in `crowdsecurity/whitelists` parser covers `127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` and `::1`, which includes the `172.x.x.x` Docker-gateway address a self-curl produces (see [`docs/standards/troubleshooting.md`](../../docs/standards/troubleshooting.md) "Common IP problems"). That list is exactly those ranges and no others: **a VPN management network is not covered**. Tailscale's `100.64.0.0/10` is CGNAT rather than RFC1918, and its IPv6 range is a ULA the parser does not name, so administrative traffic can and does trigger detection scenarios. See [docs/firewall-bouncer.md](docs/firewall-bouncer.md) → "VPN ranges are not RFC1918".

Decisions may take additional minutes to appear — background internet scanners typically show up within the hour.

**What the metrics should look like once traffic is flowing:**

| Metric | Healthy value |
|--------|---------------|
| Lines read | > 0 (increases with traffic) |
| Lines parsed | = Lines read (no unparsed) |
| Lines poured to bucket | > 0 (scenarios are evaluating) |
| Alerts | Appear when suspicious patterns detected |
| Decisions | Appear when scenarios overflow (ban threshold reached) |

### Watching detection in production

Day-to-day monitoring once Core is running:

```bash
# Live detection stream
docker compose logs -f crowdsec

# All detected threats so far
docker exec crowdsec cscli alerts list

# Active bans (kept even without a bouncer — remediation enforces them)
docker exec crowdsec cscli decisions list

# Drill into a specific alert
docker exec crowdsec cscli alerts inspect <ALERT_ID>
```

### Ad-hoc commands — only when you need them

Most of the time you won't touch these. Useful for false positives (unban) or manual testing.

```bash
# Manually ban an IP (e.g., one you've identified outside CrowdSec)
docker exec crowdsec cscli decisions add --ip 1.2.3.4 --duration 1h --reason "manual"

# Remove a specific ban (false positive / your own IP got caught)
docker exec crowdsec cscli decisions delete --ip 1.2.3.4

# Remove ALL decisions for an IP (captured-by-different-scenarios too)
docker exec crowdsec cscli decisions delete --ip 1.2.3.4 --all
```

### Maintenance — monthly or as needed

```bash
# Pull latest parsers / scenarios / collections from the Hub
docker exec crowdsec cscli hub update
docker exec crowdsec cscli hub upgrade

# Add a new data source (e.g., if you later add Nginx logs)
docker exec crowdsec cscli collections install crowdsecurity/nginx

# Inventory what's currently installed
docker exec crowdsec cscli parsers list
docker exec crowdsec cscli scenarios list
docker exec crowdsec cscli collections list
```

> **Bouncer setup** — the commands for generating bouncer API keys
> (`cscli bouncers add/list/delete`) belong to the remediation components.
> See those sections below when you are ready to turn detection
> into enforcement.

### What to expect

- **Alerts appear** when CrowdSec detects suspicious patterns (probing, brute force, CVE attempts)
- **Decisions (bans)** are created when a scenario threshold is reached
- **Without a remediation component**, decisions are stored but not enforced — detection only
- **Community blocklist** downloads automatically after CAPI registration
- **Parsed lines** increase over time as Traefik processes requests

### Installed Collections

Collections are sets of parsers and scenarios for specific services. Configured via `CROWDSEC_COLLECTIONS` in `.env`:

| Collection | What it detects |
|------------|-----------------|
| `crowdsecurity/traefik` | Traefik log parser + HTTP attack scenarios |
| `crowdsecurity/http-cve` | Known CVE exploit attempts |
| `crowdsecurity/appsec-generic-rules` | A small generic WAF set — not the Core Rule Set; SQL injection, XSS and traversal probes passed it on a host ([appsec.md](docs/appsec.md)) |
| `crowdsecurity/appsec-virtual-patching` | Virtual patches for known vulnerabilities |

Add more collections from the [CrowdSec Hub](https://hub.crowdsec.net/).

### Detected Scenarios

The scenarios come from the installed collections, and the list on a host is the
authoritative one:

```bash
docker exec crowdsec cscli scenarios list
```

`crowdsecurity/traefik` pulls in `crowdsecurity/base-http-scenarios`, whose scenarios
cover crawling, probing, bad user agents, path traversal, sensitive-file access, SQL
injection and XSS probing, backdoor and admin-interface probing, generic HTTP brute
force and open-proxy abuse; `crowdsecurity/http-cve` adds probing for known CVEs.

---

## The community blocklist — what you get, what you send

The engine registers with CrowdSec's Central API on first start and both pulls and
pushes. It is on by default, and it is a trade rather than a subscription.

**What arrives.** On a host running this blueprint: **15,880 active
decisions**, essentially all of them `Source: CAPI`. Addresses other installations
detected attacking them.

**What leaves.** The address that triggered, which scenario fired, a timestamp.
Not the request — `context` is off by default, so URLs, headers and bodies stay
on your host. Check yours:

```bash
docker exec crowdsec cscli console status   # what is forwarded
docker exec crowdsec cscli capi status      # registration and sharing
```

**Whether it is worth it.** Over fourteen hours this host's own engine produced
two genuine detections — probes for a Jira CVE, against software it does not
even run. The community list supplied 15,880. That is not a close comparison,
and the imbalance is structural: local detection can only see what reaches you,
while the list is what reached everyone else first.

Turning sharing off also ends the pull; the two are one arrangement. CrowdSec is
a French company, so for EU deployments the data leaving is at least staying
inside that jurisdiction — but it is a data flow, and it should be a decision, not
a default.

**The cost is not security, it is diagnosis.** A packet dropped by the firewall
bouncer produces no log line anywhere — not in the proxy's access log, not in the
application. Same blind spot as an access policy, except these addresses were
chosen by somebody else.

The scenario to be ready for: a client sits behind an address that reached the
list — shared CGNAT, a compromised neighbour, a VPN exit. For them the site does
not load, and nothing anywhere says why. One command answers it:

```bash
docker exec crowdsec cscli decisions list --ip <address>
```

That belongs at the *start* of "the site does not work for me", not at the end.
To clear one:

```bash
docker exec crowdsec cscli decisions delete --ip <address>
```

Note that the firewall bouncer cannot filter by origin — it enforces every
decision or none. Keeping community decisions at the proxy layer only, where a
403 at least leaves a log line, is not something the current tooling offers.

## Migrating an existing installation

Only for a deployment where the engine already runs on `proxy-public`. A fresh install
has nothing to migrate — use [Setup](#setup).

The engine used to share `proxy-public` with every routed application; it now sits on
`crowdsec-security`, which `core/traefik` creates. That is topology hardening —
control-plane segmentation and defense in depth. The migration exists because the
network's ownership and membership change, not because anything is broken today.

**What can go wrong is losing the Traefik-to-CrowdSec path during the move, not the new
network.** While that path is down, a middleware built from the repository defaults
keeps serving traffic: both AppSec failure flags ship as `false`. A middleware where
either is effectively `true` answers HTTP 403 on every route that uses it. Host-firewall remediation is
untouched throughout — the firewall bouncer talks to `127.0.0.1` on the host and never
used `proxy-public`.

The order is additive before subtractive: Traefik gains the new network, the engine
joins both, the new path is proven, and only then does the old one go.

### Pre-flight

Have a way back in that does not depend on a router carrying a CrowdSec middleware — a
Tailscale or LAN path, or the provider's console.

Then read the failure flags out of the **rendered** configuration rather than the
template, because the rendered file is what Traefik loaded:

```bash
grep -iE "appsec(Failure|Unreachable)Block" \
  ../traefik/config/dynamic/crowdsec.yml
```

Both must read `false`. A missing line is not `false`: the plugin defaults both to
`true`, so a middleware that omits them is fail-closed. The shipped
`crowdsec.yml.tmpl` carries both as `false`, so a rendered file where either is
effectively `true` comes from a locally edited template: restore it
(`git -C ../traefik checkout -- ops/templates`), run `../traefik/ops/scripts/render.sh`,
and reapply your setting after step 3.

### Step 1 — Traefik joins the new network

Nothing is removed here. Traefik and the engine both stay on `proxy-public`.

```bash
cd ../traefik
# add CROWDSEC_SECURITY_NETWORK to .env, matching core/crowdsec/.env
docker compose up -d
docker network inspect "$(grep ^CROWDSEC_SECURITY_NETWORK= .env | cut -d= -f2)" \
  --format '{{range .Containers}}{{.Name}} {{end}}'
# Expected: the Traefik container
```

### Step 2 — the engine on both networks, for the migration only

Temporarily put `proxy-public` back beside `crowdsec-security` in
`docker-compose.yml`, so the new path can be proven while the old one still carries
traffic:

```yaml
    networks:
      - crowdsec-security
      - proxy-public          # temporary — removed again in step 3

networks:
  crowdsec-security:
    external: true
    name: ${CROWDSEC_SECURITY_NETWORK}
  proxy-public:               # temporary — removed again in step 3
    external: true
```

```bash
cd ../crowdsec
docker compose up -d --force-recreate crowdsec
```

Verify before going further:

```bash
# 1. Both containers on the dedicated network?
docker network inspect "$(grep ^CROWDSEC_SECURITY_NETWORK= .env | cut -d= -f2)" \
  --format '{{range .Containers}}{{.Name}} {{end}}'

# 2. Does the bouncer still pull? This is the signal that reverse-proxy remediation survived.
docker exec crowdsec cscli bouncers list
# Expected: traefik-bouncer with a "Last API pull" inside the last ~60 s.
# The recorded IP moves to the new subnet — that is the move landing, not a fault.
```

With AppSec enabled, also run the reachability check in
[docs/appsec.md](docs/appsec.md) "Step 1", then send one request through a route that
while `CROWDSEC_APPSEC_ENABLED=true` and confirm it answers as before.

### Step 3 — remove `proxy-public` from the engine

Only once step 2 is green. Restore `docker-compose.yml` to the shipped form —
`crowdsec-security` alone — and recreate:

```bash
docker compose up -d --force-recreate crowdsec
```

Verify:

```bash
# 1. The engine is gone from the shared network; Traefik is still on both.
docker network inspect proxy-public --format '{{range .Containers}}{{.Name}} {{end}}'
docker network inspect "$(grep ^CROWDSEC_SECURITY_NETWORK= .env | cut -d= -f2)" \
  --format '{{range .Containers}}{{.Name}} {{end}}'

# 2. The bouncer pull is still fresh.
docker exec crowdsec cscli bouncers list

# 3. The isolation landed: from one application container on proxy-public,
#    the engine no longer resolves.
docker exec <an-app-container> getent hosts crowdsec
# Expected: no output, non-zero exit.
```

One application container is enough — every stack on `proxy-public` is in the same
position. Restore the AppSec failure flags if pre-flight changed them.

### Rollback

Put `proxy-public` back on the engine in the step 2 form and recreate:

```bash
cd ../crowdsec
docker compose up -d --force-recreate crowdsec
docker exec crowdsec cscli bouncers list   # pull fresh again?
```

Traefik keeps `crowdsec-security`; step 1 costs nothing and stays valid. Find out why
the dedicated path failed before retrying step 2.

---

## Reverse-Proxy Remediation — Traefik bouncer plugin

HTTP-layer enforcement. Configuration spans two directories: the bouncer API key is generated here, and the plugin itself is declared in `core/traefik/`.

> **Before attaching the bouncer to anything, read [docs/profiles.md](docs/profiles.md).**
> HTTP enforcement is one decision per deployment, placed on the reverse proxy's
> entrypoint in front of every router, in two strengths (`threat-crowdsec` →
> `threat-crowdsec-appsec`, a third deferred) — not a per-app label. That document
> also defines the whoami-first validation path, what is per-app vs global, and why
> geo is a deferred, separate mechanism. The steps below are
> the raw plugin enablement those profiles build on.

### Generate the bouncer key

The key goes straight into Traefik's key file, which Traefik — root without
capabilities — reads through group 0:

```bash
cd ../traefik
mkdir -p .secrets && chmod 700 .secrets
docker exec crowdsec cscli bouncers add traefik-bouncer -o raw > .secrets/crowdsec_bouncer_key.txt
sudo chown "$USER":0 .secrets/crowdsec_bouncer_key.txt && chmod 640 .secrets/crowdsec_bouncer_key.txt
```

The engine shows the key only this once. `core/traefik/README.md`, "How to
enable", explains the ownership.

When Traefik's container comes back with another address on `crowdsec-security` —
after a restart of the Docker daemon, for one — the local API
lists the same key a second time as `traefik-bouncer@<address>`, and the first entry
stops pulling. Both are the one bouncer; the stale line can be removed with
`cscli bouncers delete`, and nothing has to change in `core/traefik`.

### Wire the plugin in core/traefik/

1. In `core/traefik/.env`, set the switch and the overlay that mounts the key:

   ```env
   CROWDSEC_BOUNCER_ENABLED=true
   CROWDSEC_BOUNCER_PLUGIN_VERSION=v1.8.2
   COMPOSE_FILE=<as before>:crowdsec-bouncer.yml
   ```

   Nothing in the templates is edited. `render.sh` reads the switch and emits the
   plugin block and the entrypoint list into `config/traefik.yml` and the
   `threat-crowdsec` and `threat-crowdsec-appsec` middlewares into
   `config/dynamic/crowdsec.yml`, which name the key file and hold no key.
2. Render, validate, and recreate Traefik — the plugin block is static configuration:

   ```bash
   cd ../traefik
   ./ops/scripts/render.sh
   docker compose up -d --force-recreate traefik
   ```

3. **Confirm the entrypoint carries it.** The recreate placed `threat-crowdsec@file` on the `websecure` entrypoint, in front of every router — nothing is attached by hand. The plugin loading (steps 1–2) does not make the bouncer do anything by itself: its polling loop only starts once the middleware is in a request path, which the entrypoint list is after the recreate. If `cscli bouncers list` never shows a `Last API pull`, the recreate did not happen or `validate.sh` would have refused the list — see [`docs/bugfixes/traefik-crowdsec-plugin-2026-04-20.md`](../../docs/bugfixes/traefik-crowdsec-plugin-2026-04-20.md) "Bug #3" for the symptom's history. Prove it on `apps/whoami` — see [docs/profiles.md](docs/profiles.md) "whoami-first validation":

   ```bash
   grep -A2 '      middlewares:' ../traefik/config/traefik.yml   # threat-crowdsec@file, compress@file
   ```

   ```bash
   cd ../../apps/whoami   # or whichever app you edited
   docker compose up -d --force-recreate
   ```

Full reference including the exact plugin block: `core/traefik/README.md`, section "CrowdSec Bouncer Plugin".

### Verify reverse-proxy remediation

Four checks, in order. Run after **step 5** (not just step 4) — check #2 depends on at least one router actually using the middleware.

```bash
# 1. Plugin loaded successfully in Traefik?
docker compose -f ../traefik/docker-compose.yml logs traefik 2>&1 \
  | grep -iE "plugin|bouncer" | tail -5
# Expected: "Plugin bouncer loaded" — no "Plugins are disabled"
# If "Plugins are disabled because an error has occurred":
# read-only FS is blocking /plugins-storage. See
# docs/bugfixes/traefik-crowdsec-plugin-2026-04-20.md.

# 2. Bouncer actively pulls from CrowdSec?
docker exec crowdsec cscli bouncers list
# Expected: traefik-bouncer with a non-empty IP Address and a
# recent "Last API pull" timestamp (within ~60 s).

# 3. Middleware visible in Traefik dashboard?
# https://<traefik-host>/dashboard/#/http/middlewares
# Find threat-crowdsec@file — Status must be green "Success".
# If "invalid middleware type or middleware does not exist":
# plugin did not load (check 1).

# 4. Functional ban test — proves end-to-end enforcement
docker exec crowdsec cscli decisions add \
  --ip <an-IP-you-can-reach-the-app-from> \
  --duration 3m --reason "phase2-verify"

# Wait for the plugin to pull the new decision (stream mode polls
# every 60 s — do not test before that window elapses, or you will
# still see the cached empty list and assume the ban is not enforced).
sleep 65

# From that IP, the protected app must now return HTTP 403.
# After verifying, clean up:
docker exec crowdsec cscli decisions delete \
  --ip <an-IP-you-can-reach-the-app-from>
```

Do not ban the IP you administer the server from (Tailscale, LAN admin subnet) unless you have a separate path back in — the ban also blocks the Traefik dashboard, Dockhand, Portainer, etc.

---

## Host-Firewall Remediation — nftables bouncer

Host-level enforcement via nftables. Installed as a system package (`apt`) on the host
— not inside any container — because it manipulates host kernel firewall rules directly.

The bouncer polls the CrowdSec LAPI on `127.0.0.1:8081` (`CROWDSEC_LAPI_PORT`) and translates active decisions
into nftables drop rules. Traffic from banned IPs is dropped before any service sees it
— the reverse proxy, a host-terminating service, or otherwise. This is the only enforcement point that covers ports
Traefik does not terminate.

The bouncer polls the LAPI and enforces decisions for **every** source it is given, so
where that rule is attached decides whether an automated blocklist can reach the
administrator's own path. The blueprint's model keeps enforcement on the public ingress
interface and out of the management plane by construction, and runs the bouncer in
nftables `set-only` mode so the blueprint owns the rule rather than the package.

Host enforcement covers **individual source-IP decisions**, IPv4 and IPv6. CrowdSec
`range` decisions are not enforced correctly at this layer in the packaged bouncer
version — a documented capability limit, not a fault to work around.

**Host-firewall blocking is experimental.** The bouncer's lifecycle and its readiness
gate are checked at runtime; scoped enforcement is yours to prove on your own host
before you rely on it. Read [`docs/firewall-bouncer.md`](docs/firewall-bouncer.md) before
enabling anything: it owns the architecture, the setup, the safe change procedure, the
bounded rollback, the known limitations and the verification status.

---

## Configuration Reference

### Log Acquisition (`config/acquis.yaml`)

Defines which log files CrowdSec monitors. Default: Traefik access logs in JSON format.

Traefik writes that log through a buffer of `TRAEFIK_ACCESSLOG_BUFFER` lines
(`core/traefik/.env`, default 100). A line reaches the file, and this engine, when the
buffer flushes — on a quiet host that is a delay, not a loss. The measurement that a
request refused by an `acc-*` policy writes no line at all was taken with a buffer of 0
(`docs/host-session-findings.md` §2), so a missing line is the policy's doing, not the
buffer's.

The file ships with a commented-out SSH block. Uncomment it to enable SSH brute-force
detection alongside host-firewall remediation — see [`docs/firewall-bouncer.md`](docs/firewall-bouncer.md)
→ "SSH detection" for the full activation steps (volume mount + collection + restart).

### AppSec (`config/appsec.yaml`)

Application-level security analysis. The AppSec component listens on port 7422 and inspects HTTP requests forwarded by the Traefik bouncer plugin.

### Custom Profiles

To customize ban durations or remediation types, create `config/profiles.yaml` and mount it:

```yaml
# Example: ban for 4 hours instead of default
name: default_ip_remediation
filters:
  - Alert.Remediation == true && Alert.GetScope() == "Ip"
decisions:
  - type: ban
    duration: 4h
on_success: break
```

## Backup

| | |
|---|---|
| **Database** | SQLite inside `./volumes/data` — no database server, and no dump hook |
| **State** | `./volumes/data` (decisions, alerts, machine and bouncer credentials) · `./volumes/config` (installed collections, parsers, local API credentials) |
| **Reproducible** | the acquisition config in `./config/` — versioned in git, not on the host |
| **Quiescing** | **Required.** A file-level copy of a live SQLite database can capture a torn state that restores as a corrupt file. Stop the container, or snapshot the filesystem, before copying `volumes/data`. |

No database hook: borgmatic's SQLite support addresses a file, and this one lives
inside the data directory rather than being declared separately. Back the
directory up as a source directory and quiesce it.

**The bouncer credentials are the operational part.** The Traefik bouncer's key lives in
`core/traefik/.secrets/crowdsec_bouncer_key.txt` and is registered against the local API in
`volumes/data`; the engine's own machine credentials are in `volumes/config`. Restoring
one without the other leaves bouncers that authenticate against an API that has
never heard of them — Traefik then fails open or closed depending on its own
configuration, and neither is what you intended.

Losing the decision list itself is survivable: bans rebuild from live traffic.
Losing the credentials means re-enrolling every bouncer by hand.

Rehearsed on 2026-11-03 (v1.7.8): the container stopped, the stack
directory archived, the container started; restored into a throwaway instance on its own
network with `DISABLE_ONLINE_API=true`, so the copy did not speak to the central API as the
same machine. The decisions, all 100 alerts, the eight collections, the machine and the
bouncer came back; the bouncer key from `core/traefik/.env` authenticated against the
restored local API (a wrong key 403), and the restored AppSec answered `/.env` with 403.

## Open findings

<!-- findings:start — generated by scripts/ci/lifecycle-report.py from upstream-status.json; edit the text around it -->

**Findings in the upstream images** at the pin `v1.8.2` — the newest upstream release. Scanned 2026-11-28; counted are findings with a published fix, as CRITICAL · HIGH. They come with the images as upstream publishes them.

| Image | Base system | Libraries | Programs |
|---|---|---|---|
| `crowdsecurity/crowdsec:v1.8.2` | 0 · 1 | — | 0 · 9 |

<!-- findings:end -->

## Details

- [UPSTREAM.md](UPSTREAM.md) — Upstream reference, upgrade checklist
- [docs/profiles.md](docs/profiles.md) — Traefik bouncer profile architecture: the `crowdsec-*` per-app profile family, what is per-app vs global, three-level enforcement model, geo/AppSec feasibility, whoami-first validation
- [docs/runbook.md](docs/runbook.md) — Day-to-day operations: health checks, whitelisting, false positive handling, emergency procedures, maintenance, troubleshooting
- [docs/firewall-bouncer.md](docs/firewall-bouncer.md) — host-firewall remediation: setup, SSH detection, verify steps, edge cases
- [docs/dashboard.md](docs/dashboard.md) — Visual dashboard options: CrowdSec Console (opt-in), CLI alternative, deferred Prometheus/Grafana path
- [docs/geoblocking.md](docs/geoblocking.md) — Country-level blocking: GeoIP enrichment, manual country decisions, automated scenario, how each remediation point applies it, self-lockout prevention, trade-offs
- [docs/appsec.md](docs/appsec.md) — AppSec / WAF: how request-level inspection works, enabling safely, failure mode trade-offs, application-specific false positives, exclusions, emergency disable
