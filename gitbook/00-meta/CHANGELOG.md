# 更新日志

## 2026-12-17

- 类型：基线建立
- 输入：源文档 `深度学习 & 计算机视觉.md`
- 变更：创建 `inbox/`、`gitbook/`、`backups/`、`versions/` 及元数据文件。
- 备份：`backups/深度学习 & 计算机视觉_20261217_183726.md`
- 说明：确认以主笔记为唯一事实源，GitBook 为发布视图；每日 21:00 执行保守整合。

## 2026-12-17 19:01

- 类型：最小发布准备
- 输入：GitBook 结构基线
- 变更：新增 `gitbook/.gitbook.yaml`；按 GitBook 官方推荐的二级分组结构重写 `gitbook/SUMMARY.md`。
- 备份：`backups/20261217_190137_publish_prep/`
- 说明：仅补齐发布配置与目录导航，未改写主笔记正文，未执行线上发布。

## 2026-12-17 19:03

- 类型：本地预览
- 输入：GitBook 结构与 SUMMARY 导航
- 变更：新增仅用于本地预览的 `preview.html`、`_sidebar.md` 和 `preview-assets/`；启动本地 HTTP 服务进行排版检查。
- 备份：`backups/20261217_190344_before_local_preview/`
- 说明：当前预览由 docsify 渲染，是近似效果，不代表 GitBook 官方最终样式；未执行线上发布。

## 2026-12-17 19:08

- 类型：本地预览增强
- 输入：本地 docsify 预览页
- 变更：加入本地 KaTeX 资源与 auto-render 插件；预览页支持行内公式与块级公式；新增 `_math_test.md` 用于公式显示验证。
- 备份：`backups/20261217_190841_before_katex_preview/`
- 说明：公式渲染在本地预览中已验证；正式 GitBook 站点的公式渲染仍以线上发布结果为准。

## 2026-12-17 19:14

- 类型：GitHub 发布准备
- 输入：GitHub 仓库 `wjq-ctrl/Martial-Arts-Secret-Manual`
- 变更：初始化本地 Git 仓库；新增 `.gitignore`；提交并推送 `gitbook/` 正式内容到 `main`。
- 提交：`1459dda Initial GitBook textbook structure`
- 说明：仅推送 GitBook 正式内容；预览文件、输入、备份、版本与主笔记未推送。

## 2026-12-17 19:35

- 类型：内容迁移
- 输入：主笔记 `深度学习 & 计算机视觉.md` 的 3DGS 章节
- 变更：新增 `gitbook/02-computer-vision/3d-gaussian-splatting.md`；更新 `SUMMARY.md` 与分章 README。
- 备份：`backups/20261217_193519_before_3dgs_migration/`
- 说明：首个教材正文样板；来源、公式和论文/代码差异已标注；尚未推送到 GitHub。
