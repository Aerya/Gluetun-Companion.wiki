# Unraid

The official DockerMan template is available at `templates/unraid/gluetun-companion.xml`.

Important points:

- Companion must be able to access the Docker socket or the configured Docker proxy;
- `/boot/config/plugins/dockerMan/templates-user` must be mounted read/write if Companion manages the Gluetun template;
- the recommended data path is `/mnt/user/appdata/gluetun-companion`;
- the Unraid backend is detected automatically or can be forced with `CONTROL_BACKEND=unraid`.

DockerMan mode persists changes in the template before recreating the container.
