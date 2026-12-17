[English](operations.md) | 简体中文

本文面向现场运维人员，说明桌面应用的布局、日志、备份、升级、卸载、权限和
网络配置。第一次安装见[快速开始](quick-start.zh-CN.md)；故障现象见
[故障排查](troubleshooting.zh-CN.md)。

# 运维手册

## 1. 桌面应用与文件布局

Agent 以 LiteArm Agent 桌面应用（`litearm-agent-desktop`）形式运行，使用当前
登录的桌面用户身份。软件包与无桌面版服务并存安装，不启动 systemd unit。

| 路径 | 用途 |
| --- | --- |
| `/usr/lib/litearm-agent-desktop/` | 应用包，包含自带的 CPython 运行时、SDK、扩展和遥操运行时。 |
| `/usr/bin/litearm-agent-desktop` | 启动器；转发 `--config`、`--fake`、`--mqtt-paused` 等参数。 |
| `/usr/share/applications/litearm-agent.desktop` | 应用菜单项（**LiteArm Agent**）。 |
| `/usr/share/icons/hicolor/256x256/apps/litearm-agent.png` | 应用图标。 |
| `/lib/udev/rules.d/92-litearm-desktop-can.rules` | 在安装和插入 USB 时把匹配的复合 CAN 适配器以 1 Mbit/s 拉起；活动中的总线保持不变。 |
| `~/.config/litearm-agent/config.yaml` | 当前用户的配置，权限 `0600`；忽略 `/etc/litearm-agent/config.yaml`。 |
| `~/.config/litearm-agent/` | 当前用户的配置目录；也可以放预览 TLS 文件。 |
| `~/.local/state/litearm-agent/` | 默认 `agent.state_dir`（或 `$XDG_STATE_HOME/litearm-agent`）；日志在 `logs/agent.jsonl`。 |

常用命令：

```bash
litearm-agent-desktop
dpkg-query -W -f='${Version}\n' litearm-agent-desktop
```

从应用菜单或启动器启动应用。关闭窗口时会弹出确认框（默认选择取消）；确认后
关闭窗口并停止由该窗口启动的 Agent。点击配置页底部的 **立即重启** 会以相同
启动参数替换桌面进程，并重新加载已保存的配置。

**不要**在同一机械臂或本地 UI 端口上同时运行桌面应用和无桌面版的
`litearm-agent` systemd 服务。

## 2. 日志

桌面控制台提供日志抽屉（**日志**）和诊断包导出（**诊断包**）。Agent 同时把
JSONL 日志写入 `~/.local/state/litearm-agent/logs/agent.jsonl`：

```bash
tail -f ~/.local/state/litearm-agent/logs/agent.jsonl
grep -i mqtt ~/.local/state/litearm-agent/logs/agent.jsonl | tail -n 50
```

JSONL 日志按 5 MB 轮转，保留 5 个备份。记录包含时间、级别、logger 和消息；
平台命令还会记录 `req`、`reqId`、结果、耗时和错误类型。日志会脱敏 MQTT
密码、令牌和 URL 查询串。诊断包导出会下载一个 ZIP，包含运行日志、脱敏配置
摘要、设备状态及目录权限。

不要把密码、Bearer Token、签名 URL 或控制台令牌贴到工单、截图或聊天中。
需要提高日志级别时，在配置中设置 `agent.log_level`（`DEBUG`、`INFO`、
`WARNING`、`ERROR`、`CRITICAL`），点击 **立即重启**，排查完改回 `INFO`。

## 3. 配置备份与恢复

配置包含 MQTT 凭据，备份按敏感文件处理。

```bash
install -d -m 0700 ~/litearm-backup
cp -a ~/.config/litearm-agent/config.yaml \
  ~/litearm-backup/config.yaml.$(date +%F-%H%M%S)
```

预览 TLS 证书和私钥在 `~/.config/litearm-agent/` 时一并备份。恢复时先关闭
桌面应用，按原权限安装文件，再重新启动 **LiteArm Agent**：

```bash
install -m 0600 \
  ~/litearm-backup/config.yaml.2026-12-11-120000 \
  ~/.config/litearm-agent/config.yaml
litearm-agent-desktop
```

应用启动后，在控制台确认恢复的配置值。

## 4. 升级

升级前先退出客户端。校验新软件包后安装：

```bash
grep "litearm-agent-desktop_<version>_amd64.deb" SHA256SUMS | sha256sum -c -
sudo apt install ./litearm-agent-desktop_<version>_amd64.deb
```

升级会替换 `/usr/lib/litearm-agent-desktop/`，并保留
`~/.config/litearm-agent/config.yaml`。不要在远程推理运行中升级；关闭应用会
停止动作循环。

检查：

```bash
dpkg-query -W -f='${Version}\n' litearm-agent-desktop
```

然后启动 **LiteArm Agent**，在控制台确认设备。回滚时用
`sudo apt install ./litearm-agent-desktop_<previous-version>_amd64.deb` 安装
上一个版本。包管理器不保留自动回滚版本，升级前先备份配置。

