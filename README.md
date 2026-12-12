# Neo video Hub · APK 下载镜像

这是 Neo video Hub（Android TV/IPTV 直播+点播客户端）的**公开 APK 下载镜像仓库**。源码在私有仓库 `Robincheng34/NeoVideoHub`。

## 直接下载

- 最新版本：**v1.1.0**（本轮更新 2026-12-12：4K片库实测分级）
- Release 页（可直接点下载）：https://github.com/Robincheng34/NeoVideoHub-apk/releases/latest
- 最新直链：`https://github.com/Robincheng34/NeoVideoHub-apk/releases/download/v1.1.0/NeoVideoHub-v1.1.0-4k-verdict.apk`
- MD5：`465134bea6715ce4d972541613240fce` · 大小 29,479,851 字节

## 本版本更新内容

- **4K片库按实测分辨率分级**：揭穿上游「标题写4K、实际1080p+HDR」的虚标。新增 `QualityVerdict`，按「码流地址 + 片名」双键持久化真实解码高度（解码实测 M 优先于主清单证据 P）。
- **起播不再用标题推断分辨率**：m3u8 主清单探不到 `RESOLUTION` 时不再按「地址/组名含4K」标成 2160，宁可首帧给真值也不虚标。
- **片库/详情三色标注 + 证据排序**：`真4K`（绿）/ `实测1080P·标4K`（橙）/ `未证实4K`（灰），证实真4K 排最前、实测非4K 垫底；播过一部即自动准一部。
- **HDR 渲染不兼容熔断**：老 Adreno 遇到 `BT.2020 PQ OpenGL output isn't supported` 时不再无限重试同源（实测 19 次黑屏打转 → 2 次熔断并提示，转普通源或下一集）。
- 已实测机型：vivo V2408A（骁龙8至尊 / Android 17）、OnePlus HD1910（骁龙855 / Android 11），全链路 0 崩溃。

## 历史版本

| 版本文件 | 说明 |
| --- | --- |
| `NeoVideoHub-v1.1.0-4k-verdict.apk` | 4K片库实测分级 + HDR渲染熔断（最新） |
| `NeoVideoHub-v1.1.0-gpu-adaptive.apk` | GPU特效能力运行时自适应 |
| `NeoVideoHub-v1.1.0-16kb-fix.apk` | `libncnn_ai.so` 16KB 页对齐（Android 15+） |
| `NeoVideoHub-v1.1.0-release.apk` | 首个 1.1.0 发行包 |

## 安装说明

- 包名 `com.sourcehub.tv`（覆盖安装不丢收藏/历史/直播源记忆）
- arm64-v8a · Android 8.0+ · 应用图标名「Neo video Hub」
- 电视浏览器打开直链下载后安装，或 U 盘拷贝安装，或 `adb install -r`

个人自用工具，不内置任何版权内容。
