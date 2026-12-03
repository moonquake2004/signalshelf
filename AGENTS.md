# 信号书架 · SignalShelf 项目规范

本项目是个人中英双语深度文章库，托管于 GitHub Pages。

- 线上地址：https://moonquake2004.github.io/signalshelf/
- GitHub 仓库：https://github.com/moonquake2004/signalshelf（`main` 分支根目录直接发布）

## 目录结构

- `index.html`：文章库首页，维护 `ARTICLES` 数组用于检索和展示文章卡片
- `articles/`：所有双语文章 HTML 与本地配图资源目录（如 `articles/<slug>-assets/`）
- `exports/`：本地导出的速读图与朋友圈 9 图分页 PNG（已在 `.gitignore` 中排除，不推送到 GitHub）

## 新增文章标准工作流

当用户提供新的文章链接（尤其是 X / Twitter 长文）时，按以下步骤执行：

1. **抓取正文与配图**：
   - X 文章优先通过 `https://api.fxtwitter.com/<user>/status/<id>` 获取完整 JSON。
   - 下载文章封面图及全部正文插图至 `articles/<slug>-assets/`，确保 HTML 使用相对路径引用本地图片。
2. **生成中英对照 HTML**：
   - 保存为 `articles/<slug>.html`。
   - 保留所有原文图片与结构，顶部导航栏包含返回 `../index.html` 的链接，支持「并排对照 / 逐段对照 / 仅中文 / 仅英文」四种阅读模式、阅读进度条及深浅色主题切换。
3. **更新首页索引**：
   - 在 `index.html` 的 `ARTICLES` 数组顶部追加新文章记录（含中文标题、英文原标题、作者、日期、标签、摘要与相对链接）。
4. **导出手机端分页长图**：
   - 按章节合理合并为不超过 9 页的逐段对照 HTML，使用本地 Google Chrome 无头模式以 `640px` 视口、`2x` 缩放（输出宽度 `1280px`）渲染为高清 PNG，保存至 `exports/<slug>/pages/page-01.png` ... `page-09.png`（方便直接发朋友圈）。
   - 如需速读版信息图，输出至 `exports/<slug>/<slug>-speedread.png`。
   - **最后一页底端落款**：在最后一页（如 `page-09.png`）底端必须附带信号书架网址 `https://moonquake2004.github.io/signalshelf/` 与 `制作 by waterfly` 文字。
5. **发布上线**：
   - 执行 `git add .`、`git commit` 与 `git push origin main`，GitHub Pages 将自动重新构建并更新线上站点。
