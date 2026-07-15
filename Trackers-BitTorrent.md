# Trackers BitTorrent

## Découverte

Companion récupère les trackers réellement utilisés depuis qBittorrent ou rTorrent/ruTorrent, les déduplique et retire les passkeys, tokens et segments privés avant stockage ou affichage.

## Sélection

Dans **Paramètres → BitTorrent**, chaque URL peut être activée ou ignorée. La liste fournit aussi **Tout cocher** et **Tout décocher**, pratique lorsqu’une découverte remonte plusieurs dizaines ou centaines de trackers mais que seuls quelques-uns doivent servir de référence.

Le périmètre **Trackers cochés seulement** utilise cette sélection. Le périmètre **Tous les trackers détectés** ignore les coches.

## Vérification

Les contrôles vérifient successivement DNS, port et endpoint tracker. Une réponse HTTP `400`, `401`, `403` ou `invalid request` peut être considérée comme joignable : le tracker refuse la requête de test mais répond bien.

Le seuil de réussite est configurable, `80 %` par défaut. Le résultat peut devenir un critère d’éligibilité pour les bascules automatiques et les pools.

## Filtrage DNS Gluetun

Si `BLOCK_MALICIOUS=on` bloque un domaine utile, ajouter une exception ciblée via `DNS_UNBLOCK_HOSTNAMES` est préférable à la désactivation globale du filtrage.
