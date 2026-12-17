English | [简体中文](setup.zh-CN.md)

This page points to the installation procedure for the LiteArm Agent desktop
package on an Ubuntu x86_64 robot host with a desktop session.

# Setup

Download `litearm-agent-desktop_<version>_amd64.deb` and `SHA256SUMS` from the
[releases page](https://github.com/nexform-tech/litearm-platform-agent-releases/releases),
verify, and install:

```bash
VERSION=<version>
BASE="https://github.com/nexform-tech/litearm-platform-agent-releases/releases/download/v${VERSION}"
curl -fLO "${BASE}/litearm-agent-desktop_${VERSION}_amd64.deb"
curl -fLO "${BASE}/SHA256SUMS"
grep "litearm-agent-desktop_${VERSION}_amd64.deb" SHA256SUMS | sha256sum -c -
sudo apt install ./litearm-agent-desktop_${VERSION}_amd64.deb
litearm-agent-desktop
```

For package layout, configuration, CAN/udev, upgrade, and uninstall, see the
[deployment guide](../deploy/README.md). For first-run setup and verification,
see the [quick start](quick-start.md).
