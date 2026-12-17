English | [简体中文](operations.zh-CN.md)

This guide is for field operations staff. It covers the desktop app layout,
logs, backup, upgrade, uninstall, permissions, and network configuration. For
first install, see the [quick start](quick-start.md); for symptoms, see
[troubleshooting](troubleshooting.md).

# Operations

## 1. Desktop app and file layout

The Agent runs as the LiteArm Agent desktop application
(`litearm-agent-desktop`) under your logged-in desktop user. The package
installs beside the headless service and does not start a systemd unit.

| Path | Purpose |
| --- | --- |
| `/usr/lib/litearm-agent-desktop/` | Application bundle, including its own CPython runtime, SDKs, extras, and teleoperation runtime. |
| `/usr/bin/litearm-agent-desktop` | Launcher; forwards flags such as `--config`, `--fake`, and `--mqtt-paused`. |
| `/usr/share/applications/litearm-agent.desktop` | Application menu entry (**LiteArm Agent**). |
| `/usr/share/icons/hicolor/256x256/apps/litearm-agent.png` | Application icon. |
| `/lib/udev/rules.d/92-litearm-desktop-can.rules` | Brings up matching composite CAN adapters at 1 Mbit/s on install and USB insertion; active buses are left untouched. |
| `~/.config/litearm-agent/config.yaml` | Per-user configuration, mode `0600`; `/etc/litearm-agent/config.yaml` is ignored. |
| `~/.config/litearm-agent/` | Per-user configuration directory; may hold the preview TLS files. |
| `~/.local/state/litearm-agent/` | Default `agent.state_dir` (or `$XDG_STATE_HOME/litearm-agent`); logs in `logs/agent.jsonl`. |

Common commands:

```bash
litearm-agent-desktop
dpkg-query -W -f='${Version}\n' litearm-agent-desktop
```

Start the app from the application menu or the launcher. Closing the window
asks for confirmation (Cancel is the default); confirming closes the window
and stops the Agent started by that window. Clicking **立即重启** (Restart now)
at the bottom of the Configuration view replaces the desktop process with the
same launch arguments and reloads the saved configuration.

**Do not** run the desktop app alongside the headless `litearm-agent` systemd
service on the same arm or local UI port.

## 2. Logs

The desktop console provides a logs drawer (**日志** / Logs) and a diagnostics
export (**诊断包** / Diagnostics). The Agent also writes JSONL logs to
`~/.local/state/litearm-agent/logs/agent.jsonl`:

```bash
tail -f ~/.local/state/litearm-agent/logs/agent.jsonl
grep -i mqtt ~/.local/state/litearm-agent/logs/agent.jsonl | tail -n 50
```

The JSONL log rotates at 5 MB and keeps 5 backups. Records include time,
level, logger, and message; platform commands add `req`, `reqId`, result,
duration, and error type. Logs redact MQTT passwords, tokens, and URL query
strings. The diagnostics export downloads a ZIP containing the runtime logs, a
redacted configuration summary, device status, and directory permissions.

Do not paste passwords, Bearer Tokens, signed URLs, or console tokens into
tickets, screenshots, or chat. To raise the log level, set `agent.log_level`
(`DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`) in the configuration, click
**立即重启** (Restart now), and restore `INFO` after troubleshooting.

## 3. Backup and restore

The configuration contains MQTT credentials; treat backups as sensitive.

```bash
install -d -m 0700 ~/litearm-backup
cp -a ~/.config/litearm-agent/config.yaml \
  ~/litearm-backup/config.yaml.$(date +%F-%H%M%S)
```

Back up the preview TLS certificate and key if they are in
`~/.config/litearm-agent/`. To restore, close the desktop app and install the
file with its original permissions, then start **LiteArm Agent** again:

```bash
install -m 0600 \
  ~/litearm-backup/config.yaml.2026-12-11-120000 \
  ~/.config/litearm-agent/config.yaml
litearm-agent-desktop
```

Confirm the restored values in the console after the app starts.

## 4. Upgrade

Quit the client before upgrading. Verify the new package, then install it:

```bash
grep "litearm-agent-desktop_<version>_amd64.deb" SHA256SUMS | sha256sum -c -
sudo apt install ./litearm-agent-desktop_<version>_amd64.deb
```

The upgrade replaces `/usr/lib/litearm-agent-desktop/` and keeps
`~/.config/litearm-agent/config.yaml`. Do not upgrade while the arm is in
remote inference; closing the app stops the action loop.

Verify:

```bash
dpkg-query -W -f='${Version}\n' litearm-agent-desktop
```

Then launch **LiteArm Agent** and confirm the device in the console. Roll back
by installing the previous package with
`sudo apt install ./litearm-agent-desktop_<previous-version>_amd64.deb`. The
package manager keeps no automatic rollback version, so back up the
configuration before upgrading.

## 5. Uninstall

```bash
sudo apt remove litearm-agent-desktop
```

Removing the package removes the bundle, launcher, menu entry, icon, and udev
rule; the current CAN bus state is left intact. Per-user files are not removed
by `apt remove`. Delete them manually when they are no longer needed; the
configuration can contain MQTT credentials and preview TLS keys:

