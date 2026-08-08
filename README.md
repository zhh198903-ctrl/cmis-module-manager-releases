# CMIS Module Manager

免费开源的光模块可视化管理工具，严格合规 OIF CMIS 5.3 规范。支持 QSFP-DD 800G / 400G 等 CMIS 兼容模块，通过 CH341 / CH347 USB-I2C 适配器连接，提供可视化寄存器读写、实时监控、PRBS/BER 诊断、激光器调谐等功能。

## 📥 下载

**最新版本：[v2.0.1 — 修正 Page 10h 寄存器映射 + 开源 + 版本显示](https://github.com/zhh198903-ctrl/cmis-module-manager-releases/releases/latest)**

> ⚠️ **v2.0.0 及更早版本存在 Page 10h 控制寄存器地址错位问题**，在真实模块上会导致
> TX Disable 实际翻转极性、写 RX 极性掩码误触发 ApplyDPInit。**请务必升级到 v2.0.1。**

发布包文件名带版本号（如 `CMIS_dist_v2_0_1.zip`），下载后即可确认所处版本。解压后包含：

| 文件 | 说明 |
|---|---|
| `CMIS_Module_Manager.exe` | 单文件 Windows EXE，双击即用，无需安装 Python |
| `CMIS模块管理工具操作手册.html` | 完整操作手册（浏览器打开） |
| `qrcode.jpg` / `screenshot_main.png` | 辅助资源 |

## 🖥 运行环境

- Windows 10 / 11
- 浏览器打开 `http://127.0.0.1:5000`
- 硬件适配器：CH341 / CH347 / FTDI 任一即可；或使用内置 4 种 Mock 模式（无需硬件）

## ✨ 核心功能

- **Module Info** — 23 项模块信息（Vendor / Power Class / Connector / Media IF Tech / FW HW Rev 等），每项标注 Page + Address
- **Monitoring** — 8 通道 Tx/Rx 功率、偏置、温度、电压、DataPath 实时监控
- **DataPath & Control** — Applications 应用描述符、AppSelect、TX Enable / Squelch、Module Control 状态机
- **Diagnostics** — PRBS、BER（F16 精确）、SNR、Counters、Laser Tuning、Loopback、Thresholds、Flags
- **Raw Registers** — 任意 Page 直读写，越页校验

## 🎭 4 种内置 Mock 模块

| Backend | 模块类型 | 场景 |
|---|---|---|
| `mock_coherent` | 800G 相干（C-band 可调谐） | DWDM 长途 / DCI |
| `mock_dr8` | 800GBASE-DR8（SMF 500 m） | 数据中心 TOR-Leaf |
| `mock_sr8` | 800GBASE-SR8（OM4 100 m） | 机架内短距 |
| `mock_fr4x2` | 2× 400GBASE-FR4（SMF 2 km） | 园区 / 楼栋间 |

## 📂 源码

本工具已开源（MIT License）：**https://github.com/zhh198903-ctrl/cmis-module-manager**

```bash
pip install -r requirements.txt
python app.py     # 浏览器打开 http://127.0.0.1:5000
```

## 📝 反馈

遇到问题或功能建议，欢迎在 [Issues](https://github.com/zhh198903-ctrl/cmis-module-manager-releases/issues) 反馈。
