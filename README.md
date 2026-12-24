# GT5 Pro ColorOS Corner Fix

# 真我 GT5 Pro ColorOS 圆角与 HDR 修复

An LSPosed module for the realme GT5 Pro running the OnePlus 13 ColorOS 15 port. It adjusts launcher animation corner radii and restores separate panel and SDR-white-point targets during ordinary PQ HDR playback.

适用于运行一加 13 ColorOS 15 移植包的真我 GT5 Pro 的 LSPosed 模块。它调整桌面动画圆角，并在普通 PQ HDR 播放时恢复独立的面板亮度与 SDR 白点目标。

## Features / 功能

- Hooks launcher animation corner-radius methods and keeps user-configurable radius presets and slider.
- Detects an internal-display BT.2020 PQ video layer in Gallery or Hills ExoPlayer and restores the SDR target while preserving the vendor panel target.
- Excludes Dolby Vision playback and checks vendor enhancement and power-saving state before applying the PQ adjustment.

- Hook 桌面动画圆角方法，并保留用户可调的圆角预设和滑块。
- 检测系统相册或 Hills ExoPlayer 在内屏输出的 BT.2020 PQ 视频层，在保留厂商面板目标的同时恢复 SDR 白点目标。
- 播放杜比视界时跳过 PQ 修复，并在应用前检查厂商提亮状态和省电状态。

## Compatibility / 兼容性

Built and validated on realme GT5 Pro with OnePlus 13 ColorOS 15 port PJZ110_15.0.0.861(CN01), Android 15. The HDR hook is scoped to the Android system framework. Corner-radius hooks are scoped to com.android.launcher.

已在真我 GT5 Pro 和一加 13 ColorOS 15 移植包 PJZ110_15.0.0.861(CN01)、Android 15 上构建和验证。HDR Hook 的作用域为 Android 系统框架，圆角 Hook 的作用域为 com.android.launcher。

## Release / 发布版本

The current release is **1.1.2**. Download the signed APK from [GT5ProCornerFix-v1.1.2.apk](GT5ProCornerFix-v1.1.2.apk). Download the complete source package from [GT5ProCornerFix-v1.1.2-bilingual-source.zip](GT5ProCornerFix-v1.1.2-bilingual-source.zip).

当前发布版本为 **1.1.2**。可下载已签名 [APK](GT5ProCornerFix-v1.1.2.apk) 和[完整源码包](GT5ProCornerFix-v1.1.2-bilingual-source.zip)。

## Installation / 安装

1. Install the APK.
2. In LSPosed, enable the module and select both **System Framework** and **System Launcher** scopes.
3. Disable any standalone HDR module that changes the same brightness dispatch.
4. Reboot the phone so LSPosed applies the scopes.

1. 安装 APK。
2. 在 LSPosed 中启用模块，并勾选**系统框架**和**系统桌面**作用域。
3. 停用会修改同一亮度下发链路的独立 HDR 模块。
4. 重启手机，使 LSPosed 应用作用域。

## Build / 构建

The project uses Android SDK 34, JDK 21, and Xposed API 82. Set GT5PRO_TOOLS, GT5PRO_KS_PASS, and GT5PRO_KEY_PASS in the build environment. D8 can point to a newer Android build-tools executable. The signing keystore is not included. Updating an existing installation requires the original signing key.

项目使用 Android SDK 34、JDK 21 和 Xposed API 82。构建时设置 GT5PRO_TOOLS、GT5PRO_KS_PASS 和 GT5PRO_KEY_PASS。D8 可指向较新 Android Build Tools 的可执行文件。仓库不含签名密钥库。覆盖更新现有安装需使用原签名密钥。

## Validation / 验收记录

Gallery and Hills ExoPlayer ordinary PQ HDR playback reported SurfaceFlinger display-brightness targets above the SDR white point after the fix. Hills ExoPlayer Dolby Vision continued to use the Qualcomm Dolby decoder and retained vendor EDR behavior. These are system-reported targets, not instrument measurements of individual pixels.

修复后，系统相册和 Hills ExoPlayer 播放普通 PQ HDR 时，SurfaceFlinger 报告的显示亮度目标均高于 SDR 白点。Hills ExoPlayer 杜比视界继续使用高通杜比解码器，并保留厂商 EDR 行为。以上是系统报告的目标值，不是仪器对单个像素的测量结果。
