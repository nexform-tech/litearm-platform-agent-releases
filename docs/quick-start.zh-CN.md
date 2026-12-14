[English](quick-start.md) | 简体中文

# 快速开始

本文面向第一次在机器人主机上部署 Agent 的现场人员。按顺序完成后，机械臂会作为 ADB 平台设备上线，平台侧可以查看状态、准备并启动远程推理。安装脚本的完整参数见 [部署说明](../deploy/README.zh-CN.md)；日常运维和故障处理分别见 [运维手册](operations.zh-CN.md) 与 [故障排查](troubleshooting.zh-CN.md)。

## 1. 准备

### 1.1 主机与权限

- Ubuntu 22.04 或更新版本，x86_64。
- `online` 包需要系统 Python 3.11–3.13；Ubuntu 22.04 默认是 3.10，需要先安装 3.11（安装脚本会给出 `apt` 命令）。
- `offline-full` 包内置 Python 3.11，不需要安装或升级系统 Python。
- 安装脚本会创建 `litearm` 服务账号，并把它加入 `dialout`（机械臂串口）和 `video`（相机）组。
- 机械臂通过 USB CDC 连接，出现为 `/dev/ttyACM*`；相机出现为 `/dev/video*` 或 `/dev/v4l/by-id/*`。
- 使用 LiteGrip 时，先按夹爪文档配置好 CAN 接口，并确认接口处于 UP 状态。

### 1.2 网络与平台信息

机器人主机需要能访问：

- MQTT Broker 的地址和端口（常见为 `1883`；启用 TLS 时通常为 `8883`）。
- ADB 平台。平台通过 MQTT 下发命令。
- 模型服务地址（启用远程推理时）。Agent 会向 `<serve_url>/act_multi_steps` 发送请求。
- 平台浏览器访问预览流的地址和端口（默认 `8765`）。如果平台页面是 HTTPS，预览也必须是 HTTPS。

安装前向平台管理员确认下表信息，填入本地控制台时逐字一致：

| 信息 | 用途 |
| --- | --- |
| 设备名称 `device_name` | 平台设备列表中的名称，也是本地标题栏的显示名。 |
| 设备 ID `mqtt.robot_id` | 平台分配的设备 ID，必须完全一致。 |
| MQTT 客户端 ID `mqtt.client_id` | 默认是 `GID_robot@@@<设备ID>`，必须与平台配置一致。 |
| MQTT 主机、端口、用户名、密码 | 平台 Broker 的连接参数。 |
| 模型服务地址、任务文本 | 远程推理使用；任务文本要与训练时一致。 |
| 模型令牌环境变量 | 模型服务要求鉴权时使用，默认变量名是 `ADB_MODEL_API_KEY`。 |

**不要**在生产设备上使用 `stdio` 连接平台。`stdio` 只用于本机测试，不会连接 Broker。

## 2. 安装

把发布包解压到机器人主机。发布包包含 Agent wheel、`config.example.yaml`、`scripts/install.sh` 和 `deploy/`；离线安装包还会带一个 `wheelhouse/`。在解压目录执行（在线安装可省略 `--wheelhouse`）：

```bash
cd /path/to/litearm-platform-agent
# 在线安装：从配置的 pip 源获取 SDK 和依赖
sudo ./scripts/install.sh

# 离线安装：wheelhouse/ 必须包含 SDK、inference 和 vision 的全部依赖
sudo env PIP_NO_INDEX=1 ./scripts/install.sh --wheelhouse ./wheelhouse
```

如果 wheel 不在默认位置，把路径作为第一个参数传入：

```bash
sudo ./scripts/install.sh dist/litearm_platform_agent-0.3.1-py3-none-any.whl --wheelhouse ./wheelhouse
```

安装脚本会：

1. 检查 Python 版本（`offline-full` 使用包内自带运行时），创建或复用 `/opt/litearm-agent/venv`。
2. 安装 `litearm`、`litegrip` SDK，以及带 `inference`、`vision` 依赖的 Agent wheel。远程推理和相机预览因此开箱可用；纯机械臂部署可加 `--core-only` 跳过这两组依赖。
3. 创建服务账号和 `/var/lib/litearm-agent`，把账号加入 `dialout`、`video`。
4. 首次安装时从 `config.example.yaml` 生成 `/etc/litearm-agent/config.yaml`；已存在的配置永远不会被覆盖。
5. 安装 `litearm-agent.service`，启用并启动服务。

