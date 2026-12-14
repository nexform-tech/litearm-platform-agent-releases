English | [简体中文](troubleshooting.zh-CN.md)

This guide is organized by the most common field symptoms. First confirm the
binding, service status, and page badges with the verification steps in the
[quick start](quick-start.md), then run the targeted checks. For service
commands, log paths, and permissions, see [operations](operations.md).

**Do not** paste MQTT passwords, Bearer Tokens, signed URLs, or local console
tokens into tickets, screenshots, or chat. Logs are redacted, but manually
copied configuration and environment variables are not.

The local console is in Chinese. UI labels are shown as they appear, with an
English gloss in parentheses on first use.

# Troubleshooting

## 1. MQTT not connected

Symptom: the **MQTT** badge shows **未连接** (Disconnected) or **未知**
(Unknown).

Check in this order:

1. Look for connection errors in the log:

   ```bash
   sudo journalctl -u litearm-agent -n 100 --no-pager | grep -i mqtt
   ```

2. Check **MQTT 主机** (MQTT host), **MQTT 端口** (MQTT port), **MQTT 用户名**
   (MQTT username), and **MQTT 密码** (MQTT password) in
   **配置 → 平台 MQTT** (Configuration → Platform MQTT). The plaintext port
   is usually `1883`; TLS is usually `8883`.
3. When **启用 TLS** (Enable TLS) is selected, confirm that the **TLS CA 文件**
   (TLS CA file) exists and is a readable PEM, and that the broker certificate
   name matches **MQTT 主机**.
4. Confirm that the robot host can reach the broker:

   ```bash
   getent hosts <mqtt-broker>
   nc -vz <mqtt-broker> 1883
   ```

5. Check **设备 ID** (Device ID) and **MQTT 客户端 ID** (MQTT client ID). If
   the client ID is empty, it is generated as `GID_robot@@@<device ID>`; the
   client ID recorded on the platform must match exactly.
6. The platform allows one session per client ID. Stop any old client that is
   still online (an older `adb-robot-client`, LiteArm Studio, or another
   Agent), then restart the service.
7. Restart after changing the configuration:

   ```bash
   sudo systemctl restart litearm-agent
   ```

**MQTT connected but the platform still shows the device offline**:
`status.teleop.online` depends on the arm link, not the broker. Check the
**机械臂** (Arm) badge first; when the serial port is not connected, the
platform receives `state: "offline"`. This is not an MQTT fault; see section 3.

## 2. Wrong transport: stdio vs MQTT

Symptom: the **MQTT** badge shows **未启用** (Disabled), and the platform
cannot see the device at all.

Cause: **平台连接** (Platform connection) is set to **本地测试（stdio）**
(Local test, stdio). stdio exchanges JSON over standard input and output on
the local machine only and does not connect to the broker.

Fix:

1. Open **配置 → 平台 MQTT** (Configuration → Platform MQTT).
2. Change **平台连接** to **MQTT（连接平台）** (MQTT, connect to the
   platform).
3. Save and run `sudo systemctl restart litearm-agent`.
4. Confirm that the **MQTT** badge shows **已连接** (Connected).

Use stdio only for offline tests or temporary local integration, and **do
not** leave it in the production configuration.

## 3. Serial port missing or permission denied

Symptom: the **机械臂** (Arm) badge shows **离线** (Offline); the log shows
`failed to open LiteArm ...`, `Permission denied`, or `no state frame
arrived`.

Check:

```bash
ls -l /dev/ttyACM* /dev/serial/by-id/ 2>/dev/null
id litearm
sudo dmesg | tail -40
```

Resolution:

1. Confirm that the USB cable is connected and the arm is powered. The device
   node may change after replugging; prefer a stable `/dev/serial/by-id/...`
   path in **串口端口** (Serial port).
2. In **配置 → 机械臂** (Configuration → Arm), click **刷新** (Refresh) and
   select the LiteArm device (`1d50:606f`), or keep **自动发现**
   (Auto-discover).
3. Confirm that the service account is in the `dialout` group:

   ```bash
   sudo usermod -aG dialout,video litearm
   sudo systemctl restart litearm-agent
   ```

