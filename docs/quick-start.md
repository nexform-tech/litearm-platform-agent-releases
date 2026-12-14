English | [简体中文](quick-start.zh-CN.md)

This guide is for field personnel who deploy the Agent on a robot host for the
first time. After you complete the steps in order, the arm comes online as an
ADB platform device, and the platform can view status, prepare, and start
remote inference. For the full installer parameters, see the
[deployment guide](../deploy/README.md); daily operations and troubleshooting
are in the [operations manual](operations.md) and
[troubleshooting](troubleshooting.md).

The local console is in Chinese. UI labels are shown as they appear, with an
English gloss in parentheses on first use.

# Quick start

## 1. Prepare

### 1.1 Host and permissions

- Ubuntu 22.04 or newer, x86_64.
- The `online` package needs system Python 3.11-3.13. Ubuntu 22.04 ships
  3.10, so install 3.11 first; the installer prints the `apt` command.
- The `offline-full` package includes Python 3.11 and needs no system Python
  install or upgrade.
- The installer creates the `litearm` service account and adds it to
  `dialout` (arm serial port) and `video` (cameras).
- The arm connects over USB CDC and appears as `/dev/ttyACM*`; cameras appear
  as `/dev/video*` or `/dev/v4l/by-id/*`.
- When you use a LiteGrip, configure the CAN interface as described in the
  gripper documentation and confirm that the interface is UP.

### 1.2 Network and platform information

The robot host must reach:

- The MQTT broker address and port (usually `1883`, or `8883` with TLS).
- The ADB platform. The platform sends commands over MQTT.
- The model service address when remote inference is enabled. The Agent sends
  requests to `<serve_url>/act_multi_steps`.
- The address and port that the platform browser uses for preview streams
  (default `8765`). If the platform page is HTTPS, preview must also be HTTPS.

Before installation, confirm the following information with the platform
administrator, and enter it exactly in the local console:

| Information | Purpose |
| --- | --- |
| Device name `device_name` | The name in the platform device list and the local title bar. |
| Device ID `mqtt.robot_id` | The device ID assigned by the platform; it must match exactly. |
| MQTT client ID `mqtt.client_id` | Defaults to `GID_robot@@@<device ID>` and must match the platform. |
| MQTT host, port, username, password | Broker connection settings from the platform. |
| Model service URL, task text | Used for remote inference; the task text must match training. |
| Model token environment variable | Used when the model service requires authentication; the default name is `ADB_MODEL_API_KEY`. |

**Do not** use the `stdio` platform connection on a production device.
`stdio` is for local testing only and does not connect to the broker.

## 2. Install

Extract the release package on the robot host. The package contains the Agent
wheel, `config.example.yaml`, `scripts/install.sh`, and `deploy/`; the offline
package also contains a `wheelhouse/`. In the extracted directory, run (omit
`--wheelhouse` for an online install):

```bash
cd /path/to/litearm-platform-agent
# Online: fetch the SDK and dependencies from the configured pip index
sudo ./scripts/install.sh

# Offline: wheelhouse/ must contain the SDK, inference, and vision dependencies
sudo env PIP_NO_INDEX=1 ./scripts/install.sh --wheelhouse ./wheelhouse
```

If the wheel is not in the default location, pass its path as the first
argument:

```bash
sudo ./scripts/install.sh dist/litearm_platform_agent-0.3.1-py3-none-any.whl --wheelhouse ./wheelhouse
```

The installer:

1. Checks the Python version (the `offline-full` package uses its bundled
   runtime) and creates or reuses `/opt/litearm-agent/venv`.
2. Installs the `litearm` and `litegrip` SDKs and the Agent wheel with the
   `inference` and `vision` extras. Remote inference and camera preview work
   out of the box; add `--core-only` for an arm-only deployment.
3. Creates the service account and `/var/lib/litearm-agent`, and adds the
   account to `dialout` and `video`.
4. On first install, creates `/etc/litearm-agent/config.yaml` from
   `config.example.yaml`; an existing configuration is never overwritten.
5. Installs `litearm-agent.service`, enables it, and starts it.

The `offline-full` package also contains `runtime/python/`. The installer
copies it to `/opt/litearm-agent/python` and uses it to create the virtualenv,
so no system Python 3.11 is needed.

