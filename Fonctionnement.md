# Fonctionnement

## Mode Sidecar

Pour chaque serveur testé, Companion crée un container `gluetun-companion-test` configuré avec le serveur cible, puis attache `gluetun-companion-sidecar` à son namespace réseau. Les mesures Ookla, librespeed, iperf3, DNS, jitter et perte de paquets sont prises dans le tunnel de test. Le Gluetun principal n’est pas redémarré pendant le benchmark.

## Mode proxy HTTP

Le mode proxy envoie les vérifications HTTP à travers le proxy exposé par Gluetun. Il est plus rapide et n’interrompt pas le tunnel, mais ne convient pas aux mesures UDP et à certaines métriques réseau.

## Sélection et bascule

Le score combine débit actuel, historique, latence, jitter, perte de paquets, stabilité et profil d’usage. Les modes de bascule incluent aléatoire, round-robin et meilleur débit historique. Les pools peuvent appliquer une politique indépendante et un calendrier propre.

## Containers dépendants

Les containers utilisant `network_mode: service:gluetun` peuvent être détectés et recréés après une bascule. Les containers à stopper ou redémarrer sont configurables et l’ordre est conservé.

## Historique

Les résultats sont conservés par serveur, fournisseur, profil et type de test. La vue historique expose les patterns horaires, la confiance et les composantes du score.
