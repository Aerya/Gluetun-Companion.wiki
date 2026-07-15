# Development

## Tests

Python tests are under `tests/` and can be run with:

```bash
pytest -q
```

Companion and Sidecar images are built by GitHub Actions. The workflows also check dependencies, Docker images and Trivy vulnerabilities.

## Structure

- `app/`: Flask application, routes, SQLite database, scheduler and Gluetun logic;
- `sidecar/`: measurement service inside the VPN tunnel;
- `assets/`: logos, Grafana dashboard and static resources;
- `templates/unraid/`: DockerMan template;
- `tests/`: unit and lightweight integration tests.

Pull requests and their summaries are written in French in this project.
