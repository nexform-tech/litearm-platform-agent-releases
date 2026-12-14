English | [简体中文](index.zh-CN.md)

This documentation covers deployment and operations of LiteArm Platform Agent
on a robot host. It is written for field engineers and integrators.

# Deployment and operations

## Choose a package

| Host condition | Package |
| --- | --- |
| Python 3.11-3.13 is installed, and the host can reach the configured Python package index | `online` |
| Python 3.11-3.13 is unavailable, the package index is unreachable, or the site has no network | `offline-full` |

## Read in order

1. [Setup](setup.md): the shortest path from a release package to a running
   service.
2. [Quick start (Chinese)](zh-CN/quick-start.md): first install, first-run
   checklist, and verification on the robot host.
3. [Deployment guide](../deploy/README.md): installer options, install layout,
   systemd, upgrade, and uninstall.
4. [Operations (Chinese)](zh-CN/operations.md): service, logs, backup,
   permissions, preview networking, and model tokens.
5. [Troubleshooting (Chinese)](zh-CN/troubleshooting.md): symptom-based checks
   for MQTT, serial, cameras, zero-gravity, inference, and the local console.

## Reference

- [Configuration example](../config.example.yaml): every supported YAML field.
- [Release notes](https://github.com/nexform-tech/litearm-platform-agent-releases/releases):
  versions and package downloads.

## Safety

The local console and the platform provide software stops, not a physical
emergency stop. Keep the physical E-stop within reach during motion. Review the
safety checks in the [quick start (Chinese)](zh-CN/quick-start.md) before you
enable remote motion.
