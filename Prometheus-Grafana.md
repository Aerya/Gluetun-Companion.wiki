# Prometheus et Grafana

L’endpoint `GET /metrics` expose les métriques Companion au format Prometheus. Il peut être scrappé par Prometheus depuis le réseau où le port `8765` est accessible.

Le dépôt fournit un dashboard Grafana dans `assets/grafana-dashboard.json`. Importer ce fichier, sélectionner la source Prometheus et vérifier que la cible pointe vers `gluetun-companion:8765` ou vers l’adresse publiée correspondante.

Les métriques couvrent notamment les tests, les échecs, les débits, l’état VPN, les bascules et les trackers.
