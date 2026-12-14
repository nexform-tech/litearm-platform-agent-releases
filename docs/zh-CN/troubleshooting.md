# 故障排查

本文按现场最常见的故障现象组织。先按 [快速开始](quick-start.md) 的验证步骤确认绑定、服务状态和页面徽标，再做针对性检查。服务命令、日志路径和权限见 [运维手册](operations.md)。

**不要**在工单、截图或聊天中粘贴 MQTT 密码、Bearer Token、签名 URL 或本地控制台令牌。日志已经脱敏，但手工复制的配置和环境变量不会。

## 1. MQTT 未连接

现象：顶部 **MQTT** 徽标显示 **未连接** 或 **未知**。

检查顺序：

1. 看日志中的连接错误：

   ```bash
   sudo journalctl -u litearm-agent -n 100 --no-pager | grep -i mqtt
   ```

2. 核对 **配置 → 平台 MQTT** 的 **MQTT 主机**、**MQTT 端口**、**MQTT 用户名**、**MQTT 密码**。明文端口通常是 `1883`，TLS 通常是 `8883`。
3. 勾选 **启用 TLS** 时，确认 **TLS CA 文件** 存在且是可读的 PEM；Broker 证书的域名要与 **MQTT 主机** 匹配。
4. 确认机器人主机能访问 Broker：

   ```bash
   getent hosts <mqtt-broker>
   nc -vz <mqtt-broker> 1883
   ```

5. 核对 **设备 ID** 和 **MQTT 客户端 ID**。客户端 ID 留空时自动生成 `GID_robot@@@<设备ID>`；平台记录的客户端 ID 必须与之完全一致。
6. 平台只允许同一客户端 ID 一个会话。停止仍在线的旧客户端（旧版 `adb-robot-client`、LiteArm Studio 或另一台 Agent），再重启服务。
7. 修改配置后必须重启：

   ```bash
   sudo systemctl restart litearm-agent
   ```

**MQTT 已连接但平台仍显示设备离线**：`status.teleop.online` 取决于机械臂链路，不是 Broker。先看 **机械臂** 徽标；串口未连接时，平台会收到 `state: "offline"`。这不是 MQTT 故障，按第 3 节处理。

## 2. stdio 与 MQTT 选错

现象：**MQTT** 徽标显示 **未启用**，平台完全看不到设备。

原因：**平台连接** 被设为 **本地测试（stdio）**。stdio 只在本机通过标准输入输出收发 JSON，不连接 Broker。

修复：

1. 打开 **配置 → 平台 MQTT**。
2. 把 **平台连接** 改为 **MQTT（连接平台）**。
3. 保存，执行 `sudo systemctl restart litearm-agent`。
4. 确认 **MQTT** 徽标变为 **已连接**。

stdio 只用于 `scripts/demo_fake.py`、离线测试或临时联调。**不要**把它留在生产配置中。

## 3. 串口找不到或没有权限

现象：**机械臂** 徽标显示 **离线**；日志出现 `failed to open LiteArm ...`、`Permission denied` 或 `no state frame arrived`。

检查：

```bash
ls -l /dev/ttyACM* /dev/serial/by-id/ 2>/dev/null
id litearm
sudo dmesg | tail -40
```

处理：

1. 确认 USB 线插好、机械臂已上电。重新插拔后设备节点可能变化，优先在 **串口端口** 中选择稳定的 `/dev/serial/by-id/...` 路径。
2. 在 **配置 → 机械臂** 点击 **刷新**，选择 LiteArm 设备（`1d50:606f`）或保留 **自动发现**。
3. 确认服务账号在 `dialout` 组：

   ```bash
   sudo usermod -aG dialout,video litearm
   sudo systemctl restart litearm-agent
   ```

4. 确认没有其他进程占用串口。旧客户端、LiteArm Studio、`status`、`doctor` 或第二个 Agent 都可能持有端口。运行一次性命令前先停止服务：

   ```bash
   sudo systemctl stop litearm-agent
   sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
     doctor --config /etc/litearm-agent/config.yaml
   sudo systemctl start litearm-agent
   ```

