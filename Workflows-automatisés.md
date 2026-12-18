# Workflows automatisés

Les liens ci-dessous ouvrent les fichiers de configuration du dépôt.

| Automatisation | Déclenchement | Rôle |
|---|---|---|
| [Build & publication Docker](https://github.com/Aerya/Gluetun-Companion/blob/main/.github/workflows/docker-publish.yml) | Chaque PR, chaque push sur `main` et chaque tag `v*` | Construit les images Companion et Sidecar pour `amd64`/`arm64`. Sur `main` et les tags, publie les images dans GHCR. Sur les PR, exécute aussi un smoke test HTTP en `amd64`. |
| [Tests](https://github.com/Aerya/Gluetun-Companion/blob/main/.github/workflows/tests.yml) | Pull requests et mises à jour de main | Exécute la suite pytest avec une API Docker simulée. |
| [Dependabot](https://github.com/Aerya/Gluetun-Companion/blob/main/.github/dependabot.yml) | Le lundi matin | Propose des mises à jour des dépendances Python, des images Docker et des actions GitHub. |
| [Fusion Dependabot](https://github.com/Aerya/Gluetun-Companion/blob/main/.github/workflows/dependabot-auto-merge.yml) | Mise à jour d’une PR Dependabot | Demande une fusion squash automatique pour les correctifs et les versions mineures. |
| [Trivy](https://github.com/Aerya/Gluetun-Companion/blob/main/.github/workflows/security-trivy.yml) | PR, main, chaque jour à 04 h 15 UTC ou sur demande | Analyse le système de fichiers du projet. Pour une PR, compare les vulnérabilités HIGH et CRITICAL corrigibles à celles de la base. |

Une réussite du workflow Docker signifie que les images se construisent et démarrent dans le smoke test. Pour empêcher techniquement la fusion d’une PR en cas d’échec, les contrôles concernés doivent également être déclarés comme **required status checks** dans les règles de protection de `main`.

---
