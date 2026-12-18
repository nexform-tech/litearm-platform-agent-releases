English | [简体中文](quick-start.zh-CN.md)

This guide is for field personnel deploying the LiteArm Agent desktop app on a
robot host for the first time. After these steps, the arm appears on the
LiteArm platform, where you can view status and run remote inference. For daily
operations and troubleshooting, see the [operations manual](operations.md) and
[troubleshooting](troubleshooting.md).

The local console is in Chinese. UI labels are shown as they appear, with an
English gloss in parentheses on first use.

# Quick start

## 1. Prepare

### 1.1 Host and permissions

- Ubuntu 22.04 or 24.04, x86_64, with a desktop session.
- The package depends on `libc6 (>= 2.35)`, `gir1.2-webkit2-4.1`,
  `iproute2`, and `udev`; `apt` installs any missing dependency. It bundles its
  own CPython runtime, SDKs, extras, and teleoperation runtime; no system
  Python install or upgrade is needed.
- The app runs as your logged-in desktop user. Add that user to `dialout`
  (arm serial port) and `video` (cameras) as needed; see the
  [operations manual](operations.md).
- The arm connects over USB CDC as `/dev/ttyACM*`; cameras appear under
  `/dev/video*` or `/dev/v4l/by-id/*`.
- With a LiteGrip, the package installs
  `/lib/udev/rules.d/92-litearm-desktop-can.rules`, which brings up matching
  composite CAN adapters at 1 Mbit/s on installation and USB insertion. Active
  buses are left untouched. Confirm that the interface is UP.

### 1.2 Network and platform information

The robot host must reach the MQTT broker, the LiteArm platform, and the model
service when remote inference is enabled. The platform browser must also
reach the preview address (default port `8765`); if the platform page is
HTTPS, preview must also be HTTPS.

Confirm these values with the platform administrator and enter them exactly:

| Information | Purpose |
| --- | --- |
| Device name `device_name` | Platform device list and local title bar. |
| Device ID `mqtt.robot_id` | Device ID assigned by the platform. |
| MQTT client ID `mqtt.client_id` | Defaults to `GID_robot@@@<device ID>`; must match the platform. |
| MQTT host, port, username, password | Broker connection settings. |
| Model service URL, task text | Remote inference; the task text must match training. |
| Model token environment variable | Used when the model service requires authentication; default `LITEARM_MODEL_API_KEY`. |

**Do not** use the `stdio` platform connection on a production device. It is
for local testing only and does not connect to the broker.

## 2. Install

Download the release package on the robot host. Each release publishes
`litearm-agent-desktop_<version>_amd64.deb`, a `.deb.sha256` sidecar, and
`SHA256SUMS`:

```bash
VERSION=<version>
BASE="https://github.com/nexform-tech/litearm-platform-agent-releases/releases/download/v${VERSION}"
curl -fLO "${BASE}/litearm-agent-desktop_${VERSION}_amd64.deb"
curl -fLO "${BASE}/SHA256SUMS"
grep "litearm-agent-desktop_${VERSION}_amd64.deb" SHA256SUMS | sha256sum -c -
sudo apt install ./litearm-agent-desktop_${VERSION}_amd64.deb
litearm-agent-desktop
```

You can also launch **LiteArm Agent** from the application menu.

The package installs `/usr/lib/litearm-agent-desktop/` (the bundle),
`/usr/bin/litearm-agent-desktop` (the launcher),
`/usr/share/applications/litearm-agent.desktop` (the menu entry), the
application icon, and the udev rule for CAN adapters.

The desktop app uses the per-user configuration at
`~/.config/litearm-agent/config.yaml` and ignores
`/etc/litearm-agent/config.yaml`. The local console listens on
`http://127.0.0.1:8770/`. **Do not** run the desktop app alongside a headless
`litearm-agent` systemd service on the same arm or local UI port.

Closing the window asks for confirmation (Cancel is the default); confirming
closes the window and stops the Agent started by that window. The console
includes a logs drawer and diagnostics export.

If the arm is disconnected or the serial port is temporarily unavailable, the
Agent runs `offline`, retries in the background, and keeps the local console
available. Default configuration uses placeholders, so the platform connection
starts only after section 4.

## 3. Open the local console

The desktop window hosts the local console, which listens on loopback only. On
the robot host, you can also open `http://127.0.0.1:8770/` in a browser. The
page loads the access token from the running Agent; the token changes after an
Agent restart, so reopen the page.

**Do not** use a reverse proxy, forward the port to `0.0.0.0`, or change
`ui.host` to a routable address. The console can send enable, zero-gravity,
and software E-stop commands.

## 4. First-run setup