4. Confirm that no other process holds the serial port. An older client,
   LiteArm Studio, `status`, `doctor`, or a second Agent may hold it. Stop the
   service before running one-shot commands:

   ```bash
   sudo systemctl stop litearm-agent
   sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
     doctor --config /etc/litearm-agent/config.yaml
   sudo systemctl start litearm-agent
   ```

5. If you replaced the arm or firmware, confirm that the joint count is still
   7; `failed to open` may also indicate a firmware version or USB CDC
   configuration mismatch.

**Do not** use `chmod 777` to solve permission problems. Fix the group and
udev rules, or use the service account's supplementary groups.

## 4. Camera missing or no preview image

Symptom: the page shows **未选择相机** (No camera selected) or **相机未连接**
(Camera not connected); the platform's `cameraStatus` is `false`;
`status.video_streams` returns `null`.

Check the devices:

```bash
ls -l /dev/video* /dev/v4l/by-id/ 2>/dev/null
v4l2-ctl --list-devices
v4l2-ctl --list-formats-ext -d /dev/video0
```

Resolution:

1. In **配置 → 相机与预览** (Configuration → Cameras and preview), click
   **刷新** (Refresh) next to the **相机** heading, then select the actual
   camera in the **左腕** (Left wrist), **右腕** (Right wrist), or **头部**
   (Head) row; leave unused slots at **不使用相机** (No camera).
2. Each camera can be selected only once; **auto** can be used for only one
   slot. Three cameras must use different devices.
3. Confirm that `litearm` is in the `video` group:

   ```bash
   sudo usermod -aG video litearm
   sudo systemctl restart litearm-agent
   ```

4. If the camera is held by a browser, `cheese`, an OpenCV test program, or
   another service, the Agent cannot open it. Stop the process holding it and
   restart the service.
5. If the camera provides the required resolution only in MJPG, keep
   `vision.fourcc: MJPG`; if the camera does not support MJPG, change it to
   `YUYV` or clear it, and lower **宽度** (Width), **高度** (Height), and
   **相机帧率** (Camera frame rate).
6. When the log shows `opened but returned no frame`, the cause is usually the
   pixel format, bandwidth, or cable; try another USB port or a lower
   resolution.
7. If there is an image but the platform does not show it, check **预览主机**
   (Preview host), **预览端口** (Preview port), **预览 URL** (Preview URL),
   and **允许的来源** (Allowed origins). The platform browser must be able to
   reach the preview address directly; if the platform page is HTTPS, preview
   must also be HTTPS.
8. Check whether the firewall allows the preview port, and only for the
   platform subnet:

   ```bash
   sudo ufw status
   ```

**Do not** open the local console port `8770` to the network for preview.

## 5. Zero-gravity and faults

Symptom: **进入零重力** (Enter zero-gravity) is grayed out; clicking it
returns `409`; the page **错误** (Error) field shows a readable fault; enable
fails.

Common causes:

- The arm is not connected or has a fault: first handle controller faults,
  joint drive faults, or joint/axis faults shown in **错误**.
- Inference is preparing, running, or paused: zero-gravity can be entered only
  in **空闲** (Idle) state. Have the platform run `inference.exit` and confirm
  that the **推理** (Inference) badge shows **空闲**.
- Zero-gravity is already active: the button changes to **退出零重力** (Exit
  zero-gravity).

Before operating zero-gravity, support the arm and clear the workspace.
Entering zero-gravity releases torque, and the arm may fall under its own
weight; keep the physical E-stop within reach. **Do not** run `kill -9` or
forcibly disconnect the service during zero-gravity; interrupting the
keep-alive thread can drop the arm. To stop, use:

```bash
sudo systemctl stop litearm-agent
```

The page **错误** field shows controller fault details, the specific joint
drive fault, or joint/axis fault information. After ruling out mechanical causes,
click **清除故障** (Clear fault) in **空闲** (Idle) state; clearing is not
allowed during zero-gravity or inference. If the same fault recurs after
clearing, do not continue enabling or starting inference; check the mechanical
load, cables, and joint state first.

An enable that returns `ERR[0x10,0x08]` means the arm is not activated. This
error cannot be resolved by retrying or clearing the fault; complete vendor
activation first, then enable again.

## 6. Inference offline, timeout, stale actions, or cold start

