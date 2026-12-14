English | [简体中文](operations.zh-CN.md)

This guide is for field operations staff who have completed installation. It
covers service management, logs, configuration backup, upgrade, uninstall,
permissions, and network configuration. For the first install, see the
[quick start](quick-start.md); for symptoms, see
[troubleshooting](troubleshooting.md).

# Operations

## 1. Service and file layout

The Agent runs as `litearm-agent.service` under the `litearm` service
account.

| Path | Purpose |
| --- | --- |
| `/opt/litearm-agent` | Install prefix, containing `venv/` and the Agent code. |
| `/opt/litearm-agent/venv/bin/litearm-agent` | Agent CLI and the systemd `ExecStart`. |
| `/etc/litearm-agent/config.yaml` | Runtime configuration, mode `0600`, owned by `litearm`. |
| `/etc/litearm-agent/` | Configuration directory; may also hold the preview TLS certificate and key. |
| `/var/lib/litearm-agent` | Service account home and writable state root. |
| `/var/lib/litearm-agent/.local/state/litearm-agent/` | Default `agent.state_dir`; logs are in `logs/agent.jsonl`. |
| `/etc/systemd/system/litearm-agent.service` | systemd unit rendered by the installer. |

Common commands:

```bash
sudo systemctl status litearm-agent --no-pager
sudo systemctl restart litearm-agent
sudo systemctl stop litearm-agent
sudo systemctl start litearm-agent
sudo systemctl is-active litearm-agent
sudo systemctl is-enabled litearm-agent
sudo systemctl cat litearm-agent
```

`systemctl cat` shows the actual unit file. After editing the unit, run
`sudo systemctl daemon-reload` and restart the service. If a startup failure
puts the service in `failed` with `start request repeated too quickly`, fix
the configuration, then run `sudo systemctl reset-failed litearm-agent` and
start again.

Keep `agent.state_dir` under `/var/lib/litearm-agent` by default. The unit
lists only `/etc/litearm-agent` and `/var/lib/litearm-agent` in
`ReadWritePaths`; if you must put the state directory elsewhere, make sure the
service account can write to it and add the matching `ReadWritePaths` entry,
or log and state writes may fail.

## 2. Logs

View systemd logs in real time:

```bash
sudo journalctl -u litearm-agent -f
sudo journalctl -u litearm-agent --since "30 minutes ago" --no-pager
```

View the structured JSONL log:

```bash
sudo tail -f /var/lib/litearm-agent/.local/state/litearm-agent/logs/agent.jsonl
```

The log rotates at 5 MB and keeps 5 backups. Each record contains the time,
level, logger, and message; platform commands also record `req`, `reqId`,
result, duration, and error type.

Logs redact MQTT passwords, tokens, and URL query strings, but do not paste
passwords, Bearer Tokens, signed URLs, or local console tokens into tickets,
screenshots, or chat. To raise the log level, use
`sudoedit /etc/litearm-agent/config.yaml` to change `agent.log_level`
(`DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`), restart the service, and
reproduce the problem; restore `INFO` after troubleshooting.

## 3. Configuration backup and restore

The configuration file contains MQTT credentials; treat backups as sensitive
files.

```bash
sudo install -d -m 0700 /root/litearm-backup
sudo cp -a /etc/litearm-agent/config.yaml \
  /root/litearm-backup/config.yaml.$(date +%F-%H%M%S)
```

If the preview TLS certificate and key are in `/etc/litearm-agent/`, back
them up as well. To restore, stop the service first and install the files
with their original permissions:

```bash
sudo systemctl stop litearm-agent
sudo install -m 0600 -o litearm -g litearm \
  /root/litearm-backup/config.yaml.2026-12-11-120000 \
  /etc/litearm-agent/config.yaml
sudo systemctl start litearm-agent
```

After restoring, check that the configuration is readable and credentials are
redacted:

```bash
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  config show --config /etc/litearm-agent/config.yaml
```

`config show` does not open the serial port, but it reads the configuration
and prints the binding and redacted connection settings. To check the hardware
further, stop the service and run `doctor` (see section 9).

## 4. Upgrade

The installer is the supported upgrade path. Prepare the new wheel and the
matching `wheelhouse/`, back up the configuration, then run:

```bash
sudo ./scripts/install.sh /path/to/litearm_platform_agent-0.3.1-py3-none-any.whl \
  --wheelhouse ./wheelhouse
```

If you omit the wheel, the installer looks for the newest
`litearm_platform_agent-*.whl` in `dist/`, the script directory, and the
release package root.

The upgrade updates `/opt/litearm-agent/venv` and restarts the service, but
never overwrites an existing `/etc/litearm-agent/config.yaml`. Confirm that
the arm is not running remote inference; a service restart stops the current
action loop.

