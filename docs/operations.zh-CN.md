[English](operations.md) | 简体中文

# 运维手册

本文面向已经完成安装的现场运维人员，说明服务管理、日志、配置备份、升级、卸载、权限和网络配置。第一次安装见 [快速开始](quick-start.zh-CN.md)；故障现象见 [故障排查](troubleshooting.zh-CN.md)。

## 1. 服务与文件布局

Agent 以 `litearm-agent.service` 运行，服务账号是 `litearm`。

| 路径 | 用途 |
| --- | --- |
| `/opt/litearm-agent` | 安装前缀，包含 `venv/` 和 Agent 代码。 |
| `/opt/litearm-agent/venv/bin/litearm-agent` | Agent CLI，也是 systemd 的 `ExecStart`。 |
| `/etc/litearm-agent/config.yaml` | 运行配置，权限 `0600`，所有者为 `litearm`。 |
| `/etc/litearm-agent/` | 配置目录，也可以放预览 TLS 证书和私钥。 |
| `/var/lib/litearm-agent` | 服务账号的主目录和可写状态根目录。 |
| `/var/lib/litearm-agent/.local/state/litearm-agent/` | 默认 `agent.state_dir`；日志在 `logs/agent.jsonl`。 |
| `/etc/systemd/system/litearm-agent.service` | 安装脚本渲染出的 systemd unit。 |

常用命令：

```bash
sudo systemctl status litearm-agent --no-pager
sudo systemctl restart litearm-agent
sudo systemctl stop litearm-agent
sudo systemctl start litearm-agent
sudo systemctl is-active litearm-agent
sudo systemctl is-enabled litearm-agent
sudo systemctl cat litearm-agent
```

`systemctl cat` 显示实际 unit 文件。修改 unit 后执行 `sudo systemctl daemon-reload`，再重启服务。如果服务因启动失败进入 `failed`，日志提示 `start request repeated too quickly`，先修正配置，再执行 `sudo systemctl reset-failed litearm-agent`，然后重新启动。

默认保持 `agent.state_dir` 在 `/var/lib/litearm-agent` 下。unit 只把 `/etc/litearm-agent` 和 `/var/lib/litearm-agent` 显式列入 `ReadWritePaths`；确实需要把状态目录放到其他位置时，确认服务账号有写权限，并在 unit 中增加对应的 `ReadWritePaths`，否则日志和状态写入可能失败。

## 2. 日志

实时查看 systemd 日志：

```bash
sudo journalctl -u litearm-agent -f
sudo journalctl -u litearm-agent --since "30 minutes ago" --no-pager
```

查看结构化 JSONL 日志：

```bash
sudo tail -f /var/lib/litearm-agent/.local/state/litearm-agent/logs/agent.jsonl
```

日志按 5 MB 轮转，保留 5 个备份。每条记录包含时间、级别、logger 和消息；平台命令还会记录 `req`、`reqId`、结果、耗时和错误类型。

日志会脱敏 MQTT 密码、令牌和 URL 查询串，但不要把密码、Bearer Token、签名 URL 或本地控制台令牌主动贴到工单、截图或聊天中。需要提高日志级别时，用 `sudoedit /etc/litearm-agent/config.yaml` 修改 `agent.log_level`（`DEBUG`、`INFO`、`WARNING`、`ERROR`、`CRITICAL`），重启服务后再复现问题；排查完改回 `INFO`。

## 3. 配置备份与恢复

配置文件包含 MQTT 凭据，备份也要按敏感文件处理。

```bash
sudo install -d -m 0700 /root/litearm-backup
sudo cp -a /etc/litearm-agent/config.yaml \
  /root/litearm-backup/config.yaml.$(date +%F-%H%M%S)
```

如果预览 TLS 证书和私钥放在 `/etc/litearm-agent/`，一并备份。恢复时先停止服务，再按原权限安装回去：

```bash
sudo systemctl stop litearm-agent
sudo install -m 0600 -o litearm -g litearm \
  /root/litearm-backup/config.yaml.2026-12-11-120000 \
  /etc/litearm-agent/config.yaml
sudo systemctl start litearm-agent
```

恢复后检查配置可读且凭据已脱敏：

```bash
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  config show --config /etc/litearm-agent/config.yaml
```

`config show` 不会打开串口，但会读取配置并打印绑定信息和脱敏后的连接参数。需要进一步检查硬件时，先停止服务，再运行 `doctor`（见第 9 节）。

## 4. 升级

安装脚本就是受支持的升级路径。准备新 wheel 和对应 `wheelhouse/`，先备份配置，再执行：

```bash
sudo ./scripts/install.sh /path/to/litearm_platform_agent-0.3.1-py3-none-any.whl \
  --wheelhouse ./wheelhouse
```

不传 wheel 时，脚本会在 `dist/`、脚本所在目录和发布包根目录中寻找最新的 `litearm_platform_agent-*.whl`。

升级会更新 `/opt/litearm-agent/venv` 并重启服务，但**不会覆盖**已有的 `/etc/litearm-agent/config.yaml`。确认机械臂不在远程推理中；服务重启会停止当前动作循环。