5. 如果换了机械臂或固件，确认关节数仍为 7；`failed to open` 也可能是固件版本或 USB CDC 配置不匹配。

**不要**用 `chmod 777` 解决权限问题。修正属组和 udev，或使用服务账号的补充组。

## 4. 相机找不到或预览没有画面

现象：页面显示 **未选择相机** 或 **相机未连接**；平台 `cameraStatus` 为 `false`；`status.video_streams` 返回 `null`。

检查设备：

```bash
ls -l /dev/video* /dev/v4l/by-id/ 2>/dev/null
v4l2-ctl --list-devices
v4l2-ctl --list-formats-ext -d /dev/video0
```

处理：

1. 在 **配置 → 相机与预览** 点击 **相机** 标题旁的 **刷新**，然后在 **左腕**、**右腕** 或 **头部** 行选择实际相机；不需要的槽位保持 **不使用相机**。
2. 同一台相机只能选一次；**auto** 只能用于一个槽位。三路相机必须使用不同的设备。
3. 确认 `litearm` 在 `video` 组：

   ```bash
   sudo usermod -aG video litearm
   sudo systemctl restart litearm-agent
   ```

4. 相机被浏览器、`cheese`、OpenCV 测试程序或其他服务占用时，Agent 打不开设备。停掉占用进程后重启服务。
5. 相机只在 MJPG 下提供所需分辨率时，保持 `vision.fourcc: MJPG`；如果相机不支持 MJPG，改成 `YUYV` 或留空，并降低 **宽度**、**高度**、**相机帧率**。
6. 日志出现 `opened but returned no frame` 时，通常是像素格式、带宽或线缆问题；换 USB 端口、降低分辨率后重试。
7. 有画面但平台不显示：检查 **预览主机**、**预览端口**、**预览 URL** 和 **允许的来源**。平台浏览器必须能直接访问预览地址；平台页面是 HTTPS 时预览也必须是 HTTPS。
8. 检查防火墙是否放行预览端口，且只对平台网段放行：

   ```bash
   sudo ufw status
   ```

**不要**为了预览把本地控制台 `8770` 端口开放到网络。

## 5. 零重力与故障

现象：**进入零重力** 按钮灰色；点击后返回 `409`；页面 **错误** 出现可读故障；使能失败。

常见原因：

- 机械臂未连接或存在故障：先处理 **错误** 中的控制器故障、关节驱动故障或断轴提示。
- 正在准备、运行或暂停推理：零重力只允许在 **空闲** 状态进入。先由平台执行 `inference.exit`，确认 **推理** 徽标为 **空闲**。
- 已经处于零重力：按钮会变为 **退出零重力**。

操作零重力前，先扶稳机械臂并清空工作区。进入零重力会释放力矩，机械臂可能在自重下下坠；物理急停必须随手可及。**不要**在零重力期间执行 `kill -9`，也不要强制断开服务；保活线程中断会让机械臂失去托举。需要停止时使用：

```bash
sudo systemctl stop litearm-agent
```

页面 **错误** 字段会显示控制器故障详情、具体关节的驱动故障或断轴信息。排除机械原因后，在 **空闲** 状态点击 **清除故障**；零重力或推理活动期间不允许清除。清除后仍反复出现同一故障时，不要继续使能或启动推理，先检查机械负载、线缆和关节状态。

使能返回 `ERR[0x10,0x08]` 表示机械臂未激活。这个错误不能通过重试或清除故障解决；需要先完成厂商激活，再重新使能。2026-12-10 的零重力故障就是未激活机械臂导致的 `ERR[10,8]`，不是零重力代码问题。

## 6. 推理离线、超时、动作过期或冷启动

现象：**推理** 徽标显示 **未配置** 或 **离线**；平台 `inference.prepare` 返回 `400`/`502`；运行中变为 **已暂停** 或 **错误**。

