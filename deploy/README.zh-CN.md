[English](README.md) | 简体中文

# LiteArm Platform Agent：机器人主机部署

本指南介绍如何在 Ubuntu 22.04 及以上的机器人主机上安装无头 Agent，并注册为
systemd 服务。Agent 通过 USB CDC 独占机械臂，使用 MQTT 接入 ADB 平台，并可选
提供仅监听回环地址的本地控制台和局域网可达的相机预览。

## 选择安装路径

| 主机条件 | 安装包 |
| --- | --- |
| 已安装 Python 3.11–3.13，并且主机可以访问配置的 Python 包索引（PyPI 或内网镜像） | `online` |
| 没有 Python 3.11–3.13，或主机无法访问包索引，或现场不能联网 | `offline-full` |

`offline-full` 安装包自带 Python 3.11 和全部依赖。使用[安装](#安装)中对应的
命令。

## 安装布局

| 路径 | 用途 |
| --- | --- |
| `/opt/litearm-agent` | 安装前缀；虚拟环境位于 `venv/`。 |
| `/opt/litearm-agent/venv/bin/litearm-agent` | 服务入口。 |
| `/etc/litearm-agent/config.yaml` | 配置文件，权限 `0600`。 |
| `/var/lib/litearm-agent` | 服务账号的主目录和可写状态目录。 |
| `/etc/systemd/system/litearm-agent.service` | 安装后的 unit。 |
| `journalctl -u litearm-agent` | 主要日志流。 |

安装脚本根据 `--user` 渲染 `User`/`Group`，根据 `--prefix`/`--config` 渲染
`WorkingDirectory` 和 `ExecStart`，并根据配置目录和固定状态目录渲染
`ReadWritePaths`。

## 前置条件

- Ubuntu 22.04、24.04 或更新版本，PID 1 为 `systemd`。
- Python 3.11、3.12 或 3.13（包声明 `>=3.11,<3.14`）；`offline-full` 安装包
  自带 `runtime/python/`，不需要系统解释器。Ubuntu 22.04 自带 Python 3.10，
  见 [Ubuntu 上的 Python 3.11](#ubuntu-上的-python-311)。
- 发布包包含：
  - Agent wheel（`litearm_platform_agent-*.whl`），通常位于 `dist/`；
  - `config.example.yaml`、`deploy/litearm-agent.service` 和 `scripts/`；
  - 离线安装所需的 `wheelhouse/`，其中包含固定版本的 LiteArm SDK wheel
    `litearm_python-1.4.2-*`、`litegrip_python-1.3.1-*` 及全部依赖；
  - `offline-full` 安装包中的 `runtime/python/`，它提供 Python 3.11，因此不
    依赖系统 Python。
- 在机器人主机上拥有 root 或 `sudo` 权限。
- 机器人主机能访问 MQTT Broker。首次在线安装还需要访问配置的 Python 包索引
  （默认 PyPI），除非 `wheelhouse/` 已包含固定版本的 SDK wheel、`inference`
  和 `vision` 依赖及其全部传递依赖。
- 机械臂通过 USB 连接（`/dev/ttyACM*`）；相机位于 `/dev/v4l/by-id/`。安装
  脚本会把服务账号加入 `dialout` 和 `video` 组。

典型的发布包布局：

```text
litearm-platform-agent-<version>/
├── dist/litearm_platform_agent-<version>-py3-none-any.whl
├── wheelhouse/                    # 离线安装
│   ├── litearm_python-1.4.2-py3-none-any.whl
│   ├── litegrip_python-1.3.1-py3-none-any.whl
│   ├── paho_mqtt-*.whl, pyyaml-*.whl, pyserial-*.whl, ...
│   └── numpy-*.whl, msgpack-*.whl, requests-*.whl, aiohttp-*.whl,
│       aiortc-*.whl, av-*.whl, opencv_python_headless-*.whl, ...
├── runtime/python/                # 仅 offline-full；自带 Python 3.11
├── config.example.yaml
├── deploy/litearm-agent.service
├── deploy/README.md
├── deploy/README.zh-CN.md
└── scripts/install.sh, scripts/uninstall.sh
```

## 安装

使用[选择安装路径](#选择安装路径)中选定的安装包。

在线安装：

```bash
sudo ./scripts/install.sh
```

离线完整安装：

```bash
sudo env PIP_NO_INDEX=1 ./scripts/install.sh --wheelhouse ./wheelhouse
```

wheel 默认取 `dist/`、`scripts/install.sh` 旁边或发布包根目录中最新的
`litearm_platform_agent-*.whl`。发布包中有多个 wheel 时，把要安装的 wheel
作为第一个参数传入。SDK wheelhouse 会从 `scripts/wheelhouse`、发布包的
`wheelhouse/`、`$LITEARM_WHEELHOUSE` 或 Agent wheel 所在目录自动发现。

安装脚本优先使用 wheelhouse 中的 SDK wheel。如果 SDK 尚不可导入，且找不到
可用的 `litearm_python-*.whl`，脚本会从配置的 pip 索引（默认 PyPI，或 pip
配置中的索引）安装固定版本的 `litearm-python==1.4.2` 和
`litegrip-python==1.3.1`。`PIP_NO_INDEX=1` 会生效；如果固定版本安装失败，
脚本会报错退出，不会留下缺少 SDK 的虚拟环境。

默认安装 Agent wheel 的 `inference` 和 `vision` extras，因此标准安装即可使用
远程推理（`numpy`、`msgpack`、`requests`）和相机预览（`numpy`、`opencv`、
`aiohttp`、`aiortc`、`av`）。只需基础依赖时传入 `--core-only`。

选项：

| 选项 | 默认值 | 说明 |
| --- | --- | --- |
| `WHEEL` | `dist/` 中最新的 Agent wheel | 要安装的 wheel |
| `--prefix DIR` | `/opt/litearm-agent` | 应用和虚拟环境目录 |
| `--config FILE` | `/etc/litearm-agent/config.yaml` | 配置文件 |
| `--user NAME` | `litearm` | 系统服务账号 |
| `--wheelhouse DIR` | 自动发现 | 传给 pip 的额外 wheel（`--find-links`） |
| `--core-only` | 关闭 | 跳过 `inference` 和 `vision` extras |

安装脚本会：

1. 如果存在 `runtime/python/`，使用包内 Python 运行时；否则检查 Python
   3.11–3.13；
2. 创建服务用户和组（默认 `litearm`；无登录 shell，主目录
   `/var/lib/litearm-agent`），并加入 `dialout` 和 `video` 组；
3. 创建 `/opt/litearm-agent/venv`，安装 SDK（优先使用 wheelhouse，否则从
   配置的索引安装固定版本）以及带 `inference` 和 `vision` extras 的 Agent
   wheel（`--core-only` 时除外）；
4. 从 `config.example.yaml` 生成 `/etc/litearm-agent/config.yaml`，**仅在文件
   不存在时**生成，然后设置所有者为 `litearm:litearm`、权限 `0600`；
5. 安装、启用并启动 `litearm-agent.service`。

使用示例配置时，服务会启动并保持 `active`：机械臂链路报告 `offline` 并在
后台重试，本地控制台仍然可用。完成首次设置清单、保存配置后，重启服务。

### 离线安装

如果 `wheelhouse/` 包含全部依赖，包括两个固定版本的 SDK wheel 和
`inference`/`vision` extras 的 wheel（`numpy`、`msgpack`、`requests`、
`aiohttp`、`aiortc`、`av`、`opencv-python-headless` 及其传递依赖）：

```bash
sudo env PIP_NO_INDEX=1 ./scripts/install.sh --wheelhouse ./wheelhouse
```

如果安装包包含 `runtime/python/`，安装脚本会把它复制到
`/opt/litearm-agent/python`，并用它创建虚拟环境，因此主机不需要系统 Python
3.11–3.13。

不设置 `PIP_NO_INDEX` 时，pip 会用 `--find-links` 查找本地 wheel，缺失的
包再回退到配置的索引。设置 `PIP_NO_INDEX=1` 会禁用在线 SDK 回退，因此
wheelhouse 中没有 `litearm_python-*.whl` 时，安装脚本会报错，而不是创建
无法导入 `litearm` 的虚拟环境。extras 的 wheel 同理：缺失时默认安装会失败；
`--core-only` 会跳过这些 extras。

## 配置设备

```bash
sudoedit /etc/litearm-agent/config.yaml
sudo systemctl restart litearm-agent
```

平台连接的最低字段：

```yaml
device_name: "REPLACE_DEVICE_NAME"

mqtt:
  broker_host: "broker.example.internal"
  broker_port: 1883
  robot_id: "REPLACE_DEVICE_ID"                 # 平台设备 ID，必须完全一致
  client_id: "GID_robot@@@REPLACE_DEVICE_ID"    # 必须与平台一致
  username: "REPLACE_USER"
  password: "REPLACE_PASSWORD"                  # 文件权限为 0600
  tls: false
  tls_ca_file: ""                               # tls: true 时的私有 CA PEM

agent:
  platform: "mqtt"
  state_dir: "~/.local/state/litearm-agent"
```

`device_name` 是平台中的设备显示名；`mqtt.robot_id` 是设备 ID。平台只允许
同一个 `client_id` 保持一个 MQTT 客户端，因此启动本服务前先停止旧客户端。

在不接触硬件的情况下校验配置：

```bash
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  config show --config /etc/litearm-agent/config.yaml
```

`config show` 会对 MQTT 凭据脱敏。`doctor`、`status` 和 `zero-g` 会打开
串口，因此运行前先停止服务：

```bash
sudo systemctl stop litearm-agent
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  doctor --json --config /etc/litearm-agent/config.yaml
sudo systemctl start litearm-agent
```

### 远程推理令牌

如果配置了 `inference.serve_url`，且模型服务要求 Bearer Token，令牌从
`inference.auth_token_env` 指定的环境变量读取（默认
`ADB_MODEL_API_KEY`）。令牌不会写入 YAML。对 systemd 服务，使用服务可写配置
目录之外、仅 root 可读的文件和 systemd drop-in：

```bash
sudo install -m 0600 -o root -g root /dev/null /etc/litearm-agent.env
sudoedit /etc/litearm-agent.env      # 加入：ADB_MODEL_API_KEY=REPLACE_MODEL_TOKEN
sudo systemctl edit litearm-agent
```

在 `systemctl edit` 打开的编辑器中加入：

```ini
[Service]
EnvironmentFile=/etc/litearm-agent.env
```

然后重启：

```bash
sudo systemctl restart litearm-agent
```

服务账号不能修改 `/etc/litearm-agent.env`；Agent 只在进程环境中接收该值。
`inference.allow_remote_motion` 仍然默认为 `false`。

### MQTT 与 stdio

- `agent.platform: mqtt`（默认）是服务模式。Agent 连接 ADB 平台 Broker，并
  提供请求/响应主题。
- `agent.platform: stdio` 仅用于本地、无 Broker 的测试：标准输入每行一个
  JSON 请求，标准输出每行一个响应。**不要**在 systemd 服务中使用它；服务的
  标准输入是 `/dev/null`，Agent 会立即读到 EOF 并退出。需要手工运行 stdio：

  ```bash
  sudo systemctl stop litearm-agent
  sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent run \
    --config /etc/litearm-agent/config.yaml --platform stdio --fake
  ```

## 本地控制台与 SSH 隧道

本地控制台默认监听机器人主机上的 `http://127.0.0.1:8770/`。它只绑定回环
地址（`ui.host` 只接受 `127.0.0.1`、`::1` 或 `localhost`），不会暴露到网络。
Agent 会在提供的页面中注入运行时访问令牌；YAML 中没有令牌。

在操作员电脑上：

```bash
ssh -L 8770:127.0.0.1:8770 user@robot
```

然后在电脑浏览器打开 <http://127.0.0.1:8770/>。不要把 8770 端口转发到公网，
也不要把 `ui.host` 改成可路由地址；配置加载器会拒绝这类配置。

控制台显示状态、最近事件、配置编辑和软件急停。急停是**软件**急停，不是
物理急停。物理急停必须随手可及。控制台中对视觉/预览的修改保存后立即生效；
MQTT、机械臂、推理、控制台和 Agent 的修改需要重启服务。

## 平台浏览器中的相机预览

预览与本地控制台是分开的：默认端口 `8765`，并且必须能从操作员浏览器访问，
因为平台页面会直接加载 WebRTC 流。对平台浏览器来说，`127.0.0.1` 不可用。

1. 使用稳定的 by-id 路径选择相机（0–3 路；标准键为 `wrist`、
   `right_wrist`、`head`）：

   ```yaml
   vision:
     cameras:
       wrist: "/dev/v4l/by-id/usb-camera-a-video-index0"
       # right_wrist: "/dev/v4l/by-id/usb-camera-b-video-index0"
       # head: "/dev/v4l/by-id/usb-camera-c-video-index0"
   ```

2. 把预览服务绑定到机器人主机的局域网地址，或绑定通配地址并公布可达 URL：

   ```yaml
   # 方案 A：绑定机器人主机的局域网 IP；URL 由它推导。
   preview_host: "192.168.1.50"
   preview_port: 8765
   preview_url: null

   # 方案 B：通配绑定必须公布 URL。
   # preview_host: "0.0.0.0"
   # preview_url: "http://192.168.1.50:8765"
   ```

3. 把平台页面的精确来源加入 `preview_origins`。预览服务器的 CORS 检查会拒绝
   未列出的来源；使用 scheme + host + 可选端口，不要带路径或尾部斜杠：

   ```yaml
   preview_origins: ["https://adb.example.com"]
   ```

4. 从操作员网络向机器人主机开放 TCP `8765`，例如：

   ```bash
   sudo ufw allow from 192.168.1.0/24 to any port 8765 proto tcp
   ```

   在操作员电脑上检查可达性（404/405 表示服务可达）：

   ```bash
   curl -sS -o /dev/null -w '%{http_code}\n' http://192.168.1.50:8765/
   ```

如果平台页面使用 HTTPS，明文 HTTP 预览会被当作混合内容阻止。设置两个 TLS
文件并使用 HTTPS 的 `preview_url`（或在反向代理中终止 TLS）：

```yaml
preview_url: "https://192.168.1.50:8765"
preview_tls_cert: "/etc/litearm-agent/preview.crt"
preview_tls_key: "/etc/litearm-agent/preview.key"
```

证书必须被操作员浏览器信任。服务账号必须能读取这两个文件；私钥权限保持
`0600`，所有者设为 `litearm`（或 `root:litearm`、`0640`），不要提交到仓库。
证书链应包含浏览器需要的中间 CA。

## 权限

- 服务以 `litearm:litearm` 运行，附加组为 `dialout`（串口）和 `video`
  （相机）。
- 检查权限：

  ```bash
  id litearm
  ls -l /dev/ttyACM* /dev/video* /dev/v4l/by-id/ 2>/dev/null
  ```

- 如果机械臂或相机权限变化，把服务账号加入对应组
  （`sudo usermod -aG dialout litearm`），然后重启服务。组变更只对新进程
  生效。
- `/etc/litearm-agent` 属于 `litearm`，权限 `0750`；配置权限 `0600`。服务
  账号可以写配置，因为本地控制台通过它保存。管理员应使用 `sudoedit` 编辑；
  如果编辑器改变了所有者，恢复 `litearm:litearm` 和 `0600`（或重新运行安装
  脚本，它会强制这两项，但不改内容）。
- Agent 必须以服务账号运行，不能以 root 运行。一根串口只能有一个进程：
  运行 `doctor`、`status` 或 `zero-g` 前先停止服务。

## 日志

```bash
sudo systemctl status litearm-agent
sudo journalctl -u litearm-agent -f
sudo journalctl -u litearm-agent -n 100 --no-pager
```

Agent 还会在配置的状态目录下写轮转 JSONL 日志。使用示例配置和安装脚本创建的
服务账号时，路径是：

```text
/var/lib/litearm-agent/.local/state/litearm-agent/logs/agent.jsonl
```

（unit 中的 `Environment=HOME=/var/lib/litearm-agent` 使默认的
`~/.local/state/litearm-agent` 解析到可写状态目录内。）

查看 systemd 实际运行的命令：

```bash
systemctl cat litearm-agent
```

## 升级

用新 wheel 重新运行安装脚本：

```bash
sudo ./scripts/install.sh dist/litearm_platform_agent-<new-version>-py3-none-any.whl \
  --wheelhouse ./wheelhouse
```

虚拟环境会刷新，unit 会重新渲染，服务会重启。已有的
`/etc/litearm-agent/config.yaml` 永远不会被覆盖；内容保留，只强制所有者和
权限（`litearm:litearm`、`0600`）。安装脚本会在重启前清除之前的失败和启动
次数限制状态。主机能访问配置的包索引时，`--wheelhouse` 是可选的；只有在
`litearm` 不可导入时才会在线获取固定版本的 SDK。正常升级还会安装缺失的
`inference`/`vision` extras；只有刻意最小化部署时才使用 `--core-only`。

日常应用更新可以保留现有运行时，只替换 Agent wheel：

```bash
sudo ./scripts/install.sh --app-only \
  dist/litearm_platform_agent-<new-version>-py3-none-any.whl
```

这会停止服务，执行 `pip install --no-deps --force-reinstall`，用 `pip check`
检查依赖，然后重启。只有固定版本的 SDK 或 inference/vision 依赖变化时，才需要
完整安装。`scripts/build_wheelhouse.sh` 会构建裁剪后的离线运行时
（core/inference/vision/full），并生成带 sha256 的 `manifest.json`；日常
应用更新只有几百 KB，而不是完整的 20–150 MB 运行时。

验证已安装版本和入口：

```bash
/opt/litearm-agent/venv/bin/python -m pip show litearm-platform-agent
/opt/litearm-agent/venv/bin/litearm-agent --help
```

回滚就是用上一个 wheel 执行同样的命令。完成后重启并检查日志。

## 卸载

```bash
# 停止、禁用并删除 unit 和 /opt/litearm-agent。
# 保留 /etc/litearm-agent/config.yaml 和 /var/lib/litearm-agent。
sudo ./scripts/uninstall.sh

# 同时删除配置（包括 MQTT 凭据）和状态/日志。
sudo ./scripts/uninstall.sh --purge
```

`--yes` 跳过自动化场景的确认。如果前缀存在但没有 `venv/` 目录，必须加
`--force`。服务账号（默认 `litearm`）和它的组不会被删除；确认没有其他程序
使用后手工删除。`--purge` 不会删除 `/var/lib/litearm-agent` 之外的自定义
`agent.state_dir`、预览 TLS 文件以及 `/etc/litearm-agent` 中的其他文件。

## Ubuntu 上的 Python 3.11

`offline-full` 安装包自带 Python 3.11，因此本节只适用于 `online` 安装包或
不含 `runtime/python/` 的安装包。

Ubuntu 22.04 自带 Python 3.10。从 deadsnakes 安装 3.11：

```bash
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository -y ppa:deadsnakes/ppa
sudo apt update
sudo apt install -y python3.11 python3.11-venv
```

Ubuntu 24.04 自带 Python 3.12；解释器已安装，但可能缺少 venv 支持：

```bash
sudo apt install -y python3.12-venv
```

安装脚本优先使用 `python3.11`，然后 `python3.12`/`python3.13`，最后
`python3`；如果找不到 3.11–3.13，会给出这个提示并失败。虚拟环境创建失败时，
安装对应的 `pythonX.Y-venv` 包。

## 安全说明

- YAML 文件包含 MQTT 凭据，可能还包含私有 CA 路径。保持 `0600`，不要提交，
  不要粘贴到工单中。
- 本地控制台只监听回环地址，并使用令牌。通过 SSH 访问；不要暴露 8770 端口。
- 预览服务器按流使用令牌，但需要局域网可达，供平台浏览器使用。用防火墙限制
  在操作员网段，并优先使用 HTTPS。
- 本地控制台的急停是软件急停。物理急停必须随手可及。
- unit 启用以下加固项：`NoNewPrivileges`、`PrivateTmp`、`ProtectSystem=full`、
  `ProtectKernelTunables`、`ProtectKernelModules`、`ProtectControlGroups`、
  `RestrictSUIDSGID`、`UMask=0077`、`LimitNOFILE=65536`，并且只对配置目录
  和 `/var/lib/litearm-agent` 开放写权限（`ReadWritePaths`）。未启用
  `ProtectHome` 和 `PrivateDevices`，以保留默认状态路径、串口和相机的可用性。
- 只有在评审推理安全限位后才设置 `inference.allow_remote_motion: true`；它
  默认为 `false`，启用前 `inference.start` 会被拒绝。

## 故障排查

| 现象 | 检查 |
| --- | --- |
| 服务 `failed` 或反复重启 | `systemctl status litearm-agent`；`journalctl -u litearm-agent -n 100`；`config show` |
| `start request repeated too quickly` | 触发了启动次数限制；修复原因后执行 `sudo systemctl reset-failed litearm-agent`，再启动 |
| 串口权限被拒绝 | `id litearm`、`ls -l /dev/ttyACM*`、`dialout` 组，然后重启 |
| MQTT 无法连接 | Broker 主机/端口/防火墙、`tls` 和 `tls_ca_file`、客户端 ID 冲突 |
| 平台不显示预览 | `preview_host`/`preview_url` 可达、精确的 `preview_origins`、TCP 8765 防火墙、HTTPS 混合内容 |
| 本地控制台打不开 | SSH 隧道、服务 active、`ui.enabled`、8770 端口 |
| `No module named litearm` | 在线安装无法访问 pip 索引，或离线 wheelhouse 缺少 SDK wheel；检查网络/pip 配置，或用完整的 `--wheelhouse` 重新安装 |
| 远程推理或相机预览不可用 | wheel 以 `--core-only` 安装，或 extras 安装失败；在有索引访问或完整 wheelhouse 的情况下不带 `--core-only` 重新安装 |
| 升级后配置异常 | 安装脚本从不覆盖配置；与 `config.example.yaml` 对比，运行 `config show` |

出现权限或 Broker 问题时，排除问题后重启服务并查看日志：

```bash
sudo systemctl restart litearm-agent
sudo journalctl -u litearm-agent -f
```