Without `wheelhouse/`, the installer installs the pinned SDK and dependencies
from the configured pip index (PyPI by default). For an offline install,
`wheelhouse/` must contain both SDK wheels and every `inference` and `vision`
dependency wheel; otherwise the installer fails instead of leaving an
environment with missing dependencies.

Check the service status:

```bash
sudo systemctl status litearm-agent --no-pager
sudo journalctl -u litearm-agent -n 50 --no-pager
```

After the first install, the service usually stays `active`: when the arm is
not connected or the serial port is temporarily unavailable, the Agent runs
in `offline` state and retries in the background, coming online when the port
appears; the local console remains available. The device binding and broker
in the example configuration are placeholders, so the platform connection
starts only after you complete the configuration in section 4 and restart.
If a configuration error puts the service in `failed` with
`start request repeated too quickly`, clear the failed state as described in
the [operations manual](operations.md) before starting again. For installer
paths, parameters, upgrade, and uninstall details, see the
[deployment guide](../deploy/README.md).

## 3. Open the local console

The local console listens on loopback only and is never exposed to the
network. After the Agent starts, the log shows:

```text
local UI: http://127.0.0.1:8770/
```

On a robot host with a desktop, open that address directly in a browser.

On a headless robot host, use an SSH tunnel from the operator computer:

```bash
ssh -L 8770:127.0.0.1:8770 <user>@<robot-host>
```

Keep the SSH session open, then open `http://127.0.0.1:8770/` in the browser.
The page loads the access token from the running service; you do not enter it
manually. The token changes after an Agent restart, so reopen the page.

**Do not** use a reverse proxy, forward the port to `0.0.0.0`, or change
`ui.host` to a routable address. The console can send enable, zero-gravity,
and software E-stop commands, so access it only through SSH. See the
[operations manual](operations.md) for details.

## 4. First-run setup

The page header shows the device binding and three status badges: **MQTT**,
**推理** (Inference), and **机械臂** (Arm). The first-run checklist shows
progress for five items: **设备绑定** (Device binding), **平台连接**
(Platform connection), **机械臂** (Arm), **相机** (Cameras), and
**平台推理** (Platform inference). Each item's **去配置** (Configure) link
jumps to the matching fields. If no camera is installed or inference is not
enabled yet, the **相机** or **平台推理** item stays incomplete; this does
not affect arm control or platform connectivity.

Click **配置** (Configuration) in the top-right corner to edit. After each
group of fields, click **保存** (Save) in the bottom-right corner:

- **已保存，重启后生效** (Saved; takes effect after restart): restart the
  Agent.
- **已保存并生效** (Saved and applied): camera or preview settings changed
  at runtime.
- **相机已生效；其他配置重启后生效** (Camera applied; other changes take
  effect after restart): both kinds of changes were present.

Restart command:

```bash
sudo systemctl restart litearm-agent
```

### 4.1 Device binding

In **配置 → 设备** (Configuration → Device), fill in:

| UI field | YAML field | Description |
| --- | --- | --- |
| 设备名称 (Device name) | `device_name` | The name in the platform device list. |
| 设备 ID (Device ID) | `mqtt.robot_id` | The device ID assigned by the platform. |

In **配置 → 平台 MQTT** (Configuration → Platform MQTT), fill in the broker
settings:

| UI field | YAML field | Description |
| --- | --- | --- |
| MQTT 主机 (MQTT host) | `mqtt.broker_host` | Broker domain name or address. |
| MQTT 端口 (MQTT port) | `mqtt.broker_port` | Usually `1883` in plaintext, `8883` with TLS. |
| MQTT 客户端 ID (MQTT client ID) | `mqtt.client_id` | If empty, generated as `GID_robot@@@<device ID>`; must match the platform. Enter it explicitly on first setup, or the first-run check reports a missing client ID. |
| MQTT 用户名 (MQTT username) | `mqtt.username` | Broker username from the platform. |
| MQTT 密码 (MQTT password) | `mqtt.password` | Broker password. It is not shown in plaintext after saving. |
| 启用 TLS (Enable TLS) | `mqtt.tls` | Select when the broker requires TLS. |
| TLS CA 文件 (TLS CA file) | `mqtt.tls_ca_file` | Path to the private CA PEM; shown only when TLS is selected. |

