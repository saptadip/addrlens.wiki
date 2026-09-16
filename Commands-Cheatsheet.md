# Commands Cheatsheet

Operator quick-reference for **AddrLens** in production. Unless noted otherwise, every command runs **on the Hetzner production box**, as the `sapta` user, from `/srv/addrlens/repo/v0.1` (the compose project root). Source: `v0.1/docs/hetzner-deploy.md`, `v0.1/ops/deploy/README.md`, `v0.1/ops/cloudflared/README.md`, `v0.1/docs/cloudflare-waf-setup.md`, `docs/architecture.md`, and the compose/ops files under `v0.1/`.

A shorthand used throughout below:

```bash
alias dc='docker compose -f docker-compose.yml -f docker-compose.prod.yml --env-file /srv/addrlens/.env.production'
```

(Not a real alias in the repo — just a convention this page uses so commands fit on one line. Substitute the full `docker compose -f docker-compose.yml -f docker-compose.prod.yml --env-file /srv/addrlens/.env.production` in real use, or define the alias yourself in `~/.bashrc` on the box.)

---

## 1. Server Access & Bootstrap

One-time setup commands for provisioning the box and getting SSH/Git working.

| Command | Description |
|---|---|
| `ssh sapta@<box-ip>` | Log in to the production Hetzner box as the deploy user. |
| `ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_addrlens -N ""` | Generate a dedicated deploy key on the box (used for the read-only GitHub deploy key, not your personal key). |
| `cat ~/.ssh/id_ed25519_addrlens.pub` | Print the public key to paste into GitHub repo Settings, Deploy keys. |
| `ssh -T git@github.com` | Verify the deploy key works; expect a successful authentication message. |
| `sudo mkdir -p /srv/addrlens && sudo chown sapta:sapta /srv/addrlens` | Create and own the app's root directory before first clone. |
| `git clone git@github.com:saptadip/addrlens.git repo` | Clone the repo into `/srv/addrlens/repo` via the deploy key. |
| `sudo bash ops/deploy/bootstrap.sh` | Idempotent one-shot host provisioning: installs Docker Engine + Compose plugin, ufw, fail2ban, unattended-upgrades, 4 GB swapfile, Docker log rotation, and installs+enables the weekly OSM refresh systemd timer. Run from `/srv/addrlens/repo/v0.1` as root. |
| `sudo reboot` | Required after attaching a Primary IPv4 to a fresh Hetzner box (v6-only boxes have no public route). |

---

## 2. First Deploy (fresh box, run once)

Bring a freshly bootstrapped box to a live, serving state.

| Command | Description |
|---|---|
| `mkdir -p /srv/addrlens/models && curl -L -o /srv/addrlens/models/Qwen2.5-1.5B-Instruct-Q4_K_M.gguf "https://huggingface.co/bartowski/Qwen2.5-1.5B-Instruct-GGUF/resolve/main/Qwen2.5-1.5B-Instruct-Q4_K_M.gguf?download=true"` | Download the ~940 MB local-fallback LLM weights (Debian 13 blocks system pip, so this bypasses the `hf` CLI). |
| `cp /srv/addrlens/repo/v0.1/.env.production.example /srv/addrlens/.env.production && chmod 600 /srv/addrlens/.env.production` | Seed the production secrets file with correct permissions (owner read/write only). |
| `vim /srv/addrlens/.env.production` | Fill in required values: `TUNNEL_TOKEN`, `SENTRY_DSN_APP`, `SENTRY_DSN_INFERENCE`, etc. |
| `dc build` | Cold-build the `app` and `inference` images (~10 min — `llama-cpp-python` compiles from source). |
| `dc run --rm --entrypoint python app -m scripts.refresh_osm_amenities` | Seed the OSM amenities/address snapshot before first `up` — the app reads this file at boot and will not have data otherwise. |
| `ls -lh /srv/addrlens/data/osm/berlin-amenities.json` | Confirm the seeded snapshot exists and is a sane size (expect ~13 MB). |
| `dc up -d` | Start the full stack (app, inference, cloudflared, and once configured, umami/umami-db) in the background. |
| `dc logs -f cloudflared` | Tail tunnel logs; look for "Registered tunnel connection" to confirm ingress is live. |
| `curl -sSf https://addrlens.de/health` | External health check through Cloudflare; expect a status ok JSON body. |
| `curl -sSf https://addrlens.de/ready` | External readiness check; expect status ready once the in-process Index has finished booting. |
| `curl -sSf 'https://addrlens.de/api/lookup?address=Bergmannstra%C3%9Fe+27,+10961' | jq '.lens|keys'` | End-to-end smoke test of the core lookup endpoint. |

