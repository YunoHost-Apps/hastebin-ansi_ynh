The app only supports being served at the root of its domain: its frontend and API clients use absolute URLs, so it cannot live under a sub-path (`/hastebin`). Moving it to a sub-path via `yunohost app change-url` will break the web interface.

Options are managed in `__INSTALL_DIR__/config.yaml`, which the package rewrites at every install/upgrade — edit it with care.

The pastes are plain files under `__DATA_DIR__/documents`.

The service logs to the systemd journal: `journalctl -u __ID__`.
