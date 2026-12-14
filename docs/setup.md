English | [简体中文](setup.zh-CN.md)

This page points to the installation procedure for LiteArm Platform Agent on
an Ubuntu robot host.

# Setup

Download the package and `SHA256SUMS` from the
[releases page](https://github.com/nexform-tech/litearm-platform-agent-releases/releases),
then install:

```bash
# online
sudo ./scripts/install.sh

# offline-full
sudo env PIP_NO_INDEX=1 ./scripts/install.sh --wheelhouse ./wheelhouse
```

For installer options and layout, see the
[deployment guide](../deploy/README.md). For first-run setup and verification,
see the [quick start](quick-start.md).
