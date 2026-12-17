English | [简体中文](index.zh-CN.md)

This documentation covers deployment and operations of the LiteArm Agent
desktop package on an Ubuntu x86_64 robot host. It is written for field
engineers and integrators.

# Deployment and operations

## Package

Customer releases provide the LiteArm Agent desktop Debian package
`litearm-agent-desktop_<version>_amd64.deb` for Ubuntu 22.04/24.04 x86_64 with
a desktop session. It bundles its own CPython runtime, SDKs, and extras; see
the [deployment guide](../deploy/README.md) for requirements, layout, and
installation. The former headless tar.gz bundles are no longer published.

## Read in order

1. [Setup](setup.md): the shortest path from a release package to the running
   desktop app.
2. [Quick start](quick-start.md): first-run checklist and verification on the
   robot host.
3. [Deployment guide](../deploy/README.md): desktop package layout,
   configuration, CAN/udev, upgrade, and uninstall.
4. [Operations](operations.md): logs, backup, permissions, preview networking,
   and model tokens.
5. [Troubleshooting](troubleshooting.md): symptom-based checks for MQTT,
   serial, cameras, zero-gravity, inference, and the local console.

## Reference

- [Configuration example](../config.example.yaml): every supported YAML field.
- [Release notes](https://github.com/nexform-tech/litearm-platform-agent-releases/releases):
  versions and package downloads.

## Safety

The local console and the platform provide software stops that do not cut
power. The system has no physical E-stop. Clear the workspace before motion
and follow the site's power-disconnect procedure. Review the safety checks in
the [quick start](quick-start.md) before you enable remote motion.
