[English](operations.md) | 简体中文

本文面向现场运维人员，说明服务管理、日志、备份、升级、卸载、权限和网络
配置。第一次安装见[快速开始](quick-start.zh-CN.md)；故障现象见
[故障排查](troubleshooting.zh-CN.md)。

# 运维手册

## 1. 服务与文件布局

Agent 以 `litearm-agent.service` 运行，服务账号是 `litearm`。

| 路径 | 用途 |
| --- | --- |
| `/opt/litearm-agent` | 安装前缀，包含 `venv/` 和 Agent 代码。 |
| `/opt/litearm-agent/venv/bin/litearm-agent` | Agent CLI 和 systemd 的 `ExecStart`。 |
| `/etc/litearm-agent/config.yaml` | 运行配置，权限 `0600`。 |
| `/etc/litearm-agent/` | 配置目录；也可以放预览 TLS 文件。 |
| `/var/lib/litearm-agent` | 服务账号主目录和可写状态根目录。 |
| `/var/lib/litearm-agent/.local/state/litearm-agent/` | 默认 `agent.state_dir`；日志在 `logs/agent.jsonl`。 |
| `/etc/systemd/system/litearm-agent.service` | 安装后的 unit。 |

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

修改 unit 后执行 `sudo systemctl daemon-reload` 并重启。如果启动失败并提示
`start request repeated too quickly`，修复原因后执行
`sudo systemctl reset-failed litearm-agent`，再重新启动。

`agent.state_dir` 保持默认的 `/var/lib/litearm-agent`。unit 只对
`/etc/litearm-agent` 和 `/var/lib/litearm-agent` 开放写权限；其他状态路径
需要匹配的 `ReadWritePaths`。

## 2. 日志

```bash
sudo journalctl -u litearm-agent -f
sudo journalctl -u litearm-agent --since "30 minutes ago" --no-pager
sudo tail -f /var/lib/litearm-agent/.local/state/litearm-agent/logs/agent.jsonl
```

JSONL 日志按 5 MB 轮转，保留 5 个备份。记录包含时间、级别、logger 和消息；
平台命令还会记录 `req`、`reqId`、结果、耗时和错误类型。日志会脱敏 MQTT
密码、令牌和 URL 查询串。

不要把密码、Bearer Token、签名 URL 或控制台令牌贴到工单、截图或聊天中。
需要提高日志级别时，在配置中设置 `agent.log_level`（`DEBUG`、`INFO`、
`WARNING`、`ERROR`、`CRITICAL`），重启服务，排查完改回 `INFO`。

## 3. 配置备份与恢复

配置包含 MQTT 凭据，备份按敏感文件处理。

```bash
sudo install -d -m 0700 /root/litearm-backup
sudo cp -a /etc/litearm-agent/config.yaml \
  /root/litearm-backup/config.yaml.$(date +%F-%H%M%S)
```

预览 TLS 证书和私钥在 `/etc/litearm-agent/` 时一并备份。恢复时先停止服务，
再按原权限安装：

```bash
sudo systemctl stop litearm-agent
sudo install -m 0600 -o litearm -g litearm \
  /root/litearm-backup/config.yaml.2026-12-11-120000 \
  /etc/litearm-agent/config.yaml
sudo systemctl start litearm-agent
```

检查恢复后的配置：

```bash
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  config show --config /etc/litearm-agent/config.yaml
```

`config show` 不打开串口，并会对凭据脱敏。

## 4. 升级

安装脚本是受支持的升级路径。准备新 wheel 和对应的 `wheelhouse/`，备份配置，
然后执行：

```bash
sudo ./scripts/install.sh /path/to/litearm_platform_agent-0.3.2-py3-none-any.whl \
  --wheelhouse ./wheelhouse
```

升级会更新 `/opt/litearm-agent/venv` 并重启服务，但不会覆盖已有配置。不要
在远程推理运行中升级；重启会停止动作循环。

只更新 Agent 自身时：

```bash
sudo ./scripts/install.sh --app-only \
  /path/to/litearm_platform_agent-<version>-py3-none-any.whl
```

`--app-only` 停止服务，只替换 Agent wheel，执行 `pip check`，然后重启。SDK
或 inference/vision 依赖变化时使用完整升级。

检查：

```bash
sudo systemctl status litearm-agent --no-pager
sudo journalctl -u litearm-agent -n 80 --no-pager
/opt/litearm-agent/venv/bin/litearm-agent --version
```

回滚时用上一个 wheel 重新运行安装脚本。安装脚本不保留自动回滚版本，升级前
先备份。

**不要**直接对虚拟环境执行 `pip install -U`；它会绕过 unit 渲染、SDK 安装
和配置保护。

## 5. 卸载

```bash
# 停止并删除服务和 /opt/litearm-agent，保留配置和状态。
sudo ./scripts/uninstall.sh

# 同时删除配置（包括 MQTT 凭据）和状态。
sudo ./scripts/uninstall.sh --purge
```

`--yes` 跳过确认。`litearm` 账号和组不会被删除；确认没有其他程序使用后
手工删除。`--purge` 不会删除自定义的 `agent.state_dir`、预览 TLS 文件或
`/etc/litearm-agent` 中的其他文件。