日常只更新 Agent 自身时，使用应用包即可，不需要重新下载依赖运行时：

```bash
sudo ./scripts/install.sh --app-only \
  /path/to/litearm_platform_agent-<version>-py3-none-any.whl
```

`--app-only` 只替换约 212KB 的 Agent wheel（`pip install --no-deps`），会先停服务、更新后执行 `pip check` 并重启。只有 SDK、numpy、opencv、aiortc 等依赖变化时，才需要使用新的 `runtime-<hash>` wheelhouse 做完整升级。离线运行时可用 `scripts/build_wheelhouse.sh --profile core|inference|vision|full` 生成，并附带 `manifest.json` 用于增量同步。

升级后检查：

```bash
sudo systemctl status litearm-agent --no-pager
sudo journalctl -u litearm-agent -n 80 --no-pager
/opt/litearm-agent/venv/bin/litearm-agent --version
```

需要回滚时，保留上一版 wheel，重新执行安装脚本安装旧 wheel。安装器不保留自动回滚版本；配置兼容性由启动时的配置校验保证，因此升级前的备份很重要。

**不要**用 `pip install -U` 直接改 `/opt/litearm-agent/venv`。这样会绕过 unit 渲染、SDK wheel 安装和配置保护，后续升级和卸载也会不一致。

## 5. 卸载

默认保留配置和状态日志：

```bash
sudo ./scripts/uninstall.sh
```

脚本会停止并禁用服务、删除 unit 和 `/opt/litearm-agent`，保留 `/etc/litearm-agent/config.yaml` 和 `/var/lib/litearm-agent`，并提示确认。自动化场景可以加 `--yes`。

彻底删除配置（包括 MQTT 凭据）和状态日志：

```bash
sudo ./scripts/uninstall.sh --purge
```

`--purge` 会删除配置文件和 `/var/lib/litearm-agent` 状态目录；配置目录中的其他文件（例如预览 TLS 证书）和自定义到其他位置的 `agent.state_dir` 不会自动删除。执行前先备份需要保留的内容。

服务账号 `litearm` 和同名组不会被卸载脚本删除。只有确认没有其他程序使用它们时，才手工删除：

```bash
sudo userdel litearm
sudo groupdel litearm
```

## 6. 权限

安装脚本会创建 `litearm` 账号并加入 `dialout` 和 `video`：

```bash
id litearm
getent group dialout video
```

unit 中还有 `SupplementaryGroups=dialout video`。如果自定义了 `--user`，安装脚本会使用该账号；账号不存在时会创建它，并把它加入两个组。

设备权限检查：

```bash
ls -l /dev/ttyACM* /dev/video* 2>/dev/null
ls -l /dev/serial/by-id/ /dev/v4l/by-id/ 2>/dev/null
```

串口通常属于 `root:dialout`，相机通常属于 `root:video`。如果日志出现 `Permission denied`，确认服务账号在对应组中，然后重启服务：

```bash
sudo usermod -aG dialout,video litearm
sudo systemctl restart litearm-agent
```

**不要**用 `chmod 777` 开放设备节点。需要固定设备名时，使用 `/dev/serial/by-id/` 和 `/dev/v4l/by-id/`，或在 udev 中为特定设备设置稳定的权限和属组。

LiteGrip 通过 CAN 连接时，先确认 CAN 接口已经启用，并按夹爪部署文档检查接口权限。夹爪使能失败时，日志会给出 CAN 链路或权限提示。

同一根串口只能有一个进程打开。运行 `status`、`doctor`、`zero-g` 前先停止服务；旧版客户端、LiteArm Studio 或其他 Agent 也会占用串口。

## 7. 设备身份与 MQTT 会话

平台用设备 ID 和 MQTT 客户端 ID 识别设备：

- `device_name` 是平台设备列表中的显示名。
- `mqtt.robot_id` 是平台分配的设备 ID。
- `mqtt.client_id` 默认是 `GID_robot@@@<robot_id>`，必须与平台配置一致。

本地标题栏、`config show` 和启动日志显示 `设备名称 (设备 ID)`，用来和平台设备列表核对。平台状态响应还会带 `deviceName` 和 `robotId` 扩展字段。

平台只允许同一客户端 ID 保持一个会话。启动本 Agent 前，先停止仍在线的旧客户端；否则旧连接会被踢下线，平台可能短暂显示设备离线。**不要**同时运行两个 Agent 或两个使用同一客户端 ID 的进程。

修改设备名称、设备 ID 或客户端 ID 后，保存配置并重启服务，同时在平台上更新对应设备记录。只改本地显示名不会改变平台绑定；只改客户端 ID 会让平台会话与设备记录不匹配；只改设备 ID 会改变 MQTT 主题，必须同时在平台登记新 ID。

MQTT 断线时，Agent 会停止动作循环并撤销远程运动许可。重新连接后不会自动恢复运动；需要由平台重新执行 `inference.exit`、`inference.prepare`，再 `inference.start`。这是有意的安全行为。

