[English](index.md) | 简体中文

本文档说明 LiteArm Agent 桌面安装包在 Ubuntu x86_64 机器人主机上的部署与运维，
面向现场工程师和集成商。

# 部署与运维

## 安装包

客户 Release 提供适用于带桌面会话的 Ubuntu 22.04/24.04 x86_64 的 LiteArm Agent
桌面 Debian 安装包 `litearm-agent-desktop_<版本>_amd64.deb`。安装包自带 CPython
运行时、SDK 和扩展；环境要求、目录布局和安装步骤见
[部署说明](../deploy/README.zh-CN.md)。原来的无头 tar.gz 安装包不再发布。

## 按顺序阅读

1. [安装](setup.zh-CN.md)：从发布包到运行桌面应用的最短路径。
2. [快速开始](quick-start.zh-CN.md)：机器人主机上的首次设置和验证。
3. [部署说明](../deploy/README.zh-CN.md)：桌面安装包布局、配置、CAN/udev、
   升级和卸载。
4. [运维手册](operations.zh-CN.md)：日志、备份、权限、预览网络和模型令牌。
5. [故障排查](troubleshooting.zh-CN.md)：按现象定位 MQTT、串口、相机、
   零重力、推理和本地控制台问题。

## 参考

- [配置示例](../config.example.yaml)：全部支持的 YAML 字段。
- [Release Notes](https://github.com/nexform-tech/litearm-platform-agent-releases/releases)：
  版本记录和安装包下载。

## 安全

本地控制台和平台提供的是软件停止，不切断电源。本系统没有物理急停。运动前
清空工作区，并确认现场的断电流程。
开启远程运动前，先阅读[快速开始](quick-start.zh-CN.md)中的安全确认。
