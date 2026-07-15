# Port forwarding

Companion prend en charge trois modes :

- règles fournisseur, notamment AirVPN et les fournisseurs à port dynamique ;
- port forwarding natif Gluetun via `/v1/portforward` ;
- règles custom pour les installations particulières.

Après une bascule ou un renouvellement détecté, Companion peut appliquer les règles et synchroniser le port d’écoute avec qBittorrent ou rTorrent. Les hooks `on_port_change` peuvent déclencher une action externe.

Pour ProtonVPN, le port NAT-PMP est attribué dynamiquement : il ne faut pas le publier comme un port fixe dans Compose. Activez le port forwarding dans le profil ProtonVPN et utilisez le mode natif ou la règle fournisseur prévue.
