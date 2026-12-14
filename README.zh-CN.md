[English](README.md) | 简体中文

LiteArm Platform Agent 是无头、只负责控制的 LiteArm 机械臂平台代理：通过
USB CDC 独占机械臂，使用 MQTT 接入 LiteArm 平台，执行远程推理生命周期和本地
安全检查，并提供仅监听回环地址的本地控制台和可选的相机预览。可选的
LiteGrip 夹爪通过 CAN 接入。

# LiteArm Platform Agent

LiteArm 平台是主操作界面；本地控制台用于主机侧配置、状态查看、维护、相机预览和
软件急停。

## 下载

安装包发布在
[Releases 页面](https://github.com/nexform-tech/litearm-platform-agent-releases/releases)。
每个版本提供：

| 资产 | wheelhouse | 安装时依赖 | 适用场景 |
| --- | --- | --- | --- |
| `litearm-platform-agent-<版本>-online.tar.gz` | 无 | 系统 Python 3.11–3.13，以及访问配置的 Python 包索引（默认 PyPI） | 机器人主机已有 Python 3.11–3.13，并且可以访问包索引。 |
| `litearm-platform-agent-<版本>-linux-x86_64-py311-offline-full.tar.gz` | 完整（`inference` + `vision`） | 不需要网络，也不需要系统 Python；包内自带 Python 3.11 | 机器人主机没有 Python 3.11–3.13、无法访问包索引，或现场不能联网。 |
| `SHA256SUMS` | — | — | 校验该版本的所有资产。 |

离线 wheelhouse 只适用于一个 Python 版本。`offline-full` 包内自带 CPython
3.11 运行时，Ubuntu 22.04 主机不需要额外安装新版 Python。`offline-core`
（仅机械臂）和 `offline-inference`（无相机）可以按现场需要，用包内
`scripts/build_wheelhouse.sh` 构建。

## 环境要求

- Ubuntu 22.04/24.04 x86_64，使用 systemd。
- `online`：机器人主机需要 Python 3.11–3.13。
- `offline-full`：不需要系统 Python，包内自带 Python 3.11。
- 机械臂通过 USB CDC 连接；相机出现在 `/dev/v4l/by-id/`；使用 LiteGrip 时
  CAN 接口已配置并处于 UP 状态。
- 机器人主机能访问 MQTT Broker 和 LiteArm 平台。

## 安装

把 `VERSION` 设为 Release 页面显示的版本，下载安装包和校验文件：

```bash
VERSION=0.3.3
BASE="https://github.com/nexform-tech/litearm-platform-agent-releases/releases/download/v${VERSION}"
curl -fLO "${BASE}/litearm-platform-agent-${VERSION}-online.tar.gz"
curl -fLO "${BASE}/SHA256SUMS"
grep "litearm-platform-agent-${VERSION}-online.tar.gz" SHA256SUMS | sha256sum -c -
```

隔离现场把 `online` 换成 `linux-x86_64-py311-offline-full`，下载和校验命令
同样替换。

解压并安装：

```bash
tar -xzf "litearm-platform-agent-${VERSION}-<变体>.tar.gz"
cd "litearm-platform-agent-${VERSION}-<变体>"

# 在线包
sudo ./scripts/install.sh

# 离线完整包
sudo env PIP_NO_INDEX=1 ./scripts/install.sh --wheelhouse ./wheelhouse
```

安装脚本会创建 `litearm` 服务账号，在 `/opt/litearm-agent` 安装虚拟环境，
仅在 `/etc/litearm-agent/config.yaml` 不存在时从模板创建配置，安装 systemd
服务并启动。重复执行安装脚本即是受支持的升级方式。

## 首次配置

在机器人主机上打开 `http://127.0.0.1:8770/`，按首次设置清单填写设备绑定、
平台 MQTT、机械臂串口、相机和平台推理，保存后重启服务：

```bash
sudo systemctl restart litearm-agent
```

## 验证

```bash
sudo systemctl status litearm-agent --no-pager
sudo journalctl -u litearm-agent -n 50 --no-pager
```

`doctor`、`status`、`zero-g` 会打开串口，必须先停止服务：

```bash
sudo systemctl stop litearm-agent
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  doctor --config /etc/litearm-agent/config.yaml
sudo systemctl start litearm-agent
```

## 升级与卸载

用新安装包执行同样的 `scripts/install.sh` 命令即可升级。只更新 Agent 本身时，
保留现有运行环境，只替换 wheel：

```bash
sudo ./scripts/install.sh --app-only dist/litearm_platform_agent-<版本>-py3-none-any.whl
```

回滚时使用上一个版本的 wheel。卸载服务和运行环境：

```bash
sudo ./scripts/uninstall.sh
```

## 文档

每个安装包都包含自己的客户 README、部署说明，以及中英文快速开始、运维和故障
排查手册。本仓库同步存放同样的文档：

- [文档索引](docs/index.zh-CN.md)
- [安装](docs/setup.zh-CN.md)
- [部署说明](deploy/README.zh-CN.md)
- [快速开始](docs/quick-start.zh-CN.md)
- [运维手册](docs/operations.zh-CN.md)
- [故障排查](docs/troubleshooting.zh-CN.md)

## 许可证

专有且保密，详见 [LICENSE](LICENSE)；访问本软件不授予任何许可或所有权。请勿在
工单和日志中写入 MQTT 密码、模型 Token 或带签名的 URL。
