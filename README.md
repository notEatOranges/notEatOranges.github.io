# notEatOranges.github.io —— 域名锚点仓库（⚠️ 勿删）

## 这个仓库是干嘛的

这是 GitHub Pages 的**用户站点**仓库。它本身**没有任何页面内容**，核心只有一个 `CNAME` 文件（内容 = `1996818.xyz`），作用是把自定义域名 **1996818.xyz** 绑定到本账号的 GitHub Pages 上。

真正有用的工具页面都在别的仓库（GitHub Pages 项目站点），它们会**自动**挂到这个域名下面：

| 线上地址 | 内容 | 源码 |
| --- | --- | --- |
| https://1996818.xyz/testFile/mock-data-pro/ | 假数据生成器 Pro | [notEatOranges/testFile](https://github.com/notEatOranges/testFile) 仓库 `testFile/mock-data-pro/` |
| https://1996818.xyz/testFile/qr-toolbox/ | 二维码·条形码生成器 | 同上，`testFile/qr-toolbox/` |
| https://1996818.xyz/testFile/mock-data-generator.html | 假数据生成器（单文件版） | 同上，`testFile/mock-data-generator.html` |

> 主页 https://1996818.xyz/ 历史上就没有 index.html，一直是 404，属正常现象，不是坏了。

## ⚠️ 教训（2026-12-04 实际发生过）

**删掉本仓库 = 1996818.xyz 整个域名下所有页面全部 404**（项目仓库本身不受影响，代码都在）。

误删恢复手册：

1. GitHub → 个人 Settings → Repositories → **Deleted repositories** → 对本仓库点 **Restore**（删除 90 天内可恢复，代码历史原样带回）
2. Pages 配置一般会随仓库异步恢复（2026-12-04 实测：恢复完 `has_pages` 迟了约 20 分钟才变 true，期间站点全 404，别慌）；如果等了十几分钟还是 404，到本仓库 Settings → Pages 检查，没开就手动选 **Deploy from a branch** → `main` / `(root)` → Save
3. 等 DNS/证书生效几分钟，域名下所有页面自动复原（`CNAME` 文件还在仓库里，域名会自动挂回去）

## 其他

- 本仓库只需要 `CNAME` + `README.md`（+ `CHANGELOG.md`），不要放别的东西，也不要删任何文件
- 历史上绑过 `iosipa.me`，现已换成 `1996818.xyz`
- 想让主页有内容（比如工具导航页），在本仓库加 `index.html` 即可