### 6.1 未配置或离线

- **未配置**：`inference.serve_url` 为空。填写 **平台模型服务地址**，保存并重启。平台推理命令在未配置时返回 `501`。
- **离线**：已配置，但机械臂未连接或推理状态不可用。先修好 **机械臂** 链路；`status.inference.online` 只表示推理已配置，`state` 和 `armStatus` 才反映实际可用性。
- `inference.prepare` 返回 `400 deployment URL does not match inference.serve_url`：平台传入的 URL 与本地配置不一致。平台 URL 可以带 `/act_multi_steps` 或尾部斜杠，Agent 会归一化；域名、路径、协议或端口必须一致。不要在 URL 中带查询串或凭据。

### 6.2 请求超时与冷启动

- `request_timeout_s` 太小时，云端模型冷启动会超时。**请求超时（秒）** 默认 `5`，8D 预设填 `10`；冷启动可能超过 10 秒。
- `inference.prepare` 会做一次只读预检请求，通常会预热模型。预热后单次请求通常不到 1 秒。先执行 prepare，再 start。
- 如果 prepare 返回 `502 model service preparation failed`，检查网络、模型服务健康状态、Bearer Token 和模型输入绑定。日志和 **推理** 面板的 `lastError` 会给出原因。
- 模型服务要求鉴权时，确认 systemd 环境文件中的 `ADB_MODEL_API_KEY`（或 `inference.auth_token_env` 指定的变量）已加载。令牌修改后需要 `daemon-reload` 和重启服务。

### 6.3 动作过期

报错类似 `Observation expired before inference completed`，或平台显示动作时效错误。

原因：从观测到动作执行的时间超过 **动作最大时效（秒）**。可能是一次模型请求太慢、网络抖动，或动作块执行窗口本身过长。

处理：

1. 确认配置满足 `执行步数 / 帧率 < 动作最大时效`。不满足时保存会被拒绝；例如 `8 / 10 = 0.8 秒 < 3 秒`。
2. 优先降低 **执行步数** 或提高 **帧率**，缩短一个动作块的执行时间。
3. 在确认安全的前提下，才调高 **动作最大时效**。不要为了掩盖网络问题把它设得很大；旧动作执行到机械臂上可能已经不符合当前场景。
4. 如果模型返回的动作块短于 **执行步数**，会报 `Inference chunk is shorter than the configured execution window`。降低执行步数，或让模型返回足够的行数。

### 6.4 暂停后如何恢复

动作被拒绝、模型出错或 MQTT 断线后，会话进入 **已暂停** 或 **错误**，不会自动恢复。按顺序处理：

1. 排除机械、网络、模型或绑定问题。
2. 由平台执行 `inference.exit`，回到 **空闲**。
3. 重新 `inference.prepare`；确认 `state=prepared`、`ready=true`。
4. 确认 **允许远程运动** 仍为开启，再 `inference.start`。

MQTT 断线会撤销远程运动许可；仅重新连接 Broker 不会恢复运动，必须重新 exit、prepare、start。

## 7. 8D 夹爪映射错误

8D 的动作是 7 个关节加 1 个夹爪：`joint1.pos` 到 `joint7.pos` 是弧度，`gripper.pos` 是毫米。模型输出的列顺序、单位或数量不一致时，会出现以下错误：

- `The model returned N action columns, but the device binding has M.`：模型输出宽度与 `action_keys` 不一致。确认训练时是 7 维还是 8 维，检查 **高级绑定** 的 `action_keys`。
- `Inference action exceeded the configured limits`：模型值超出 `action_limits`，也可能是顺序或单位错了（例如把毫米当成米）。不要放宽限位来掩盖映射错误。
- `action is missing gripper.pos required by inference.action_keys`：配置声明了 8D，但动作里没有夹爪列。
- 点击 **填充 LiteArm 8D 绑定** 提示先勾选夹爪：先在 **机械臂** 勾选 **末端有夹爪** 并填写 **负载质量（kg）** 和 **质心（米）**。

