English | [简体中文](README.zh-CN.md)

# LiteArm Platform Agent

Headless, control-only agent that connects a LiteArm arm and an optional
LiteGrip to the ADB platform. It owns the arm over USB CDC, speaks the platform
MQTT protocol, runs the remote-inference lifecycle, applies local safety checks,
and serves a loopback-only local console plus optional camera preview.

The ADB platform remains the primary operator UI. The local console is for
on-host configuration, status, maintenance, camera preview, and the software
E-STOP.

## Downloads

Packages are published on the
[Releases page](https://github.com/nexform-tech/litearm-platform-agent-releases/releases).
Each release provides:

| Asset | Wheelhouse | Install requires | Use when |
| --- | --- | --- | --- |
| `litearm-platform-agent-<version>-online.tar.gz` | None | Network access to the configured Python package index (PyPI by default) | The robot host can reach the package index. |
| `litearm-platform-agent-<version>-linux-x86_64-py311-offline-full.tar.gz` | Full (`inference` + `vision`) | No network | The site is isolated and needs remote inference and camera preview. |
| `SHA256SUMS` | — | — | Verifies every asset in the release. |

The offline wheelhouse is built for one Python version (`py311` in the current
asset name). Confirm the exact version in `BUILD-INFO.json` inside the bundle.
`offline-core` (arm only) and `offline-inference` (no cameras) can be built on
request with `scripts/build_wheelhouse.sh` in the bundle.

## Requirements

- Ubuntu 22.04/24.04 x86_64 with systemd.
- Python 3.11-3.13. An offline bundle only works with the Python version
  recorded in `BUILD-INFO.json`.
- The arm over USB CDC, cameras under `/dev/v4l/by-id/`, and a LiteGrip CAN
  interface when a gripper is fitted.
- Network reachability to the MQTT broker and the ADB platform.

## Install

Set `VERSION` to the release version, then download both the variant and the
checksums:

```bash
VERSION=0.2.0
BASE="https://github.com/nexform-tech/litearm-platform-agent-releases/releases/download/v${VERSION}"
curl -fLO "${BASE}/litearm-platform-agent-${VERSION}-online.tar.gz"
curl -fLO "${BASE}/SHA256SUMS"
grep "litearm-platform-agent-${VERSION}-online.tar.gz" SHA256SUMS | sha256sum -c -
```

For the isolated site, replace `online` with
`linux-x86_64-py311-offline-full` in the download and checksum commands.

Extract and install:

```bash
tar -xzf "litearm-platform-agent-${VERSION}-<variant>.tar.gz"
cd "litearm-platform-agent-${VERSION}-<variant>"

# online
sudo ./scripts/install.sh

# offline-full
sudo env PIP_NO_INDEX=1 ./scripts/install.sh --wheelhouse ./wheelhouse
```

The installer creates the `litearm` service account, installs the virtualenv
under `/opt/litearm-agent`, creates `/etc/litearm-agent/config.yaml` only when
it is absent, installs the systemd unit, and starts the service. Re-running the
installer is the supported upgrade path.

## First run

Open the local console through an SSH tunnel; it listens on loopback only:

```bash
ssh -L 8770:127.0.0.1:8770 <user>@<robot-host>
```

Open `http://localhost:8770/` on the operator workstation and complete the
first-run checklist: device binding, platform MQTT, arm serial port, cameras,
and platform inference. Save, then restart the service:

```bash
sudo systemctl restart litearm-agent
```

## Verify

```bash
sudo systemctl status litearm-agent --no-pager
sudo journalctl -u litearm-agent -n 50 --no-pager
```

`doctor`, `status`, and `zero-g` open the serial port and need exclusive access.
Stop the service before running them:

```bash
sudo systemctl stop litearm-agent
sudo -u litearm /opt/litearm-agent/venv/bin/litearm-agent \
  doctor --config /etc/litearm-agent/config.yaml
sudo systemctl start litearm-agent
```

## Upgrade and uninstall

Install a newer bundle with the same `scripts/install.sh` command. For an
agent-only update, keep the existing runtime and replace only the wheel:

```bash
sudo ./scripts/install.sh --app-only dist/litearm_platform_agent-<version>-py3-none-any.whl
```

Roll back with the previous wheel. To remove the service and runtime:

```bash
sudo ./scripts/uninstall.sh
```

## Documentation

Every package contains its own customer README, deployment guide, and Chinese
quick-start, operations, and troubleshooting manuals. The same documents are
mirrored in this repository:

- [Deployment guide](deploy/README.md)
- [Quick start (Chinese)](docs/zh-CN/quick-start.md)
- [Operations (Chinese)](docs/zh-CN/operations.md)
- [Troubleshooting (Chinese)](docs/zh-CN/troubleshooting.md)

## License

Proprietary and confidential. See [LICENSE](LICENSE); access does not grant a
license or ownership rights. Keep MQTT passwords, model tokens, and signed URLs
out of tickets and logs.