`offline-full` 包内还包含 `runtime/python/`。安装脚本会把它复制到 `/opt/litearm-agent/python`，并用它创建虚拟环境，因此不需要系统 Python 3.11。

没有 `wheelhouse/` 时，安装脚本会从配置的 pip 源（默认 PyPI）安装固定版本的 SDK 和依赖。离线安装时，`wheelhouse/` 必须同时包含两个 SDK wheel 和 `inference`、`vision` 的全部依赖 wheel；否则脚本会报错，不会留下缺依赖的环境。

确认服务状态：

```bash
sudo systemctl status litearm-agent --no-pager
sudo journalctl -u litearm-agent -n 50 --no-pager
```

首次安装后服务通常保持 `active`：机械臂尚未连接或串口暂时不可用时，Agent 会以 `offline` 状态运行并在后台自动重试，串口出现后自动上线；本地控制台也仍然可用。示例配置里的设备绑定和 Broker 还是占位值，完成第 4 节的配置并重启后才会连接平台。如果服务因配置错误进入 `failed` 并提示 `start request repeated too quickly`，按 [运维手册](operations.zh-CN.md) 清除失败状态后再启动。安装脚本的路径、参数、升级和卸载细节见 [部署说明](../deploy/README.zh-CN.md)。

## 3. 打开本地控制台

本地控制台只监听回环地址，不会暴露到网络。Agent 启动后，日志中会出现：

```text
local UI: http://127.0.0.1:8770/
```

有桌面的机器人主机可以直接在浏览器打开这个地址。

无桌面的机器人主机使用 SSH 隧道，在操作员的电脑上执行：

```bash
ssh -L 8770:127.0.0.1:8770 <user>@<robot-host>
```

保持 SSH 会话，然后在电脑浏览器打开 `http://127.0.0.1:8770/`。页面会从当前服务加载访问令牌，不需要手工填写。重启 Agent 后令牌会变化，重新打开页面即可。

**不要**用反向代理、端口转发到 `0.0.0.0`，或把 `ui.host` 改成可路由地址。控制台可以下发使能、零重力和软件急停命令，只应通过 SSH 访问。详见 [运维手册](operations.md)。

## 4. 首次设置

页面顶部显示设备绑定和三个状态徽标：**MQTT**、**推理**、**机械臂**。首次设置卡片按 **设备绑定**、**平台连接**、**机械臂**、**相机**、**平台推理** 五项显示进度，每项右侧的 **去配置** 会跳到对应字段。没有安装相机或暂时不启用推理时，**相机** 或 **平台推理** 项会保持未完成，不影响机械臂控制和平台上线。

点击右上角 **配置** 进入编辑页。每改完一组字段，点击右下角 **保存**：

- 提示 **已保存，重启后生效**：需要重启 Agent。
- 提示 **已保存并生效**：相机或预览配置已在运行中切换。
- 提示 **相机已生效；其他配置重启后生效**：两类修改同时存在。

重启命令：

```bash
sudo systemctl restart litearm-agent
```

### 4.1 设备绑定

在 **配置 → 设备** 填写：

| 界面字段 | YAML 字段 | 说明 |
| --- | --- | --- |
| 设备名称 | `device_name` | 平台设备列表中的名称。 |
| 设备 ID | `mqtt.robot_id` | 平台分配的设备 ID。 |

在 **配置 → 平台 MQTT** 填写 Broker 参数：

| 界面字段 | YAML 字段 | 说明 |
| --- | --- | --- |
| MQTT 主机 | `mqtt.broker_host` | Broker 域名或地址。 |
| MQTT 端口 | `mqtt.broker_port` | 明文通常 `1883`，TLS 通常 `8883`。 |
| MQTT 客户端 ID | `mqtt.client_id` | 留空时自动生成 `GID_robot@@@<设备ID>`；必须与平台一致。首次设置建议显式填写，否则 **首次设置** 检查项会提示缺少客户端 ID。 |
| MQTT 用户名 | `mqtt.username` | Broker 用户名，按平台提供值填写。 |
| MQTT 密码 | `mqtt.password` | Broker 密码。保存后不会回显明文。 |
| 启用 TLS | `mqtt.tls` | Broker 要求 TLS 时勾选。 |
| TLS CA 文件 | `mqtt.tls_ca_file` | 私有 CA 的 PEM 路径；勾选 TLS 后才显示。 |

