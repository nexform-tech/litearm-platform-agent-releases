English | [简体中文](setup.zh-CN.md)

This page points to the installation procedure for LiteArm Platform Agent. The
agent is installed from a release package on an Ubuntu robot host.

# Setup

## Prerequisites

- Ubuntu 22.04 or 24.04, x86_64, with systemd.
- Root or `sudo` on the robot host.
- `online`: Python 3.11-3.13 and access to the configured Python package index.
- `offline-full`: no system Python and no network access; the bundle includes
  Python 3.11.
- The arm connected over USB CDC; cameras under `/dev/v4l/by-id/` when preview
  is used.

## Install

Download the package and `SHA256SUMS` from the
[releases page](https://github.com/nexform-tech/litearm-platform-agent-releases/releases).
Verify and extract the archive, then run:

```bash
# online
sudo ./scripts/install.sh

# offline-full
sudo env PIP_NO_INDEX=1 ./scripts/install.sh --wheelhouse ./wheelhouse
```

The installer creates the `litearm` service account, installs the virtualenv
under `/opt/litearm-agent`, creates `/etc/litearm-agent/config.yaml` only when
it is absent, and starts `litearm-agent.service`.

## Next

- [Quick start (Chinese)](zh-CN/quick-start.md): first-run checklist and
  verification.
- [Deployment guide](../deploy/README.md): installer options, install layout,
  upgrade, and uninstall.
