# CHANGELOG

## 2026-12-04

- **改了什么**：README.md 从 25 字节占位标题（`# notEatOranges.github.io`）扩写成正经说明：仓库用途（域名锚点）、项目页索引、误删恢复手册；新增本 CHANGELOG.md。
- **为什么**：本仓库今天被误删，1996818.xyz 整个域名下所有页面（mock-data-pro / qr-toolbox 等）全部 404。恢复后发现 README 只有一行标题，完全看不出这仓库是干啥的、为什么不能删，很容易被再次误删。
- **影响面**：纯文档改动，不影响 Pages 构建产物；仓库仍只有 CNAME + README + CHANGELOG 三个文件。
- **踩坑**：GitHub 恢复已删仓库（Settings → Deleted repositories → Restore）后，Pages 配置随仓库**异步**恢复——恢复完的十几分钟里 `has_pages=false`、全域 404，别急着动手；超时未恢复才去 Settings → Pages 手动选 Deploy from a branch: `main` / `(root)`；仓库里的 CNAME 文件会把 1996818.xyz 自动挂回去。
