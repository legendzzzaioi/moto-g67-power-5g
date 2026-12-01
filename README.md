# Moto G67 Power 5G 工具集

本项目是为 **moto g67 power 5g** 设备整理的工具包，汇集了常用的驱动、镜像、APK 及模块，方便进行刷机、Root、系统维护和个性化设置。

---

## 📱 固件

当前采用固件：PORTOV_RETAIL_16_W1VTS36H.22-20-3-2-4，若和你手机版本不一致，请自行提取init_boot.img，并使用KernelSU Next自行修补。

- **官方固件**：[PORTOV_RETAIL](https://mirrors.lolinet.com/firmware/lenomola/2025/portov/official/RETAIL/)  
  来源：`lolinet` 镜像站

- **刷机工具**：[TinyFastbootScript](https://mirrors.lolinet.com/software/windows/TinyFastbootScript/)  
  来源：`lolinet` 镜像站

> 刷机仅支持升级，降级可能变砖。

---

## 📦 文件清单

| 文件名 | 说明 | 来源 |
| :--- | :--- | :--- |
| `Motorola_Mobile_Drivers_64bit.msi` | 摩托罗拉官方 64 位 USB 驱动，用于电脑连接手机 | Motorola |
| `platform-tools.zip` | ADB 和 Fastboot 命令行工具，刷机和调试必备 | Google |
| `init_boot.img` | 初始启动镜像，可用于修补或启动操作 | lolinet |
| `kernelsu_next_patched_20260904_064103.img` | KernelSU Next 修补后的内核镜像，用于 Root | Custom |
| `KernelSU_Next_v3.3.0-spoofed_33214-release.apk` | KernelSU Next 管理器，管理 Root 授权 | GitHub (KernelSU-Next) |
| `BootloaderSpoofer-v1.0.0.apk` | 伪装Bootloader状态 | GitHub (takattowo) |
| `HideMyDevice-1.2.0-release.apk` | 伪装设备信息，包括设备ID、型号、SIM、网络、区域、代理等 | GitHub (imkamaran) |
| `HMA-V3.8.3.r520.9605640-release.apk `| 隐藏apk列表 | GitHub (Dr-TSNG) |
| `AdAway-6.1.4-20241027.apk` | 广告拦截工具，通过修改 hosts 实现全局去广告 | GitHub (AdAway) |
| `BCR-3.8-release.zip` | BCR 通话录音模块 | GitHub (chenxiaolong) |
| `MT2.26.8.apk` | MT 管理器，APK 编辑和文件管理神器 | MT |
| `RVX-Spotify-v260318.apk` | Revanced Spotify 修改版，解锁高级功能 | GitHub (simoabid) |
| `TikTokRegionHook-1.5.0.apk` | TikTok 地区解锁工具，可切换内容区域 | GitHub (kjqg-cn) |
| `cmfa-2.11.33-meta-universal-release.apk` | Clash 代理客户端 | GitHub (MetaCubeX) |
| `com.motorola.cn.compass_06.0.0.45.0.apk` | 摩托罗拉指南针 | APKMirror |
| `com.motorola.cn.deskclock_8.0.000.0007.apk` | 摩托罗拉时钟 | APKMirror |
| `com.motorola.journal_36.00.60.16.0.apk` | 摩托罗拉日记 / 笔记 | APKMirror |
| `com.motorola.stylus_36.00.05.32.1.apk` | 摩托罗拉手写笔相关应用 | APKMirror |
| `Copy-to-SIM-Card_2.36.apk` | 手机联系人导出到SIM卡 | Google Play |
| `李跳跳2.2正式版.apk` | 李跳跳，自动跳过 App 开屏广告 | GitHub (eddlez) |

---

## ⚠️ 重要提示

1. **谨慎操作**  
   刷写镜像文件（如 `init_boot.img`、`kernelsu_next_patched_*.img`）及获取 Root 权限涉及系统底层修改，**操作不当可能导致设备变砖**。请务必在充分了解相关步骤后再进行操作，并自行承担一切风险。

2. **文件来源与版权**  
   本仓库所有文件均收集自网络，仅供学习研究使用，请于下载后 24 小时内删除。请尊重每位原作者的版权。

3. **设备适配**  
   本仓库文件主要针对 **moto g67 power 5g** 整理，不保证在其他机型上兼容或正常工作。

4. **安全建议**  
   对于非官方渠道的 APK（如修改版应用），建议安装前使用安全工具扫描，确保文件安全。

---

## 🔧 快速开始

1. **安装驱动**  
   在电脑上安装 `Motorola_Mobile_Drivers_64bit.msi`。

2. **准备 ADB 工具**  
   解压 `platform-tools.zip`，建议将路径添加到系统环境变量，或直接在解压目录下打开命令行操作。

3. **安装应用**  
   根据需求，将 APK 文件传输至手机并安装即可。

4. **刷入镜像（进阶）**  
   如需刷入 `init_boot.img` 或内核修补镜像：  
   - 重启手机至 Bootloader 模式  
   - 使用 `fastboot flash` 命令刷入  
   - **强烈建议**：操作前先阅读 KernelSU Next 官方文档，了解详细步骤与注意事项。

---

## 🙏 致谢

感谢所有相关工具、模块和应用的开发者，以及无私提供资源的社区和镜像站。
