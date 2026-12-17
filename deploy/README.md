English | [简体中文](README.zh-CN.md)

# LiteArm platform agent: desktop package deployment

This guide installs the LiteArm Agent desktop package
(`litearm-agent-desktop_<version>_amd64.deb`) on an Ubuntu 22.04/24.04 x86_64
robot host with a desktop session. The agent owns the arm over USB CDC, serves
the LiteArm platform over MQTT, and provides a desktop window hosting the
loopback-only local console and optional camera preview. For first-run setup,
see the [quick start](../docs/quick-start.md).

The desktop package replaces the former `online` and `offline-full` tar.gz
bundles. The headless systemd service install scripts are not part of the
customer package.

## Prerequisites

- Ubuntu 22.04/24.04 x86_64 with a desktop session.
- Root or `sudo` on the robot host to install the package.
- Package dependencies: `libc6 (>= 2.35)`, `gir1.2-webkit2-4.1` (system
  WebKitGTK), `iproute2`, and `udev`. `apt` installs them when missing.
- The package includes its own CPython runtime, the LiteArm SDKs, the
  `inference`, `vision`, `record`, and `teleop` extras, and the teleop runtime.
  No system Python is required.
- The arm over USB CDC; cameras under `/dev/v4l/by-id/` when preview is used.
- A LiteGrip CAN interface when a gripper is fitted; the package's udev rule
  brings up matching composite CAN adapters at 1 Mbit/s.
- Network reachability to the MQTT broker and the LiteArm platform.

## Install

Set `VERSION` to the release version, then download the package and checksums,
verify, and install:

```bash
VERSION=<version>
BASE="https://github.com/nexform-tech/litearm-platform-agent-releases/releases/download/v${VERSION}"
curl -fLO "${BASE}/litearm-agent-desktop_${VERSION}_amd64.deb"
curl -fLO "${BASE}/SHA256SUMS"
grep "litearm-agent-desktop_${VERSION}_amd64.deb" SHA256SUMS | sha256sum -c -
sudo apt install ./litearm-agent-desktop_${VERSION}_amd64.deb
litearm-agent-desktop
```

The release also provides a
`litearm-agent-desktop_<version>_amd64.deb.sha256` sidecar for checking the
package alone:

```bash
sha256sum -c litearm-agent-desktop_${VERSION}_amd64.deb.sha256
```

You can launch the app from a terminal with `litearm-agent-desktop` or from the
application menu entry **LiteArm Agent**. The launcher forwards flags such as
`--fake` and `--mqtt-paused`.

## Install layout

| Path | Purpose |
| --- | --- |
| `/usr/lib/litearm-agent-desktop/` | Application bundle, including the bundled CPython runtime, SDKs, and extras. |
| `/usr/lib/litearm-agent-desktop/litearm-agent-desktop` | Frozen launcher; runs `litearm-agent run --desktop`. |
| `/usr/bin/litearm-agent-desktop` | Launcher wrapper on `PATH`. |
| `/usr/share/applications/litearm-agent.desktop` | Desktop entry (`Name=LiteArm Agent`). |
| `/usr/share/icons/hicolor/256x256/apps/litearm-agent.png` | Application icon. |
| `/lib/udev/rules.d/92-litearm-desktop-can.rules` | CAN adapter udev rule; removed on uninstall. |
| `~/.config/litearm-agent/config.yaml` | Per-user configuration, mode `0600`. |
| `~/.local/state/litearm-agent` | Default per-user state directory (`agent.state_dir`). |

## First run and launch

1. Start **LiteArm Agent** from the application menu or run
   `litearm-agent-desktop`.
2. The desktop window hosts the local console at `http://127.0.0.1:8770/`; the
   same address is available in a local browser while the app runs. The console
   listens on loopback only.
3. Complete the first-run checklist in the [quick start](../docs/quick-start.md):
   device binding, platform MQTT, arm serial port, cameras, and platform
   inference.
4. Save each group. When a change requires a restart, use the console's restart
   action; it releases the devices, replaces the desktop process with the same
   launch arguments, and reloads the saved configuration.

Closing the window asks for confirmation (Cancel is the default). Confirming
closes the window and stops the Agent started by that window.

Do not run the desktop app alongside a headless systemd service on the same arm
or local UI port; only one process can own the serial port and local console.

## Configure

Desktop mode keeps configuration per user in
`~/.config/litearm-agent/config.yaml` and ignores
`/etc/litearm-agent/config.yaml`. Configuration resolves in this order:

1. explicit `--config`;
2. `$LITEARM_AGENT_CONFIG` (a missing named file is an error);
3. `~/.config/litearm-agent/config.yaml` when it exists;
4. built-in defaults, written to `~/.config/litearm-agent/config.yaml` on save.