Symptom: the **推理** (Inference) badge shows **未配置** (Not configured) or
**离线** (Offline); the platform's `inference.prepare` returns `400`/`502`;
the state changes to **已暂停** (Paused) or **错误** (Error) while running.

### 6.1 Not configured or offline

- **未配置** (Not configured): `inference.serve_url` is empty. Enter the
  **平台模型服务地址** (Platform model service URL), save, and restart.
  Platform inference commands return `501` when it is not configured.
- **离线** (Offline): configured, but the arm is not connected or the
  inference state is unavailable. Fix the **机械臂** (Arm) link first;
  `status.inference.online` only means inference is configured, while `state`
  and `armStatus` reflect actual availability.
- `inference.prepare` returns `400 deployment URL does not match
  inference.serve_url`: the URL sent by the platform does not match the local
  configuration. The platform URL may include `/act_multi_steps` or a trailing
  slash; the Agent normalizes it. The scheme, host, path, port, and protocol
  must match. Do not include query strings or credentials in the URL.

### 6.2 Request timeout and cold start

- If `request_timeout_s` is too small, a cloud model cold start times out.
  **请求超时（秒）** (Request timeout (s)) defaults to `5`; the 8D preset sets
  `10`. A cold start may take more than 10 seconds.
- `inference.prepare` performs a read-only preflight request, which usually
  warms the model. After warming, a single request usually takes less than one
  second. Run prepare before start.
- If prepare returns `502 model service preparation failed`, check the
  network, model service health, Bearer Token, and model input binding. The
  log and the **推理** panel's `lastError` give the reason.
- When the model service requires authentication, confirm that
  `ADB_MODEL_API_KEY` (or the variable named by
  `inference.auth_token_env`) is loaded from the systemd environment file.
  After changing the token, run `daemon-reload` and restart the service.

### 6.3 Stale actions

The error is similar to `Observation expired before inference completed`, or
the platform reports an action-age error.

Cause: the time from observation to action execution exceeded **动作最大时效
（秒）** (Max action age (s)). A model request may be too slow, the network may
jitter, or the action chunk execution window may be too long.

Resolution:

1. Confirm that the configuration satisfies `execution steps / frame rate <
   max action age`. If not, the save is rejected; for example, `8 / 10 = 0.8 s
   < 3 s`.
2. Lower **执行步数** (Execution steps) or raise **帧率** (Frame rate) first
   to shorten one action chunk.
3. Raise **动作最大时效** only after confirming safety. Do not set it high
   to hide network problems; a delayed action may no longer fit the current
   scene.
4. If the model returns an action chunk shorter than **执行步数**, the error
   is `Inference chunk is shorter than the configured execution window`.
   Lower the execution steps, or make the model return enough rows.

### 6.4 Recovering after a pause

After an action is rejected, the model errors, or MQTT disconnects, the
session enters **已暂停** (Paused) or **错误** (Error) and does not recover
automatically. Do the following in order:

1. Rule out mechanical, network, model, or binding problems.
2. Have the platform run `inference.exit` to return to **空闲** (Idle).
3. Run `inference.prepare` again; confirm `state=prepared` and `ready=true`.
4. Confirm that **允许远程运动** (Allow remote motion) is still on, then run
   `inference.start`.

An MQTT disconnect revokes the remote motion permission; reconnecting to the
broker alone does not restore motion. You must exit, prepare, and start again.

## 7. 8D gripper mapping errors

8D actions are 7 joints plus 1 gripper: `joint1.pos` through `joint7.pos` are
radians, and `gripper.pos` is millimeters. When the model output's column
order, units, or count does not match, the following errors appear:

- `The model returned N action columns, but the device binding has M.`: the
  model output width does not match `action_keys`. Confirm whether training
  used 7 or 8 dimensions and check `action_keys` in **高级绑定** (Advanced
  binding).
- `Inference action exceeded the configured limits`: the model value exceeds
  `action_limits`, or the order or unit is wrong (for example, millimeters
  treated as meters). Do not relax the limits to hide a mapping error.
- `action is missing gripper.pos required by inference.action_keys`: the
  configuration declares 8D, but the action has no gripper column.
