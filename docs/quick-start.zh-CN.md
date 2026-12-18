[English](quick-start.md) | 简体中文

本文面向第一次在机器人主机上部署 LiteArm Agent 桌面应用的现场人员。按顺序
完成后，机械臂会作为 LiteArm 平台设备上线，平台侧可以查看状态并运行远程推理。
日常运维和故障处理见[运维手册](operations.zh-CN.md) 和
[故障排查](troubleshooting.zh-CN.md)。

# 快速开始

## 1. 准备

### 1.1 主机与权限

- Ubuntu 22.04 或 24.04，x86_64，带桌面会话。
- 软件包依赖 `libc6 (>= 2.35)`、`gir1.2-webkit2-4.1`、`iproute2` 和
  `udev`；缺失的依赖由 `apt` 安装。包内自带 CPython 运行时、SDK、扩展和遥操
  运行时，不需要安装或升级系统 Python。
- 应用以当前登录的桌面用户身份运行。按需把该用户加入 `dialout`（串口）和
  `video`（相机）组，见[运维手册](operations.zh-CN.md)。
- 机械臂通过 USB CDC 连接，出现为 `/dev/ttyACM*`；相机位于 `/dev/video*`
  或 `/dev/v4l/by-id/*`。
- 使用 LiteGrip 时，软件包会安装
  `/lib/udev/rules.d/92-litearm-desktop-can.rules`，在安装和插入 USB 时把匹配
  的复合 CAN 适配器以 1 Mbit/s 拉起；已经处于活动状态的总线保持不变。确认
  接口处于 UP 状态。

### 1.2 网络与平台信息

机器人主机需要能访问 MQTT Broker、LiteArm 平台，以及启用远程推理时的模型服务。
平台浏览器还需要能访问预览地址（默认端口 `8765`）；平台页面是 HTTPS 时，
预览也必须是 HTTPS。

安装前向平台管理员确认下表信息，并在本地控制台逐字填写：

| 信息 | 用途 |
| --- | --- |
| 设备名称 `device_name` | 平台设备列表和本地标题栏的显示名。 |
| 设备 ID `mqtt.robot_id` | 平台分配的设备 ID。 |
| MQTT 客户端 ID `mqtt.client_id` | 默认 `GID_robot@@@<设备ID>`，必须与平台一致。 |
| MQTT 主机、端口、用户名、密码 | Broker 连接参数。 |
| 模型服务地址、任务文本 | 远程推理使用；任务文本要与训练时一致。 |
| 模型令牌环境变量 | 模型服务要求鉴权时使用，默认 `LITEARM_MODEL_API_KEY`。 |

**不要**在生产设备上使用 `stdio` 平台连接。它只用于本机测试，不会连接
Broker。

## 2. 安装

在机器人主机上下载发布包。每个版本发布
`litearm-agent-desktop_<version>_amd64.deb`、`.deb.sha256` 校验文件和
`SHA256SUMS`：

```bash
VERSION=<version>
BASE="https://github.com/nexform-tech/litearm-platform-agent-releases/releases/download/v${VERSION}"
curl -fLO "${BASE}/litearm-agent-desktop_${VERSION}_amd64.deb"
curl -fLO "${BASE}/SHA256SUMS"
grep "litearm-agent-desktop_${VERSION}_amd64.deb" SHA256SUMS | sha256sum -c -
sudo apt install ./litearm-agent-desktop_${VERSION}_amd64.deb
litearm-agent-desktop
```

也可以在应用菜单中打开 **LiteArm Agent**。

软件包会安装 `/usr/lib/litearm-agent-desktop/`（应用包）、
`/usr/bin/litearm-agent-desktop`（启动器）、
`/usr/share/applications/litearm-agent.desktop`（菜单项）、应用图标，以及
CAN 适配器的 udev 规则。

桌面应用使用当前用户的配置文件
`~/.config/litearm-agent/config.yaml`，忽略
`/etc/litearm-agent/config.yaml`。本地控制台监听
`http://127.0.0.1:8770/`。**不要**在同一机械臂或本地 UI 端口上同时运行桌面
应用和无桌面版的 `litearm-agent` systemd 服务。

关闭窗口时会弹出确认框（默认选择取消）；确认后关闭窗口并停止由该窗口启动的
Agent。控制台内提供日志抽屉和诊断包导出。

机械臂未连接或串口暂时不可用时，Agent 以 `offline` 状态运行，在后台重试，并
保持本地控制台可用。默认配置使用占位值，完成第 4 节后才会连接平台。

## 3. 打开本地控制台