---

## 3. Routine Deployment (every release)

Run after `git push origin main` has landed new code.

| Command | Description |
|---|---|
| `cd /srv/addrlens/repo/v0.1 && ./ops/deploy/update.sh` | The standard deploy command. Records the current SHA for rollback, fast-forwards to `origin/main`, stamps `GIT_SHA` into the env file, rebuilds only `app`+`inference`, recreates changed containers, polls `/ready` for up to 90 s, and prunes images older than a week. Exits non-zero if the app never becomes ready. |
| `DEPLOY_BRANCH=<branch> ./ops/deploy/update.sh` | Deploy a branch other than `main` (e.g. to test a hotfix branch in prod before merging). |
| `dc build --pull app inference` | Manually rebuild just the two application images (what `update.sh` does under the hood). |
| `dc up -d --remove-orphans` | Recreate containers whose config/image changed and remove any that are no longer defined in compose. |
| `docker image prune -f --filter "until=168h"` | Delete dangling images older than 7 days to keep disk usage in check (run weekly by `update.sh`). |

---

## 4. Rollback

| Command | Description |
|---|---|
| `./ops/deploy/rollback.sh` | Roll back to the SHA recorded in `/srv/addrlens/last-deployed.sha` (i.e., undo the most recent `update.sh`). Rebuilds and force-recreates `app` + `inference` at that commit. |
| `./ops/deploy/rollback.sh <sha>` | Roll back (or forward) to any specific commit SHA. |
| `cat /srv/addrlens/last-deployed.sha` | Check which SHA a rollback would target. |

---

## 5. Docker Compose — Stack Management

Everyday container lifecycle commands. All require the two `-f` compose files plus `--env-file` (see the alias note above) except where a plain `docker` command is shown.

