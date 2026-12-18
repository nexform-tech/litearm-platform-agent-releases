English | [简体中文](troubleshooting.zh-CN.md)

This guide is organized by field symptoms. First confirm the binding, app
status, and page badges with the [quick start](quick-start.md), then run the
targeted checks. Desktop app behavior and log paths are in
[operations](operations.md).

**Do not** paste MQTT passwords, Bearer Tokens, signed URLs, or console tokens
into tickets, screenshots, or chat. Logs are redacted; manually copied values
are not.

# Troubleshooting

## 1. MQTT not connected

Symptom: the **MQTT** badge shows **未连接** (Disconnected) or **未知** (Unknown).

1. Check the logs in the console's **日志** (Logs) drawer, or at
   `~/.local/state/litearm-agent/logs/agent.jsonl`:

   ```bash
   grep -i mqtt ~/.local/state/litearm-agent/logs/agent.jsonl | tail -n 100
   ```

2. Check **配置 → 平台 MQTT** host, port, username, and password. Plaintext is
   usually `1883`; TLS is `8883`.
3. With **启用 TLS**, confirm the **TLS CA 文件** is a readable PEM and the
   broker certificate matches the host.
4. Confirm the host can reach the broker:

   ```bash
   getent hosts <mqtt-broker>
   nc -vz <mqtt-broker> 1883
   ```

5. Check **设备 ID** and **MQTT 客户端 ID**; the client ID must match the
   platform. The platform allows one session per client ID; stop old clients.

Restart after changes by clicking **立即重启** (Restart now) in the
Configuration view, or close the window and start **LiteArm Agent** again.

If MQTT is connected but the platform shows the device offline,
`status.teleop.online` depends on the arm link; see section 3.

## 2. stdio selected

Symptom: the **MQTT** badge shows **未启用** (Disabled) and the platform cannot
see the device.

**平台连接** is set to **本地测试（stdio）**. Change it to **MQTT（连接平台）**,
save, and restart. stdio is for local tests only and does not connect to the
broker.

## 3. Serial port missing or permission denied

Symptom: the **机械臂** (Arm) badge shows **离线** (Offline); the log shows
`failed to open LiteArm ...`, `Permission denied`, or `no state frame arrived`.

1. Check devices and group:

   ```bash
   ls -l /dev/ttyACM* /dev/serial/by-id/ 2>/dev/null
   id
   sudo dmesg | tail -40
   ```

2. Confirm the USB cable, power, and a stable `/dev/serial/by-id/...` path;
   refresh the port list in **配置 → 机械臂**.
3. Add your desktop user to `dialout` and `video`, then log out and back in so
   the desktop session picks up the new groups:

   ```bash
   sudo usermod -aG dialout,video "$USER"
   ```

4. Stop any other process holding the port: an old client, LiteArm Studio, or
   a second Agent. Close the desktop app before opening another client or
   tool.

**Do not** use `chmod 777`; fix groups or udev rules.

## 4. Camera missing or no preview

Symptom: **未选择相机** (No camera selected) or **相机未连接** (Camera not
connected); `cameraStatus` is `false`; `video_streams` returns `null`.

1. Check devices:

   ```bash
   ls -l /dev/video* /dev/v4l/by-id/ 2>/dev/null
   v4l2-ctl --list-devices
   v4l2-ctl --list-formats-ext -d /dev/video0
   ```

2. Select each camera once in **配置 → 相机与预览**; **auto** can be used for
   one slot.
3. Add your desktop user to `video`, then log out and back in.
4. Stop other processes using the camera. If the log shows
   `opened but returned no frame`, try another USB port or a lower
   resolution/format.
5. If there is an image but the platform does not show it, check **预览主机**,
   **预览端口**, **预览 URL**, **允许的来源**, firewall, and HTTPS/mixed
   content. Automatic preview tries ports 8765 through 8769 when the port is
   in use; setting `preview_port` or `preview_url` disables this fallback. Do
   not open `8770`.

## 5. Zero-gravity and faults

Symptom: **进入零重力** (Enter zero-gravity) is grayed out; clicking returns
`409`; **错误** (Error) shows a fault; enable fails.

- Zero-gravity is allowed only in **空闲** (Idle). Have the platform run
  `inference.exit` first.
- The arm is disconnected or has a fault: handle controller, joint drive, or
  joint/axis faults first.
- Support the arm and clear the workspace before entering zero-gravity. It
  releases torque; the system has no physical E-stop. Follow the site's
  power-disconnect procedure.
