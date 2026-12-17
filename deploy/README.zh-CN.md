[English](README.md) | 简体中文

# LiteArm Platform Agent：桌面安装包部署

本指南介绍如何在带桌面会话的 Ubuntu 22.04/24.04 x86_64 机器人主机上安装
LiteArm Agent 桌面安装包（`litearm-agent-desktop_<版本>_amd64.deb`）。Agent
通过 USB CDC 独占机械臂，使用 MQTT 接入 LiteArm 平台，并通过桌面窗口提供仅监听
回环地址的本地控制台和可选的相机预览。首次设置见
[快速开始](../docs/quick-start.zh-CN.md)。

桌面安装包取代原来的 `online` 和 `offline-full` tar.gz 安装包。无头 systemd
服务的安装脚本不在客户安装包内。

## 前置条件

- Ubuntu 22.04/24.04 x86_64，带桌面会话。
- 机器人主机上的 root 或 `sudo` 权限，用于安装安装包。
- 安装包依赖：`libc6 (>= 2.35)`、`gir1.2-webkit2-4.1`（系统 WebKitGTK）、
  `iproute2` 和 `udev`。缺失时 `apt` 会自动安装。
- 安装包自带 CPython 运行时、LiteArm SDK、`inference`、`vision`、`record`、
  `teleop` 扩展和遥操作运行时，不需要系统 Python。
- 机械臂通过 USB CDC 连接；使用预览时相机位于 `/dev/v4l/by-id/`。
- 使用 LiteGrip 时需要 CAN 接口；安装包的 udev 规则会把匹配的复合 CAN 适配器
  设置为 1 Mbit/s。
- 主机能访问 MQTT Broker 和 LiteArm 平台。

## 安装

把 `VERSION` 设为 Release 页面显示的版本，下载安装包和校验文件，校验后安装：

```bash
VERSION=<版本>
BASE="https://github.com/nexform-tech/litearm-platform-agent-releases/releases/download/v${VERSION}"
curl -fLO "${BASE}/litearm-agent-desktop_${VERSION}_amd64.deb"
curl -fLO "${BASE}/SHA256SUMS"
grep "litearm-agent-desktop_${VERSION}_amd64.deb" SHA256SUMS | sha256sum -c -
sudo apt install ./litearm-agent-desktop_${VERSION}_amd64.deb
litearm-agent-desktop
```

Release 还提供
`litearm-agent-desktop_<版本>_amd64.deb.sha256` 校验文件，用于单独校验安装包：

```bash
sha256sum -c litearm-agent-desktop_${VERSION}_amd64.deb.sha256
```

可以在终端运行 `litearm-agent-desktop` 启动，也可以从应用菜单的
**LiteArm Agent** 入口启动。启动器会转发 `--fake`、`--mqtt-paused` 等参数。

## 安装布局

| 路径 | 用途 |
| --- | --- |
| `/usr/lib/litearm-agent-desktop/` | 应用运行包，包含自带的 CPython 运行时、SDK 和扩展。 |
| `/usr/lib/litearm-agent-desktop/litearm-agent-desktop` | 冻结的启动器，执行 `litearm-agent run --desktop`。 |
| `/usr/bin/litearm-agent-desktop` | `PATH` 上的启动器封装。 |
| `/usr/share/applications/litearm-agent.desktop` | 桌面入口（`Name=LiteArm Agent`）。 |
| `/usr/share/icons/hicolor/256x256/apps/litearm-agent.png` | 应用图标。 |
| `/lib/udev/rules.d/92-litearm-desktop-can.rules` | CAN 适配器 udev 规则，卸载时移除。 |
| `~/.config/litearm-agent/config.yaml` | 按用户保存的配置，权限 `0600`。 |
| `~/.local/state/litearm-agent` | 默认的按用户状态目录（`agent.state_dir`）。 |

## 首次运行与启动

1. 从应用菜单启动 **LiteArm Agent**，或运行 `litearm-agent-desktop`。
2. 桌面窗口内托管本地控制台 `http://127.0.0.1:8770/`；应用运行时也可以在本地
   浏览器打开同一地址。控制台只监听回环地址。
3. 按[快速开始](../docs/quick-start.zh-CN.md)完成首次设置清单：设备绑定、
   平台 MQTT、机械臂串口、相机和平台推理。
4. 逐组保存。页面提示需要重启时，使用控制台的重启操作；它会释放设备，用相同
   启动参数替换桌面进程，并重新加载已保存的配置。

关闭窗口时会弹出确认（默认取消）。确认后关闭窗口，并停止由该窗口启动的 Agent。

不要在同一机械臂或本地 UI 端口上同时运行桌面应用和无头 systemd 服务；串口和
本地控制台只能由一个进程占用。

## 配置

桌面模式按用户将配置保存在 `~/.config/litearm-agent/config.yaml`，并忽略
`/etc/litearm-agent/config.yaml`。配置按以下顺序解析：

1. 显式 `--config`；
2. `$LITEARM_AGENT_CONFIG`（指定的文件不存在会报错）；
3. 存在时使用 `~/.config/litearm-agent/config.yaml`；
4. 内置默认值，保存时写入 `~/.config/litearm-agent/config.yaml`。

从桌面控制台保存配置时，只会写入用户文件（或显式/环境变量指定的路径），不会
写入系统服务文件。配置文件保持 `0600` 权限；它可能包含 MQTT 凭据：

