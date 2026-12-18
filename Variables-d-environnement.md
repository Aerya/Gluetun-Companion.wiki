# Variables d'environnement

| Variable | Défaut | Description |
|---|---|---|
| `SECRET_KEY` | *(requis)* | Clé Flask pour les sessions |
| `GLUETUN_HOST` | `host.docker.internal` | Hôte du proxy HTTP Gluetun |
| `GLUETUN_PROXY_PORT` | `8887` | Port du proxy HTTP Gluetun |
| `TRAFFIC_RELAY_ALLOW` | vide | IPv4 privées ou CIDR autorisés, séparés par des virgules. Obligatoire pour le relais. [Trafic VPN](https://github.com/Aerya/Gluetun-Companion/wiki/Trafic-VPN) |
| `TRAFFIC_GATEWAY_CHAIN` | HYDRA_GATEWAY | Chaîne iptables de la passerelle. [Trafic VPN](https://github.com/Aerya/Gluetun-Companion/wiki/Trafic-VPN) |
| `TRAFFIC_DOCKER_HOST` | DOCKER_HOST | Proxy Docker dédié aux mesures. [Trafic VPN](https://github.com/Aerya/Gluetun-Companion/wiki/Trafic-VPN) |
| `GLUETUN_CONTAINER` | `gluetun-airvpn` | Nom du container Gluetun |
| `COMPOSE_DIR` | `/compose` | Chemin (dans le container) du dossier compose Gluetun |
| `CONTROL_BACKEND` | `auto` | Backend de contrôle : détection automatique, ou `compose` / `unraid` pour forcer le mode |
| `UNRAID_TEMPLATE_DIR` | `/boot/config/plugins/dockerMan/templates-user` | Dossier des templates DockerMan Unraid, à monter en écriture si `CONTROL_BACKEND=unraid` ou si le container Gluetun est détecté comme DockerMan |
| `DATA_DIR` | `/data` | Dossier de la base SQLite |
| `OPENVPN_CONFIG_DIR` | `/openvpn` | Dossier accessible en écriture par Companion pour les fichiers Custom OpenVPN |
| `OPENVPN_CONTAINER_DIR` | `/gluetun/openvpn` | Chemin équivalent vu depuis le container Gluetun |
| `DOCKER_HOST` | *(socket local)* | Remplacer par `tcp://socket-proxy:2375` si vous utilisez le proxy Tecnativa |
| `METRICS_TOKEN` | *(vide)* | Si défini, l'endpoint `/metrics` exige `Authorization: Bearer <token>` ; laisser vide pour un accès libre (standard réseau interne) |

Les paramètres de benchmark (flux, durée, warm-up, retry…) se configurent dans l'UI → **Paramètres**.

---