For a routine application-only update, use the app-only path; you do not need
to download the dependency runtime again:

```bash
sudo ./scripts/install.sh --app-only \
  /path/to/litearm_platform_agent-<version>-py3-none-any.whl
```

`--app-only` replaces only the approximately 212 KB Agent wheel
(`pip install --no-deps`), stops the service first, runs `pip check` after
the update, and restarts. Use a full upgrade with a new `runtime-<hash>`
wheelhouse only when the SDK, numpy, opencv, aiortc, or other dependencies
change. For offline runtimes, `scripts/build_wheelhouse.sh --profile
core|inference|vision|full` builds the runtime and a `manifest.json` for
incremental sync.

After the upgrade, check:

```bash
sudo systemctl status litearm-agent --no-pager
sudo journalctl -u litearm-agent -n 80 --no-pager
/opt/litearm-agent/venv/bin/litearm-agent --version
```

To roll back, keep the previous wheel and run the installer with the old
wheel. The installer does not keep an automatic rollback version;
configuration validation at startup protects compatibility, so a backup
before the upgrade matters.

**Do not** use `pip install -U` directly on `/opt/litearm-agent/venv`. It
bypasses unit rendering, SDK wheel installation, and configuration
protection, and later upgrades and uninstalls become inconsistent.

## 5. Uninstall

By default, keep the configuration and state logs:

```bash
sudo ./scripts/uninstall.sh
```

The script stops and disables the service, removes the unit and
`/opt/litearm-agent`, keeps `/etc/litearm-agent/config.yaml` and
`/var/lib/litearm-agent`, and asks for confirmation. Add `--yes` for
automation.

To delete the configuration (including MQTT credentials) and state logs:

```bash
sudo ./scripts/uninstall.sh --purge
```

`--purge` deletes the configuration file and the `/var/lib/litearm-agent`
state directory; other files in the configuration directory (for example,
the preview TLS certificate) and an `agent.state_dir` customized to another
location are not deleted automatically. Back up anything you need first.

The `litearm` service account and group are not deleted by the uninstall
script. Delete them manually only after confirming that nothing else uses
them:

```bash
sudo userdel litearm
sudo groupdel litearm
```

## 6. Permissions

The installer creates the `litearm` account and adds it to `dialout` and
`video`:

```bash
id litearm
getent group dialout video
```

The unit also has `SupplementaryGroups=dialout video`. If you customize
`--user`, the installer uses that account; if it does not exist, the installer
creates it and adds it to both groups.

Check device permissions:

```bash
ls -l /dev/ttyACM* /dev/video* 2>/dev/null
ls -l /dev/serial/by-id/ /dev/v4l/by-id/ 2>/dev/null
```

Serial ports are usually `root:dialout`; cameras are usually `root:video`. If
the log shows `Permission denied`, confirm that the service account is in the
matching group and restart the service:

```bash
sudo usermod -aG dialout,video litearm
sudo systemctl restart litearm-agent
```

**Do not** use `chmod 777` on device nodes. To pin device names, use
`/dev/serial/by-id/` and `/dev/v4l/by-id/`, or set stable permissions and
groups for specific devices in udev.

When LiteGrip connects over CAN, confirm that the CAN interface is enabled and
check interface permissions as described in the gripper deployment
documentation. If gripper enable fails, the log reports the CAN link or
permission problem.

Only one process can open a serial port. Stop the service before running
`status`, `doctor`, or `zero-g`; an older client, LiteArm Studio, or another
Agent can also hold the port.

## 7. Device identity and MQTT sessions

The platform identifies devices by device ID and MQTT client ID:

- `device_name` is the display name in the platform device list.
- `mqtt.robot_id` is the device ID assigned by the platform.
- `mqtt.client_id` defaults to `GID_robot@@@<robot_id>` and must match the
  platform configuration.

The local title bar, `config show`, and startup log show
`device name (device ID)` for comparison with the platform device list. The
platform status response also includes the `deviceName` and `robotId`
extension fields.

The platform allows only one session per client ID. Before starting this
Agent, stop any old client that is still online; otherwise the old connection
is displaced and the platform may briefly show the device as offline. **Do
not** run two Agents or two processes with the same client ID at the same
time.

After changing the device name, device ID, or client ID, save the
configuration and restart the service, and update the matching device record
on the platform. Changing only the local display name does not change the
platform binding; changing only the client ID makes the platform session and
device record inconsistent; changing only the device ID changes the MQTT
topics, so the new ID must also be registered on the platform.

When MQTT disconnects, the Agent stops the action loop and revokes the remote
motion permission. Reconnection does not restore motion automatically; the
platform must run `inference.exit`, `inference.prepare`, and then
`inference.start` again. This is intentional safety behavior.

## 8. Preview, LAN, and firewall

