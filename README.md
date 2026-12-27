# 阿布价格行为 · 模块化交易知识库

这是一个 **100% 纯云端、零本地开发环境** 的个人交易手册框架。通过 **GitHub Pages + GitHub Actions 自动索引**，以后每次新增章节只需在 GitHub 网页端向 `chapters/` 目录下粘贴一个 HTML 文件，左侧导航目录与首页分类卡片就会自动更新。

## 一、首次上线（纯浏览器 3 步搞定）

1. **创建仓库并上传文件**
   - 登录 GitHub，点击右上角 `+` -> `New repository`，命名如 `trading-handbook`（公开 `Public` 即可免费使用 GitHub Pages）。
   - 进入空仓库后点击 **uploading an existing file**，把解压后的所有文件和文件夹（含 `.github`、`chapters`、`index.html`、`chapters.json`、`SKILL.md`）直接拖进去，点击 `Commit changes`。
2. **开启 GitHub Actions 写入权限（让目录自动更新）**
   - 进入仓库 `Settings` -> `Actions` -> `General`。
   - 滑到底部 `Workflow permissions`，勾选 **Read and write permissions**，点击 `Save`。
3. **开启 GitHub Pages 发布网站**
   - 进入仓库 `Settings` -> `Pages`。
   - `Build and deployment` 下 `Branch` 选择 `main`（文件夹保持 `/ (root)`），点击 `Save`。
   - 等待约 30 秒刷新页面，顶部会出现你的专属永久网址：`https://<你的用户名>.github.io/trading-handbook/`。

## 二、以后如何 10 秒扩充新章节

1. 在对话中把你的笔记、书摘或复盘发给 Gemini，说一句：**「按交易手册规范生成第 04 章」**（已保存的 `trading-handbook-chapter` Skill 会自动生效）。
2. 打开你的 GitHub 仓库，点进 `chapters/` 文件夹 -> 右上角 `Add file` -> `Create new file`。
3. 文件名填 `04-你的英文短名.html`，粘贴代码后点击 `Commit changes`。
4. 30 秒后刷新你的知识库网址，新章节已自动归类出现在左侧导航栏和首页卡片中！