| Command | Description |
|---|---|
| `dc ps` | List all stack containers and their health/status at a glance. |
| `dc ps umami-db umami` | Check the status of a specific subset of services (e.g. confirm Umami reached "healthy"). |
| `dc up -d <service>` | Start/create a single service (e.g. `umami`, `umami-db`) without touching the rest of the stack. |
| `dc up -d --force-recreate <service>` | Recreate a container so environment variable changes take effect — plain `restart` does not re-read env vars, only a recreate does. Needed after editing `.env.production` (Sentry DSNs, Umami secrets, etc). |
| `dc up -d --no-deps <service>` | Recreate one service without also restarting the services it depends on (e.g. restart `umami` without bouncing `umami-db`). |
| `dc restart <service>` | Restart a container in place (keeps the same env — use `up -d --force-recreate` instead if you just changed `.env.production`). |
| `dc pull <service>` | Pull a newer image for a service that uses a published image (e.g. `umami`) rather than building from source. |
| `dc exec <service> <cmd>` | Run a command inside a running container, e.g. `dc exec app sh`. |
| `dc exec -T app python -c "..."` | Run a one-off Python snippet inside the `app` container non-interactively (the `-T` disables TTY allocation, used by `update.sh`'s readiness probe). |
| `docker exec <container-name> <cmd>` | Run a command by container name directly (bypassing compose file lookup) — e.g. `docker exec v01-app-1 python -c "..."`. Get the exact name from `dc ps`. |
| `docker stats` | Live CPU/memory/network usage per container — first stop when memory pressure or a runaway process is suspected. |
| `docker inspect <container> | grep -i oom` | Check whether a container was killed by the OOM killer (`OOMKilled: true`). |
| `docker manifest inspect ghcr.io/umami-software/umami:<tag>` | Verify a new Umami image tag's digest/variant before bumping the pinned version in `docker-compose.prod.yml`. |

---

## 6. Logs & Monitoring

| Command | Description |
|---|---|
| `dc logs -f app` | Tail the FastAPI app service logs live. |
| `dc logs -f inference` | Tail the LLM inference service logs; watch for a "fell back to local" message when Cloudflare Workers AI fails over to the local backend. |
| `dc logs -f cloudflared` | Tail the Cloudflare Tunnel sidecar logs; the key line to look for is "Registered tunnel connection". |
| `dc logs -f umami` | Tail the analytics dashboard logs, e.g. to confirm a clean boot after adding the 2FA encryption key. |
| `dc logs --tail=100 <service>` | Print just the last 100 lines instead of following live — useful for pasting into an incident report. |
| `systemctl list-timers refresh-osm-amenities.timer` | Confirm the weekly OSM data-refresh timer is scheduled; the NEXT column should show the upcoming Sunday 03:00. |
| `sudo journalctl -u refresh-osm-amenities.service -n 100 --no-pager` | View the last 100 log lines from the most recent OSM refresh run. |
| `dig +short umami.addrlens.de` | Confirm the Umami subdomain resolves to Cloudflare's anycast IPs (same pattern as the apex). |

---

## 7. Health Checks & Verification

| Command | Description |
|---|---|
| `curl -sSf https://addrlens.de/health` | Liveness probe through Cloudflare — should always return ok even while `/ready` is still warming up. |
| `curl -sSf https://addrlens.de/ready` | Readiness probe — 503 until the in-process Index has finished loading all WFS/OSM layers at boot. |
| `curl -sSf http://localhost:8001/health` | Same liveness check run from inside the box, bypassing Cloudflare entirely — useful when the tunnel itself is suspect. |
| `dc exec app curl -sSf http://127.0.0.1:8001/health` | Health check from inside the `app` container — the only way to reach the origin at all, since the box has no public port besides SSH. |
| `curl https://gdi.berlin.de/services/wfs/schulen?...&outputFormat=application/json | head` | Check whether the Berlin Senate WFS is serving JSON or returning an HTML maintenance page — the single largest external dependency risk. |

---

## 8. Troubleshooting

Common production incidents and the diagnostic/fix commands for each.

| Symptom | Command(s) | Description |
|---|---|---|
| 502 from Cloudflare | `dc ps` then `dc logs cloudflared` | Usually the origin app is mid-restart (during a deploy) or `cloudflared` lost its tunnel connection. |
| `/ready` stuck at 503 | `curl https://gdi.berlin.de/services/wfs/...` and `ls /srv/addrlens/data/osm/berlin-amenities.json` | The in-process Index failed to boot — either the Berlin WFS is down, or the OSM snapshot file is missing/too small (expect >10 MB). |
| Inference container OOM-killed | `docker inspect v0.1-inference-1 | grep -i oom` | If `OOMKilled: true`, raise `mem_limit` in `docker-compose.prod.yml`, add swap, drop to a smaller model quant (Q3_K_M), or upgrade the box. |
| Cloudflare Tunnel disconnected | `dc restart cloudflared` | 5-second recovery for a dropped tunnel connection. If it keeps failing, the `TUNNEL_TOKEN` is likely stale — regenerate in the CF dashboard and update `.env.production`. |
| `git clone`/`git pull` network unreachable | `ip a`, check Hetzner console | Box has no public IPv4 route (CGNAT-only). Attach a Primary IPv4 in the Hetzner console, then `sudo reboot`. |
| `git clone` rejects password auth | use `git@github.com:saptadip/addrlens.git` | GitHub disabled HTTPS password auth; must clone/pull over SSH using the deploy key. |
| `bootstrap.sh` 404s on the Docker apt repo | re-check OS image | The script targets Debian's Docker repo; running it on an Ubuntu image fails. Rebuild the box as Debian 13 (trixie). |
| OSM seed step: PermissionError on the tmp file | `sudo chown -R 10001:10001 /srv/addrlens/data/osm /srv/addrlens/models` | Containers run as UID 10001; bind-mounted dirs must be owned by that UID, not the deploy user's UID 1000. |
| Cloudflare "DNS record already exists" when creating the tunnel | fix in CF dashboard, no CLI | Delete the conflicting apex A/AAAA record in Cloudflare DNS (keep MX/TXT/SRV — those are email routing). |
| Deploy never becomes ready (update.sh fails) | `dc logs --tail=100 app` then `./ops/deploy/rollback.sh $PREV_SHA` | `update.sh` prints the exact rollback command to run when its 90-second readiness gate times out. |

---

## 9. Scheduled Data Refresh (Weekly OSM Snapshot)

The amenities/address-autocomplete data is refreshed weekly by a systemd timer. Manual controls:

| Command | Description |
|---|---|
| `systemctl list-timers refresh-osm-amenities.timer` | Show when the timer last ran and when it will next fire (Sunday 03:00 Europe/Berlin + up to 15 min random delay). |
| `sudo systemctl start refresh-osm-amenities.service` | Force an out-of-schedule refresh run right now. |
| `sudo journalctl -u refresh-osm-amenities.service -n 100 --no-pager` | Inspect the output/errors of the last refresh run. |
| `dc run --rm --entrypoint python app -m scripts.refresh_osm_amenities` | Manually re-run the full refresh (download Geofabrik PBF, re-parse, rewrite snapshot) inside the `app` image, same as the timer does. |
| `dc run --rm --entrypoint python app -m scripts.refresh_osm_amenities --skip-download` | Re-parse an already-downloaded `.osm.pbf` without re-fetching it from Geofabrik — useful when only the filter rules changed. |
| `dc restart app` | Restart the app so it picks up a freshly written snapshot (the systemd service does this automatically). |
| `ls -lh /srv/addrlens/data/osm/berlin-amenities.json /srv/addrlens/data/osm/berlin-addresses.json` | Confirm both output files exist and have plausible sizes after a refresh. |

---

## 10. Secrets & Environment Configuration

| Command | Description |
|---|---|
| `sudo vim /srv/addrlens/.env.production` | Edit the production secrets file (git-ignored, chmod 600, never leaves the box). |
| `openssl rand -hex 24` | Generate a value for `UMAMI_DB_PASSWORD`. |
| `openssl rand -hex 32` | Generate a value for `UMAMI_APP_SECRET` or `UMAMI_TWO_FACTOR_ENCRYPTION_KEY`. |
| `sudo chmod 600 /srv/addrlens/.env.production` | Re-confirm tight permissions after any manual edit. |
| `grep -q '^GIT_SHA=' .env.production` | Check whether the `GIT_SHA` line already exists before appending (what update.sh/rollback.sh do internally). |

---

## 11. Cloudflare Tunnel Management

| Command | Description |
|---|---|
| `dc logs cloudflared --tail=100` | Check tunnel status; look for auth failures (token rotated/revoked) vs network errors (outbound 443 blocked). |
| `dc restart cloudflared` | Reconnect after a dropped tunnel. |
| `dc up -d cloudflared` | Restart only `cloudflared` after updating `TUNNEL_TOKEN` in `.env.production` (e.g. after rotating a compromised token). |
| `curl -sSf http://localhost:8001/health` | Confirm the origin itself is healthy when Cloudflare's dashboard shows the tunnel as connected but users still see errors. |

---

## 12. WAF & Rate-Limit Verification

Run these from a machine that is not the Hetzner box, so requests actually traverse the Cloudflare edge.

| Command | Description |
|---|---|
| `for i in $(seq 1 8); do curl -sS -o /dev/null -w "#$i %{http_code}\n" "https://addrlens.de/api/history?lat=52.55&lon=13.47&street=X&hnr=1&plz=13088"; done` | Verify the free-tier Rate Limiting Rule (5 req/10s per IP) — expect 403 from roughly the 6th request onward. |
| `curl -sS -o /dev/null -w "%{http_code}\n" -A "" https://addrlens.de/api/lookup?address=Test` | Verify the "block empty User-Agent on /api/*" Custom Rule — expect an immediate 403. |

---

## 13. Umami Analytics Administration

| Command | Description |
|---|---|
| `dc up -d umami-db umami` | Bring up the self-hosted analytics stack (first boot takes ~30s for Prisma DB migrations). |
| `dc ps umami-db umami` | Confirm both reach healthy/Up. |
| `dc exec umami sh -c 'grep -m1 "version" /app/package.json'` | Check the running Umami version (needed before enabling TOTP 2FA, which requires v3.3.0+). |
| `dc pull umami && dc up -d --no-deps umami` | Upgrade Umami to a newer pinned image tag. |
| `dc up -d --no-deps umami` | Restart only Umami (e.g. after adding `UMAMI_TWO_FACTOR_ENCRYPTION_KEY`) without disturbing `umami-db`. Must be run with `--env-file /srv/addrlens/.env.production` — Umami's compose service uses variable interpolation, not env_file, so omitting it silently blanks secrets like the 2FA key. |
| `curl -sS https://addrlens.de/ | grep -c 'data-website-id='` | Confirm the tracker snippet is actually being injected into served HTML (expect 1). |

---

## 14. Error Tracking (Sentry) Verification

| Command | Description |
|---|---|
| `dc up -d --force-recreate app inference` | Apply new `SENTRY_DSN_APP`/`SENTRY_DSN_INFERENCE` values from `.env.production` (env vars are fixed at container-create time, so a plain restart won't pick them up). |
| `docker exec v01-app-1 python -c "import sentry_sdk; sentry_sdk.capture_message('addrlens Sentry wiring check', level='info')"` | Fire a controlled test event from the app container to confirm Sentry ingestion is working. Repeat against the inference container name to verify that project too. |

---

## 15. Security Hardening

| Command | Description |
|---|---|
| `sudo vim /etc/ssh/sshd_config` | Edit SSH daemon config — set PermitRootLogin no, PasswordAuthentication no, PubkeyAuthentication yes. |
| `sudo systemctl reload sshd` | Apply SSH config changes without dropping the current session. Always open a second terminal and confirm login works before closing the first, to avoid self-lockout. |
| `sudo ufw allow 22/tcp comment 'SSH'` | Explicitly allow SSH through the firewall (done by bootstrap.sh; needed again if moving SSH to a non-default port). |
| `sudo ufw status` | Review current firewall rules. |
| `systemctl status fail2ban` | Confirm the SSH brute-force protection service is active. |

---

## 16. In-Container Diagnostics (Selfchecks)

Pure, fast, side-effect-free checks that exercise a single module's contract — handy for isolating a problem to one subsystem without a full redeploy. Run inside the `app`/`inference` container on the box via `dc exec`.

| Command | Description |
|---|---|
| `dc exec app python -m app.selfcheck` | Full live-network boot check — pulls all WFS layers from gdi.berlin.de; the definitive test of whether the Index can actually boot right now. |
| `dc exec app python -m app.core.scorer` | Pure assertion check of tier boundaries and lens-composition logic (no network). |
| `dc exec app python -m app.core.rate_limit` | Verifies CF-Connecting-IP header extraction logic used for per-IP rate limiting. |
| `dc exec app python -m app.core.address_index` | Verifies address normalization (umlaut folding, street-suffix handling). |

---

### Notes

- All `docker compose` commands above assume you are in `/srv/addrlens/repo/v0.1` and use both compose files (`docker-compose.yml` + `docker-compose.prod.yml`) plus `--env-file /srv/addrlens/.env.production` — omitting any of the three is a common source of confusion, especially for `umami`, whose secrets are compose-time interpolated.
- Exact container names (`v01-app-1`, `v0.1-inference-1`, etc.) depend on the Compose project name, which defaults to the containing directory name. Always confirm with `dc ps` rather than assuming a name.
- Source docs for this page: `v0.1/docs/hetzner-deploy.md`, `v0.1/ops/deploy/README.md`, `v0.1/ops/cloudflared/README.md`, `v0.1/docs/cloudflare-waf-setup.md`, `docs/architecture.md`.
