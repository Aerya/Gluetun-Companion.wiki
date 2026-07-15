# Troubleshooting

## The UI cannot find Gluetun

Check `GLUETUN_CONTAINER`, Docker socket access and the real name with `docker ps`. If Compose is used for switches, also check `COMPOSE_DIR` and write permissions.

## Sidecar benchmark fails

Check that `ghcr.io/aerya/gluetun-companion-sidecar:latest` is accessible, that the Gluetun container provides the required variables and that Docker networking allows a shared namespace to be created.

## Trackers are blocked

First test proxy mode and DNS resolution. If Gluetun blocks a domain through `BLOCK_MALICIOUS`, add a targeted `DNS_UNBLOCK_HOSTNAMES` exception. In “checked trackers” mode, also verify that the URL is enabled.

## A dependent container remains stopped after a switch

Check `network_mode: service:gluetun`, the recreate list and switch logs. Containers intentionally stopped are not started automatically.