The page header shows the device binding and three badges: **MQTT**,
**推理** (Inference), and **机械臂** (Arm). The checklist covers five items:
**设备绑定** (Device binding), **平台连接** (Platform connection),
**机械臂** (Arm), **相机** (Cameras), and **平台推理** (Platform inference).
Each item's **去配置** (Configure) link opens the matching fields. A missing
camera or disabled inference leaves that item incomplete but does not block
arm control or platform connectivity.

Click **配置** (Configuration) to edit. After each group, click **保存**
(Save):

- **已保存，重启后生效** (Saved; takes effect after restart).
- **已保存并生效** (Saved and applied).
- **相机已生效；其他配置重启后生效** (Camera applied; other changes take
  effect after restart).

Restart when required by clicking **立即重启** (Restart now) at the bottom of
the Configuration view. The console replaces the desktop process with the same
launch arguments and reloads the saved configuration. You can also close the
window and start **LiteArm Agent** again.

### 4.1 Device binding

In **配置 → 设备** (Configuration → Device), enter the device name and device
ID. In **配置 → 平台 MQTT** (Configuration → Platform MQTT), enter:

| UI field | YAML field | Description |
| --- | --- | --- |
| MQTT 主机 (MQTT host) | `mqtt.broker_host` | Broker domain or address. |
| MQTT 端口 (MQTT port) | `mqtt.broker_port` | `1883` plaintext, `8883` TLS. |
| MQTT 客户端 ID (MQTT client ID) | `mqtt.client_id` | Empty generates `GID_robot@@@<device ID>`; must match the platform. Enter it explicitly on first setup. |
| MQTT 用户名/密码 (MQTT username/password) | `mqtt.username`, `mqtt.password` | Broker credentials. The password is not shown after saving. |
| 启用 TLS / TLS CA 文件 (Enable TLS / TLS CA file) | `mqtt.tls`, `mqtt.tls_ca_file` | Required when the broker uses TLS; the CA file is the private CA PEM. |

Save and restart. The title bar should show `device name (device ID)`, and
the **MQTT** badge should show **已连接** (Connected).

The platform allows one session per client ID. Stop any old client that is
still online before starting this Agent; otherwise the old session is
displaced.

### 4.2 Platform connection

In **配置 → 平台 MQTT → 平台连接** (Configuration → Platform MQTT → Platform
connection), select **MQTT（连接平台）** (MQTT, connect to the platform) for
production, or **本地测试（stdio）** (Local test, stdio) for local testing.
stdio does not connect to the broker and is for local tests only. Save and
restart after switching.

### 4.3 Arm

In **配置 → 机械臂** (Configuration → Arm):

1. Click **刷新** (Refresh) next to **串口端口** (Serial port). Prefer a
   stable `/dev/serial/by-id/...` path; **自动发现** (Auto-discover) also
   works.
2. If no gripper is fitted, leave **末端有夹爪** (Gripper fitted) cleared.
   With a LiteGrip, select it and enter **负载质量（kg）** (Payload mass) and
   **质心（米）** (Center of mass). The standard LiteGrip reference is
   `0.6 kg` and `Z +0.03 m`.
3. Save and restart.

The **机械臂** badge shows the firmware mode. Hover for details such as
**已连接 · 未使能 · 待机** (Connected · Not enabled · Standby). The joint
table shows **位置 (q)** (Position) and **速度 (dq)** (Velocity). The **错误**
(Error) field shows readable faults; **零重力** (Zero-gravity) shows
**未激活** (Not activated) when inactive.

Only one process can open the serial port. Close the desktop app before
running other clients or tools, and stop any older client or LiteArm Studio.

### 4.4 Cameras

In **配置 → 相机与预览** (Configuration → Cameras and preview):

1. Click **刷新** (Refresh) next to **相机** (Cameras). Select a camera for
   **左腕** (Left wrist), **右腕** (Right wrist), or **头部** (Head); leave
   unused slots at **不使用相机** (No camera). A single camera usually uses
   **左腕**, which maps to `left_wrist_camera`.
2. Each camera can be selected once; **auto** can be used for one slot.
3. Keep **宽度** / **高度** / **相机帧率** (Width / Height / Camera frame
   rate) at `640 × 480 @ 30` unless the camera does not support them. Keep
   `vision.fourcc: MJPG` unless the camera requires another format.
4. For preview, set **预览主机** (Preview host), **预览端口** (Preview port,
   default `8765`), **预览 URL** (Preview URL), and **允许的来源** (Allowed
   origins, exact `scheme://host[:port]`). Automatic preview tries ports 8765
   through 8769 in order when the port is in use; setting `preview_port` or
   `preview_url` disables this fallback. If the platform page is HTTPS, set
   both preview TLS files and use an HTTPS preview URL.