- Clicking **填充 LiteArm 8D 绑定** (Fill LiteArm 8D binding) asks for the
  gripper first: in **机械臂** (Arm), select **末端有夹爪** (Gripper fitted)
  and enter **负载质量（kg）** (Payload mass (kg)) and **质心（米）** (Center
  of mass (m)).

Checklist:

1. **末端有夹爪** is selected, and the payload and center of mass are measured
   values.
2. **高级绑定** `action_keys` is 7 joints followed by `gripper.pos`;
   `action_limits` provides a `[low, high]` pair for each key.
3. The `cameras` and `state` model field names match the training
   configuration; the preset `observation.images.wrist` and
   `observation.state` are examples only.
4. The gripper limit defaults to `[0, 120]` mm; change it if the actual travel
   differs.
5. Do not use the 8D binding on an arm without a gripper; use a 7-joint
   binding.

After changing the binding, save and restart, then run prepare again. The
prepare preflight validates the action width and limits; do not skip it.

## 8. Platform cannot see the device

Symptom: the Agent runs locally, but the platform device list does not show
it online or keeps showing it offline.

Check in order:

1. Does the local title bar show the expected `device name (device ID)`?
   Compare `device_name` and `mqtt.robot_id` with the platform device record
   exactly.
2. Is the **MQTT** badge **已连接** (Connected)? If not, see section 1.
3. Is the **机械臂** (Arm) badge offline? `status.teleop.online` depends on the
   arm link; a serial failure makes the platform show the device offline even
   when MQTT is healthy.
4. Does `mqtt.client_id` match the platform? The default is
   `GID_robot@@@<device ID>`. A client ID conflict displaces the old session.
5. Is **平台连接** (Platform connection) set to **MQTT（连接平台）** (MQTT,
   connect to the platform)? The platform never sees a device in stdio mode.
6. Is the device ID registered on the platform, and does the MQTT account have
   permission to subscribe to `robot/<device ID>/req` and publish to
   `robot/<device ID>/res`?
7. Does the network and firewall between the robot host and the broker allow
   the connection? Is the TLS CA correct?
8. Do the `deviceName` and `robotId` extension fields in the platform status
   response match the device record? Stop the service first, then check the
   local binding with `sudo -u litearm
   /opt/litearm-agent/venv/bin/litearm-agent status --json --config
   /etc/litearm-agent/config.yaml`.

After changing the device ID or client ID, restart the Agent and update the
platform record. Changing only the local name does not change the MQTT topics.

## 9. Local console will not open

Symptom: the browser cannot reach `http://127.0.0.1:8770/`, or the page shows
**未授权** (Unauthorized) or **本地 API 不可达** (Local API unreachable).

Check:

1. The local console listens only on loopback. A headless host requires an SSH
   tunnel:

   ```bash
   ssh -L 8770:127.0.0.1:8770 <user>@<robot-host>
   ```

   Then open `http://127.0.0.1:8770/` on the operator computer. Opening the
   robot host's LAN address directly does not work; this is intentional.

2. Check the local UI address and startup errors in the service log:

   ```bash
   sudo journalctl -u litearm-agent -n 100 --no-pager | grep -i 'local UI'
   ```

3. Confirm that `[ui].enabled` is `true`, `[ui].host` is `127.0.0.1`, `::1`,
   or `localhost`, and the port is not held by another process. A port
   conflict only logs a warning; it does not stop platform control.
4. **未授权** (Unauthorized): the access token changes after an Agent restart.
   Close the old page and reopen it through the current service; do not copy
   an old token manually.
5. **本地 API 不可达** (Local API unreachable): confirm that the service is
   still running and the SSH tunnel is connected; check
   `systemctl status litearm-agent`.
6. If the page refuses access with `invalid Host header`, a reverse proxy or a
   non-loopback hostname is in use. The console does not support reverse
   proxies; use an SSH tunnel instead.

**Do not** change `ui.host` to `0.0.0.0` or put a public reverse proxy in
front. The console can operate the arm and must remain loopback-only.

## 10. Related documents

- First install and setup: [quick start](quick-start.md).
- Service, logs, backup, upgrade, and permissions: [operations](operations.md).
- Installer and deployment layout:
  [deployment guide](../deploy/README.md).