```bash
chmod 600 ~/.config/litearm-agent/config.yaml
```

最低字段：

```yaml
device_name: "REPLACE_DEVICE_NAME"

mqtt:
  broker_host: "broker.example.internal"
  broker_port: 1883
  robot_id: "REPLACE_DEVICE_ID"
  client_id: "GID_robot@@@REPLACE_DEVICE_ID"
  username: "REPLACE_USER"
  password: "REPLACE_PASSWORD"
  tls: false
  tls_ca_file: ""

agent:
  platform: "mqtt"
  state_dir: "~/.local/state/litearm-agent"
```

`device_name` 是平台显示名；`mqtt.robot_id` 是平台设备 ID。同一个
`client_id` 只能有一个 MQTT 客户端。全部支持的字段（包括相机、预览、机械臂和
推理设置）见 [`config.example.yaml`](../config.example.yaml)。

在控制台中的配置修改会立即保存；页面提示需要重启时，使用控制台的重启操作。
也可以退出客户端，编辑 `~/.config/litearm-agent/config.yaml` 后重新启动。

本地控制台、相机预览、权限、日志和推理令牌见
[运维手册](../docs/operations.zh-CN.md)。

## CAN 与 udev

`.deb` 安装 `/lib/udev/rules.d/92-litearm-desktop-can.rules`。规则会在安装时
和插入 USB 时检查已连接的 STM32 CDC + SocketCAN 复合适配器：

- 匹配的 DOWN 总线会以 1 Mbit/s 启用；
- 已处于活动状态的总线保持不变；
- 卸载安装包时移除规则，并保持当前总线状态不变。

启用 LiteGrip 前确认接口处于 UP 状态：

```bash
ip link show
```

如有需要，重新加载规则并重新插入适配器：

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

## 升级与卸载

升级前先退出客户端。下载新版本安装包和校验文件，校验后覆盖安装：

```bash
VERSION=<新版本>
BASE="https://github.com/nexform-tech/litearm-platform-agent-releases/releases/download/v${VERSION}"
curl -fLO "${BASE}/litearm-agent-desktop_${VERSION}_amd64.deb"
curl -fLO "${BASE}/SHA256SUMS"
grep "litearm-agent-desktop_${VERSION}_amd64.deb" SHA256SUMS | sha256sum -c -
sudo apt install ./litearm-agent-desktop_${VERSION}_amd64.deb
```

升级会保留按用户保存的配置。卸载应用：

```bash
sudo apt remove litearm-agent-desktop
```

卸载会移除 udev 规则，并保持当前 CAN 总线状态不变。备份说明见
[运维手册](../docs/operations.zh-CN.md)。

## 运维

- **本地控制台**：`http://127.0.0.1:8770/`，仅监听回环地址。不要暴露 8770。
- **预览端口**：地址冲突时自动预览按顺序尝试 `8765` 到 `8769` 端口。设置
  `preview_port` 或 `preview_url` 会关闭该回退。
- **重启**：控制台重启会用相同启动参数替换桌面进程，并重新加载已保存的配置。
- **关闭行为**：关闭窗口时会弹出确认（默认取消），确认后停止由该窗口启动的
  Agent。
- **诊断**：在终端运行 `litearm-agent-desktop` 查看启动和运行输出。
- **与无头服务共存**：不要在同一机械臂或本地 UI 端口上同时运行桌面应用和无头
  systemd 服务。

## 安全

- `~/.config/litearm-agent/config.yaml` 保持 `0600`；它包含 MQTT 凭据。
- 本地控制台只监听回环地址，不要暴露 8770。
- 预览服务器在局域网可达；用防火墙限制在操作员网段，并优先使用 HTTPS。
- 本系统没有物理急停。软件急停只停止运动，不切断电源。
- 只有在评审推理安全限位后才设置 `inference.allow_remote_motion: true`。

## 故障排查

| 现象 | 检查 |
| --- | --- |
| 应用无法启动或窗口空白 | 在终端运行 `litearm-agent-desktop`；确认 Ubuntu 22.04+ x86_64、`gir1.2-webkit2-4.1` 和桌面会话 |
| 串口权限被拒绝 | `id`、`ls -l /dev/ttyACM*`、是否在 `dialout` 组；修改组后重新登录 |
| LiteGrip CAN 接口处于 DOWN | `ip link show`；检查 `/lib/udev/rules.d/92-litearm-desktop-can.rules`，重新加载 udev 并重新插入适配器 |
| MQTT 无法连接 | Broker 主机/端口/防火墙、`tls` 和 `tls_ca_file`、客户端 ID 冲突 |
| 本地控制台无法打开 | 其他 Agent 或无头服务占用了 8770 端口；检查桌面进程是否在运行 |
| 预览端口冲突 | 未设置 `preview_port` 或 `preview_url` 时，自动预览会回退到 8765–8769 |
| 远程推理或预览不可用 | 确认已安装的安装包和配置；检查控制台徽标和日志 |
| 配置未生效 | 桌面应用读取 `~/.config/litearm-agent/config.yaml`，忽略 `/etc/litearm-agent/config.yaml` |
| 升级后配置丢失 | `apt install` 会保留用户配置；与 `config.example.yaml` 对比 |

出现权限或 Broker 问题时，修复原因后在控制台重启应用，或退出后重新运行
`litearm-agent-desktop`。按现象逐项检查见
[故障排查手册](../docs/troubleshooting.zh-CN.md)。