## 5. 卸载

```bash
sudo apt remove litearm-agent-desktop
```

卸载软件包会删除应用包、启动器、菜单项、图标和 udev 规则；当前 CAN 总线状态
保持不变。`apt remove` 不会删除用户目录下的文件。不再需要时手工删除；配置中
可能包含 MQTT 凭据和预览 TLS 密钥：

```bash
rm -rf ~/.config/litearm-agent ~/.local/state/litearm-agent
```

## 6. 权限

桌面应用以当前登录的桌面用户身份运行。访问机械臂串口（`dialout`）和相机
（`video`）需要对应权限：

```bash
id
getent group dialout video
ls -l /dev/ttyACM* /dev/video* 2>/dev/null
ls -l /dev/serial/by-id/ /dev/v4l/by-id/ 2>/dev/null
```

串口通常属于 `root:dialout`，相机通常属于 `root:video`。出现
`Permission denied` 时，把当前用户加入对应组，然后注销并重新登录，让桌面会话
获得新组权限：

```bash
sudo usermod -aG dialout,video "$USER"
```

软件包的 udev 规则 `/lib/udev/rules.d/92-litearm-desktop-can.rules` 会在安装和
插入 USB 时把匹配的复合 CAN 适配器以 1 Mbit/s 拉起；活动中的总线保持不变。

**不要**对设备节点使用 `chmod 777`。需要稳定名称和权限时使用 by-id 路径或
udev 规则。同一根串口只能有一个进程打开；其他客户端或工具使用机械臂前先关闭
桌面应用。

## 7. 设备身份与 MQTT 会话

- `device_name` 是平台显示名。
- `mqtt.robot_id` 是平台设备 ID。
- `mqtt.client_id` 默认 `GID_robot@@@<robot_id>`，必须与平台一致。

本地标题栏和启动日志显示 `设备名称 (设备 ID)`。平台只允许同一客户端 ID 一个
会话；启动本 Agent 前停止旧客户端。

MQTT 断线时，Agent 停止动作循环并撤销远程运动许可。重新连接不会自动恢复
运动；平台需要重新执行 `inference.exit`、`inference.prepare`，再执行
`inference.start`。

## 8. 预览、局域网与防火墙

预览默认监听 `127.0.0.1:8765`。端口被占用时，自动预览会依次尝试 8765 到
8769；设置 `preview_port` 或 `preview_url` 会关闭这一回退。平台浏览器直接
拉流时，在 `~/.config/litearm-agent/config.yaml` 中把 `preview_host` 设为
可达地址，并把 `preview_url` 设为平台浏览器实际使用的地址：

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

## 9. 启动参数、重启与关闭

从应用菜单或运行 `litearm-agent-desktop` 启动。启动器会把参数转发给应用：

```bash
litearm-agent-desktop --config /path/to/config.yaml
litearm-agent-desktop --fake --mqtt-paused
```

桌面模式按以下顺序解析配置：`--config`、`$LITEARM_AGENT_CONFIG`（指定的文件
不存在时报错）、`~/.config/litearm-agent/config.yaml`、内置默认值。它忽略
`/etc/litearm-agent/config.yaml`。

在控制台点击 **立即重启** 会以相同启动参数替换进程，并重新加载已保存的配置。
关闭窗口时会弹出确认框（默认选择取消），确认后停止由该窗口启动的 Agent。

**不要**在同一机械臂或本地 UI 端口上同时运行桌面应用和无桌面版的
`litearm-agent` systemd 服务。

## 10. 本地控制台安全

- 控制台只监听 `127.0.0.1`、`::1` 或 `localhost`。
- 每次 Agent 启动都会生成新的访问令牌；令牌不写入 YAML，也不打印在日志中。
- 服务端校验回环 `Host` 头，防止 DNS rebinding。
- 桌面窗口内嵌控制台；需要时在机器人主机上用浏览器打开
  `http://127.0.0.1:8770/`。

**不要**把控制台绑定到 `0.0.0.0`、放在反向代理后，或把 `8770` 开放到
局域网。本系统没有物理急停；它的 E-STOP 是软件停止，不切断电源。

## 11. 模型令牌

模型服务要求 Bearer Token 时，只放在桌面应用的进程环境中，变量名由
`inference.auth_token_env` 指定（默认 `LITEARM_MODEL_API_KEY`）。桌面应用
没有 systemd unit 或环境文件。可以在终端中带该变量启动：

```bash
LITEARM_MODEL_API_KEY=<token> litearm-agent-desktop
```

从菜单启动时，在打开 **LiteArm Agent** 前在桌面会话环境中设置
`LITEARM_MODEL_API_KEY`。更换令牌后退出应用并重新启动。

不要把令牌写入 YAML、命令行参数、工单、截图或日志。

## 12. 相关文档

- 首次安装与设置：[快速开始](quick-start.zh-CN.md)。
- 故障现象：[故障排查](troubleshooting.zh-CN.md)。