Saving from the desktop console writes the user file (or the explicit/env path),
never a system service file. Keep the file at mode `0600`; it can contain MQTT
credentials:

```bash
chmod 600 ~/.config/litearm-agent/config.yaml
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
device ID. Only one MQTT client may use a `client_id`. See
[`config.example.yaml`](../config.example.yaml) for every supported field,
including cameras, preview, arm, and inference settings.

Configuration changes made in the console are saved immediately; use the
console restart action when the page reports that a restart is required. You
can also quit the client, edit `~/.config/litearm-agent/config.yaml`, and start
it again.

For the local console, camera preview, permissions, logs, and the inference
token, see the [operations manual](../docs/operations.md).

## CAN and udev

The `.deb` installs `/lib/udev/rules.d/92-litearm-desktop-can.rules`. The rule
checks connected STM32 CDC + SocketCAN composite adapters at installation and
on USB insertion:

- matching DOWN buses are brought up at 1 Mbit/s;
- active buses are left untouched;
- removing the package removes the rule and leaves the current bus state
  intact.

Confirm the interface is UP before enabling a LiteGrip:

```bash
ip link show
```

If needed, reload rules and replug the adapter:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

## Upgrade and uninstall

Quit the client before upgrading. Download the new package and checksums,
verify, then install over the existing version:

```bash
VERSION=<new-version>
BASE="https://github.com/nexform-tech/litearm-platform-agent-releases/releases/download/v${VERSION}"
curl -fLO "${BASE}/litearm-agent-desktop_${VERSION}_amd64.deb"
curl -fLO "${BASE}/SHA256SUMS"
grep "litearm-agent-desktop_${VERSION}_amd64.deb" SHA256SUMS | sha256sum -c -
sudo apt install ./litearm-agent-desktop_${VERSION}_amd64.deb
```

Upgrading keeps the per-user configuration. Remove the application with:

```bash
sudo apt remove litearm-agent-desktop
```

Removing the package removes the udev rule and leaves the current CAN bus state
intact. See the [operations manual](../docs/operations.md) for backup details.

## Operations

- **Local console**: `http://127.0.0.1:8770/`, loopback only. Do not expose
  8770.
- **Preview ports**: automatic preview tries ports `8765` through `8769` in
  order on address conflicts. Setting `preview_port` or `preview_url` disables
  this fallback.
- **Restart**: the console restart replaces the desktop process with the same
  launch arguments and reloads the saved configuration.
- **Close behavior**: closing the window asks for confirmation (Cancel is the
  default) and stops the Agent started by that window.
- **Diagnostics**: launch `litearm-agent-desktop` from a terminal to see startup
  and runtime output.
- **Headless coexistence**: do not run the desktop app alongside a headless
  systemd service on the same arm or local UI port.

## Security

- Keep `~/.config/litearm-agent/config.yaml` at `0600`; it contains MQTT
  credentials.
- The local console is loopback-only. Do not expose 8770.
- The preview server is LAN-reachable. Firewall it to the operator network and
  prefer HTTPS.
- The system has no physical E-stop. The software E-stop stops motion but does
  not cut power.
- Set `inference.allow_remote_motion: true` only after reviewing inference
  safety limits.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| App does not start or window is blank | Run `litearm-agent-desktop` from a terminal; confirm Ubuntu 22.04+ x86_64, `gir1.2-webkit2-4.1`, and a desktop session |
| Serial permission denied | `id`, `ls -l /dev/ttyACM*`, membership in `dialout`; sign out and back in after group changes |
| LiteGrip CAN interface is DOWN | `ip link show`; check `/lib/udev/rules.d/92-litearm-desktop-can.rules`, reload udev, replug the adapter |
| MQTT will not connect | Broker host/port/firewall, `tls` and `tls_ca_file`, client-id conflict |
| Local console will not open | Another Agent or headless service using port 8770; check whether the desktop process is running |
| Preview port conflict | Automatic preview falls back to ports 8765-8769 unless `preview_port` or `preview_url` is set |
| Remote inference or preview unavailable | Confirm the installed package and configuration; check the console badges and logs |
| Configuration not picked up | The desktop app reads `~/.config/litearm-agent/config.yaml` and ignores `/etc/litearm-agent/config.yaml` |
| Configuration lost after upgrade | `apt install` keeps the user config; compare with `config.example.yaml` |

For a permission or broker problem, fix the cause and restart the app from the
console or by quitting and running `litearm-agent-desktop` again. For detailed
symptom-based checks, see the [troubleshooting manual](../docs/troubleshooting.md).
