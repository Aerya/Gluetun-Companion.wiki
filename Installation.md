# Installation

## Prérequis

- Docker et Docker Compose v2.
- Un container Gluetun existant et fonctionnel.
- Le socket Docker, directement ou via un proxy sécurisé.
- Le dossier Compose de Gluetun monté dans Companion en lecture/écriture si les bascules doivent modifier la configuration.

## Compose minimal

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
      - /chemin/du/compose:/gluetun-compose:rw
      - /chemin/appdata/gluetun-companion:/data
```

Le nom de `GLUETUN_CONTAINER` doit correspondre au nom réel du container Gluetun. Le port `8765` peut être remappé côté hôte.

## Première ouverture

Ouvrir `http://adresse-du-serveur:8765`, définir le mot de passe si demandé, vérifier le container Gluetun détecté puis importer le catalogue du fournisseur actif.

Pour Unraid, voir [[Unraid]]. Pour le réseau et les tests, voir [[Fonctionnement]].
