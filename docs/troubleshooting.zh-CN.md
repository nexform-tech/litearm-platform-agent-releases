[English](troubleshooting.md) | 简体中文

本文按现场故障现象组织。先按[快速开始](quick-start.zh-CN.md)确认绑定、应用
状态和页面徽标，再做针对性检查。桌面应用行为和日志路径见
[运维手册](operations.zh-CN.md)。

**不要**在工单、截图或聊天中粘贴 MQTT 密码、Bearer Token、签名 URL 或控制台
令牌。日志已经脱敏，但手工复制的值不会。

# 故障排查

## 1. MQTT 未连接

现象：**MQTT** 徽标显示 **未连接** 或 **未知**。

1. 查看控制台的 **日志** 抽屉，或查看
   `~/.local/state/litearm-agent/logs/agent.jsonl`：

   ```bash
   grep -i mqtt ~/.local/state/litearm-agent/logs/agent.jsonl | tail -n 100
   ```

2. 核对 **配置 → 平台 MQTT** 的主机、端口、用户名和密码。明文通常为
   `1883`，TLS 为 `8883`。
3. 勾选 **启用 TLS** 时，确认 **TLS CA 文件** 是可读的 PEM，且 Broker
   证书与主机匹配。
4. 确认主机能访问 Broker：

   ```bash
   getent hosts <mqtt-broker>
   nc -vz <mqtt-broker> 1883
   ```

5. 核对 **设备 ID** 和 **MQTT 客户端 ID**；客户端 ID 必须与平台一致。平台
   只允许同一客户端 ID 一个会话，先停止旧客户端。

修改后点击配置页底部的 **立即重启**，或关闭窗口后重新启动 **LiteArm
Agent**。

MQTT 已连接但平台显示离线时，`status.teleop.online` 取决于机械臂链路，见
第 3 节。

## 2. 选错 stdio

现象：**MQTT** 徽标显示 **未启用**，平台看不到设备。

**平台连接** 被设为 **本地测试（stdio）**。改为 **MQTT（连接平台）**，保存
并重启。stdio 只用于本机测试，不连接 Broker。

## 3. 串口找不到或没有权限

现象：**机械臂** 徽标显示 **离线**；日志出现 `failed to open LiteArm ...`、
`Permission denied` 或 `no state frame arrived`。

1. 检查设备和组：

   ```bash
   ls -l /dev/ttyACM* /dev/serial/by-id/ 2>/dev/null
   id
   sudo dmesg | tail -40
   ```

2. 确认 USB 线、供电和稳定的 `/dev/serial/by-id/...` 路径；在
   **配置 → 机械臂** 刷新端口列表。
3. 把桌面用户加入 `dialout` 和 `video`，然后注销并重新登录，让桌面会话
   获得新组权限：

   ```bash
   sudo usermod -aG dialout,video "$USER"
   ```

4. 停止占用串口的其他进程：旧客户端、LiteArm Studio 或第二个 Agent。
   打开其他客户端或工具前先关闭桌面应用。

**不要**使用 `chmod 777`；修正组或 udev 规则。

## 4. 相机找不到或没有预览

现象：**未选择相机** 或 **相机未连接**；`cameraStatus` 为 `false`；
`video_streams` 返回 `null`。

1. 检查设备：

   ```bash
   ls -l /dev/video* /dev/v4l/by-id/ 2>/dev/null
   v4l2-ctl --list-devices
   v4l2-ctl --list-formats-ext -d /dev/video0
   ```

2. 在 **配置 → 相机与预览** 为每个槽位选择一次相机；**auto** 只能用于
   一个槽位。
3. 把桌面用户加入 `video`，然后注销并重新登录。
4. 停止占用相机的其他进程。日志出现 `opened but returned no frame` 时，
   换 USB 端口或降低分辨率/格式。
5. 有画面但平台不显示时，检查 **预览主机**、**预览端口**、**预览 URL**、
   **允许的来源**、防火墙和 HTTPS/混合内容。端口被占用时，自动预览会依次
   尝试 8765 到 8769；设置 `preview_port` 或 `preview_url` 会关闭这一回退。
   不要开放 `8770`。

## 5. 零重力与故障

现象：**进入零重力** 按钮灰色；点击返回 `409`；**错误** 显示故障；使能
失败。

- 零重力只允许在 **空闲** 状态进入。先由平台执行 `inference.exit`。
- 机械臂未连接或存在故障：先处理控制器、关节驱动或断轴故障。
- 进入零重力前扶稳机械臂并清空工作区。进入零重力会释放力矩；本系统没有
  物理急停。确认现场的断电流程。
- 零重力期间不要结束进程或断开机械臂；需要停止时关闭桌面窗口并确认退出。
- 排除机械原因后，再使用 **清除故障**。
- 使能返回 `ERR[0x10,0x08]` 表示机械臂未激活；先完成厂商激活。