保存后重启。标题栏应显示 `设备名称 (设备 ID)`，**MQTT** 徽标应变为 **已连接**。

MQTT 使用客户端 ID 识别设备，平台只允许同一 ID 保持一个会话。启动本 Agent 前，先停止仍在线的旧客户端（例如旧版 `adb-robot-client` 或另一个 Agent），否则旧会话会被踢下线。**不要**同时运行两个使用同一客户端 ID 的进程。

### 4.2 平台连接

在 **配置 → 平台 MQTT → 平台连接** 选择：

- **MQTT（连接平台）**：生产模式，连接 ADB 平台。
- **本地测试（stdio）**：只用于本机联调，不连接 Broker。此模式下顶部 **MQTT** 徽标显示 **未启用**。

选择后保存并重启。切换传输方式必须重启，保存提示会显示 **已保存，重启后生效**。

systemd 服务的标准输入是 `/dev/null`；把 **平台连接** 设为 stdio 后，服务会读到 EOF 并立即退出。stdio 只用于按 [部署说明](../deploy/README.zh-CN.md) 手工启动的本机联调，不要留在 systemd 配置中。

### 4.3 机械臂

在 **配置 → 机械臂**：

1. 点击 **串口端口** 右侧的 **刷新**。下拉列表会列出 `/dev/serial/by-id`、`/dev/serial/by-path` 和 `/dev/ttyACM*`、`/dev/ttyUSB*`；LiteArm 的 USB CDC 设备（`1d50:606f`）会被标记。
2. 优先选择稳定的 `/dev/serial/by-id/...` 路径。保留 **自动发现** 也可以；Agent 会按 `litearm.find_cdc_port()` 查找。
3. 未接夹爪时保持 **末端有夹爪** 不勾选。
4. 接了 LiteGrip 时勾选 **末端有夹爪**，并填写 **负载质量（kg）** 和 **质心（米）**。LiteGrip 标准装配的参考值是 `0.6 kg` 和 `Z +0.03 m`；更换末端后按实测值修改。
5. 保存并重启。

重启后 **机械臂** 徽标的数值应显示固件模式（例如 **待机**、**零重力**）；把鼠标停在徽标上，可看到 **已连接 · 未使能 · 待机** 这类详情。右侧关节表应显示两行实时数据：

- **位置 (q)**：七个关节的当前位置。
- **速度 (dq)**：七个关节的当前速度。

**设备信息** 区域显示 **串口**、**负载** 和 **相机**。**错误** 字段显示可读的故障文本；没有故障时显示 **无** 或 `—`。**零重力** 显示 **未激活**。

同一根串口只能有一个进程打开。运行 `status`、`doctor`、`zero-g` 前必须先停止服务；运行旧版客户端或 LiteArm Studio 时也要先停掉它们。**不要**在服务运行时再启动第二个 Agent。

### 4.4 相机

在 **配置 → 相机与预览**：