Preview listens on `127.0.0.1:8765` by default. When the platform browser
pulls streams directly, set `preview_host` to `0.0.0.0` (or the robot host NIC
address reachable from the platform), and set `preview_url` to the address
that the platform browser actually uses.

Common configuration:

```yaml
preview_host: "0.0.0.0"
preview_port: 8765
preview_url: "https://<robot-host>:8765"
preview_origins:
  - "https://platform.example.com"
```

- **Preview URL** must be reachable from the platform browser, not the robot
  host's loopback address.
- **Allowed origins** must be exact `scheme://host[:port]` values; do not use
  wildcards.
- If the platform page is HTTPS, preview must also use HTTPS. Set
  `preview_tls_cert` and `preview_tls_key` (both files must be set together),
  or put a TLS-terminating reverse proxy in front and point `preview_url` at
  the proxy's external HTTPS address.
- With a reverse proxy, forward `/preview/{token}/{index}` to the local
  preview service; a self-signed certificate must be trusted in the browser
  first.
- `preview_camera_aliases` maps `wrist`, `right_wrist`, and `head` to the
  platform's three fixed panes by default. A single camera uses only `wrist`,
  which maps to `left_wrist_camera`.

With UFW, open the preview port only for the platform subnet:

```bash
sudo ufw allow from <platform-network> to any port 8765 proto tcp
sudo ufw status
```

**Do not** open `8770` at the same time. `8770` is the local console and
must remain loopback-only.

Three `640×480@30` MJPG streams use significant CPU and network bandwidth. If
frames stutter, lower **相机帧率** (Camera frame rate) or resolution first,
then check the switch and wireless link. A preview startup failure does not
stop the platform control plane, but `cameraStatus` becomes `false`.

## 9. One-shot commands and serial port ownership

`status`, `doctor`, `zero-g`, and `config show` are one-shot commands. Except
for `config show`, they open the serial port and require the service to be
stopped:

```bash
sudo systemctl stop litearm-agent
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  status --config /etc/litearm-agent/config.yaml
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  doctor --config /etc/litearm-agent/config.yaml
sudo systemctl start litearm-agent
```

`doctor` checks configuration, license, serial port, connection, enable,
firmware mode, zero-gravity, faults, and MQTT in that order. Exit codes: `0`
healthy, `1` warning, `2` blocking, `3` usage or internal error.
`doctor --zero-g` actually enters zero-gravity; use it only after confirming
that the workspace is safe and the arm is supported.

**Do not** run these commands while the service is running, and do not run two
one-shot commands concurrently; only one process can own the serial port.

## 10. Local console security

- The console listens only on `127.0.0.1`, `::1`, or `localhost`; any other
  `ui.host` value is rejected when the configuration loads.
- Each Agent start generates a new access token and injects it into the page it
  serves. The token is not written to YAML and is not printed in the startup
  log.
- The server validates the loopback `Host` header to prevent DNS rebinding.
  The token changes after an Agent restart, so reopen the page; the old page
  shows unauthorized.
- On a headless host, use an SSH tunnel:

```bash
ssh -L 8770:127.0.0.1:8770 <user>@<robot-host>
```

Then open `http://127.0.0.1:8770/` on the operator computer.

**Do not** bind the console to `0.0.0.0`, put it behind a reverse proxy, or
open `8770` to the LAN. The console can send enable, zero-gravity, clear-fault,
and software E-stop commands; its E-STOP is still a software stop, not a
physical emergency stop.

## 11. Model token

If the model service requires a Bearer Token, keep the token only in the
service process environment. The default variable is `ADB_MODEL_API_KEY`,
named by `inference.auth_token_env`.

Create an environment file that only root can read and that is outside the
service-writable configuration directory:

```bash
sudo install -m 0600 -o root -g root /dev/null /etc/litearm-agent.env
sudoedit /etc/litearm-agent.env
```

File contents:

```text
ADB_MODEL_API_KEY=<token>
```

Load the file with a systemd drop-in:

```bash
sudo systemctl edit litearm-agent
```

Add to the editor:

```ini
[Service]
EnvironmentFile=/etc/litearm-agent.env
```

Save, then run:

```bash
sudo systemctl daemon-reload
sudo systemctl restart litearm-agent
```

After changing the token, repeat `daemon-reload` and `restart`. Do not write
the token into `/etc/litearm-agent/config.yaml`, command-line arguments,
tickets, or logs. Skip this section when the model service does not require
authentication. `--purge` uninstall does not delete `/etc/litearm-agent.env`;
delete it manually when it is no longer needed.

## 12. Related documents

- First install and setup: [quick start](quick-start.md).
- MQTT, serial, camera, inference, and local console symptoms:
  [troubleshooting](troubleshooting.md).
- Installer parameters and directory layout:
  [deployment guide](../deploy/README.md).