## 6. 推理问题

现象：**推理** 徽标显示 **未配置** 或 **离线**；`inference.prepare` 返回
`400`/`502`；运行中变为 **已暂停** 或 **错误**。

| 现象 | 原因与处理 |
| --- | --- |
| **未配置** | `inference.serve_url` 为空；填写后保存并重启。命令返回 `501`。 |
| **离线** | 已配置但机械臂离线；先修好机械臂链路。`online` 只表示已配置；`state` 和 `armStatus` 反映可用性。 |
| `400 deployment URL does not match` | 平台 URL 与 `inference.serve_url` 不一致；scheme、主机、路径和端口必须一致。 |
| `502 model service preparation failed` | 检查网络、模型服务健康、Bearer Token 和输入绑定；查看 `lastError`（包含模型服务的错误详情，如缺失的观测键；凭据和带签名的 URL 查询参数会被脱敏）。 |
| 模型服务报缺少 `observation.images.<相机>` 键 | 模型训练时使用的相机未在 `inference.cameras` 中发送。按训练时的键绑定全部相机，例如 `observation.images.front: front` 与 `observation.images.wrist: wrist`；或点击 **填充 LiteArm 绑定** 按当前已配置相机重新生成。已配置相机未绑定时控制台会给出提示。`lastError` 会显示服务返回的缺失键信息（凭据和带签名的 URL 会被脱敏）。 |
| 请求超时 | `request_timeout_s` 不足以覆盖冷启动。`prepare` 会做只读预检，通常会预热模型。 |
| 动作过期 / `Observation expired` | 从观测到执行超过 `max_action_age_s`。保持 `执行步数 / 帧率 < 动作最大时效`；先降低执行步数或提高帧率，再考虑调大时效。 |
| 已暂停/错误 | 排除原因后执行 `inference.exit`，再 `inference.prepare`，再 `inference.start`。MQTT 重连不会恢复运动。 |

模型服务要求 Bearer Token 时，确认桌面应用进程环境中存在
`inference.auth_token_env` 指定的变量，然后退出并重新启动应用。

## 7. 8D 夹爪映射错误

8D 动作是 7 个关节（弧度）加 `gripper.pos`（毫米）。常见错误：

- `The model returned N action columns, but the device binding has M.`：
  `action_keys` 宽度不一致；检查训练维度和 **高级绑定**。
- `Inference action exceeded the configured limits`：超出
  `action_limits`，或顺序/单位错误；不要放宽限位。
- `action is missing gripper.pos ...`：声明了 8D，但动作没有夹爪列。
- 8D 预设提示先填夹爪：勾选 **末端有夹爪**，填写负载和质心。

检查清单：已装夹爪并填写负载/质心；`action_keys` 为 7 个关节加
`gripper.pos`；`action_limits` 为每个 key 提供 `[low, high]`；相机/state
字段与训练一致；未装夹爪时使用 7 关节绑定。

## 8. 平台看不到设备

1. 核对标题栏 `设备名称 (设备 ID)` 与平台记录。
2. 检查 **MQTT** 徽标；未连接时见第 1 节。
3. 检查 **机械臂** 徽标；`status.teleop.online` 取决于机械臂链路。
4. 检查 `mqtt.client_id` 和客户端 ID 冲突。
5. 确认 **平台连接** 为 **MQTT（连接平台）**、设备 ID 已注册、MQTT 账号
   有订阅/发布权限，以及网络/防火墙/TLS CA 正确。

修改设备 ID 或客户端 ID 后，重启并同步平台记录。

## 9. 本地控制台打不开

1. 桌面窗口内嵌控制台，控制台只监听回环地址。需要用浏览器访问时，在机器人
   主机上打开 `http://127.0.0.1:8770/`。不支持从其他机器直接访问局域网
   地址。

2. 查看控制台的 **日志** 抽屉或日志文件：

   ```bash
   grep -i 'local UI' ~/.local/state/litearm-agent/logs/agent.jsonl | tail -n 100
   ```

3. 确认控制台端口（`ui.port`，默认 `8770`）未被占用。无论 `ui.enabled`
   如何设置，桌面模式都会启用回环控制台。
4. **未授权**：重启后令牌变化，重新打开页面。**本地 API 不可达**：检查
   应用和日志。`invalid Host header` 表示使用了反向代理或非回环主机名；
   改用回环地址。

**不要**把 `ui.host` 绑定到 `0.0.0.0`，也不要使用反向代理。

## 10. 相关文档

- 首次安装：[快速开始](quick-start.zh-CN.md)。
- 桌面应用布局、日志、备份、升级：[运维手册](operations.zh-CN.md)。