1. 点击 **相机** 标题旁的 **刷新**，等待列表更新。**相机** 下有三行：**左腕**、**右腕**、**头部**；分别为需要的槽位选择相机，不需要的槽位保持 **不使用相机**。
2. 单相机机器人通常把相机放在 **左腕**，它会填入平台的 `left_wrist_camera` 画面。三路相机的本地键是 `wrist`、`right_wrist`、`head`，分别对应 `left_wrist_camera`、`right_wrist_camera`、`head_camera`。
3. 同一台相机只能选一次；**auto** 只能用于一个槽位。
4. **宽度**、**高度**、**相机帧率** 默认 `640 × 480 @ 30`。相机不支持时先改分辨率或帧率，不要直接改像素格式。
5. 像素格式由 `vision.fourcc` 统一控制，默认 `MJPG`。很多 UVC 相机只在 MJPG 下提供所需分辨率；除非确认相机支持，否则不要清空。
6. 预览设置：
   - **预览主机**：机器人主机接受平台连接的网卡地址；需要从局域网访问时填 `0.0.0.0`。
   - **预览端口**：默认 `8765`。
   - **预览 URL**：平台浏览器实际访问的基础地址，例如 `https://<robot-host>:8765`。绑定 `0.0.0.0` 时必须显式填写；留空只适合绑定具体网卡地址，由主机和端口推导。
   - **允许的来源**：平台页面的精确来源，例如 `https://platform.example.com`。多个来源用换行分隔。
   - **预览 TLS 证书**、**预览 TLS 私钥**：平台页面是 HTTPS 时必须配置，两个文件要成对填写；配置后 `preview_url` 也必须使用 `https://`。
7. 保存。推理处于 **空闲** 或 **离线** 时，相机和预览会立即切换；否则先退出推理，再保存。

验证：页面左侧出现 **左腕相机**、**右腕相机** 或 **头部相机** 画面。没有画面时显示 **相机未连接**；没有选择相机时显示 **未选择相机**。平台侧 `status.inference.cameraStatus` 应为 `true`，`status.video_streams` 应返回对应画面地址。

预览画面需要平台浏览器能直接访问机器人主机的预览地址。跨网段时在防火墙开放对应 TCP 端口，只对平台网段放行；**不要**把本地控制台的 `8770` 端口一起开放。

### 4.5 平台推理

在 **配置 → 平台推理** 填写：

| 界面字段 | YAML 字段 | 说明 |
| --- | --- | --- |
| 平台模型服务地址 | `inference.serve_url` | 模型服务基础地址；Agent 自动追加 `/act_multi_steps`。 |
| 任务指令 | `inference.task` | 训练时使用的任务文本。留空时尝试使用平台 `inference.prepare` 的 `description`。 |
| 允许远程运动 | `inference.allow_remote_motion` | 默认关闭。开启后平台 `inference.start` 才能驱动机械臂。 |
| 帧率 fps | `inference.fps` | 动作块内每一步的下发频率。 |
| 执行步数 | `inference.execute_steps` | 每次推理执行动作块的前多少步。 |
| 动作最大时效（秒） | `inference.max_action_age_s` | 从观测到动作执行的允许时长；超时动作会被拒绝。 |
| 请求超时（秒） | `inference.request_timeout_s` | 单次模型请求的超时。 |

模型服务地址只填基础地址。下面以部署一个 pi05 模型为例，`https://model.example/pi05` 是占位地址，实际地址以模型部署结果为准；不要手工追加 `/act_multi_steps`。

**允许远程运动** 是最后一道本地开关。默认关闭时，平台调用 `inference.start` 会被拒绝；确认工作区安全、物理急停在手边、模型和动作绑定都验证过之后，才由负责人在本页勾选。

#### 8D 绑定

夹爪已装配、负载已填写时，点击 **填充 LiteArm 8D 绑定**。按钮会：

- 在 **高级绑定** 中写入 8 列的动作顺序：`joint1.pos` 到 `joint7.pos`（弧度），最后是 `gripper.pos`（毫米）。
- 写入默认限位：J1 ±2.8、J2 ±1.7、J3 ±2.8、J4 -3.0715 到 0.0175、J5 ±2.8、J6 ±1.7、J7 ±2.8（弧度），夹爪 `0` 到 `120` 毫米。
- 把 **帧率 fps** 设为 `10`、**执行步数** 设为 `8`、**动作最大时效** 设为 `3` 秒、**请求超时** 设为 `10` 秒。

这些限位是 LiteArm 固件的默认范围，不是对具体模型的验收。训练时的动作顺序或实测限位不同，必须修改 **高级绑定**，不要直接使用默认值。**高级绑定** 里的 `cameras`、`state` 模型字段也要与训练配置一致；预设使用 `observation.images.wrist` 和 `observation.state`，只是示例。

8D = 7 个关节（弧度）+ 夹爪（毫米）。未装夹爪的机械臂不能使用 8D 绑定；点击预设前必须先勾选 **末端有夹爪** 并填写负载，否则页面会提示先补齐夹爪输入。

