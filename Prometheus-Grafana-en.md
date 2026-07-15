# Prometheus and Grafana

The `GET /metrics` endpoint exposes Companion metrics in Prometheus format. Prometheus can scrape it from any network where port `8765` is reachable.

The repository provides a Grafana dashboard in `assets/grafana-dashboard.json`. Import the file, select the Prometheus data source and make sure the target points to `gluetun-companion:8765` or the corresponding published address.

Metrics cover tests, failures, throughput, VPN state, switches and trackers.
