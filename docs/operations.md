English | [简体中文](operations.zh-CN.md)

This guide is for field operations staff. It covers service management, logs,
backup, upgrade, uninstall, permissions, and network configuration. For first
install, see the [quick start](quick-start.md); for symptoms, see
[troubleshooting](troubleshooting.md).

# Operations

## 1. Service and file layout

The Agent runs as `litearm-agent.service` under the `litearm` account.

| Path | Purpose |
| --- | --- |
| `/opt/litearm-agent` | Install prefix, including `venv/` and the Agent code. |
| `/opt/litearm-agent/venv/bin/litearm-agent` | Agent CLI and systemd `ExecStart`. |
| `/etc/litearm-agent/config.yaml` | Configuration, mode `0600`. |
| `/etc/litearm-agent/` | Configuration directory; may hold the preview TLS files. |
| `/var/lib/litearm-agent` | Service account home and writable state root. |
| `/var/lib/litearm-agent/.local/state/litearm-agent/` | Default `agent.state_dir`; logs in `logs/agent.jsonl`. |
| `/etc/systemd/system/litearm-agent.service` | Installed unit. |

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

After editing the unit, run `sudo systemctl daemon-reload` and restart. If
startup fails with `start request repeated too quickly`, fix the cause, then
run `sudo systemctl reset-failed litearm-agent` and start again.

Keep `agent.state_dir` under `/var/lib/litearm-agent`. The unit grants write
access only to `/etc/litearm-agent` and `/var/lib/litearm-agent`; other state
paths need a matching `ReadWritePaths` entry.

## 2. Logs

```bash
sudo journalctl -u litearm-agent -f
sudo journalctl -u litearm-agent --since "30 minutes ago" --no-pager
sudo tail -f /var/lib/litearm-agent/.local/state/litearm-agent/logs/agent.jsonl
```

The JSONL log rotates at 5 MB and keeps 5 backups. Records include time,
level, logger, and message; platform commands add `req`, `reqId`, result,
duration, and error type. Logs redact MQTT passwords, tokens, and URL query
strings.

Do not paste passwords, Bearer Tokens, signed URLs, or console tokens into
tickets, screenshots, or chat. To raise the log level, set `agent.log_level`
(`DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`) in the configuration,
restart, and restore `INFO` after troubleshooting.

## 3. Backup and restore

The configuration contains MQTT credentials; treat backups as sensitive.

```bash
sudo install -d -m 0700 /root/litearm-backup
sudo cp -a /etc/litearm-agent/config.yaml \
  /root/litearm-backup/config.yaml.$(date +%F-%H%M%S)
```

Back up the preview TLS certificate and key if they are in
`/etc/litearm-agent/`. To restore, stop the service and install the file with
its original permissions:

```bash
sudo systemctl stop litearm-agent
sudo install -m 0600 -o litearm -g litearm \
  /root/litearm-backup/config.yaml.2026-12-11-120000 \
  /etc/litearm-agent/config.yaml
sudo systemctl start litearm-agent
```

Check the restored configuration:

```bash
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  config show --config /etc/litearm-agent/config.yaml
```

`config show` does not open the serial port and redacts credentials.

## 4. Upgrade

The installer is the supported upgrade path. Prepare the new wheel and the
matching `wheelhouse/`, back up the configuration, then run:

```bash
sudo ./scripts/install.sh /path/to/litearm_platform_agent-0.3.3-py3-none-any.whl \
  --wheelhouse ./wheelhouse
```

The upgrade updates `/opt/litearm-agent/venv` and restarts the service, but
never overwrites an existing configuration. Do not run it while the arm is in
remote inference; a restart stops the action loop.

For an agent-only update:

```bash
sudo ./scripts/install.sh --app-only \
  /path/to/litearm_platform_agent-<version>-py3-none-any.whl
```

`--app-only` stops the service, replaces only the Agent wheel, runs
`pip check`, and restarts. Use a full upgrade when the SDK or an
inference/vision dependency changes.

Verify:

```bash
sudo systemctl status litearm-agent --no-pager
sudo journalctl -u litearm-agent -n 80 --no-pager
/opt/litearm-agent/venv/bin/litearm-agent --version
```

Roll back by running the installer with the previous wheel. The installer
keeps no automatic rollback version, so back up before upgrading.

