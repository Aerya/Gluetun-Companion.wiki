# Gluetun Companion

Gluetun Companion est une interface Web qui pilote un container [Gluetun](https://github.com/qdm12/gluetun) existant : catalogue de serveurs, benchmarks, bascules automatiques ou manuelles, gestion des containers dépendants, port forwarding, contrôle des trackers BitTorrent et métriques Prometheus.

> Statut : bêta. Le projet est principalement éprouvé avec AirVPN. Les autres fournisseurs utilisent la même mécanique, mais doivent être validés en conditions réelles.

## Démarrage rapide

1. Exposer le proxy HTTP de Gluetun sur l’hôte.
2. Monter le dossier contenant le Compose de Gluetun dans Companion.
3. Lancer `ghcr.io/aerya/gluetun-companion:latest`.
4. Ouvrir l’interface sur le port `8765` et importer les serveurs.

Voir [[Installation]] pour le Compose complet et [[Configuration]] pour les variables disponibles.

## Fonctionnalités

- WireGuard et OpenVPN, avec profils VPN et identifiants séparés.
- Benchmarks en mode sidecar, sans redémarrer Gluetun pendant les tests.
- Mode proxy HTTP pour les vérifications rapides.
- Sélection automatique selon le débit, la latence, le jitter, la perte de paquets et l’historique.
- Pools de rotation, failover et sélection intelligente pour les gros catalogues.
- Découverte des trackers depuis qBittorrent ou rTorrent/ruTorrent.
- Contrôle par URL, avec **Tout cocher** et **Tout décocher**.
- Port forwarding fournisseur, natif Gluetun ou personnalisé.
- Notifications Discord/Apprise, API REST, métriques Prometheus et dashboard Grafana.

## Documentation

La structure de cette Wiki reprend les grands thèmes de `README.md` et `README.en.md`. Les README du dépôt restent inchangés pour le moment.
