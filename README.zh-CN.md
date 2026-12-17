[English](README.md) | 简体中文

LiteArm Platform Agent 是 Linux 桌面应用，用于把 LiteArm 机械臂和可选的
LiteGrip 夹爪接入 LiteArm 平台：通过 USB CDC 独占机械臂，使用 MQTT 接入 LiteArm
平台，执行远程推理生命周期和本地安全检查，并提供仅监听回环地址的本地控制台
和可选的相机预览。

# LiteArm Platform Agent

LiteArm 平台是主操作界面；本地控制台用于主机侧配置、状态查看、维护、相机预览和
软件急停。

## 下载

安装包发布在
[Releases 页面](https://github.com/nexform-tech/litearm-platform-agent-releases/releases)。
每个版本提供：

| 资产 | 用途 |
| --- | --- |
| `litearm-agent-desktop_<版本>_amd64.deb` | 适用于 Ubuntu x86_64 的 LiteArm Agent 桌面安装包。 |
| `litearm-agent-desktop_<版本>_amd64.deb.sha256` | `.deb` 文件的 SHA-256 校验文件。 |
| `SHA256SUMS` | 该版本所有资产的校验和。 |

桌面安装包取代原来的 `online` 和 `offline-full` tar.gz 安装包，这两种安装包
不再发布。无头 systemd 服务的安装脚本不在客户安装包内。

## 环境要求

- Ubuntu 22.04/24.04 x86_64，带桌面会话。
- 安装包依赖：`libc6 (>= 2.35)`、`gir1.2-webkit2-4.1`（系统 WebKitGTK）、
  `iproute2` 和 `udev`。
- 安装包自带 CPython 运行时、LiteArm SDK、`inference`、`vision`、`record`、
  `teleop` 扩展和遥操作运行时，不需要系统 Python。
- 机械臂通过 USB CDC 连接；相机出现在 `/dev/v4l/by-id/`；使用 LiteGrip 时
  需要 CAN 接口。安装的 udev 规则会在安装时和插入 USB 时把匹配的复合 CAN
  适配器设置为 1 Mbit/s。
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

也可以从应用菜单启动 **LiteArm Agent**。

安装包会安装：

- `/usr/lib/litearm-agent-desktop/`：应用运行包。
- `/usr/bin/litearm-agent-desktop`：启动器。
- `/usr/share/applications/litearm-agent.desktop`：桌面入口。
- `/usr/share/icons/hicolor/256x256/apps/litearm-agent.png`：应用图标。
- `/lib/udev/rules.d/92-litearm-desktop-can.rules`：CAN 适配器规则，卸载时移除。

## 首次配置

使用桌面窗口，或在本地浏览器打开 `http://127.0.0.1:8770/`，按首次设置清单填写
设备绑定、平台 MQTT、机械臂串口、相机和平台推理。

桌面模式按用户保存配置到 `~/.config/litearm-agent/config.yaml`，并忽略
`/etc/litearm-agent/config.yaml`。配置文件保持 `0600` 权限；它可能包含 MQTT
凭据。保存需要重启的更改后，使用控制台的重启操作，它会替换进程并重新加载已保存
的配置。

关闭窗口时会弹出确认（默认取消），确认后停止由该窗口启动的 Agent。不要在同一
机械臂或本地 UI 端口上同时运行桌面应用和无头 systemd 服务。

## 验证

- 确认安装包已安装：`dpkg -s litearm-agent-desktop`。
- 在终端运行 `litearm-agent-desktop` 可查看启动诊断；本地控制台应能通过
  `http://127.0.0.1:8770/` 访问。
- 在控制台检查 **MQTT**、**推理**和**机械臂** 徽标以及首次设置清单。
- 使用 LiteGrip 时，确认 CAN 接口处于 UP 状态（`ip link show`）。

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

卸载会移除 udev 规则，并保持当前 CAN 总线状态不变。

## 文档

客户文档在本仓库中以中英文维护：

- [文档索引](docs/index.zh-CN.md)
- [安装](docs/setup.zh-CN.md)
- [部署说明](deploy/README.zh-CN.md)
- [快速开始](docs/quick-start.zh-CN.md)
- [运维手册](docs/operations.zh-CN.md)
- [故障排查](docs/troubleshooting.zh-CN.md)

## 许可证

专有且保密，详见 [LICENSE](LICENSE)；访问本软件不授予任何许可或所有权。请勿在
工单和日志中写入 MQTT 密码、模型 Token 或带签名的 URL。