**Do not** use `pip install -U` directly on the virtualenv; it bypasses unit
rendering, SDK installation, and configuration protection.

## 5. Uninstall

```bash
# Stop and remove the service and /opt/litearm-agent.
# Keep the config and state.
sudo ./scripts/uninstall.sh

# Also delete the config, including MQTT credentials, and state.
sudo ./scripts/uninstall.sh --purge
```

`--yes` skips the confirmation. The `litearm` account and group are not
deleted; remove them manually if nothing else uses them. `--purge` does not
delete a custom `agent.state_dir`, preview TLS files, or other files in
`/etc/litearm-agent`.

## 6. Permissions

The installer creates `litearm` and adds it to `dialout` and `video`:

```bash
id litearm
getent group dialout video
ls -l /dev/ttyACM* /dev/video* 2>/dev/null
ls -l /dev/serial/by-id/ /dev/v4l/by-id/ 2>/dev/null
```

Serial ports are usually `root:dialout`; cameras are usually `root:video`. On
`Permission denied`, add the service account to the matching group and restart:

```bash
sudo usermod -aG dialout,video litearm
sudo systemctl restart litearm-agent
```

**Do not** use `chmod 777` on device nodes. Use by-id paths or udev rules for
stable names and permissions. Only one process can open a serial port; stop
the service before `status`, `doctor`, or `zero-g`.

## 7. Device identity and MQTT sessions

- `device_name` is the platform display name.
- `mqtt.robot_id` is the platform device ID.
- `mqtt.client_id` defaults to `GID_robot@@@<robot_id>` and must match the
  platform.

The local title bar, `config show`, and startup log show
`device name (device ID)`. The platform allows one session per client ID;
stop any old client before starting this Agent.

When MQTT disconnects, the Agent stops the action loop and revokes remote
motion permission. Reconnection does not restore motion; the platform must
run `inference.exit`, `inference.prepare`, then `inference.start` again.

## 8. Preview, LAN, and firewall

Preview listens on `127.0.0.1:8765` by default. For direct platform streams,
set `preview_host` to a reachable address and `preview_url` to the address
the platform browser uses:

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

## 9. One-shot commands

`status`, `doctor`, `zero-g`, and `config show` are one-shot commands. Except
for `config show`, they open the serial port; stop the service first:

```bash
sudo systemctl stop litearm-agent
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  status --config /etc/litearm-agent/config.yaml
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  doctor --config /etc/litearm-agent/config.yaml
sudo systemctl start litearm-agent
```

`doctor` checks configuration, license, serial port, connection, enable,
firmware mode, zero-gravity, faults, and MQTT. Exit codes: `0` healthy, `1`
warning, `2` blocking, `3` usage or internal error. `doctor --zero-g` enters
zero-gravity; use it only when the workspace is safe and the arm is supported.

## 10. Local console security

- The console listens only on `127.0.0.1`, `::1`, or `localhost`.
- Each Agent start generates a new access token; it is not stored in YAML or
  printed in logs.
- The server validates the loopback `Host` header to prevent DNS rebinding.
- On a headless host, use `ssh -L 8770:127.0.0.1:8770 <user>@<robot-host>`.

**Do not** bind the console to `0.0.0.0`, put it behind a reverse proxy, or
open `8770` to the LAN. The system has no physical E-stop; its E-STOP is a
software stop and does not cut power.

## 11. Model token

If the model service requires a Bearer Token, keep it only in the service
environment under `inference.auth_token_env` (default `LITEARM_MODEL_API_KEY`).

```bash
sudo install -m 0600 -o root -g root /dev/null /etc/litearm-agent.env
sudoedit /etc/litearm-agent.env
```

Add `LITEARM_MODEL_API_KEY=<token>`, then load the file with a systemd drop-in:

```bash
sudo systemctl edit litearm-agent
```

```ini
[Service]
EnvironmentFile=/etc/litearm-agent.env
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart litearm-agent
```

Do not write the token into the YAML, command-line arguments, tickets, or
logs. `--purge` does not delete `/etc/litearm-agent.env`.

## 12. Related documents

- First install and setup: [quick start](quick-start.md).
- Symptoms: [troubleshooting](troubleshooting.md).
- Installer parameters: [deployment guide](../deploy/README.md).
