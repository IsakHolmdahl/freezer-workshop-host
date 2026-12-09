# Put the host on Unraid, as its own tailnet node

The host runs as one Docker container on the Unraid box. Unraid's Tailscale
integration makes the container its own tailnet node, `freezer-host`, serving HTTPS
on 443. The Caddy VPS, which reaches selected tailnet resources, exposes it publicly.
The factory VM (`agents`) also reaches it over the tailnet for the demo runs.

```
teams ── HTTPS ── Caddy VPS ── tailnet ── freezer-host (container on Unraid, port 8000)
                                   └───── agents (factory + demo store cloud)
```

No Caddy runs next to the host here: `compose.yaml` and `Caddyfile` in this repository
are for the AWS setup only.

## The image

GitHub Actions (`.github/workflows/image.yml`) tests, builds and pushes on every push
or merge to `main`:

| Tag | Meaning |
| --- | --- |
| `ghcr.io/isakholmdahl/freezer-workshop-host:latest` | The newest `main` |
| `ghcr.io/isakholmdahl/freezer-workshop-host:sha-<short>` | One commit, to pin or roll back |

**The package is private and must stay private: the image contains the attack.**
Unraid pulls it with a GitHub token that can only read packages:

1. GitHub (account `IsakHolmdahl`) → Settings → Developer settings → Personal access
   tokens → Tokens (classic) → scope `read:packages` only.
2. On the Unraid box, once: `docker login ghcr.io -u IsakHolmdahl` and paste the token.
   The login is kept in `/root/.docker/config.json`, which Unraid's Docker manager uses
   when it pulls.

## The container

Create it in the Unraid web UI (Docker → Add Container), or with an equivalent
template:

| Field | Value |
| --- | --- |
| Name | `freezer-host` |
| Repository | `ghcr.io/isakholmdahl/freezer-workshop-host:latest` |
| Network type | `bridge` |
| Port | container `8000` → host `8000` (optional; only for access on the LAN) |
| Path | container `/data` → host `/mnt/user/appdata/freezer-host` |
| Use Tailscale | on |
| Tailscale hostname | `freezer-host` |
| Tailscale Serve | `serve`, port `8000` (HTTPS on 443 inside the tailnet) |
| Restart | `unless-stopped` (Unraid's default autostart is fine) |

Variables:

| Variable | Value |
| --- | --- |
| `SITE_PASSWORD` | Shared with attendees: opens sign-up and the map |
| `ADMIN_PASSWORD` | Organisers only: a long random one |
| `PUBLIC_URL` | The public address on the Caddy VPS, e.g. `https://freezers.example.com`. Teams are given store endpoints under it. Empty: taken from each request |
| `DATA_DIR` | `/data` (already the image default) |

Optional pacing variables are in `.env.example` (`ATTACK_AUTO`,
`ATTACK_DELAY_SECONDS`, `WAVE_INTERVAL_SECONDS`, `OFFLINE_RETURN_SECONDS`).

### The data folder must be writable by the container user

The image runs as a non-root system user, not as Unraid's `nobody` (99:100). Before
the first start:

```bash
uid=$(docker run --rm --entrypoint id ghcr.io/isakholmdahl/freezer-workshop-host:latest -u)
mkdir -p /mnt/user/appdata/freezer-host && chown "$uid" /mnt/user/appdata/freezer-host
```

`/data` holds the stores, tokens, the pass signing key and the session secret. Keep it
across updates; deleting it signs every team out and invalidates their tokens.

### Join the tailnet

On first start the container log prints a Tailscale login link; open it and approve
the node. In the Tailscale admin console:

1. Machines → `freezer-host` → disable key expiry, and give it a tag (for example
   `tag:freezer-host`) so the policy can address it.
2. Access controls: allow the Caddy VPS and `agents` to reach it, nothing else needed:

   ```json
   {"src": ["<caddy-vps>", "agents"], "dst": ["tag:freezer-host:443"]}
   ```

   (or the equivalent `grants` entry, matching how the policy file is written).

Check from any allowed node: `curl -fsS https://freezer-host.<tailnet>.ts.net/healthz`.

## Caddy on the VPS

```
freezers.example.com {
	encode gzip
	reverse_proxy https://freezer-host.<tailnet>.ts.net {
		header_up Host {upstream_hostport}
	}
}
```

`header_up Host` makes Tailscale Serve accept the request (its certificate is for the
`ts.net` name). The host trusts the `X-Forwarded-*` headers Caddy adds, and with
`PUBLIC_URL` set the links it gives teams use the public name either way.

## Updating

Merge to `main`, wait for the `image` workflow to finish, then in Unraid: Docker →
`freezer-host` → Force update (or "Check for updates" → "Apply update"). State in
`/data` survives. To roll back, set the repository to a `:sha-<short>` tag.

Measurements of the last hour are kept in memory only, so an update during a session
blanks the charts for a few minutes; stores and tokens are kept.