Save and restart. The title bar should show `device name (device ID)`, and
the **MQTT** badge should show **已连接** (Connected).

MQTT identifies devices by client ID, and the platform allows only one
session per ID. Before starting this Agent, stop any old client that is still
online (for example, an older `adb-robot-client` or another Agent), or the
old session is displaced. **Do not** run two processes with the same client
ID at the same time.

### 4.2 Platform connection

In **配置 → 平台 MQTT → 平台连接** (Configuration → Platform MQTT → Platform
connection), select:

- **MQTT（连接平台）** (MQTT, connect to the platform): production mode,
  connects to the ADB platform.
- **本地测试（stdio）** (Local test, stdio): local integration testing only;
  does not connect to the broker. In this mode the **MQTT** badge shows
  **未启用** (Disabled).

Save and restart after selecting. Switching transport always requires a
restart; the save message shows **已保存，重启后生效** (Saved; takes effect
after restart).

The systemd service's standard input is `/dev/null`; if you set **平台连接**
to stdio, the service reads EOF and exits immediately. Use stdio only for
local integration testing started manually as described in the
[deployment guide](../deploy/README.md), and do not leave it in the systemd
configuration.

### 4.3 Arm

In **配置 → 机械臂** (Configuration → Arm):

1. Click **刷新** (Refresh) next to **串口端口** (Serial port). The list
   shows `/dev/serial/by-id`, `/dev/serial/by-path`, `/dev/ttyACM*`, and
   `/dev/ttyUSB*`; the LiteArm USB CDC device (`1d50:606f`) is marked.
2. Prefer a stable `/dev/serial/by-id/...` path. Keeping **自动发现**
   (Auto-discover) also works; the Agent uses `litearm.find_cdc_port()`.
3. If no gripper is fitted, leave **末端有夹爪** (Gripper fitted) cleared.
4. With a LiteGrip, select **末端有夹爪** and enter **负载质量（kg）**
   (Payload mass (kg)) and **质心（米）** (Center of mass (m)). For the
   standard LiteGrip assembly, the reference values are `0.6 kg` and
   `Z +0.03 m`; update them after changing the end effector.
5. Save and restart.

After the restart, the **机械臂** badge should show the firmware mode (for
example, **待机** (Standby) or **零重力** (Zero-gravity)). Hover over the
badge to see details such as **已连接 · 未使能 · 待机** (Connected · Not
enabled · Standby). The joint table on the right should show two rows of live
data:

- **位置 (q)** (Position (q)): current position of the seven joints.
- **速度 (dq)** (Velocity (dq)): current velocity of the seven joints.

The **设备信息** (Device information) area shows **串口** (Serial port),
**负载** (Payload), and **相机** (Cameras). The **错误** (Error) field shows
readable fault text; when there is no fault it shows **无** (None) or `—`.
**零重力** (Zero-gravity) shows **未激活** (Not activated).

Only one process can open a serial port. Stop the service before running
`status`, `doctor`, or `zero-g`; also stop an older client or LiteArm Studio.
**Do not** start a second Agent while the service is running.

### 4.4 Cameras

In **配置 → 相机与预览** (Configuration → Cameras and preview):

1. Click **刷新** (Refresh) next to the **相机** heading and wait for the
   list to update. There are three rows: **左腕** (Left wrist), **右腕**
   (Right wrist), and **头部** (Head). Select a camera for each slot you
   need; leave unused slots at **不使用相机** (No camera).
2. A single-camera robot usually uses **左腕**, which maps to the platform's
   `left_wrist_camera` stream. The three local camera keys are `wrist`,
   `right_wrist`, and `head`, mapping to `left_wrist_camera`,
   `right_wrist_camera`, and `head_camera`.
3. Each camera can be selected only once; **auto** can be used for only one
   slot.
4. **宽度** (Width), **高度** (Height), and **相机帧率** (Camera frame rate)
   default to `640 × 480 @ 30`. If the camera does not support those values,
   change the resolution or frame rate first, not the pixel format.
5. **vision.fourcc** controls the pixel format and defaults to `MJPG`. Many
   UVC cameras provide the required resolution only with MJPG; do not clear
   it unless you have confirmed that the camera supports another format.