桌面窗口内嵌本地控制台，控制台只监听回环地址。在机器人主机上也可以用浏览器
打开 `http://127.0.0.1:8770/`。页面会从正在运行的 Agent 加载访问令牌；Agent
重启后令牌变化，重新打开页面即可。

**不要**使用反向代理、把端口转发到 `0.0.0.0`，或把 `ui.host` 改成可路由
地址。控制台可以下发使能、零重力和软件急停命令。

## 4. 首次设置

页面顶部显示设备绑定和三个徽标：**MQTT**、**推理**、**机械臂**。首次设置
清单包含五项：**设备绑定**、**平台连接**、**机械臂**、**相机**、**平台
推理**。每项右侧的 **去配置** 会跳到对应字段。没有相机或未启用推理时，该项
保持未完成，不影响机械臂控制和平台上线。

点击 **配置** 编辑。每改完一组字段，点击 **保存**：

- **已保存，重启后生效**。
- **已保存并生效**。
- **相机已生效；其他配置重启后生效**。

需要重启时，点击配置页底部的 **立即重启**。控制台会以相同的启动参数替换
桌面进程，并重新加载已保存的配置。也可以关闭窗口后重新启动 **LiteArm
Agent**。

### 4.1 设备绑定

在 **配置 → 设备** 填写设备名称和设备 ID。在 **配置 → 平台 MQTT**
填写：

| 界面字段 | YAML 字段 | 说明 |
| --- | --- | --- |
| MQTT 主机 | `mqtt.broker_host` | Broker 域名或地址。 |
| MQTT 端口 | `mqtt.broker_port` | 明文 `1883`，TLS `8883`。 |
| MQTT 客户端 ID | `mqtt.client_id` | 留空时生成 `GID_robot@@@<设备ID>`；必须与平台一致。首次设置建议显式填写。 |
| MQTT 用户名/密码 | `mqtt.username`、`mqtt.password` | Broker 凭据。保存后密码不回显。 |
| 启用 TLS / TLS CA 文件 | `mqtt.tls`、`mqtt.tls_ca_file` | Broker 要求 TLS 时使用；CA 文件是私有 CA 的 PEM。 |

保存并重启。标题栏应显示 `设备名称 (设备 ID)`，**MQTT** 徽标应变为
**已连接**。

平台只允许同一客户端 ID 一个会话。启动本 Agent 前，先停止仍在线的旧客户端；
否则旧会话会被踢下线。

### 4.2 平台连接

在 **配置 → 平台 MQTT → 平台连接** 选择 **MQTT（连接平台）** 用于生产，
或 **本地测试（stdio）** 用于本机联调。stdio 不连接 Broker，只用于本机
测试。切换后保存并重启。

### 4.3 机械臂

在 **配置 → 机械臂**：

1. 点击 **串口端口** 旁的 **刷新**。优先选择稳定的 `/dev/serial/by-id/...`
   路径；**自动发现** 也可以。
2. 未接夹爪时保持 **末端有夹爪** 不勾选。使用 LiteGrip 时勾选，并填写
   **负载质量（kg）** 和 **质心（米）**。LiteGrip 标准装配参考值为
   `0.6 kg` 和 `Z +0.03 m`。
3. 保存并重启。

**机械臂** 徽标显示固件模式。悬停可看到 **已连接 · 未使能 · 待机** 等详情。
关节表显示 **位置 (q)** 和 **速度 (dq)**。**错误** 字段显示可读故障；
**零重力** 未激活时显示 **未激活**。

同一根串口只能有一个进程打开。运行其他客户端或工具前先关闭桌面应用；旧客户端
或 LiteArm Studio 也要先停掉。

### 4.4 相机

在 **配置 → 相机与预览**：

1. 点击 **相机** 旁的 **刷新**，为 **左腕**、**右腕** 或 **头部** 选择
   相机；不需要的槽位保持 **不使用相机**。单相机通常放在 **左腕**，对应
   `left_wrist_camera`。
2. 同一台相机只能选一次；**auto** 只能用于一个槽位。
3. **宽度** / **高度** / **相机帧率** 默认 `640 × 480 @ 30`，相机不支持时
   再调整。`vision.fourcc` 默认 `MJPG`，除非相机要求其他格式，否则不要
   清空。
4. 预览设置：**预览主机**、**预览端口**（默认 `8765`）、**预览 URL**、
   **允许的来源**（精确的 `scheme://host[:port]`）。端口被占用时，自动预览会
   依次尝试 8765 到 8769；设置 `preview_port` 或 `preview_url` 会关闭这一
   回退。平台页面是 HTTPS 时，配置两个预览 TLS 文件并使用 HTTPS 预览 URL。

