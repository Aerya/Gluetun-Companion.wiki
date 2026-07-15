# Configuration

## Main variables

| Variable | Default | Purpose |
|---|---:|---|
| `TZ` | `UTC` | UI and scheduler timezone |
| `GLUETUN_CONTAINER` | — | Name of the controlled Gluetun container |
| `COMPOSE_DIR` | — | Gluetun Compose directory |
| `WEBUI_PORT` | `8765` | UI listening port |
| `WEBUI_PASSWORD` | — | UI password |
| `DOCKER_SOCKET` | local socket | Docker socket or Docker proxy |
| `SIDECAR_IMAGE` | GHCR image | Image used for sidecar benchmarks |

Values can be provided in Compose or in a `.env` file, depending on the installation.

## VPN profiles

Profiles store the provider, protocol (`wireguard` or `openvpn`) and credentials specific to that profile. Secrets are encrypted in the database. During a switch, Companion writes the required Compose override and removes variables inherited from another profile.

## Measurement settings

Sidecar mode is recommended: Companion clones the Gluetun configuration into a test container and measures throughput inside its network namespace. HTTP proxy mode is suitable for quick checks without a reconnection.

Intelligent selection, allowed Gluetun types, country exclusions, tracker thresholds, notifications and pools are available in **Settings**.
