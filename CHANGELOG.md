# Changelog

## 0.5.0

- Compose: the default image tag is now `0.5`. If you set `SKYLEDGER_VERSION=0.4` in `.env`, change it to `0.5` to upgrade.
- Web UI preview: `skyledger web` serves the start of skyledger's own web UI on port 1200: the Now page (reception rose over a map, live aircraft, key numbers, worth a look, in range, traffic charts). Off by default (Compose: add `web` to `COMPOSE_PROFILES`; Helm: `web.enabled=true`). It has no login, so keep it on your LAN or VPN. It reads the database as the read-only login and never gets the owner's password. Grafana is unchanged.
- Web UI: the rose zooms (50, 100, 150, 200 or 300 nm at the rim; the browser remembers the choice). Without one it starts at the smallest step that holds today's typical reach, so the aircraft in range now aren't bunched in the middle.
- Demo feed: it now reports each aircraft's range and bearing (`r_dst`, `r_dir`) like readsb with a location set, so the demo's live range and bearing panels fill in Grafana too.
- `READONLY_DB_PASSWORD` is the new name for `GRAFANA_DB_PASSWORD` (the read-only login Grafana and the web UI share). The old name still works, nothing to change; if both are set to different values, skyledger refuses to start and says so. The Helm Secret key stays `GRAFANA_DB_PASSWORD`.
- `history` stores the receiver's location (from readsb's receiver.json) in the database each run, for the web UI's map.
- Grafana 13.3.2 (was 13.2.2), in Compose and the Helm chart. The image runs on Alpine 3.25.
- The four Grafana alert rules are gone (receiver stats stale, decoding nothing, history import stale, GPS degraded). Upgrading removes them from Grafana; if you routed them to a contact point, that route no longer gets anything. The Receiver dashboard still shows all four conditions.

## 0.4.0

- skyledger is now written in Go instead of Python. Nothing changes for users: the same commands, settings, database schema, image name and health checks. The image is about 30 MB, and the arm64 build is cross-compiled. Developers: see the README's Development section (`go test ./...`, `go run ./tools/gendashboards`).
- Compose: the default image tag is now `0.4`. If you set `SKYLEDGER_VERSION=0.3` in `.env`, change it to `0.4` to upgrade.
- A password in `TAR1090_URL` (a receiver behind basic auth) is no longer printed in logs and error messages.
- `ingest` and `history` stop cleanly on SIGTERM (`docker compose down`, a pod being replaced) instead of being killed.

## 0.3.5

- Live positions: each history run (at start and nightly) fills gaps in live positions left by an ingest or database outage with the receiver's own history, so the live panels show what was heard meanwhile. Filled stretches have one position per aircraft per minute and no wind, temperature, signal or GPS accuracy data, so those panels stay empty there. Gaps from the current UTC day fill after the next day's import.
- Dashboards: the remaining Receiver panels (Signal and noise, Messages per second, Strong signals, Aircraft heard, Max range) now show an outage as a gap instead of a straight line.

## 0.3.4

- Dashboards: an outage shows as a gap instead of a straight line joining the last point before it to the first one after it. Affects Aircraft tracked and Aircraft by altitude (Overview), Wind speed, Outside air temperature and Wind direction (History), and Aircraft with degraded GPS (Receiver). A stretch with no aircraft at all now shows as a gap too. The other Receiver panels still draw a line across an outage.

## 0.3.3

- Demo feed: aircraft now leave range between passes, so its week of history has many separate flights instead of one 7-day flight per aircraft. The History dashboard's flight log, flights per hour, regulars and rare visitors fill in (the military RCH99 is a C17 that visits every 2.5 days or so), and at least two aircraft are always overhead.

## 0.3.2

- Grafana: dashboards are titled "Skyledger Overview", "Skyledger Receiver" and "Skyledger History", in folder "Skyledger", and the alert rules are in folder "Skyledger" too. If an empty "skyledger" folder is left behind after the upgrade, delete it. Dashboard links (uids) don't change.

## 0.3.1

- History dashboard: "Flights by weekday and hour" is now "Flights per hour, last 7 days": one row per date instead of every weekday folded together, and it always shows the last 7 days (it was blank most of the time on the dashboard's default 24 h range). Narrow columns, so all 24 hours fit without scrolling sideways.
- The two maps fit to all layers again. Fitting to one named layer (0.3.0) never works in Grafana 13; with all layers, re-selecting the view frames your area. The README's Troubleshooting has the details.

## 0.3.0

- Kubernetes: a Helm chart (`oci://ghcr.io/d1srupt3d/charts/skyledger`) that installs the whole stack, TimescaleDB and Grafana included; switch either off to bring your own.
- Breaking: `deploy/kubernetes/` is gone. Use the chart, or `helm template` for plain YAML.
- The Grafana provisioning files moved to `charts/skyledger/grafana/` (Compose mounts them from there; `git pull` is enough).
- The reception maps frame your reception area instead of every point ever heard.
- TimescaleDB runs with `max_locks_per_transaction=128`, for queries across many months of chunks.
- The "Receiver stats stale" (receiver down) and "History import stale" alert descriptions name both `docker compose logs` and `kubectl logs`.

## 0.2.0

- Kubernetes: example manifests in `deploy/kubernetes/`, for a TimescaleDB you already run.
- skyledger no longer needs a superuser: it runs as the owner of its own database.
- The Grafana role reads skyledger's tables only. It used to read every database on the server; upgrading removes that.
- The history service writes heartbeat files for container health checks.

## 0.1.0

First release.

- Live ingest of positions (with weather, autopilot, emergency and GPS integrity fields) and receiver statistics.
- Import of readsb's heatmap replay history, backfilled then kept current nightly.
- Flights, daily statistics, an all-time reception outline and tar1090's aircraft database.
- Three Grafana dashboards and four alert rules.
- A demo feed for trying skyledger without a receiver.
