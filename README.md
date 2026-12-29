# 星米自习室 · Xingmi Studyroom

在线 PWA：<https://zhe75qing.github.io/xingmi-studyroom/>

**Anki 桌面工作台 1.1.0**：下载 [`xingmi-workspace-anki-1.1.0.ankiaddon`](https://github.com/zhe75qing/xingmi-studyroom/raw/main/xingmi-workspace-anki-1.1.0.ankiaddon)

![星米工作台在 Anki 中的实际界面](https://zhe75qing.github.io/xingmi-studyroom/docs/images/anki-workbench-home.png)

## Anki 工作台

把 Anki 主窗口变成一个像 Synapse（Anki 插件 `236979321`）一样的完整工作台：

- **顶部保留** Anki 自带的牌组 / 添加 / 浏览 / 统计 / 同步栏，浏览、统计、添加仍打开 Anki 原生窗口
- **左侧原生图标栏**：小屋、专注、衣橱、商店、扭蛋、设置、Anki；当前页面高亮
- **全宽内容区**：首页仪表盘、番茄钟 / 专注、Anki 结算、衣橱 / 染色 / 素材工坊、商店、扭蛋、设置
- 点左侧「Anki」回到 Anki 牌组列表；点「设置」直接打开工作台设置
- JSON 备份直接保存到系统「下载」文件夹，并提示完整保存路径

### 安装

1. 下载上面的 `.ankiaddon` 文件。
2. 打开 Anki →「工具 → 插件 → 从文件安装…」→ 选择该文件 → 重启 Anki。
3. 第一次进入仍需完成星米的 5 步捏脸引导；之后启动会自动显示工作台。

也可以关闭 Anki，把插件文件夹手动放到 Anki 数据目录的 `addons21/xingmi_studyroom`。网页包的 `dist/` 目录里保留了同样的本地打包文件；仓库根目录提供可直接安装的 `.ankiaddon`。

**要求**：带 PyQt6-WebEngine 的 Anki 桌面版（已在 Windows / Anki 26.9.2 实测）。**AnkiDroid 和 iOS 版 Anki 不能加载桌面插件**。工作台使用独立 WebEngine 存档（Anki 数据目录下的 `xingmi_workspace_web`），和浏览器 PWA 的进度互不相通。

### 参考与许可

交互布局思路参考 MIT 许可的 Synapse（Anki 插件 `236979321`）；本插件是独立实现，不含 Synapse 的代码、图像、声音、品牌素材或 AI 服务。

## 网页 PWA 1.0.5

同一套学习、换装、扭蛋和专注玩法也可以直接在浏览器里使用：

- 支持手机 / 平板添加到主屏幕、离线缓存（Service Worker 联网优先、断网回退）
- 专注计时 25 / 45 / 60 分钟、手动打卡、AnkiConnect 读取、CSV / 剪贴板导入、错题小测
- 商店、衣橱、染色、套装卡、搭配卡 PNG、扭蛋与 SSR 保底
- 设置里的 JSON 导出 / 导入、素材工坊、重新捏脸
- 早期 Android 悬浮窗 APK 只在 v1.0.1 的 Release 中作为历史归档，已暂停；当前电脑端推荐使用上面的 Anki 工作台

## 仓库文件

- `xingmi-studyroom.zip`：GitHub Actions 解压到 `_site` 后发布到 GitHub Pages 的网站包；包含完整网页、README、`dist/` 安装包、文档与验收记录
- `xingmi-workspace-anki-1.1.0.ankiaddon`：可直接安装的 Anki 插件
- `.github/workflows/deploy.yml`：Pages 部署工作流

详细安装、数据位置、技术结构与实测记录在网站包的 `docs/ANKI-WORKSPACE.md` 与 `docs/QA-WORKBENCH-1.1.0.md`，部署后可从 <https://zhe75qing.github.io/xingmi-studyroom/docs/ANKI-WORKSPACE.md> 查看。
