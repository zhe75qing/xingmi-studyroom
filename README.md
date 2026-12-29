# 星米自习室 · Xingmi Studyroom

把认真学习的时间换成星布币、裙子、发型与扭蛋惊喜的本地优先自习室。现在有两种使用方式：

- **网页 PWA（手机 / 平板 / 电脑，立即可用）**：<https://zhe75qing.github.io/xingmi-studyroom/>
- **Android 悬浮窗版（在 Anki 上面看见星米）**：到 [Releases](https://github.com/zhe75qing/xingmi-studyroom/releases/latest) 下载 `xingmi-studyroom-android-1.0.1.apk`，需要 Android 10 或更新版本。

> iPhone / iPad 不允许第三方 App 跨 App 悬浮窗，只能使用网页 PWA + 分屏 / 台前调度；这不是代码能绕过的限制。

## 在 Anki 上看见星米（Android）

1. 安装 APK，打开「星米自习室」，完成初始捏脸。
2. 点右上角齿轮 →「设置」→「Anki 悬浮窗（Android）」→「开启 / 关闭 Anki 悬浮窗」。
3. 首次会跳到系统的「显示在其他应用上层」页面；允许「星米自习室」后返回，小窗会自动出现。
4. 切到 Anki 就能看到迷你自习室：拖标题栏移动，「—」收成写着「星」的悬浮球，点球展开，「↻」刷新，「×」或通知栏「关闭悬浮窗」结束。
5. 导出 JSON / Anki CSV / 搭配卡 PNG 会保存到「下载 / 星米自习室」；导入备份、素材工坊等文件选择请在完整 App 里操作。

小米 / HyperOS 如果一段时间后悬浮窗被系统收走，请在系统应用设置里允许「星米自习室」后台运行，并关闭省电限制。其他限制与排查见 [Android 悬浮窗版说明](https://zhe75qing.github.io/xingmi-studyroom/docs/ANDROID-OVERLAY.md)。

## 这个版本有什么

- 完整 PWA：首次捏脸、专注计时（25 / 45 / 60 分钟）、手动打卡、Anki 快速记入 / CSV / 本机 AnkiConnect 只读、错题间隔复习、14 级成长、70 件换装收藏、染色台、套装、搭配卡 PNG、扭蛋、素材工坊、JSON 备份、离线缓存。
- Android 原生壳：系统级悬浮窗（`TYPE_APPLICATION_OVERLAY`）、可拖动迷你 WebView、悬浮球、前台服务通知、应用内开关、原生文件导出。
- 第一版奶油贴纸风界面保持不变；本次只增加 Android 入口与桥接，不改现有布局。

## 已知限制

- Android APK 用系统 WebView 加载线上同一套页面，**首次打开需要联网**；之后会跟随线上版本更新，离线能力沿用网页的 Service Worker。
- 本次完成了 APK 构建、签名、清单检查和浏览器模拟桥接测试，**尚未在 Android 真机上安装验证**；不同厂商对悬浮窗和后台的管控不同，需要安装后实际确认。
- AnkiDroid API / ContentProvider 尚未接线；AnkiConnect 只适用于电脑端本机 Anki。
- 角色、服装、背景等均为本项目原创占位素材，不包含其他游戏官方图片、角色或 Logo。

版本：1.0.1 · Android versionCode 2 · minSdk 29 / targetSdk 34
