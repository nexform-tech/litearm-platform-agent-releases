[English](setup.md) | 简体中文

本页指向 LiteArm Agent 桌面安装包在带桌面会话的 Ubuntu x86_64 机器人主机上的
安装步骤。

# 安装

从 [Releases 页面](https://github.com/nexform-tech/litearm-platform-agent-releases/releases)
下载 `litearm-agent-desktop_<版本>_amd64.deb` 和 `SHA256SUMS`，校验后安装：

```bash
VERSION=<版本>
BASE="https://github.com/nexform-tech/litearm-platform-agent-releases/releases/download/v${VERSION}"
curl -fLO "${BASE}/litearm-agent-desktop_${VERSION}_amd64.deb"
curl -fLO "${BASE}/SHA256SUMS"
grep "litearm-agent-desktop_${VERSION}_amd64.deb" SHA256SUMS | sha256sum -c -
sudo apt install ./litearm-agent-desktop_${VERSION}_amd64.deb
litearm-agent-desktop
```

安装包布局、配置、CAN/udev、升级和卸载见[部署说明](../deploy/README.zh-CN.md)。
首次设置和验证见[快速开始](quick-start.zh-CN.md)。
