[English](README.md) | 简体中文

# LiteArm Platform Agent：机器人主机部署

本指南介绍如何在 Ubuntu 22.04 及以上的 x86_64 机器人主机上安装无头 Agent，
并注册为 systemd 服务。Agent 通过 USB CDC 独占机械臂，使用 MQTT 接入 LiteArm
平台，并可选提供仅监听回环地址的本地控制台和相机预览。首次设置见
[快速开始](../docs/quick-start.zh-CN.md)。

## 选择安装路径

| 主机条件 | 安装包 |
| --- | --- |
| 已安装 Python 3.11–3.13，并且主机可以访问配置的 Python 包索引 | `online` |
| 没有 Python 3.11–3.13，或主机无法访问包索引，或现场不能联网 | `offline-full` |

`offline-full` 自带 Python 3.11 和全部依赖。

## 安装布局

| 路径 | 用途 |
| --- | --- |
| `/opt/litearm-agent` | 安装前缀；虚拟环境位于 `venv/`。 |
| `/opt/litearm-agent/venv/bin/litearm-agent` | 服务入口。 |
| `/etc/litearm-agent/config.yaml` | 配置文件，权限 `0600`。 |
| `/var/lib/litearm-agent` | 服务账号的主目录和可写状态目录。 |
| `/etc/systemd/system/litearm-agent.service` | 安装后的 unit。 |
| `journalctl -u litearm-agent` | 主要日志流。 |

## 前置条件

- Ubuntu 22.04/24.04 x86_64，使用 systemd。
- 机器人主机上的 root 或 `sudo` 权限。
- `online`：Python 3.11–3.13，以及访问配置的包索引。
- `offline-full`：不需要系统 Python 和网络；包内自带 Python 3.11。
- 机械臂通过 USB CDC 连接；使用预览时相机位于 `/dev/v4l/by-id/`。
- 机器人主机能访问 MQTT Broker。

典型的安装包：

```text
litearm-platform-agent-<version>/
├── dist/litearm_platform_agent-<version>-py3-none-any.whl
├── wheelhouse/                    # 离线安装
├── runtime/python/                # 仅 offline-full；自带 Python 3.11
├── config.example.yaml
├── deploy/litearm-agent.service
├── deploy/README.md
├── deploy/README.zh-CN.md
└── scripts/install.sh, scripts/uninstall.sh
```

## 安装

```bash
# 在线包
sudo ./scripts/install.sh

# 离线完整包
sudo env PIP_NO_INDEX=1 ./scripts/install.sh --wheelhouse ./wheelhouse
```

wheel 默认取 `dist/`、安装包根目录或脚本旁边最新的
`litearm_platform_agent-*.whl`。安装包中有多个 wheel 时，把要安装的 wheel
作为第一个参数传入。SDK wheelhouse 会从 `scripts/wheelhouse`、安装包的
`wheelhouse/`、`$LITEARM_WHEELHOUSE` 或 wheel 所在目录自动发现。

选项：

| 选项 | 默认值 | 说明 |
| --- | --- | --- |
| `WHEEL` | 最新的 Agent wheel | 要安装的 wheel |
| `--prefix DIR` | `/opt/litearm-agent` | 应用和虚拟环境目录 |
| `--config FILE` | `/etc/litearm-agent/config.yaml` | 配置文件 |
| `--user NAME` | `litearm` | 系统服务账号 |
| `--wheelhouse DIR` | 自动发现 | 传给 pip 的额外 wheel（`--find-links`） |
| `--core-only` | 关闭 | 跳过 `inference` 和 `vision` extras |

安装脚本会：

1. 创建服务用户和组（默认 `litearm`，主目录 `/var/lib/litearm-agent`），
   并加入 `dialout` 和 `video` 组；
2. 在 `/opt/litearm-agent/venv` 安装 SDK、Agent wheel 和 `inference`、
   `vision` extras（`--core-only` 时除外）；
