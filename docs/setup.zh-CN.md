[English](setup.md) | 简体中文

本页指向 LiteArm Platform Agent 在 Ubuntu 机器人主机上的安装步骤。

# 安装

从 [Releases 页面](https://github.com/nexform-tech/litearm-platform-agent-releases/releases)
下载安装包和 `SHA256SUMS`，然后安装：

```bash
# 在线包
sudo ./scripts/install.sh

# 离线完整包
sudo env PIP_NO_INDEX=1 ./scripts/install.sh --wheelhouse ./wheelhouse
```

安装器参数和目录布局见[部署说明](../deploy/README.zh-CN.md)。首次设置和验证
见[快速开始](quick-start.zh-CN.md)。