## 6. 权限

安装脚本创建 `litearm`，并加入 `dialout` 和 `video`：

```bash
id litearm
getent group dialout video
ls -l /dev/ttyACM* /dev/video* 2>/dev/null
ls -l /dev/serial/by-id/ /dev/v4l/by-id/ 2>/dev/null
```

串口通常属于 `root:dialout`，相机通常属于 `root:video`。出现
`Permission denied` 时，把服务账号加入对应组并重启：

```bash
sudo usermod -aG dialout,video litearm
sudo systemctl restart litearm-agent
```

**不要**对设备节点使用 `chmod 777`。需要稳定名称和权限时使用 by-id 路径或
udev 规则。同一根串口只能有一个进程打开；运行 `status`、`doctor`、
`zero-g` 前停止服务。

## 7. 设备身份与 MQTT 会话

- `device_name` 是平台显示名。
- `mqtt.robot_id` 是平台设备 ID。
- `mqtt.client_id` 默认 `GID_robot@@@<robot_id>`，必须与平台一致。

本地标题栏、`config show` 和启动日志显示 `设备名称 (设备 ID)`。平台只允许
同一客户端 ID 一个会话；启动本 Agent 前停止旧客户端。

MQTT 断线时，Agent 停止动作循环并撤销远程运动许可。重新连接不会自动恢复
运动；平台需要重新执行 `inference.exit`、`inference.prepare`，再执行
`inference.start`。

## 8. 预览、局域网与防火墙

预览默认监听 `127.0.0.1:8765`。平台浏览器直接拉流时，把 `preview_host`
设为可达地址，并把 `preview_url` 设为平台浏览器实际使用的地址：

```yaml
preview_host: "0.0.0.0"
preview_port: 8765
preview_url: "https://<robot-host>:8765"
preview_origins:
  - "https://platform.example.com"
```

- `preview_url` 必须能被平台浏览器访问，不能是回环地址。
- `preview_origins` 必须是精确的 `scheme://host[:port]`，不能使用通配符。
- 平台页面是 HTTPS 时，预览也必须使用 HTTPS。成对设置 `preview_tls_cert`
  和 `preview_tls_key`，或在反向代理中终止 TLS。
- 使用反向代理时，把 `/preview/{token}/{index}` 转发到预览服务，并在浏览器
  中信任自签名证书。

只对平台网段开放端口：

```bash
sudo ufw allow from <platform-network> to any port 8765 proto tcp
sudo ufw status
```

**不要**开放 `8770`；本地控制台只允许回环访问。三路 `640×480@30` 的 MJPG
流会占用可观的 CPU 和网络带宽；画面卡顿时先降低帧率或分辨率。

## 9. 一次性命令

`status`、`doctor`、`zero-g` 和 `config show` 是一次性命令。除
`config show` 外，它们会打开串口；先停止服务：

```bash
sudo systemctl stop litearm-agent
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  status --config /etc/litearm-agent/config.yaml
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  doctor --config /etc/litearm-agent/config.yaml
sudo systemctl start litearm-agent
```

`doctor` 按配置、许可、串口、连接、使能、固件模式、零重力、故障和 MQTT
的顺序检查。退出码：`0` 正常，`1` 警告，`2` 阻断，`3` 用法或内部错误。
`doctor --zero-g` 会实际进入零重力；只在工作区安全且机械臂有支撑时使用。

## 10. 本地控制台安全

- 控制台只监听 `127.0.0.1`、`::1` 或 `localhost`。
- 每次 Agent 启动都会生成新的访问令牌；令牌不写入 YAML，也不打印在日志中。
- 服务端校验回环 `Host` 头，防止 DNS rebinding。
- 无桌面主机使用 `ssh -L 8770:127.0.0.1:8770 <user>@<robot-host>`。

**不要**把控制台绑定到 `0.0.0.0`、放在反向代理后，或把 `8770` 开放到
局域网。本系统没有物理急停；它的 E-STOP 是软件停止，不切断电源。

## 11. 模型令牌

模型服务要求 Bearer Token 时，只放在服务进程的环境中，变量名由
`inference.auth_token_env` 指定（默认 `LITEARM_MODEL_API_KEY`）。

```bash
sudo install -m 0600 -o root -g root /dev/null /etc/litearm-agent.env
sudoedit /etc/litearm-agent.env
```

加入 `LITEARM_MODEL_API_KEY=<token>`，然后用 systemd drop-in 加载：

```bash
sudo systemctl edit litearm-agent
```

```ini
[Service]
EnvironmentFile=/etc/litearm-agent.env
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart litearm-agent
```

不要把令牌写入 YAML、命令行参数、工单或日志。`--purge` 不会删除
`/etc/litearm-agent.env`。

## 12. 相关文档

- 首次安装与设置：[快速开始](quick-start.zh-CN.md)。
- 故障现象：[故障排查](troubleshooting.zh-CN.md)。
- 安装脚本参数：[部署说明](../deploy/README.zh-CN.md)。
