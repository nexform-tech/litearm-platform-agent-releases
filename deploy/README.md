English | [简体中文](README.zh-CN.md)

# LiteArm platform agent: robot-host deployment

This guide installs the headless agent as a systemd service on an Ubuntu
22.04+ robot host. The agent owns the arm over USB CDC, serves the ADB
platform over MQTT, and optionally serves a loopback-only local UI and
LAN-reachable camera preview.

## Choose an installation path

| Host condition | Bundle |
| --- | --- |
| Python 3.11-3.13 is installed, and the host can reach the configured Python package index (PyPI or an internal mirror) | `online` |
| Python 3.11-3.13 is not available, or the host cannot reach the package index, or the site has no network | `offline-full` |

The `offline-full` bundle includes Python 3.11 and every dependency. Use the
matching command in [Install](#install).

## Install layout

| Path | Purpose |
| --- | --- |
| `/opt/litearm-agent` | Application prefix; the virtualenv is in `venv/` |
| `/opt/litearm-agent/venv/bin/litearm-agent` | Service entry point |
| `/etc/litearm-agent/config.yaml` | Configuration, mode `0600` |
| `/var/lib/litearm-agent` | Service user's home and writable state area |
| `/etc/systemd/system/litearm-agent.service` | Installed unit |
| `journalctl -u litearm-agent` | Primary log stream |

The installer renders `User`/`Group` from `--user`, `WorkingDirectory` and
`ExecStart` from `--prefix`/`--config`, and `ReadWritePaths` from the config
directory plus the fixed state directory.

## Prerequisites

- Ubuntu 22.04, 24.04 or newer, `systemd` as PID 1.
- Python 3.11, 3.12 or 3.13 (the package declares `>=3.11,<3.14`) when the
  bundle does not include `runtime/python/`. The portable `offline-full` bundle
  ships Python 3.11 and does not need a system interpreter.
  Ubuntu 22.04 ships 3.10; see [Python 3.11 on Ubuntu](#python-311-on-ubuntu).
- A release bundle containing:
  - the agent wheel (`litearm_platform_agent-*.whl`), normally in `dist/`;
  - `config.example.yaml`, `deploy/litearm-agent.service` and `scripts/`;
  - `wheelhouse/` for an offline install, with the pinned LiteArm SDK wheels
    `litearm_python-1.4.2-*` and `litegrip_python-1.3.1-*` plus every
    dependency;
  - `runtime/python/` in the portable `offline-full` bundle; it provides
    Python 3.11 and removes the system-Python requirement.
- Root or `sudo` on the robot host.
- Network reachability to the MQTT broker. A first online install also needs
  access to the configured Python package index (PyPI by default) unless
  `wheelhouse/` contains the pinned SDK wheels, the inference and vision
  extras' dependency wheels, and every transitive dependency.
- The arm connected over USB (`/dev/ttyACM*`) and any cameras in
  `/dev/v4l/by-id/`. The installer puts the service user in `dialout` and
  `video`.

A typical bundle layout:

```text
litearm-platform-agent-<version>/
├── dist/litearm_platform_agent-<version>-py3-none-any.whl
├── wheelhouse/                    # offline installs
│   ├── litearm_python-1.4.2-py3-none-any.whl
│   ├── litegrip_python-1.3.1-py3-none-any.whl
│   ├── paho_mqtt-*.whl, pyyaml-*.whl, pyserial-*.whl, ...
│   └── numpy-*.whl, msgpack-*.whl, requests-*.whl, aiohttp-*.whl,
│       aiortc-*.whl, av-*.whl, opencv_python_headless-*.whl, ...
├── runtime/python/                # offline-full only; bundled Python 3.11
├── config.example.yaml
├── deploy/litearm-agent.service
├── deploy/README.md
├── deploy/README.zh-CN.md
└── scripts/install.sh, scripts/uninstall.sh
```

## Install

Use the bundle selected in [Choose an installation path](#choose-an-installation-path).

Online:

```bash
sudo ./scripts/install.sh
```

Offline-full:

```bash
sudo env PIP_NO_INDEX=1 ./scripts/install.sh --wheelhouse ./wheelhouse
```

The wheel defaults to the newest `litearm_platform_agent-*.whl` in `dist/`,
next to `scripts/install.sh`, or in the bundle root. Pass an explicit wheel as
the first argument when the bundle contains more than one. The SDK wheelhouse
is auto-detected from `scripts/wheelhouse`, the bundle's `wheelhouse/`,
`$LITEARM_WHEELHOUSE`, or the agent wheel's own directory.

The installer prefers SDK wheels from the wheelhouse. When the SDK is not
already importable and no usable `litearm_python-*.whl` is found, it installs
the pinned `litearm-python==1.4.2` and `litegrip-python==1.3.1` packages from
the configured pip index (PyPI by default, or the index in your pip
configuration). `PIP_NO_INDEX=1` is honored; if the pinned install fails, the
installer stops with an error instead of leaving a venv without the SDK.

The agent wheel is installed with its `inference` and `vision` extras by
default, so remote inference (`numpy`, `msgpack`, `requests`) and camera
preview (`numpy`, `opencv`, `aiohttp`, `aiortc`, `av`) work on a standard
install. Pass `--core-only` to install the base dependencies only.

Options:

| Option | Default | Meaning |
| --- | --- | --- |
| `WHEEL` | newest agent wheel in `dist/` | Wheel to install |
| `--prefix DIR` | `/opt/litearm-agent` | Application and venv directory |
| `--config FILE` | `/etc/litearm-agent/config.yaml` | Configuration file |
| `--user NAME` | `litearm` | System service account |
| `--wheelhouse DIR` | auto-detected | Extra wheels for pip (`--find-links`) |
| `--core-only` | off | Skip the `inference` and `vision` extras |

The installer:

1. uses the bundled Python runtime in `runtime/python/` when present, otherwise
   verifies Python 3.11-3.13;
2. creates the service user/group (default `litearm`; no login shell, home
   `/var/lib/litearm-agent`) and adds it to `dialout` and `video`;
3. creates `/opt/litearm-agent/venv` and installs the SDK (from the wheelhouse
   when available, otherwise the pinned versions from the configured index)
   and the agent wheel with the `inference` and `vision` extras (unless
   `--core-only`);
4. creates `/etc/litearm-agent/config.yaml` from `config.example.yaml` **only
   if it does not exist**, then sets owner `litearm:litearm`, mode `0600`;
5. installs, enables and starts `litearm-agent.service`.

The service starts and stays active with the example config: the arm link is
reported `offline` and retried in the background, and the local console remains
available. Complete the first-run checklist, save the configuration, and
restart the service.

### Offline install

If the `wheelhouse/` contains every dependency, including the two pinned SDK
wheels and the `inference`/`vision` extras' wheels (`numpy`, `msgpack`,
`requests`, `aiohttp`, `aiortc`, `av`, `opencv-python-headless`, and their
transitive dependencies):

```bash
sudo env PIP_NO_INDEX=1 ./scripts/install.sh --wheelhouse ./wheelhouse
```

When the bundle contains `runtime/python/`, the installer copies it to
`/opt/litearm-agent/python` and uses it to create the venv, so the host does
not need a system Python 3.11-3.13.

Without `PIP_NO_INDEX`, pip uses `--find-links` for local wheels and falls
back to the configured index for anything missing. With `PIP_NO_INDEX=1` the
online SDK fallback is disabled, so a wheelhouse without
`litearm_python-*.whl` makes the installer fail instead of creating a venv
that cannot import `litearm`. The same applies to the extras' wheels: if they
are absent, the default install fails; `--core-only` skips those extras.

## Configure the device

```bash
sudoedit /etc/litearm-agent/config.yaml
sudo systemctl restart litearm-agent
```

Minimum fields for the platform:

```yaml
device_name: "REPLACE_DEVICE_NAME"

mqtt:
  broker_host: "broker.example.internal"
  broker_port: 1883
  robot_id: "REPLACE_DEVICE_ID"                 # platform device ID, exact
  client_id: "GID_robot@@@REPLACE_DEVICE_ID"    # must match the platform
  username: "REPLACE_USER"
  password: "REPLACE_PASSWORD"                  # file mode is 0600
  tls: false
  tls_ca_file: ""                               # private CA PEM if tls: true

agent:
  platform: "mqtt"
  state_dir: "~/.local/state/litearm-agent"
```

`device_name` is the platform's human-readable device name; `mqtt.robot_id`
is the device ID. The platform allows one MQTT client per `client_id`, so
stop any old client before starting this service.

Validate the file without touching the hardware:

```bash
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  config show --config /etc/litearm-agent/config.yaml
```

`config show` redacts MQTT credentials. The `doctor`, `status` and `zero-g`
commands open the serial link, so stop the service before running them:

```bash
sudo systemctl stop litearm-agent
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  doctor --json --config /etc/litearm-agent/config.yaml
sudo systemctl start litearm-agent
```

### Remote inference token

If `inference.serve_url` is configured and the model service uses a bearer
token, the token is read from the environment variable named by
`inference.auth_token_env` (default `ADB_MODEL_API_KEY`). It is never stored in
the YAML. For the service, use a root-owned file outside the service-writable
config directory and a systemd drop-in:

```bash
sudo install -m 0600 -o root -g root /dev/null /etc/litearm-agent.env
sudoedit /etc/litearm-agent.env      # add: ADB_MODEL_API_KEY=REPLACE_MODEL_TOKEN
sudo systemctl edit litearm-agent
```

In the editor opened by `systemctl edit`, add:

```ini
[Service]
EnvironmentFile=/etc/litearm-agent.env
```

Then restart:

```bash
sudo systemctl restart litearm-agent
```

The service account cannot modify `/etc/litearm-agent.env`; the agent only
receives the value in its process environment. `inference.allow_remote_motion`
still defaults to `false`.

### MQTT versus stdio

- `agent.platform: mqtt` (default) is the service mode. The agent connects
  to the ADB platform broker and serves its request/response topics.
- `agent.platform: stdio` is for local, broker-free testing: one JSON request
  per stdin line, one response per line. Do **not** use it for the systemd
  service; the service's stdin is `/dev/null`, so the agent sees EOF and
  exits immediately. Run stdio manually instead:

  ```bash
  sudo systemctl stop litearm-agent
  sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent run \
    --config /etc/litearm-agent/config.yaml --platform stdio --fake
  ```

## Local UI and SSH tunnel

The local UI defaults to `http://127.0.0.1:8770/` on the robot. It binds
loopback only (`ui.host` accepts only `127.0.0.1`, `::1` or `localhost`) and
is never exposed on the network. The agent injects a runtime access token into
the page it serves; there is no token in the YAML.

From a laptop:

```bash
ssh -L 8770:127.0.0.1:8770 user@robot
```

Then open <http://127.0.0.1:8770/> in the laptop browser. Do not port-forward
8770 publicly or change `ui.host` to a routable address; the config loader
rejects that.

The UI shows status, recent events, config editing and a software emergency
stop. The E-stop is **software**, not a physical emergency stop. Keep the
physical E-stop within reach. Vision/preview changes from the UI apply on
save; MQTT, arm, inference, UI and agent changes need a service restart.

## Camera preview for the platform browser

Preview is separate from the local UI: it defaults to port `8765` and must be
reachable from the operator's browser, because the platform page loads the
WebRTC streams directly. `127.0.0.1` will not work for the platform browser.

1. Select cameras with stable by-id paths (0-3 cameras; canonical keys are
   `wrist`, `right_wrist`, `head`):

   ```yaml
   vision:
     cameras:
       wrist: "/dev/v4l/by-id/usb-camera-a-video-index0"
       # right_wrist: "/dev/v4l/by-id/usb-camera-b-video-index0"
       # head: "/dev/v4l/by-id/usb-camera-c-video-index0"
   ```

2. Bind the preview server to the robot's LAN address, or bind a wildcard and
   advertise the reachable URL:

   ```yaml
   # Option A: bind the robot's LAN IP; the URL is derived from it.
   preview_host: "192.168.1.50"
   preview_port: 8765
   preview_url: null

   # Option B: wildcard bind requires an advertised URL.
   # preview_host: "0.0.0.0"
   # preview_url: "http://192.168.1.50:8765"
   ```

3. Add the exact platform page origin to `preview_origins`. The preview
   server's CORS check rejects unlisted origins; use scheme + host + optional
   port, with no path and no trailing slash:

   ```yaml
   preview_origins: ["https://adb.example.com"]
   ```

4. Open TCP `8765` from the operator network to the robot, for example:

   ```bash
   sudo ufw allow from 192.168.1.0/24 to any port 8765 proto tcp
   ```

   From a laptop, check reachability (a 404/405 is a healthy HTTP response):

   ```bash
   curl -sS -o /dev/null -w '%{http_code}\n' http://192.168.1.50:8765/
   ```

If the platform page is served over HTTPS, a plain-HTTP preview is blocked as
mixed content. Set both TLS files and an HTTPS `preview_url` (or terminate TLS
in a reverse proxy):

```yaml
preview_url: "https://192.168.1.50:8765"
preview_tls_cert: "/etc/litearm-agent/preview.crt"
preview_tls_key: "/etc/litearm-agent/preview.key"
```

The certificate must be trusted by the operator's browser. The service account
must be able to read both files; keep the key mode `0600` and owned by
`litearm` (or `root:litearm` mode `0640`), and do not commit it. The provided
certificate chain should include any intermediate CA the browser needs.

## Permissions

- The service runs as `litearm:litearm` with supplementary groups `dialout`
  (serial) and `video` (cameras).
- Check access:

  ```bash
  id litearm
  ls -l /dev/ttyACM* /dev/video* /dev/v4l/by-id/ 2>/dev/null
  ```

- If the arm or camera permissions change, add the service user to the group
  (`sudo usermod -aG dialout litearm`) and restart the service. Group changes
  only take effect for new processes.
- `/etc/litearm-agent` is owned by `litearm` and mode `0750`; the config is
  mode `0600`. The service account can write the config because the local UI
  saves through it. Admins should edit with `sudoedit`; if an editor changes
  the owner, restore `litearm:litearm` and mode `0600` (or re-run the
  installer, which enforces both without touching the content).
- The agent must run as the service user, not as root. One process per serial
  link: stop the service before `doctor`, `status` or `zero-g`.

## Logs

```bash
sudo systemctl status litearm-agent
sudo journalctl -u litearm-agent -f
sudo journalctl -u litearm-agent -n 100 --no-pager
```

The agent also writes rotating JSONL logs under its configured state
directory. With the example config and the installer's service account, that
is:

```text
/var/lib/litearm-agent/.local/state/litearm-agent/logs/agent.jsonl
```

(`Environment=HOME=/var/lib/litearm-agent` in the unit makes the default
`~/.local/state/litearm-agent` resolve inside the writable state directory.)

To see what systemd actually runs:

```bash
systemctl cat litearm-agent
```

## Upgrade

Re-run the installer with the new wheel:

```bash
sudo ./scripts/install.sh dist/litearm_platform_agent-<new-version>-py3-none-any.whl \
  --wheelhouse ./wheelhouse
```

The venv is refreshed, the unit is re-rendered, and the service is restarted.
An existing `/etc/litearm-agent/config.yaml` is never overwritten; its content
is preserved and only its owner/mode are enforced (`litearm:litearm`, `0600`).
The installer clears any previous failed/start-limit state before restarting.
`--wheelhouse` is optional when the host can reach the configured package
index; the pinned SDK is fetched online only when `litearm` is not importable.
A normal upgrade also installs any missing `inference`/`vision` extras; pass
`--core-only` only for a deliberately minimal deployment.

For a routine application update, keep the existing runtime and replace only
the agent wheel:

```bash
sudo ./scripts/install.sh --app-only \
  dist/litearm_platform_agent-<new-version>-py3-none-any.whl
```

This stops the service, runs `pip install --no-deps --force-reinstall`, checks
dependencies with `pip check`, and restarts. Use a full install only when the
pinned SDK or an inference/vision dependency changed. `scripts/build_wheelhouse.sh`
builds a pruned offline runtime (core/inference/vision/full) with a sha256
`manifest.json`; routine app-only updates are a few hundred KB rather than the
full 20–150 MB runtime.

Verify the installed version and entry point:

```bash
/opt/litearm-agent/venv/bin/python -m pip show litearm-platform-agent
/opt/litearm-agent/venv/bin/litearm-agent --help
```

Rollback is the same command with the previous wheel. Restart afterwards and
check the logs.

## Uninstall

```bash
# Stop, disable and remove the unit and /opt/litearm-agent.
# /etc/litearm-agent/config.yaml and /var/lib/litearm-agent are preserved.
sudo ./scripts/uninstall.sh

# Also delete the config (including MQTT credentials) and state/logs.
sudo ./scripts/uninstall.sh --purge
```

`--yes` skips the confirmation for automation. `--force` is required if the
prefix exists but has no `venv/` directory. The service account (default
`litearm`) and its groups are left in place; remove them manually if nothing
else uses them. A custom `agent.state_dir` outside `/var/lib/litearm-agent`,
preview TLS files, and other files in `/etc/litearm-agent` are not removed by
`--purge`.

## Python 3.11 on Ubuntu

The portable `offline-full` bundle includes Python 3.11, so this section is
only needed for the `online` bundle or a bundle without `runtime/python/`.

Ubuntu 22.04 ships Python 3.10. Install 3.11 from deadsnakes:

```bash
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository -y ppa:deadsnakes/ppa
sudo apt update
sudo apt install -y python3.11 python3.11-venv
```

Ubuntu 24.04 ships Python 3.12; the interpreter is present but venv support
may not be:

```bash
sudo apt install -y python3.12-venv
```

The installer prefers `python3.11`, then `python3.12`/`python3.13`, then
`python3`, and fails with this hint if no version in `3.11`-`3.13` is found.
If virtualenv creation fails, install the matching `pythonX.Y-venv` package.

## Security notes

- The YAML file contains MQTT credentials and possibly a private CA path.
  Keep it `0600`, never commit it, and do not paste it into tickets.
- The local UI is loopback-only and tokenized. Reach it through SSH; do not
  expose port 8770.
- The preview server is tokenized per stream but is reachable on the LAN for
  the platform browser. Firewall it to the operator network and prefer HTTPS.
- The local UI's E-stop is a software stop. Keep the physical E-stop within
  reach.
- The unit applies pragmatic hardening: `NoNewPrivileges`, `PrivateTmp`,
  `ProtectSystem=full`, `ProtectKernelTunables`, `ProtectKernelModules`,
  `ProtectControlGroups`, `RestrictSUIDSGID`, `UMask=0077`,
  `LimitNOFILE=65536`, and writable access only to the config directory and
  `/var/lib/litearm-agent` (`ReadWritePaths`). `ProtectHome` and
  `PrivateDevices` are intentionally not enabled so the default state path,
  serial port and cameras stay usable.
- Set `inference.allow_remote_motion: true` only after reviewing the inference
  safety limits; it defaults to `false` and `inference.start` is refused until
  enabled.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Service `failed` or restarting | `systemctl status litearm-agent`; `journalctl -u litearm-agent -n 100`; `config show` |
| `start request repeated too quickly` | The start limit was reached; fix the cause, then `sudo systemctl reset-failed litearm-agent` and start again |
| Serial permission denied | `id litearm`, `ls -l /dev/ttyACM*`, group `dialout`, restart |
| MQTT will not connect | broker host/port/firewall, `tls` and `tls_ca_file`, client-id displacement |
| Preview not shown on platform | `preview_host`/`preview_url` reachable, exact `preview_origins`, TCP 8765 firewall, HTTPS mixed content |
| Local UI unreachable | SSH tunnel, service active, `ui.enabled`, port 8770 |
| `No module named litearm` | The online install could not reach the pip index, or an offline wheelhouse lacks the SDK wheels; check network/pip configuration, or re-run with a complete `--wheelhouse` |
| Remote inference or camera preview unavailable | The wheel was installed with `--core-only`, or the extras failed to install; re-run without `--core-only` with index access or a complete wheelhouse |
| Bad config after upgrade | installer never overwrites; compare with `config.example.yaml`, run `config show` |

For a permission or broker problem, fix the cause and restart:

```bash
sudo systemctl restart litearm-agent
sudo journalctl -u litearm-agent -f
```
