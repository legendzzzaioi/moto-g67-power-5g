# Moto G67 Power 5G 工具集

本项目专为 **Motorola Moto G67 Power 5G** 整理，收集常用固件、驱动、刷机工具、APK 及 KernelSU Next 模块，方便进行刷机、Root、系统维护和个性化设置。

> **设备型号：** Moto G67 Power 5G  
> **当前固件：** `PORTOV_RETAIL_16_W1VTS36H.22-20-3-2-4`  
> **Root 方案：** KernelSU Next

---

## 📱 一、官方固件与刷机工具

### 1. USB 驱动与开发工具

| 文件名 | 说明 | 来源 |
|---|---|---|
| `Motorola_Mobile_Drivers_64bit.msi` | Motorola 64 位 USB 驱动 | Motorola |
| `platform-tools.zip` | ADB / Fastboot 工具 | Google |

### 2. 解锁 Bootloader

1. 进入开发者选项，开启 USB 调试和 OEM 解锁。
2. 进入 Fastboot 模式，执行 Bootloader 解锁操作。

具体步骤请自行搜索相关教程。**解锁会清除手机全部数据，请提前备份。**

### 3. 官方固件（可选）

| 资源 | 说明 |
|---|---|
| [Motorola 官方固件](https://mirrors.lolinet.com/firmware/lenomola/2025/portov/official/RETAIL/) | Moto G67 Power 5G RETAIL 固件 |
| [TinyFastbootScript](https://mirrors.lolinet.com/software/windows/TinyFastbootScript/) | Motorola Fastboot 刷机工具 |

来源：lolinet 镜像站。

> 注意：刷机前确认设备型号及固件版本，建议仅升级，不要随意降级，以免设备变砖。

---

## 📦 二、资源清单

### 1. KernelSU Next（Root）

| 文件名 | 说明 | 来源 |
|---|---|---|
| `KernelSU_Next_v3.3.0-spoofed_33214-release.apk` | KernelSU Next 管理器 | GitHub（KernelSU-Next） |

**安装方式：**

1. 安装并打开 KernelSU Next。
2. 点击「安装」。
3. 选择 `Direct install (Recommended)`。
4. 等待完成后重启手机。

### 2. KernelSU Next 模块

| 模块名称 | 说明 | 来源 |
|---|---|---|
| `BCR-3.8-release.zip` | 通话录音 | GitHub（chenxiaolong） |
| `OverlayFS MetaModule` | OverlayFS 文件系统支持 | Repo |
| `SUSFS-FOR-KERNELSU` | SUSFS 文件系统模块 | Repo |
| `Vector` | LSP 模块框架 | Repo |
| `NeoZygisk` | Zygisk 运行环境 | Repo |
| `HMA-OSS Zygisk` | 应用隐藏模块 | Repo |
| `Re-Malwack` | 广告屏蔽模块 | Repo |
| `Tricky-Store-OSS-v3.1.0-172-41383f5-Release.zip` | Bootloader 状态伪装模块 | GitHub（beakthoven） |
| `Tricky Addon` | Bootloader 状态伪装 UI | Repo |
| `sim-country-spoofer-v1.1.zip` | SIM 国家码伪装 | GitHub（ffhmfd） |

### 3. Vector（LSP）模块

| 模块名称 | 说明 | 来源 |
|---|---|---|
| `Hide My Device` | 设备信息伪装 | Repo |
| `RVX Spotify` | Spotify ReVanced 扩展 | Repo |

### 4. 常用 APK 应用

| 文件名 | 说明 | 来源 |
|---|---|---|
| `com.motorola.cn.compass_06.0.0.45.0.apk` | Motorola 指南针 | APKMirror |
| `com.motorola.cn.deskclock_8.0.000.0007.apk` | Motorola 时钟 | APKMirror |
| `com.motorola.journal_36.00.60.16.0.apk` | Motorola 日记 | APKMirror |
| `com.motorola.stylus_36.00.05.32.1.apk` | Motorola 手写笔应用 | APKMirror |
| `Copy-to-SIM-Card_2.36.apk` | 联系人导出至 SIM 卡 | Google Play |
| `MT2.26.8.apk` | MT 管理器 | MT |
| `李跳跳2.2正式版.apk` | 自动跳过应用开屏广告 | GitHub（eddlez） |
| `cmfa-2.11.33-meta-universal-release.apk` | Clash Meta 代理客户端 | GitHub（MetaCubeX） |
| `KeyAttestation-v1.8.4.apk` | 验证密钥可信性 | GitHub（vvb2060） |

---

## ⚠️ 三、注意事项

1. **数据备份：** 解锁 Bootloader、刷机前请备份重要数据。
2. **版本匹配：** Root 修补镜像必须与当前系统版本匹配，系统升级后建议重新修补。
3. **模块兼容：** 模块安装前确认依赖及兼容性，避免冲突导致系统异常。
4. **文件安全：** 第三方 APK 和模块请确认来源，谨慎授予 Root 权限。
5. **设备适配：** 本项目主要适用于 Moto G67 Power 5G，其他机型请勿直接套用。

---

## 🙏 四、致谢

感谢 Motorola、Google、KernelSU Next、AdAway、MetaCubeX、lolinet 及各开源项目开发者提供的工具和资源。

---

## 📝 五、免责声明

本项目仅用于个人学习和技术交流，资源版权归原作者所有。使用第三方资源及进行刷机、Root 等操作存在风险，请自行评估并承担相关责任。

**本项目非 Motorola 官方项目。**