```bash
rm -rf ~/.config/litearm-agent ~/.local/state/litearm-agent
```

## 6. Permissions

The desktop app runs as your logged-in desktop user. It needs access to the arm
serial port (`dialout`) and cameras (`video`):

```bash
id
getent group dialout video
ls -l /dev/ttyACM* /dev/video* 2>/dev/null
ls -l /dev/serial/by-id/ /dev/v4l/by-id/ 2>/dev/null
```

Serial ports are usually `root:dialout`; cameras are usually `root:video`. On
`Permission denied`, add your user to the matching groups, then log out and
back in so the desktop session picks up the new groups:

```bash
sudo usermod -aG dialout,video "$USER"
```

The package's udev rule `/lib/udev/rules.d/92-litearm-desktop-can.rules` brings
up matching composite CAN adapters at 1 Mbit/s on install and USB insertion;
active buses are left untouched.

**Do not** use `chmod 777` on device nodes. Use by-id paths or udev rules for
stable names and permissions. Only one process can open a serial port; close
the desktop app before another client or tool uses the arm.

## 7. Device identity and MQTT sessions

- `device_name` is the platform display name.
- `mqtt.robot_id` is the platform device ID.
- `mqtt.client_id` defaults to `GID_robot@@@<robot_id>` and must match the
  platform.

The local title bar and startup log show `device name (device ID)`. The
platform allows one session per client ID; stop any old client before starting
this Agent.

When MQTT disconnects, the Agent stops the action loop and revokes remote
motion permission. Reconnection does not restore motion; the platform must
run `inference.exit`, `inference.prepare`, then `inference.start` again.

## 8. Preview, LAN, and firewall

Preview listens on `127.0.0.1:8765` by default. Automatic preview tries ports
8765 through 8769 in order when the port is in use; setting `preview_port` or
`preview_url` disables this fallback. For direct platform streams, set
`preview_host` to a reachable address and `preview_url` to the address the
platform browser uses in `~/.config/litearm-agent/config.yaml`:

```yaml
preview_host: "0.0.0.0"
preview_port: 8765
preview_url: "https://<robot-host>:8765"
preview_origins:
  - "https://platform.example.com"
```

- `preview_url` must be reachable from the platform browser, not loopback.
- `preview_origins` must be exact `scheme://host[:port]` values; no wildcards.
- HTTPS platform pages require HTTPS preview. Set `preview_tls_cert` and
  `preview_tls_key` together, or terminate TLS in a reverse proxy.
- With a reverse proxy, forward `/preview/{token}/{index}` to the preview
  service and trust a self-signed certificate once in the browser.

Open the port only for the platform subnet:

```bash
sudo ufw allow from <platform-network> to any port 8765 proto tcp
sudo ufw status
```

**Do not** open `8770`; the local console is loopback-only. Three
`640×480@30` MJPG streams use significant CPU and network bandwidth; lower
the frame rate or resolution if frames stutter.

## 9. Launch flags, restart, and close

Start from the menu or `litearm-agent-desktop`. The launcher forwards flags to
the app:

```bash
litearm-agent-desktop --config /path/to/config.yaml
litearm-agent-desktop --fake --mqtt-paused
```

Desktop mode resolves configuration from `--config`, then
`$LITEARM_AGENT_CONFIG` (a missing named file is an error), then
`~/.config/litearm-agent/config.yaml`, then built-in defaults. It ignores
`/etc/litearm-agent/config.yaml`.

Clicking **立即重启** (Restart now) in the console replaces the process with
the same launch arguments and reloads the saved configuration. Closing the
window asks for confirmation (Cancel is the default) and stops the Agent
started by that window.

**Do not** run the desktop app alongside the headless `litearm-agent` systemd
service on the same arm or local UI port.

## 10. Local console security

- The console listens only on `127.0.0.1`, `::1`, or `localhost`.
- Each Agent start generates a new access token; it is not stored in YAML or
  printed in logs.
- The server validates the loopback `Host` header to prevent DNS rebinding.
- The desktop window hosts the console; on the robot host, open
  `http://127.0.0.1:8770/` in a browser if needed.

**Do not** bind the console to `0.0.0.0`, put it behind a reverse proxy, or
open `8770` to the LAN. The system has no physical E-stop; its E-STOP is a
software stop and does not cut power.

## 11. Model token

If the model service requires a Bearer Token, keep it only in the desktop
app's process environment under `inference.auth_token_env` (default
`LITEARM_MODEL_API_KEY`). There is no systemd unit or environment file for the
desktop app. Start it from a terminal with the variable set:

```bash
LITEARM_MODEL_API_KEY=<token> litearm-agent-desktop
```

For a menu launch, set `LITEARM_MODEL_API_KEY` in the desktop session
environment before opening **LiteArm Agent**. To change the token, quit the
app and start it again.

Do not write the token into the YAML, command-line arguments, tickets,
screenshots, or logs.

## 12. Related documents

- First install and setup: [quick start](quick-start.md).
- Symptoms: [troubleshooting](troubleshooting.md).
