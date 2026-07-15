# Installation

## Requirements

- Docker and Docker Compose v2.
- An existing, working Gluetun container.
- Docker socket access, directly or through a secured proxy.
- Gluetun’s Compose directory mounted into Companion read/write if switches must update the configuration.

## Minimal Compose

```yaml
services:
  gluetun-companion:
    image: ghcr.io/aerya/gluetun-companion:latest
    container_name: gluetun-companion
    restart: unless-stopped
    ports:
      - "8765:8765"
    environment:
      - TZ=Europe/Paris
      - GLUETUN_CONTAINER=gluetun
      - COMPOSE_DIR=/gluetun-compose
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /path/to/compose:/gluetun-compose:rw
      - /path/to/appdata/gluetun-companion:/data
```

`GLUETUN_CONTAINER` must match the real Gluetun container name. Host port `8765` can be remapped.

## First launch

Open `http://server-address:8765`, set the password if requested, verify the detected Gluetun container and import the active provider catalogue.

For Unraid, see [[Unraid-en]]. For networking and tests, see [[Operation-en]].