Save. Cameras and preview switch immediately while inference is **空闲**
(Idle) or **离线** (Offline); otherwise exit inference first. The platform
browser must reach the preview address directly; open the port only for the
platform subnet and **do not** open `8770`.

### 4.5 Platform inference

In **配置 → 平台推理** (Configuration → Platform inference), enter:

| UI field | YAML field | Description |
| --- | --- | --- |
| 平台模型服务地址 (Model service URL) | `inference.serve_url` | Base URL; the Agent appends `/act_multi_steps`. |
| 任务指令 (Task instruction) | `inference.task` | Training task text; empty uses the platform `description`. |
| 允许远程运动 (Allow remote motion) | `inference.allow_remote_motion` | Off by default; required for `inference.start`. |
| 帧率 fps (Frame rate) | `inference.fps` | Step send rate. |
| 执行步数 (Execution steps) | `inference.execute_steps` | Leading steps of each action chunk to execute. |
| 动作最大时效（秒） (Max action age) | `inference.max_action_age_s` | Allowed time from observation to execution. |
| 请求超时（秒） (Request timeout) | `inference.request_timeout_s` | Timeout for one model request. |

**允许远程运动** is the final local switch. Enable it only after the
workspace is safe, the site's power-disconnect procedure is confirmed, and
the model and action binding are verified. The responsible person makes this
decision.

**填充 LiteArm 绑定** (Fill LiteArm binding) writes the 7 joint positions
(radians), adds `gripper.pos` (millimeters) when a gripper is configured, and
fills the firmware default limits and timing preset. It maps every configured
camera as `observation.images.<camera>`; a multi-camera model needs all of its
cameras in `inference.cameras`, and the console warns when a configured camera
is not bound. These are defaults, not model acceptance; verify the action
order, units and limits in `inference.action_keys` / `action_limits` /
`cameras` / `state` in `config.yaml` when training differs. Actions satisfy
`execution steps / frame rate < max action age`; otherwise the save is
rejected.

If the model service requires a Bearer Token, put it in the desktop app's
process environment under the variable named by `inference.auth_token_env`
(default `LITEARM_MODEL_API_KEY`). Start the app from a terminal with the
variable set, or set it in the desktop session environment before opening
**LiteArm Agent**. Do not write it into YAML or paste it into the page or
logs. See the [operations manual](operations.md) for details.

Save and restart. The **推理** (Inference) badge shows **未配置** (Not
configured), **离线** (Offline), **空闲** (Idle), **已准备** (Prepared),
**运行中** (Running), **错误** (Error), or **已暂停** (Paused).

## 5. Verify

### 5.1 Local page

1. The title bar shows the correct `device name (device ID)`.
2. The **MQTT** badge is **已连接** (Connected).
3. The **机械臂** badge shows a firmware mode, not **离线** (Offline) or
   **故障** (Fault); **位置 (q)** and **速度 (dq)** keep updating.
4. **错误** is **无** (None) or `—`; **零重力** is **未激活** (Not activated).
5. The camera slots show their images; **推理** is **空闲** (Idle) or
   **未配置** (Not configured); **远程运动** (Remote motion) shows
   **允许** (Allowed) or **未允许** (Not allowed).

### 5.2 Platform side

- `status.teleop`: `state` is `idle`, `online` is `true`. Without the arm,
  `state` is `offline`.
- `status.inference`: `state` is `idle`, `online` is `true` when configured,
  `armStatus` is `true`, and `cameraStatus` is `true` when an image is
  available.
- `inference.prepare` succeeds: `state` is `prepared`, `ready` is `true`, and
  the arm stays read-only.
- After enabling **允许远程运动**, `inference.start` sets `state` to
  `running`. A `403` means the local switch is off; a `409` means prepare is
  incomplete or motion permission was revoked after a disconnect.
- `inference.pause` sets `state` to `paused`; `inference.reset` or
  `inference.exit` returns it to `idle`.

### 5.3 Safety

- The system has no physical E-stop. The page **E-STOP** and the platform
  `emergency_stop` are software stops and do not cut power. Clear the
  workspace before motion and follow the site's power-disconnect procedure.
- Enter zero-gravity only in **空闲** (Idle) state. It releases torque and the
  arm may fall; support the arm and clear the workspace first.
- Keep personnel on site while remote inference runs. A rejected action stops
  the Agent and holds the last target.
- Rule out mechanical causes before **清除故障** (Clear fault). An unactivated
  arm returns `ERR[0x10,0x08]` on enable; complete activation first.

## 6. Next steps

- Desktop app layout, logs, backup, upgrade, uninstall, permissions, and
  network: [operations manual](operations.md).
- MQTT, serial, camera, zero-gravity, inference, and local console failures:
  [troubleshooting](troubleshooting.md).