6. Preview settings:
   - **预览主机** (Preview host): the robot host NIC address that the
     platform connects to; use `0.0.0.0` for LAN access.
   - **预览端口** (Preview port): default `8765`.
   - **预览 URL** (Preview URL): the base address that the platform browser
     actually uses, for example `https://<robot-host>:8765`. Required when
     binding `0.0.0.0`; when empty, the URL is derived from the host and port
     for a specific NIC.
   - **允许的来源** (Allowed origins): the exact platform page origin, for
     example `https://platform.example.com`. Separate multiple origins with
     newlines.
   - **预览 TLS 证书** (Preview TLS certificate) and **预览 TLS 私钥**
     (Preview TLS private key): required when the platform page is HTTPS;
     both files must be set together, and `preview_url` must then use
     `https://`.
7. Save. When inference is **空闲** (Idle) or **离线** (Offline), cameras and
   preview switch immediately; otherwise exit inference before saving.

Verify: the left side of the page shows the **左腕相机** (Left wrist camera),
**右腕相机** (Right wrist camera), or **头部相机** (Head camera) image. If
there is no image, the page shows **相机未连接** (Camera not connected); if
no camera is selected, it shows **未选择相机** (No camera selected). On the
platform, `status.inference.cameraStatus` should be `true`, and
`status.video_streams` should return the corresponding stream addresses.

The platform browser must be able to reach the robot host's preview address
directly. Across subnets, open the TCP port in the firewall only for the
platform subnet; **do not** open the local console port `8770` as well.

### 4.5 Platform inference

In **配置 → 平台推理** (Configuration → Platform inference), fill in:

| UI field | YAML field | Description |
| --- | --- | --- |
| 平台模型服务地址 (Platform model service URL) | `inference.serve_url` | Model service base URL; the Agent appends `/act_multi_steps`. |
| 任务指令 (Task instruction) | `inference.task` | Task text used during training. If empty, the Agent tries the `description` from the platform's `inference.prepare`. |
| 允许远程运动 (Allow remote motion) | `inference.allow_remote_motion` | Off by default. When enabled, the platform's `inference.start` can move the arm. |
| 帧率 fps (Frame rate fps) | `inference.fps` | Rate at which each step in an action chunk is sent. |
| 执行步数 (Execution steps) | `inference.execute_steps` | How many leading steps of each action chunk to execute. |
| 动作最大时效（秒） (Max action age (s)) | `inference.max_action_age_s` | Allowed time from observation to action execution; older actions are rejected. |
| 请求超时（秒） (Request timeout (s)) | `inference.request_timeout_s` | Timeout for one model request. |

Enter only the base model service URL. The example below deploys a pi05 model;
`https://model.example/pi05` is a placeholder. Use the actual deployment URL
and do not append `/act_multi_steps` manually.

**允许远程运动** is the final local switch. It is off by default, and the
platform's `inference.start` is rejected. Enable it on this page only after
the workspace is safe, the physical E-stop is within reach, and the model and
action binding have been verified; the responsible person should make this
decision.

#### 8D binding

With a gripper fitted and payload entered, click **填充 LiteArm 8D 绑定**
(Fill LiteArm 8D binding). The button:

- Writes the 8-column action order into **高级绑定** (Advanced binding):
  `joint1.pos` through `joint7.pos` (radians), followed by `gripper.pos`
  (millimeters).
- Writes default limits: J1 ±2.8, J2 ±1.7, J3 ±2.8, J4 -3.0715 to 0.0175,
  J5 ±2.8, J6 ±1.7, J7 ±2.8 (radians), and gripper `0` to `120` mm.
- Sets **帧率 fps** to `10`, **执行步数** to `8`, **动作最大时效** to `3`
  seconds, and **请求超时** to `10` seconds.

These limits are the LiteArm firmware defaults, not an acceptance of a
specific model. If the training action order or measured limits differ, edit
**高级绑定**; do not use the defaults unmodified. The `cameras` and `state`
model fields in **高级绑定** must also match the training configuration; the
preset uses `observation.images.wrist` and `observation.state` only as
examples.

8D means 7 joints (radians) plus a gripper (millimeters). An arm without a
gripper cannot use the 8D binding; before clicking the preset, select
**末端有夹爪** and enter the payload, or the page asks you to complete the
gripper inputs.

