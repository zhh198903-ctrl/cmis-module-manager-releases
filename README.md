# 本仓库已迁移 / This repository has moved

CMIS Module Manager 已**完全开源**，源码与下载合并到同一个仓库：

## 👉 **https://github.com/zhh198903-ctrl/cmis-module-manager**

- **下载免安装 Windows 版**：[最新 Release](https://github.com/zhh198903-ctrl/cmis-module-manager/releases/latest)
- **查看源码**（MIT License）：仓库主页

---

## ⚠️ 请务必升级到 v2.0.1 或更新版本

本仓库曾发布的 **v2.0.0 存在 Page 10h 控制寄存器地址错位**，在真实模块上会导致：

- 点「TX Disable」实际翻转的是 Tx 输入极性，TX 并未关闭
- 写 RX 极性掩码落在 143（ApplyDPInit）上，意外触发数据通道重配置
- 点「Apply」写入 160（CDREnableTx），破坏 EQ 配置且 Apply 从未真正生效

v2.0.1 已按 OIF CMIS 5.3 规范全部修正，并修复了模块拒绝配置时不告警、监控读取失败静默冻结、
Module Control 篡改无关位等问题。请到新仓库下载。

---

本仓库不再更新，仅作为旧链接的跳转页保留。
This repository is no longer maintained and is kept only to redirect old links.
