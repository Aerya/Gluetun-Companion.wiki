# Dépannage

## L’interface ne voit pas Gluetun

Vérifier `GLUETUN_CONTAINER`, l’accès au socket Docker et le nom réel avec `docker ps`. Si le Compose est utilisé pour les bascules, vérifier aussi `COMPOSE_DIR` et les droits d’écriture.

## Le benchmark sidecar échoue

Vérifier que l’image `ghcr.io/aerya/gluetun-companion-sidecar:latest` est accessible, que le container Gluetun fournit les variables nécessaires et que le réseau Docker autorise la création d’un namespace partagé.

## Les trackers sont bloqués

Tester d’abord le mode proxy et la résolution DNS. Si Gluetun bloque un domaine via `BLOCK_MALICIOUS`, ajouter une exception ciblée dans `DNS_UNBLOCK_HOSTNAMES`. En mode « trackers cochés », vérifier aussi que l’URL est activée.

## Après une bascule, un container dépendant reste arrêté

Vérifier `network_mode: service:gluetun`, la liste des containers à recréer et les logs de la bascule. Les containers volontairement stoppés ne sont pas relancés automatiquement.
