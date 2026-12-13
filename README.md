# homelab-hancock

It's not quite cattle.

## Grafana dashboards

`grafana/dashboards/` holds dashboards for services hancock itself runs (moved
out of proxmox-manager, which keeps only its fleet/game-server dashboards):

- `caddy-access-logs.json` — reverse-proxy access logs from Loki.
- `media-library.json` — `mms_inventory_*` / `mms_activity_*` gauges that
  media-management-service's `mms inventory scan --push-metrics` pushes to the
  Pushgateway.

Deploy them the way proxmox-manager's `deploy-dashboards` workflow does: the
`pushDashboard` method of a `@keeb/grafana/instance` swamp behavior (global
argument `grafanaUrl: http://grafana.treehouse.lan`; Grafana is authless) with
`--input dashboardFile=grafana/dashboards/<file>.json`. `dashboardFile` is
resolved relative to the swamp repo root, so run it from a swamp repo rooted
here — or import the JSON through Grafana's Dashboards → Import.