3. 仅在 `/etc/litearm-agent/config.yaml` 不存在时从 `config.example.yaml`
   生成配置，然后设置所有者 `litearm:litearm`、权限 `0600`；
4. 安装、启用并启动 `litearm-agent.service`。

使用示例配置时，服务保持 `active`，机械臂未连接时报告 `offline`，在后台
重试，并保持本地控制台可用。按[快速开始](../docs/quick-start.zh-CN.md)完成
首次设置，然后重启服务。

### 离线安装

`wheelhouse/` 必须包含两个 SDK wheel 和 `inference`/`vision` 的全部依赖
wheel。设置 `PIP_NO_INDEX=1` 时，缺少 wheel 会让安装失败，不会留下缺依赖的
环境。安装包包含 `runtime/python/` 时，安装脚本会把它复制到
`/opt/litearm-agent/python`，并用它创建虚拟环境。

## 配置

```bash
sudoedit /etc/litearm-agent/config.yaml
sudo systemctl restart litearm-agent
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
`client_id` 只能有一个 MQTT 客户端。

在不接触硬件的情况下校验配置：

```bash
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  config show --config /etc/litearm-agent/config.yaml
```

`config show` 会对凭据脱敏。`doctor`、`status` 和 `zero-g` 会打开串口，先
停止服务：

```bash
sudo systemctl stop litearm-agent
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  doctor --json --config /etc/litearm-agent/config.yaml
sudo systemctl start litearm-agent
```

本地控制台、相机预览、权限、日志和推理令牌见
[运维手册](../docs/operations.zh-CN.md)。

## 升级与卸载

用新安装包重新运行安装脚本；已有配置永远不会被覆盖。只更新 Agent 本身时：

```bash
sudo ./scripts/install.sh --app-only dist/litearm_platform_agent-<version>-py3-none-any.whl
```

回滚时使用上一个 wheel。卸载服务和运行时：

```bash
sudo ./scripts/uninstall.sh
```

`--purge` 还会删除配置和状态。详见[运维手册](../docs/operations.zh-CN.md)。

## Ubuntu 上的 Python 3.11

`offline-full` 自带 Python 3.11。`online` 安装包：

- Ubuntu 22.04：从 deadsnakes 安装 `python3.11` 和 `python3.11-venv`。
- Ubuntu 24.04：安装 `python3.12-venv`。

安装脚本优先使用 3.11，然后 3.12/3.13，最后 `python3`。

## 安全

- `/etc/litearm-agent/config.yaml` 保持 `0600`；它包含 MQTT 凭据。
- 本地控制台只监听回环地址，不要暴露 8770。
- 预览服务器在局域网可达；用防火墙限制在操作员网段，并优先使用 HTTPS。
- 本系统没有物理急停。软件急停只停止运动，不切断电源。
- 只有在评审推理安全限位后才设置 `inference.allow_remote_motion: true`。

## 故障排查

| 现象 | 检查 |
| --- | --- |
| 服务 `failed` 或反复重启 | `systemctl status litearm-agent`；`journalctl -u litearm-agent -n 100`；`config show` |
| `start request repeated too quickly` | 修复原因，然后 `sudo systemctl reset-failed litearm-agent` 并重新启动 |
| 串口权限被拒绝 | `id litearm`、`ls -l /dev/ttyACM*`、`dialout` 组，然后重启 |
| MQTT 无法连接 | Broker 主机/端口/防火墙、`tls` 和 `tls_ca_file`、客户端 ID 冲突 |
| `No module named litearm` | 在线安装无法访问索引，或 wheelhouse 缺少 SDK；在有索引访问或完整 `--wheelhouse` 的情况下重新安装 |
| 远程推理或预览不可用 | 以 `--core-only` 安装，或 extras 安装失败；不带 `--core-only` 重新安装 |
| 升级后配置丢失 | 安装脚本从不覆盖配置；与 `config.example.yaml` 对比并运行 `config show` |

出现权限或 Broker 问题时，修复原因后重启：

```bash
sudo systemctl restart litearm-agent
sudo journalctl -u litearm-agent -f
```