#### Action timing

One inference call returns an action chunk. The Agent executes only the first
**执行步数** rows, one row every `1 / frame rate` seconds. The following must
hold:

```text
execution steps / frame rate < max action age
```

For example, `8 / 10 = 0.8 s < 3 s`. If the condition fails, the save is
rejected; lower the execution steps, raise the frame rate, or raise the max
action age after confirming safety. If the action chunk is shorter than the
execution steps, the model response is rejected; the Agent does not execute
only part of it.

Cloud models may take more than 10 seconds to cold-start. **请求超时** must
cover the cold start; the platform's `inference.prepare` performs a read-only
preflight request, which usually warms the model. After warming, a single
request usually takes less than one second. **动作最大时效** covers the total
time from observation to execution; do not raise it blindly to wait for a
cold start.

If the model service requires a Bearer Token, put the token in the service
process environment under the variable named by
`inference.auth_token_env` (default `ADB_MODEL_API_KEY`). Do not write the
token into YAML or paste it into the page or logs. For systemd setup, see the
[operations manual](operations.md).

Save and restart. The **推理** (Inference) badge changes as follows:

- No platform model service URL: **未配置** (Not configured).
- Configured but the arm is offline: **离线** (Offline).
- Arm connected, no inference session: **空闲** (Idle).
- Platform prepare succeeds: **已准备** (Prepared).
- Platform start succeeds: **运行中** (Running).
- Action rejected or inference error: **错误** (Error) or **已暂停**
  (Paused).

## 5. Verify

After configuration, check in the following order.

### 5.1 Local page

1. The title bar shows the correct `device name (device ID)`.
2. The **MQTT** badge is **已连接** (Connected).
3. The **机械臂** (Arm) badge shows a firmware mode, not **离线** (Offline) or
   **故障** (Fault); hover shows **已连接** (Connected). **位置 (q)** and
   **速度 (dq)** keep updating.
4. **错误** (Error) is **无** (None) or `—`; **零重力** is **未激活** (Not
   activated).
5. The camera slots show the **左腕相机**, **右腕相机**, or **头部相机**
   image.
6. The **推理** badge is **空闲** (Idle; **未配置** if inference is not
   configured); **远程运动** (Remote motion) shows **允许** (Allowed) or
   **未允许** (Not allowed).

### 5.2 Platform side

On the platform, check:

- `status.teleop`: `state` is `idle`, `online` is `true`. When the arm is not
  connected, `state` is `offline`.
- `status.inference`: `state` is `idle`, `online` is `true` (when inference
  is configured), `armStatus` is `true`, and `cameraStatus` is `true` when a
  camera image is available.
- Send `inference.prepare`: on success `state` becomes `prepared`, `ready` is
  `true`, and the arm remains read-only and must not move.
- After selecting **允许远程运动**, send `inference.start`: `state` becomes
  `running`. A `403` means the local switch is off; a `409` means prepare is
  incomplete or motion permission was revoked after a disconnect.
- After `inference.pause`, `state` is `paused`; after `inference.reset` or
  `inference.exit`, it returns to `idle`.

### 5.3 Safety checks

- The physical E-stop must be within reach. The page's **E-STOP** and the
  platform's `emergency_stop` are software stops, not a physical E-stop.
- Zero-gravity can be entered only in **空闲** (Idle) state; it is not allowed
  while inference is prepared, running, or paused. Entering zero-gravity
  releases torque, and the arm may fall under its own weight; support it and
  clear the workspace first.
- Keep personnel on site while remote inference runs. If an action is
  rejected, the Agent stops and holds the last target; it does not continue
  automatically.
- When a readable fault appears, rule out mechanical causes before using
  **清除故障** (Clear fault). An unactivated arm returns `ERR[0x10,0x08]` on
  enable; complete activation first. Retrying enable does not solve it.

## 6. Next steps

- Service, logs, backup, upgrade, uninstall, permissions, and network
  configuration: [operations manual](operations.md).
- MQTT, serial, camera, zero-gravity, inference, and local console failures:
  [troubleshooting](troubleshooting.md).
- Installer parameters and deployment layout:
  [deployment guide](../deploy/README.md).