检查清单：

1. **末端有夹爪** 已勾选，负载和质心是实测值。
2. **高级绑定** 的 `action_keys` 顺序是 7 个关节后接 `gripper.pos`；`action_limits` 为每个 key 提供一对 `[low, high]`。
3. `cameras` 和 `state` 的模型字段名与训练配置一致；预设中的 `observation.images.wrist`、`observation.state` 只是示例。
4. 夹爪限位默认 `[0, 120]` 毫米；实际行程不同则修改。
5. 没有夹爪的机械臂不要使用 8D 绑定；使用 7 个关节的绑定。

修改绑定后保存并重启，再重新执行 prepare。prepare 的预检会验证动作宽度和限位，不要跳过。

## 8. 平台看不到设备

现象：Agent 本地运行正常，但平台设备列表没有上线或一直离线。

按顺序检查：

1. 本地标题栏是否显示预期的 `设备名称 (设备 ID)`；与平台设备记录逐字核对 `device_name` 和 `mqtt.robot_id`。
2. **MQTT** 徽标是否为 **已连接**；若否，按第 1 节处理。
3. **机械臂** 徽标是否离线。`status.teleop.online` 依赖机械臂连接；串口失败时平台会显示设备离线，即使 MQTT 正常。
4. `mqtt.client_id` 是否与平台一致；默认 `GID_robot@@@<设备ID>`。客户端 ID 冲突会把旧会话踢下线。
5. **平台连接** 是否为 **MQTT（连接平台）**；stdio 模式平台永远看不到。
6. 平台是否已注册该设备 ID，且 MQTT 账号有权限订阅 `robot/<设备ID>/req`、发布 `robot/<设备ID>/res`。
7. 机器人主机到 Broker 的网络和防火墙是否放行；TLS CA 是否正确。
8. 平台状态响应中的 `deviceName`、`robotId` 扩展字段是否与设备记录一致；先停止服务，再用 `sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent status --json --config /etc/litearm-agent/config.yaml` 检查本地绑定。

修改设备 ID 或客户端 ID 后必须重启 Agent，并同步平台记录。只改本地名称不会改变 MQTT 主题。

## 9. 本地控制台打不开

现象：浏览器无法访问 `http://127.0.0.1:8770/`，或页面显示 **未授权**、**本地 API 不可达**。

检查：

1. 本地控制台只监听回环地址。无桌面主机必须建立 SSH 隧道：

   ```bash
   ssh -L 8770:127.0.0.1:8770 <user>@<robot-host>
   ```

   然后在操作员电脑打开 `http://127.0.0.1:8770/`。直接访问机器人主机的局域网地址不会成功，这是设计行为。

2. 查看服务日志中的本地 UI 地址和启动错误：

   ```bash
   sudo journalctl -u litearm-agent -n 100 --no-pager | grep -i 'local UI'
   ```

3. 确认 `[ui].enabled` 为 `true`，`[ui].host` 是 `127.0.0.1`、`::1` 或 `localhost`，端口未被其他进程占用。端口冲突只会在日志中警告，不会阻止平台控制。
4. **未授权**：Agent 重启后访问令牌会变化。关闭旧页面，重新通过当前服务打开；不要手工复制旧令牌。
5. **本地 API 不可达**：确认服务仍在运行，SSH 隧道没有断开；检查 `systemctl status litearm-agent`。
6. 页面拒绝访问并提示 `invalid Host header`：使用了反向代理或非回环主机名。控制台不支持反向代理，改用 SSH 隧道。

**不要**把 `ui.host` 改成 `0.0.0.0`，也不要在前面加公网反向代理。控制台可以操作机械臂，必须保持回环访问。

## 10. 相关文档

- 首次安装和设置：[快速开始](quick-start.md)。
- 服务、日志、备份、升级和权限：[运维手册](operations.md)。
- 安装脚本和部署布局：[部署说明](../../deploy/README.md)。
