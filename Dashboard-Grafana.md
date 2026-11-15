# Dashboard Grafana

Un fichier JSON de dashboard Grafana est téléchargeable depuis **Paramètres**. Il est pré-câblé sur les métriques Prometheus de Companion et comprend des panneaux pour :

- Débit descendant/montant par serveur (bar gauge)
- Latence, jitter, perte de paquets, DNS (bar gauge)
- Indice de confiance et score de profil (bar gauge)
- Erreurs par type (donut chart)
- Observation continue : activée/en cours, progression du cycle
- Pools de rotation : nombre de pools, pools automatiques actifs, dernière/prochaine rotation
- Tableau récapitulatif de tous les serveurs
- Filtres automatiques Grafana par provider, profil VPN et serveur

### Métriques Prometheus disponibles

> [!NOTE]
> Les métriques `gluetun_companion_vpn_traffic_*` et `gluetun_companion_vpn_tunnel_*` arrivent avec la [PR #158](https://github.com/Aerya/Gluetun-Companion/pull/158) et ne sont pas encore dans l'image stable publiée.

En plus des métriques de base (`avg_dl`, `avg_ul`, `avg_latency`, `test_count`, `failure_count`, `enabled`, `active`), Companion expose :

| Métrique | Description |
|---|---|
| `gluetun_companion_server_avg_jitter_ms` | Jitter moyen (tests sidecar uniquement) |
| `gluetun_companion_server_avg_loss_pct` | Perte de paquets moyenne |
| `gluetun_companion_server_avg_dns_ms` | Latence DNS moyenne |
| `gluetun_companion_server_confidence` | Indice de confiance : 0=LOW, 1=MEDIUM, 2=HIGH |
| `gluetun_companion_server_score` | Score du profil actif [0–1] |
| `gluetun_companion_server_last_benchmark_ts_seconds` | Timestamp Unix du dernier test |
| `gluetun_companion_benchmark_total_servers`, `*_done_servers`, `*_remaining_servers` | Progression du cycle de benchmark/observation en cours |
| `gluetun_companion_continuous_observation_enabled`, `*_running` | État de l'observation continue |
| `gluetun_companion_rotation_pools_total`, `*_enabled`, `*_auto_enabled` | Compteurs globaux des pools |
| `gluetun_companion_rotation_pool_last_speed_mbps`, `*_last_rotation_timestamp_seconds`, `*_next_rotation_timestamp_seconds` | Métriques par pool (`pool`) |
| `gluetun_companion_vpn_traffic_received_bytes_total`, `*_sent_bytes_total` | Octets reçus / envoyés dans le tunnel VPN réel (compteurs persistés, hors benchmarks) |
| `gluetun_companion_vpn_traffic_receive_bytes_per_second`, `*_transmit_bytes_per_second` | Débit réel courant du tunnel (absent si non mesurable) |
| `gluetun_companion_vpn_tunnel_up` | 1 si l'interface VPN de Gluetun est présente et mesurée (ne prouve pas que le VPN fonctionne) |
| `gluetun_companion_vpn_tunnel_healthy` | Healthcheck Docker de Gluetun à travers le tunnel : 1 sain, 0 en échec (absent si inconnu) |
| `gluetun_companion_vpn_traffic_monitoring_enabled`, `*_monitoring_available{status}` | Mesure activée / disponible (`status` : connected, unavailable, container_down…) |
| `gluetun_companion_vpn_traffic_info{interface,protocol,provider}` | Tunnel mesuré |
| `gluetun_companion_errors_total{type}` | Compteur d'erreurs par type : timeout, connection, vpn, other |

---
