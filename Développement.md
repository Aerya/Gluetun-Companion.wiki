# Développement

## Tests

Les tests Python sont dans `tests/` et se lancent avec :

```bash
pytest -q
```

Les images Companion et Sidecar sont construites par GitHub Actions. Les workflows vérifient aussi les dépendances, les images Docker et les vulnérabilités Trivy.

## Structure

- `app/` : application Flask, routes, base SQLite, scheduler et logique Gluetun ;
- `sidecar/` : service de mesure dans le tunnel VPN ;
- `assets/` : logos, dashboard Grafana et ressources statiques ;
- `templates/unraid/` : template DockerMan ;
- `tests/` : tests unitaires et d’intégration légère.

Les pull requests et leurs résumés sont rédigés en français dans le projet.
