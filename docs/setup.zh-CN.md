[English](setup.md) | 简体中文

本页指向 LiteArm Platform Agent 的安装步骤。Agent 从发布包安装到 Ubuntu
机器人主机。

# 安装

## 前置条件

- Ubuntu 22.04 或 24.04，x86_64，使用 systemd。
- 机器人主机上的 root 或 `sudo` 权限。
- `online`：Python 3.11–3.13，以及访问配置的 Python 包索引。
- `offline-full`：不需要系统 Python，也不需要网络；包内自带 Python 3.11。
- 机械臂通过 USB CDC 连接；使用预览时相机出现在 `/dev/v4l/by-id/`。

## 安装

从 [Releases 页面](https://github.com/nexform-tech/litearm-platform-agent-releases/releases)
下载安装包和 `SHA256SUMS`。校验并解压后执行：

```bash
# 在线包
sudo ./scripts/install.sh

# 离线完整包
sudo env PIP_NO_INDEX=1 ./scripts/install.sh --wheelhouse ./wheelhouse
```

安装脚本会创建 `litearm` 服务账号，在 `/opt/litearm-agent` 安装虚拟环境，仅在
`/etc/litearm-agent/config.yaml` 不存在时从模板创建配置，并启动
`litearm-agent.service`。

## 后续

- [快速开始](quick-start.zh-CN.md)：首次设置清单和验证。
- [部署说明](../deploy/README.zh-CN.md)：安装器参数、目录布局、升级和卸载。
