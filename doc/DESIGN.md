# hastebin-ansi — packaging design

Armbian's Go rewrite of Hastebin: single static binary, file-backed paste store, absolute-URL frontend. The absolute-URL frontend is the property that shapes this package (root-only install).

Anything not mentioned below is standard YunoHost boilerplate identical in most packages.

## Lifecycle
- **Install:** domain + permission questions → pinned tarball → `[resources.go]` toolchain → `go build` into `$install_dir` → render `config.yaml` → nginx/systemd → start.
- **Upgrade:** same build path with `--full_replace --keep="config.yaml"`; `$data_dir` pastes untouched.
- **Backup/restore:** `$install_dir` (binary included — restore never rebuilds) + `$data_dir`; config rerendered only on upgrade, restored verbatim.

## Decisions
- **Source:** commit-pinned GitHub archive tarball, sha256-pinned [manifest.toml L44-L47](../manifest.toml#L44-L47). Upstream publishes no tags/releases → no `autoupdate` possible; manual bump documented in that comment. Manifest `version = 0.0.13~ynh1` mirrors the frontend asset version (`static/index.html?v=`), NOT the pinned commit — they drift independently.
- **Runtime:** `[resources.go]` version `"1.27"` (goenv + xxenv-latest resolves latest 1.27.x; go.mod pins `go 1.27.5` as minimum). Build as `$app` with `GOCACHE`/`GOPATH` under `/opt/$app-build` [scripts/install L33-L45](../scripts/install#L33-L45): in-`$install_dir` caches made upgrade safety-backups ~700 MB.
- **Services:** only the app unit. Logs go to journald (no log file, so no logrotate).
- **Storage:** no DB — pastes are files in `$data_dir/documents` [conf/config.yaml L16](../conf/config.yaml#L16); the app also copies `about.md` into the paste store at every start.
- **Auth:** app has no own login; `ldap=false sso=false`, single `main` permission at `/`; public-for-visitors by default via `init_main_permission`.
- **Email:** no mail.
- **Path:** root-only; frontend/clients fetch `/documents`, `/api/config` from host root. Enforced by pinning the `path` setting to `/` [scripts/install L15](../scripts/install#L15) and excluding tests (see Don't break).
- **Ports/firewall:** loopback only, `main.default = 7777`; nginx proxy with `proxy_params_with_auth`, `client_max_body_size 10M` matches app `max_length` 4000000 [conf/nginx.conf L4-L8](../conf/nginx.conf#L4-L8).
- **Scheduler:** none; expiry cleanup is internal to the binary.
- **Migration:** first release; `ynh_app_setting_set_default --key=path` upgrade guard [scripts/upgrade L22](../scripts/upgrade#L22). No secrets generated — none exist.
- **Sandboxing:** example_ynh hardening baseline, no relaxations; journald capture.
- **Backup:** `$install_dir` + `$data_dir` + nginx + unit; build caches `/opt/$app-build` deliberately NOT backed up (regenerated on next upgrade, removed on remove [scripts/remove L23](../scripts/remove#L23)).
- **Admin-surface:** no config panel — options live in the managed `$install_dir/config.yaml`, rerendered every upgrade; ADMIN.md says so.

## Don't break
- `tests.toml` excludes `install.subdir` and `change_url` [tests.toml L9](../tests.toml#L9): app really cannot serve a sub-path; do not re-add those tests.
- `--keep="config.yaml"` in upgrade's `full_replace` [scripts/upgrade L29](../scripts/upgrade#L29): without it the wiped file trips the "manually modified" checksum gate every upgrade (CI FAIL).
- `2>&1` on the `go build` calls [scripts/install L45](../scripts/install#L45): go's module-download stderr otherwise becomes ~90 WARNING lines and fails the install test.
- `trusted_proxy_count: 1` [conf/config.yaml L28](../conf/config.yaml#L28): rate limiter must see the real client through nginx XFF; setting it to 0 silently rate-limits nginx instead of clients.
- `colorize: false` [conf/config.yaml L33](../conf/config.yaml#L33): ANSI in journal breaks greps and any future log-pattern gate.
