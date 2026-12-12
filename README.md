# Neo video Hub · APK 下载镜像

这是 Neo video Hub（Android TV/IPTV 直播+点播客户端）的**公开 APK 下载镜像仓库**。源码已开源：`Robincheng34/NeoVideoHub`（公开）。

## 直接下载

- 最新版本：**v1.1.0**（本轮更新 2026-12-12：适配 32 位 SOC 电视 + 遥控器整栏导航修复）
- Release 页（可直接点下载）：https://github.com/Robincheng34/NeoVideoHub-apk/releases/latest

### 选哪个包？

| 你的电视 | 下载文件 | 直链 |
| --- | --- | --- |
| **32 位 SOC 电视**（小米 T963D4 / TCL T972、Android 9/11、armeabi-v7a） | `NeoVideoHub-v1.1.0-32bit-armv7.apk` | https://github.com/Robincheng34/NeoVideoHub-apk/releases/download/v1.1.0/NeoVideoHub-v1.1.0-32bit-armv7.apk |
| 64 位电视 / 手机（arm64-v8a，也可向下兼容 32 位） | `NeoVideoHub-v1.1.0-32bit-universal.apk` | https://github.com/Robincheng34/NeoVideoHub-apk/releases/download/v1.1.0/NeoVideoHub-v1.1.0-32bit-universal.apk |

校验（32 位专版）：MD5 `7729e994f52a4e56f0d9c554f63e07f9` · 大小 24,838,817 字节
校验（通用版）：MD5 `c6d4ce59cb01dd687b943be200d8cb52` · 大小 38,199,145 字节

> 两台 32 位电视都装 **32位专版（armv7）** 即可。它只含 `armeabi-v7a` 原生库，体积更小，适配低内存/低存储；通用版同时含 arm64 + armv7 两套库，图省事也可以一律装它。

## 本版本更新内容

- **适配 32 位 SOC 电视**：新增完整 `armeabi-v7a` 原生库（`libffmpegJNI.so` / `libncnn.so` / `libncnn_ai.so` / `libc++_shared.so`），解决此前只有 arm64 库、32 位电视无法安装的问题。默认打双架构包，也可 `-PsourcehubAbis=armeabi-v7a` 出纯 32 位包。
- **低配电视资源自适应**：按进程堆/32 位低内存自动收紧海报缓存、图片改 `RGB_565`；TCL 240dpi 低密度做尺寸补偿；32 位优先直渲、关闭 AI 超分；低存储自动轮转日志与清理详情缓存。
- **遥控器整栏导航修复**：上下键改为按「片库栏」整栏对齐跳转（顶栏下沿对齐栏标题），换栏按横向就近选片，彻底解决「一屏只显示一行海报 + 下面大片空白 / 按一次跨两栏」的问题；片库行高 286dp→252dp 去掉死白。
- **4K片库实测分级（上一版）**：揭穿上游「标题写4K、实际1080p+HDR」虚标，按 `QualityVerdict` 双键证据分级（`真4K` / `实测1080P·标4K` / `未证实4K`）并证据排序。
- **HDR 渲染不兼容熔断（上一版）**：老 GPU 遇到帧处理失败不再无限重试同源。

## 历史版本

| 版本文件 | 说明 |
| --- | --- |
| `NeoVideoHub-v1.1.0-32bit-universal.apk` | 32位适配 + 整栏导航（通用双架构） |
| `NeoVideoHub-v1.1.0-32bit-armv7.apk` | 32位适配 + 整栏导航（纯32位专版） |
| `NeoVideoHub-v1.1.0-4k-verdict.apk` | 4K片库实测分级 + HDR渲染熔断 |
| `NeoVideoHub-v1.1.0-gpu-adaptive.apk` | GPU特效能力运行时自适应 |
| `NeoVideoHub-v1.1.0-16kb-fix.apk` | `libncnn_ai.so` 16KB 页对齐（Android 15+） |
| `NeoVideoHub-v1.1.0-release.apk` | 首个 1.1.0 发行包 |

## 安装说明

- 包名 `com.sourcehub.tv`（覆盖安装不丢收藏/历史/直播源记忆）
- Android 8.0+ · 应用图标名「Neo video Hub」
- 32 位专版：armeabi-v7a（适配 32 位 SOC 电视）；通用版：arm64-v8a + armeabi-v7a
- 电视浏览器打开直链下载后安装，或 U 盘拷贝安装，或 `adb install -r`

个人自用工具，不内置任何版权内容。
