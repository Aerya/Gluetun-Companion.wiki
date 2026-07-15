# Configuration

## Variables principales

| Variable | Défaut | Rôle |
|---|---:|---|
| `TZ` | `UTC` | Fuseau horaire de l’interface et du scheduler |
| `GLUETUN_CONTAINER` | — | Nom du container Gluetun contrôlé |
| `COMPOSE_DIR` | — | Dossier du Compose Gluetun |
| `WEBUI_PORT` | `8765` | Port d’écoute de l’interface |
| `WEBUI_PASSWORD` | — | Mot de passe de l’interface |
| `DOCKER_SOCKET` | socket local | Socket Docker ou proxy Docker |
| `SIDECAR_IMAGE` | image GHCR | Image utilisée pour les benchmarks sidecar |

Les valeurs peuvent être définies dans le Compose ou dans un fichier `.env` selon l’installation.

## Profils VPN

Les profils enregistrent le fournisseur, le protocole (`wireguard` ou `openvpn`) et les identifiants propres au profil. Les secrets sont chiffrés dans la base de données. Lors d’une bascule, Companion génère l’override Compose nécessaire et nettoie les variables héritées d’un autre profil.

## Réglages de mesure

Le mode sidecar est recommandé : Companion clone la configuration de Gluetun dans un container de test, puis mesure le débit dans son namespace réseau. Le mode proxy HTTP convient aux contrôles rapides sans reconnexion.

Les options de sélection intelligente, types Gluetun autorisés, exclusions de pays, seuils trackers, notifications et pools sont disponibles dans l’interface **Paramètres**.
