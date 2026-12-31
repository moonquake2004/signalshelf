# 信号书架 · SignalShelf 项目规范

本项目是个人中英双语深度文章库，托管于 GitHub Pages。本仓库同时是豆包工作项目目录中的本地工作副本（`main` 分支已关联 `origin`，可直接提交与推送）。

- 线上地址：https://moonquake2004.github.io/signalshelf/
- GitHub 仓库：https://github.com/moonquake2004/signalshelf（`main` 分支根目录直接发布）

## 目录结构

- `index.html`：书架首页外壳（Vite 构建产物），加载 `assets/index-CiUothiu.js` 与 `assets/index-DMAijKkw.css`，引用 `favicon.svg`
- `assets/index-CiUothiu.js`：前端 bundle，**文章索引数组内嵌其中**。在文件中搜索 `a5=[{slug:` 可定位 `ARTICLES` 数组（字段：`slug`、`titleZh`、`titleEn`、`author`、`date`、`tags`、`summary`、`href`、`liveUrl`，可选 `coverImage`），数组按新文章在前排序
- `articles/`：所有双语文章 HTML 与本地配图资源目录（如 `articles/<slug>-assets/`）
- `exports/`：本地导出的速读图与朋友圈 9 图分页 PNG（已在 `.gitignore` 中排除，不推送到 GitHub）
- `README.md`：文章目录表格，新增文章后同步追加一行

> 注意：首页由 React 源码（旧路径 `~/gemini工作区/signalshelf-react-bits-demo`，未随项目迁移）经 Vite 构建后落入本仓库。该源码目录停留在 2026-12-13 的 11 篇文章版本，已落后于线上；未同步 `src/data/articles.ts` 之前，**不要用重新构建的方式覆盖本仓库的 `assets/index-CiUothiu.js`**，请直接按下方第 3 步向 bundle 内数组插入新记录。

## 新增文章标准工作流

当用户提供新的文章链接（尤其是 X / Twitter 长文）时，按以下步骤执行：

1. **抓取正文与配图**：
   - X 文章优先通过 `https://api.fxtwitter.com/<user>/status/<id>` 获取完整 JSON。
   - 下载文章封面图及全部正文插图至 `articles/<slug>-assets/`，确保 HTML 使用相对路径引用本地图片。
2. **生成中英对照 HTML**：
   - 保存为 `articles/<slug>.html`。
   - 保留所有原文图片与结构，顶部导航栏包含返回 `../index.html` 的链接，支持「并排对照 / 逐段对照 / 仅中文 / 仅英文」四种阅读模式、阅读进度条及深浅色主题切换。
3. **更新首页索引**：
   - 在 `assets/index-CiUothiu.js` 的 `ARTICLES` 数组（`a5=[{slug:` 起始）最前面插入一条新记录，字段写法与相邻条目保持一致（字符串用反引号，`liveUrl` 引用数组上方的 `LIVE_BASE_URL` 常量 `${i5}` 时为站内链接、为推文地址时写官方原文 URL），插入后保存并检查该文件仍能正常加载。
   - 同步在 `README.md` 的文章表格顶部追加一行。
4. **导出手机端分页长图**：
   - 按章节合理合并为不超过 9 页的逐段对照 HTML，使用本地 Google Chrome 无头模式以 `640px` 视口、`2x` 缩放（输出宽度 `1280px`）渲染为高清 PNG，保存至 `exports/<slug>/pages/page-01.png` ... `page-09.png`（方便直接发朋友圈）。
   - 如需速读版信息图，输出至 `exports/<slug>/<slug>-speedread.png`。
   - **最后一页底端落款**：在最后一页（如 `page-09.png`）底端必须附带信号书架网址 `https://moonquake2004.github.io/signalshelf/` 与 `制作 by waterfly` 文字。
5. **本地自检**：
   - 在仓库根目录执行 `python3 -m http.server 8000` 后打开 `http://localhost:8000/`，确认首页能检索到新文章、文章页配图正常。
6. **发布上线**：
   - 执行 `git add .`、`git commit` 与 `git push origin main`，GitHub Pages 将自动重新构建并更新线上站点。