## 8. 预览、局域网与防火墙

预览默认监听 `127.0.0.1:8765`。平台浏览器要直接拉流时，把 `preview_host` 改为 `0.0.0.0`（或机器人主机上平台可达的网卡地址），并把 `preview_url` 设为平台浏览器实际访问的地址。

常见配置：

```yaml
preview_host: "0.0.0.0"
preview_port: 8765
preview_url: "https://<robot-host>:8765"
preview_origins:
  - "https://platform.example.com"
```

- **预览 URL** 必须是平台浏览器可达的地址，不是机器人主机自己的回环地址。
- **允许的来源** 必须是完整、精确的 `scheme://host[:port]`，不要填通配符。
- 平台页面是 HTTPS 时，预览也必须用 HTTPS。配置 `preview_tls_cert` 和 `preview_tls_key`（两个文件必须成对），或在前方放 TLS 终止反向代理，并把 `preview_url` 指向代理的外部 HTTPS 地址。
- 使用反向代理时，必须把 `/preview/{token}/{index}` 转发到本地预览服务；自签名证书需要先在浏览器中信任一次。
- `preview_camera_aliases` 默认把 `wrist`、`right_wrist`、`head` 映射到平台三个固定画面。单相机只填 `wrist`，对应 `left_wrist_camera`。

使用 UFW 时，只对平台网段开放预览端口：

```bash
sudo ufw allow from <platform-network> to any port 8765 proto tcp
sudo ufw status
```

**不要**同时开放 `8770`。`8770` 是本地控制台，只允许回环访问。

三路 `640×480@30` 的 MJPG 流会占用可观的 CPU 和网络带宽。画面卡顿时先降低 **相机帧率** 或分辨率，再检查交换机和无线链路。预览启动失败不会阻止平台控制面运行，但 `cameraStatus` 会变为 `false`。

## 9. 一次性命令与串口所有权

`status`、`doctor`、`zero-g` 和 `config show` 都是一次性命令。除 `config show` 外，它们会打开串口，必须先停止服务：

```bash
sudo systemctl stop litearm-agent
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  status --config /etc/litearm-agent/config.yaml
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  doctor --config /etc/litearm-agent/config.yaml
sudo systemctl start litearm-agent
```

`doctor` 会按配置、许可、串口、连接、使能、固件模式、零重力、故障和 MQTT 的顺序检查。退出码：`0` 正常，`1` 警告，`2` 阻断，`3` 用法或内部错误。`doctor --zero-g` 会实际进入零重力，只有在确认工作区安全并做好支撑时才使用。

**不要**在服务运行时执行这些命令，也不要并发运行两个一次性命令；串口只能有一个所有者。

## 10. 本地控制台安全

- 控制台只监听 `127.0.0.1`、`::1` 或 `localhost`；`ui.host` 填其他地址会在配置加载时被拒绝。
- 每次 Agent 启动都会生成新的访问令牌，并注入它提供的页面。令牌不写入 YAML，也不打印在启动日志中。
- 服务端校验回环 `Host` 头，防止 DNS rebinding。Agent 重启后访问令牌会变化，需要重新打开页面；旧页面会显示未授权。
- 无桌面主机使用 SSH 隧道：

```bash
ssh -L 8770:127.0.0.1:8770 <user>@<robot-host>
```

然后在操作员电脑打开 `http://127.0.0.1:8770/`。

**不要**把控制台绑定到 `0.0.0.0`，不要做反向代理，不要把 `8770` 开放到局域网。控制台可以下发使能、零重力、清除故障和软件急停命令；它的 E-STOP 仍然是软件停止，不是物理急停。

## 11. 模型令牌

模型服务要求 Bearer Token 时，令牌只放在服务进程的环境中。默认变量名是 `ADB_MODEL_API_KEY`，由 `inference.auth_token_env` 指定。

创建仅 root 可读、且位于服务可写配置目录之外的环境文件：

```bash
sudo install -m 0600 -o root -g root /dev/null /etc/litearm-agent.env
sudoedit /etc/litearm-agent.env
```

文件内容：

```text
ADB_MODEL_API_KEY=<token>
```

用 systemd drop-in 加载该文件：

```bash
sudo systemctl edit litearm-agent
```

在编辑器中加入：

```ini
[Service]
EnvironmentFile=/etc/litearm-agent.env
```

保存后执行：

```bash
sudo systemctl daemon-reload
sudo systemctl restart litearm-agent
```

修改令牌后重复 `daemon-reload` 和 `restart`。不要把令牌写进 `/etc/litearm-agent/config.yaml`、命令行参数、工单或日志。模型服务不需要鉴权时跳过本节。`--purge` 卸载不会删除 `/etc/litearm-agent.env`；确定不再使用后手工删除。

## 12. 相关文档

- 第一次安装与首次设置：[快速开始](quick-start.zh-CN.md)。
- MQTT、串口、相机、推理和本地控制台的故障现象：[故障排查](troubleshooting.zh-CN.md)。
- 安装脚本参数和目录布局：[部署说明](../deploy/README.zh-CN.md)。
