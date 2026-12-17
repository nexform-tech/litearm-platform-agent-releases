English | [简体中文](README.zh-CN.md)

LiteArm Platform Agent is a Linux desktop application that connects a LiteArm
arm and an optional LiteGrip to the LiteArm platform. It owns the arm over USB
CDC, speaks the platform MQTT protocol, runs the remote-inference lifecycle,
applies local safety checks, and serves a loopback-only local console plus
optional camera preview.

# LiteArm Platform Agent

The LiteArm platform remains the primary operator UI. The local console is for
on-host configuration, status, maintenance, camera preview, and the software
E-STOP.

## Downloads

Packages are published on the
[Releases page](https://github.com/nexform-tech/litearm-platform-agent-releases/releases).
Each release provides:

| Asset | Use |
| --- | --- |
| `litearm-agent-desktop_<version>_amd64.deb` | LiteArm Agent desktop package for Ubuntu x86_64. |
| `litearm-agent-desktop_<version>_amd64.deb.sha256` | SHA-256 checksum for the `.deb` file. |
| `SHA256SUMS` | Checksums for every asset in the release. |

The desktop package replaces the former `online` and `offline-full` tar.gz
bundles; those bundles are no longer published. The headless systemd service
install scripts are not part of the customer package.

## Requirements

- Ubuntu 22.04/24.04 x86_64 with a desktop session.
- Package dependencies: `libc6 (>= 2.35)`, `gir1.2-webkit2-4.1` (system
  WebKitGTK), `iproute2`, and `udev`.
- The package includes its own CPython runtime, the LiteArm SDKs, the
  `inference`, `vision`, `record`, and `teleop` extras, and the teleop runtime.
  No system Python is required.
- The arm over USB CDC, cameras under `/dev/v4l/by-id/`, and a LiteGrip CAN
  interface when a gripper is fitted. The installed udev rule brings up
  matching composite CAN adapters at 1 Mbit/s on install and on USB insertion.
- Network reachability to the MQTT broker and the LiteArm platform.

## Install

Set `VERSION` to the release version, then download the package and checksums,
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

You can also launch **LiteArm Agent** from the application menu.

The package installs:

- `/usr/lib/litearm-agent-desktop/`: application bundle.
- `/usr/bin/litearm-agent-desktop`: launcher.
- `/usr/share/applications/litearm-agent.desktop`: desktop entry.
- `/usr/share/icons/hicolor/256x256/apps/litearm-agent.png`: application icon.
- `/lib/udev/rules.d/92-litearm-desktop-can.rules`: CAN adapter rule, removed on
  uninstall.

## First run

Use the desktop window or open `http://127.0.0.1:8770/` in a local browser.
Complete the first-run checklist: device binding, platform MQTT, arm serial
port, cameras, and platform inference.

Desktop mode stores its configuration per user in
`~/.config/litearm-agent/config.yaml` and ignores
`/etc/litearm-agent/config.yaml`. Keep the file at mode `0600`; it can contain
MQTT credentials. After saving changes that require a restart, use the
console's restart action, which replaces the process and reloads the saved
configuration.

Closing the window asks for confirmation (Cancel is the default) and stops the
Agent started by that window. Do not run the desktop app alongside a headless
systemd service on the same arm or local UI port.

## Verify

- Confirm the package is installed: `dpkg -s litearm-agent-desktop`.
- Launch `litearm-agent-desktop` from a terminal to see startup diagnostics; the
  local console should be reachable at `http://127.0.0.1:8770/`.
- On the console, check the **MQTT**, **推理** (Inference), and **机械臂** (Arm)
  badges and the first-run checklist.
- With a LiteGrip, confirm the CAN interface is UP (`ip link show`).

## Upgrade and uninstall

Quit the client before upgrading. Download the new package and checksums,
verify, then install over the existing version:

```bash
VERSION=<new-version>
BASE="https://github.com/nexform-tech/litearm-platform-agent-releases/releases/download/v${VERSION}"
curl -fLO "${BASE}/litearm-agent-desktop_${VERSION}_amd64.deb"
curl -fLO "${BASE}/SHA256SUMS"
grep "litearm-agent-desktop_${VERSION}_amd64.deb" SHA256SUMS | sha256sum -c -
sudo apt install ./litearm-agent-desktop_${VERSION}_amd64.deb
```

Upgrading keeps the per-user configuration. To remove the application:

```bash
sudo apt remove litearm-agent-desktop
```

Removing the package removes the udev rule and leaves the current CAN bus state
intact.

## Documentation

The customer documentation is maintained in this repository in English and
Chinese:

- [Documentation index](docs/index.md)
- [Setup](docs/setup.md)
- [Deployment guide](deploy/README.md)
- [Quick start](docs/quick-start.md)
- [Operations](docs/operations.md)
- [Troubleshooting](docs/troubleshooting.md)

## 文档

中文文档入口：[部署与运维文档](docs/index.zh-CN.md)。

## License

Proprietary and confidential. See [LICENSE](LICENSE); access does not grant a
license or ownership rights. Keep MQTT passwords, model tokens, and signed URLs
out of tickets and logs.
