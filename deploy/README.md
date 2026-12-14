English | [简体中文](README.zh-CN.md)

# LiteArm platform agent: robot-host deployment

This guide installs the headless agent as a systemd service on an Ubuntu
22.04+ x86_64 robot host. The agent owns the arm over USB CDC, serves the LiteArm
platform over MQTT, and optionally serves a loopback-only local console and
camera preview. For first-run setup, see the
[quick start](../docs/quick-start.md).

## Choose an installation path

| Host condition | Bundle |
| --- | --- |
| Python 3.11-3.13 is installed and the host can reach the configured Python package index | `online` |
| Python 3.11-3.13 is unavailable, the package index is unreachable, or the site has no network | `offline-full` |

`offline-full` includes Python 3.11 and all dependencies.

## Install layout

| Path | Purpose |
| --- | --- |
| `/opt/litearm-agent` | Application prefix; the virtualenv is in `venv/`. |
| `/opt/litearm-agent/venv/bin/litearm-agent` | Service entry point. |
| `/etc/litearm-agent/config.yaml` | Configuration, mode `0600`. |
| `/var/lib/litearm-agent` | Service user's home and writable state area. |
| `/etc/systemd/system/litearm-agent.service` | Installed unit. |
| `journalctl -u litearm-agent` | Primary log stream. |

## Prerequisites

- Ubuntu 22.04/24.04 x86_64 with systemd.
- Root or `sudo` on the robot host.
- `online`: Python 3.11-3.13 and access to the configured package index.
- `offline-full`: no system Python or network; the bundle includes Python 3.11.
- The arm over USB CDC; cameras under `/dev/v4l/by-id/` when preview is used.
- Network reachability to the MQTT broker.

A typical bundle:

```text
litearm-platform-agent-<version>/
├── dist/litearm_platform_agent-<version>-py3-none-any.whl
├── wheelhouse/                    # offline installs
├── runtime/python/                # offline-full only; bundled Python 3.11
├── config.example.yaml
├── deploy/litearm-agent.service
├── deploy/README.md
├── deploy/README.zh-CN.md
└── scripts/install.sh, scripts/uninstall.sh
```

## Install

```bash
# online
sudo ./scripts/install.sh

# offline-full
sudo env PIP_NO_INDEX=1 ./scripts/install.sh --wheelhouse ./wheelhouse
```

The wheel defaults to the newest `litearm_platform_agent-*.whl` in `dist/`,
the bundle root, or next to the script. Pass an explicit wheel as the first
argument when the bundle contains more than one. The SDK wheelhouse is
auto-detected from `scripts/wheelhouse`, the bundle's `wheelhouse/`,
`$LITEARM_WHEELHOUSE`, or the wheel directory.

Options:

| Option | Default | Meaning |
| --- | --- | --- |
| `WHEEL` | newest agent wheel | Wheel to install |
| `--prefix DIR` | `/opt/litearm-agent` | Application and venv directory |
| `--config FILE` | `/etc/litearm-agent/config.yaml` | Configuration file |
| `--user NAME` | `litearm` | System service account |
| `--wheelhouse DIR` | auto-detected | Extra wheels for pip (`--find-links`) |
| `--core-only` | off | Skip the `inference` and `vision` extras |

The installer:

1. creates the service user/group (default `litearm`, home
   `/var/lib/litearm-agent`) and adds it to `dialout` and `video`;
2. installs `/opt/litearm-agent/venv` with the SDK, the agent wheel, and the
   `inference` and `vision` extras (unless `--core-only`);
3. creates `/etc/litearm-agent/config.yaml` from `config.example.yaml` only
   when it is absent, then sets owner `litearm:litearm` and mode `0600`;
4. installs, enables, and starts `litearm-agent.service`.

With the example config the service stays `active`, reports `offline` while
the arm is absent, retries in the background, and keeps the local console
available. Complete the first-run checklist in the
[quick start](../docs/quick-start.md), then restart the service.

### Offline install

`wheelhouse/` must contain both SDK wheels and every `inference`/`vision`
dependency wheel. With `PIP_NO_INDEX=1`, a missing wheel fails the install
instead of leaving an incomplete environment. If the bundle contains
`runtime/python/`, the installer copies it to `/opt/litearm-agent/python` and
uses it for the virtualenv.

## Configure

```bash
sudoedit /etc/litearm-agent/config.yaml
sudo systemctl restart litearm-agent
```

Minimum fields:

```yaml
device_name: "REPLACE_DEVICE_NAME"

mqtt:
  broker_host: "broker.example.internal"
  broker_port: 1883
  robot_id: "REPLACE_DEVICE_ID"
  client_id: "GID_robot@@@REPLACE_DEVICE_ID"
  username: "REPLACE_USER"
  password: "REPLACE_PASSWORD"
  tls: false
  tls_ca_file: ""

agent:
  platform: "mqtt"
  state_dir: "~/.local/state/litearm-agent"
```

`device_name` is the platform display name; `mqtt.robot_id` is the platform
device ID. Only one MQTT client may use a `client_id`.

Validate without hardware:

```bash
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  config show --config /etc/litearm-agent/config.yaml
```

`config show` redacts credentials. `doctor`, `status`, and `zero-g` open the
serial port; stop the service first:

```bash
sudo systemctl stop litearm-agent
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  doctor --json --config /etc/litearm-agent/config.yaml
sudo systemctl start litearm-agent
```

For the local console, camera preview, permissions, logs, and the inference
token, see the [operations manual](../docs/operations.md).

## Upgrade and uninstall

Re-run the installer with the new bundle; an existing config is never
overwritten. For an agent-only update:

```bash
sudo ./scripts/install.sh --app-only dist/litearm_platform_agent-<version>-py3-none-any.whl
```

Roll back with the previous wheel. Remove the service and runtime:

```bash
sudo ./scripts/uninstall.sh
```

`--purge` also deletes the config and state. See the
[operations manual](../docs/operations.md) for details.

## Python 3.11 on Ubuntu

`offline-full` includes Python 3.11. For `online`:

- Ubuntu 22.04: install `python3.11` and `python3.11-venv` from deadsnakes.
- Ubuntu 24.04: install `python3.12-venv`.

The installer prefers 3.11, then 3.12/3.13, then `python3`.

## Security

- Keep `/etc/litearm-agent/config.yaml` at `0600`; it contains MQTT
  credentials.
- The local console is loopback-only. Do not expose 8770.
- The preview server is LAN-reachable. Firewall it to the operator network and
  prefer HTTPS.
- The system has no physical E-stop. The software E-stop stops motion but
  does not cut power.
- Set `inference.allow_remote_motion: true` only after reviewing inference
  safety limits.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Service `failed` or restarting | `systemctl status litearm-agent`; `journalctl -u litearm-agent -n 100`; `config show` |
| `start request repeated too quickly` | Fix the cause, then `sudo systemctl reset-failed litearm-agent` and start again |
| Serial permission denied | `id litearm`, `ls -l /dev/ttyACM*`, group `dialout`, restart |
| MQTT will not connect | broker host/port/firewall, `tls` and `tls_ca_file`, client-id conflict |
| `No module named litearm` | online install could not reach the index, or the wheelhouse lacks the SDK; reinstall with index access or a complete `--wheelhouse` |
| Remote inference or preview unavailable | installed with `--core-only`, or extras failed; reinstall without `--core-only` |
| Configuration lost after upgrade | the installer never overwrites the config; compare with `config.example.yaml` and run `config show` |

For a permission or broker problem, fix the cause and restart:

```bash
sudo systemctl restart litearm-agent
sudo journalctl -u litearm-agent -f
```
