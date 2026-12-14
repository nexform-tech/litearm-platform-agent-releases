[English](index.md) | 简体中文

本文档说明 LiteArm Platform Agent 在机器人主机上的部署与运维，面向现场工程师
和集成商。

# 部署与运维

## 选择安装包

| 主机条件 | 安装包 |
| --- | --- |
| 已有 Python 3.11–3.13，并且可以访问配置的 Python 包索引 | `online` |
| 没有 Python 3.11–3.13、无法访问包索引，或现场不能联网 | `offline-full` |

## 按顺序阅读

1. [安装](setup.zh-CN.md)：从发布包到运行服务的最短路径。
2. [快速开始](quick-start.zh-CN.md)：首次安装、首次设置和验证。
3. [部署说明](../deploy/README.zh-CN.md)：安装器参数、目录布局、systemd、升级
   和卸载。
4. [运维手册](operations.zh-CN.md)：服务、日志、备份、权限、预览网络和模型
   令牌。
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