保存。推理处于 **空闲** 或 **离线** 时，相机和预览立即切换；否则先退出
推理。平台浏览器必须能直接访问预览地址；只对平台网段开放端口，**不要**
开放 `8770`。

### 4.5 平台推理

在 **配置 → 平台推理** 填写：

| 界面字段 | YAML 字段 | 说明 |
| --- | --- | --- |
| 平台模型服务地址 | `inference.serve_url` | 基础地址；Agent 自动追加 `/act_multi_steps`。 |
| 任务指令 | `inference.task` | 训练任务文本；留空时使用平台 `description`。 |
| 允许远程运动 | `inference.allow_remote_motion` | 默认关闭；开启后才能执行 `inference.start`。 |
| 帧率 fps | `inference.fps` | 动作步下发频率。 |
| 执行步数 | `inference.execute_steps` | 每次执行动作块的前多少步。 |
| 动作最大时效（秒） | `inference.max_action_age_s` | 从观测到执行的允许时长。 |
| 请求超时（秒） | `inference.request_timeout_s` | 单次模型请求的超时。 |

**允许远程运动** 是最后一道本地开关。确认工作区安全、现场断电流程已确认、
模型和动作绑定已验证后，才由负责人开启。

**填充 LiteArm 绑定** 会写入 7 个关节位置（弧度），已配置夹爪时加入
`gripper.pos`（毫米），并填写固件默认限位和时序预设。它会把每个已配置相机
映射为 `observation.images.<相机>`；多相机模型需要在 `inference.cameras` 中
包含其全部相机，已配置相机未绑定时控制台会给出提示。这些是默认值，不是对
具体模型的验收；训练配置不同时在 `config.yaml` 中修改 `inference.action_keys` /
`action_limits` / `cameras` / `state`。动作需满足
`执行步数 / 帧率 < 动作最大时效`，否则保存会被拒绝。

模型服务要求 Bearer Token 时，把令牌放在桌面应用的进程环境中，变量名由
`inference.auth_token_env` 指定（默认 `LITEARM_MODEL_API_KEY`）。可以在终端
中带该变量启动应用，或在打开 **LiteArm Agent** 前在桌面会话环境中设置该
变量。令牌不写入 YAML，也不要粘贴到页面或日志。详细设置见
[运维手册](operations.zh-CN.md)。

保存并重启。**推理** 徽标显示 **未配置**、**离线**、**空闲**、**已准备**、
**运行中**、**错误** 或 **已暂停**。

## 5. 验证

### 5.1 本地页面

1. 标题栏显示正确的 `设备名称 (设备 ID)`。
2. **MQTT** 徽标为 **已连接**。
3. **机械臂** 徽标显示固件模式，不是 **离线** 或 **故障**；**位置 (q)**
   和 **速度 (dq)** 持续更新。
4. **错误** 为 **无** 或 `—`；**零重力** 为 **未激活**。
5. 相机槽位显示画面；**推理** 为 **空闲** 或 **未配置**；**远程运动**
   显示 **允许** 或 **未允许**。

### 5.2 平台侧

- `status.teleop`：`state` 为 `idle`，`online` 为 `true`。机械臂未连接时
  `state` 为 `offline`。
- `status.inference`：`state` 为 `idle`，已配置时 `online` 为 `true`，
  `armStatus` 为 `true`，有画面时 `cameraStatus` 为 `true`。
- `inference.prepare` 成功：`state` 为 `prepared`，`ready` 为 `true`，
  机械臂保持只读。
- 开启 **允许远程运动** 后，`inference.start` 使 `state` 变为 `running`。
  `403` 表示本地开关未开；`409` 表示 prepare 未完成，或断线后运动许可已
  撤销。
- `inference.pause` 后 `state` 为 `paused`；`inference.reset` 或
  `inference.exit` 后回到 `idle`。

### 5.3 安全

- 本系统没有物理急停。页面 **E-STOP** 和平台 `emergency_stop` 都是软件
  停止，不切断电源。运动前清空工作区，并确认现场的断电流程。
- 零重力只能在 **空闲** 状态进入。进入零重力会释放力矩，机械臂可能下坠；
  先扶稳并清空工作区。
- 远程推理运行期间保持人员在现场。动作被拒绝时 Agent 会停住并保持最后目标。
- 出现可读故障时先排除机械原因，再使用 **清除故障**。未激活的机械臂使能时
  返回 `ERR[0x10,0x08]`，需要先完成激活。

## 6. 后续

- 桌面应用布局、日志、备份、升级、卸载、权限和网络：
  [运维手册](operations.zh-CN.md)。
- MQTT、串口、相机、零重力、推理和本地控制台故障：
  [故障排查](troubleshooting.zh-CN.md)。
