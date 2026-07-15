# Unraid

Le template DockerMan officiel est disponible dans `templates/unraid/gluetun-companion.xml`.

Points importants :

- le container Companion doit pouvoir lire le socket Docker ou le proxy configuré ;
- le dossier `/boot/config/plugins/dockerMan/templates-user` doit être monté en écriture si Companion gère le template Gluetun ;
- le chemin de données recommandé est `/mnt/user/appdata/gluetun-companion` ;
- le backend Unraid est détecté automatiquement ou peut être forcé avec `CONTROL_BACKEND=unraid`.

Le mode DockerMan persiste les changements dans le template avant la recréation du container.