#### 动作时序

一次推理会返回一个动作块，Agent 只执行前 **执行步数** 行，每行间隔 `1 / 帧率` 秒。必须满足：

```text
执行步数 / 帧率 < 动作最大时效
```

例如 `8 / 10 = 0.8 秒 < 3 秒`。如果不满足，保存会被拒绝；调低执行步数、调高帧率，或在确认安全后调高动作最大时效。动作块如果不足执行步数，模型响应会被拒绝，不会只执行一部分。

云端模型冷启动可能超过 10 秒。**请求超时** 要覆盖冷启动；平台 `inference.prepare` 会做一次只读预检请求，通常可以把模型预热。预热后单次请求通常不到 1 秒。**动作最大时效** 管的是从观测到执行的总时长，不要为了等冷启动把它盲目调得很大。

模型服务要求 Bearer Token 时，把令牌放在服务进程的环境变量中，变量名由 `inference.auth_token_env` 指定（默认 `ADB_MODEL_API_KEY`）。令牌不写入 YAML，也不要在页面或日志中粘贴。systemd 的设置方法见 [运维手册](operations.md)。

保存并重启。**推理** 徽标的变化：

- 没有填写平台模型服务地址：**未配置**。
- 已配置但机械臂离线：**离线**。
- 机械臂已连接、尚无推理会话：**空闲**。
- 平台 prepare 成功：**已准备**。
- 平台 start 成功：**运行中**。
- 动作被拒绝或推理出错：**错误** 或 **已暂停**。

## 5. 验证

完成配置后，按下面顺序检查。

### 5.1 本地页面

1. 标题栏显示正确的 `设备名称 (设备 ID)`。
2. **MQTT** 徽标为 **已连接**。
3. **机械臂** 徽标显示固件模式而不是 **离线** 或 **故障**；悬停可见 **已连接**。**位置 (q)** 和 **速度 (dq)** 持续更新。
4. **错误** 为 **无** 或 `—`；**零重力** 为 **未激活**。
5. 相机槽位显示 **左腕相机**、**右腕相机** 或 **头部相机** 的画面。
6. **推理** 徽标为 **空闲**（未配置推理时显示 **未配置**）；**远程运动** 显示 **允许** 或 **未允许**。

### 5.2 平台侧

在平台上检查：

- `status.teleop`：`state` 为 `idle`，`online` 为 `true`。机械臂未连接时 `state` 为 `offline`。
- `status.inference`：`state` 为 `idle`，`online` 为 `true`（已配置推理），`armStatus` 为 `true`，`cameraStatus` 在有相机画面时为 `true`。
- 发起 `inference.prepare`：成功后 `state` 变为 `prepared`，`ready` 为 `true`，机械臂仍保持只读，不应运动。
- 勾选 **允许远程运动** 后发起 `inference.start`：`state` 变为 `running`。如果返回 `403`，检查本页开关；如果返回 `409`，检查是否已完成 prepare、是否因断线撤销了运动许可。
- `inference.pause` 后 `state` 为 `paused`；`inference.reset` 或 `inference.exit` 后回到 `idle`。

### 5.3 安全确认

- 物理急停必须随手可及。页面的 **E-STOP** 和平台的 `emergency_stop` 都是软件停止，不是物理急停。
- 零重力只能在 **空闲** 状态进入；推理已准备、运行或暂停时不允许进入。进入零重力会释放力矩，机械臂可能在自重下下坠，先扶稳并清空工作区。
- 远程推理运行期间保持人员在现场。动作被拒绝时 Agent 会停住并保持最后目标，不会自动继续。
- 出现可读故障时先排除机械原因，再使用 **清除故障**；未激活的机械臂会在使能时返回 `ERR[0x10,0x08]`，需要先完成激活，重试使能不会解决。

## 6. 后续

- 服务、日志、备份、升级、卸载、权限和网络配置：[运维手册](operations.zh-CN.md)。
- MQTT、串口、相机、零重力、推理和本地控制台故障：[故障排查](troubleshooting.zh-CN.md)。
- 安装脚本参数和部署布局：[部署说明](../deploy/README.zh-CN.md)。