- Do not kill the process or unplug the arm during zero-gravity; close the
  desktop window and confirm exit to stop the Agent.
- Rule out mechanical causes before **清除故障** (Clear fault).
- `ERR[0x10,0x08]` on enable means the arm is not activated; complete vendor
  activation first.

## 6. Inference problems

Symptom: **推理** (Inference) is **未配置** (Not configured) or **离线**
(Offline); `inference.prepare` returns `400`/`502`; running changes to
**已暂停** (Paused) or **错误** (Error).

| Symptom | Cause and action |
| --- | --- |
| **未配置** | `inference.serve_url` is empty; fill it, save, restart. Commands return `501`. |
| **离线** | Configured but the arm is offline; fix the arm link. `online` only means configured; `state` and `armStatus` show availability. |
| `400 deployment URL does not match` | The platform URL differs from `inference.serve_url`; scheme, host, path, and port must match. |
| `502 model service preparation failed` | Check network, model service health, Bearer Token, and input binding; see `lastError` (it includes the model service error detail, such as a missing observation key; credentials and signed URL queries are redacted). |
| Model service reports a missing `observation.images.<camera>` key | A training camera is not sent by `inference.cameras`. Bind every training camera under the same key, for example `observation.images.front: front` and `observation.images.wrist: wrist`, or click **填充 LiteArm 绑定** to regenerate the mapping from the configured cameras. The console warns when a configured camera is unbound. `lastError` repeats the missing key from the service error response (credentials and signed URL queries are redacted). |
| Request timeout | `request_timeout_s` is too small for cold start. `prepare` performs a read-only preflight that usually warms the model. |
| Stale action / `Observation expired` | Time from observation to execution exceeded `max_action_age_s`. Keep `execution steps / frame rate < max action age`; lower steps or raise frame rate before raising the age. |
| Paused/error | Rule out the cause, run `inference.exit`, then `inference.prepare`, then `inference.start`. MQTT reconnect does not restore motion. |

If the model service requires a Bearer Token, confirm the variable named by
`inference.auth_token_env` is present in the desktop app's process environment,
then quit and start the app again.

## 7. 8D gripper mapping errors

8D actions are 7 joints (radians) plus `gripper.pos` (millimeters). Common
errors:

- `The model returned N action columns, but the device binding has M.` —
  `action_keys` width mismatch; check the training dimension and **高级绑定**
  (Advanced binding).
- `Inference action exceeded the configured limits` — value outside
  `action_limits`, or wrong order/unit; do not relax limits.
- `action is missing gripper.pos ...` — 8D declared but no gripper column.
- The 8D preset asks for gripper inputs — select **末端有夹爪** and enter
  payload and center of mass.

Checklist: gripper fitted and payload/center entered; `action_keys` 7 joints
plus `gripper.pos`; `action_limits` has a `[low, high]` pair per key;
camera/state field names match training; use a 7-joint binding without a
gripper.

## 8. Platform cannot see the device

1. Compare the title bar `device name (device ID)` with the platform record.
2. Check the **MQTT** badge; if disconnected, see section 1.
3. Check the **机械臂** badge; `status.teleop.online` depends on the arm link.
4. Check `mqtt.client_id` and for client-ID conflicts.
5. Confirm **平台连接** is **MQTT（连接平台）**, the device ID is registered,
   the MQTT account can subscribe/publish, and the network/firewall/TLS CA are
   correct.

After changing the device ID or client ID, restart and update the platform
record.

## 9. Local console will not open

1. The desktop window hosts the console, which listens on loopback only. To
   use the console in a browser, open `http://127.0.0.1:8770/` on the robot
   host. Opening the LAN address from another machine is not supported.

2. Check the console's **日志** (Logs) drawer or the log file:

   ```bash
   grep -i 'local UI' ~/.local/state/litearm-agent/logs/agent.jsonl | tail -n 100
   ```

3. Confirm the console port (`ui.port`, default `8770`) is free. Desktop mode
   always enables the loopback console, regardless of `ui.enabled`.
4. **未授权** (Unauthorized): the token changed after a restart; reopen the
   page. **本地 API 不可达** (Local API unreachable): check the app and log.
   `invalid Host header` means a reverse proxy or non-loopback hostname; use
   the loopback address.

**Do not** bind `ui.host` to `0.0.0.0` or use a reverse proxy.

## 10. Related documents

- First install: [quick start](quick-start.md).
- Desktop app layout, logs, backup, upgrade: [operations](operations.md).
