---
description: static-release 仓库开发规范：新增或变更落地页、站点与路由配置时必须同步更新 README.md
---

# static-release 仓库规范

项目完整结构、落地页模板与现有站点清单见根目录 [`README.md`](./README.md)。涉及目录结构查询、新增落地页或修改站点路由前，先阅读该文档。

## 一、新增或变更落地页规范

执行新增、复制或修改落地页（`advertising*`、`share*`、`promotion*`、`iosDownload*` 等）时，逐项核对以下条目：

1. **目录与命名**：在目标 `<分组>/<品牌>/` 下顺延编号命名目录；新建顶层分组时同时创建 `<分组>/server.conf`，并提醒用户让运维在 Nginx 主配置中 `include`。
2. **Nginx 配置**：在对应分组的 `server.conf` 中新增或修改 `server` 块，`root` 必须为 `/www/static/release/<仓库相对路径>` 且大小写与实际目录完全一致。
3. **页面配置替换**：从现有页面复制模板后，逐项替换以下字段，确保全部为新页面对应值：
   - 社交分享域名（`og:url`、`og:image`、`og:image:secure_url`）
   - 广告像素（Meta Pixel ID：`fbq("init", ...)` 及 `<noscript>` 中的 `id`）
   - 下载与跳转目标（APK 页的 `APK_NAME`、`APK_BASE`、Telegram 链接、`API_BASE`；PWA 页的 `H5_URL` 与 `manifest.json` 名称图标）
   - 页面基础信息与素材（`<title>`、`lang`、`favicon`、`ogimage.jpg`、`files/` 内图片与文案）

## 二、文档同步更新规则（必须执行）

凡是本次改动触及以下任一情形，必须在同一任务内同步更新根目录 [`README.md`](./README.md)，做到文档与仓库目录、`server.conf` 完全一致后才可结束任务：

1. **新增、删除、重命名或迁移**任意落地页或子站点目录。
2. **新增、删除或调整**顶层业务分组或品牌目录（同步更新「目录总览」与「各分组站点与落地页清单」）。
3. **修改任意 `server.conf`** 中的域名绑定（`server_name`）、目录映射（`root`）或特殊路由规则。
4. **新增或变更**落地页通用模板、文件结构约定或上线流程。

单纯更新已有业务后台构建产物（如仅替换 `appmgr`、`lgm`、`u88Games` 里的静态构建文件，且目录结构与 `server.conf` 均无变化）时，无需修改 `README.md`。
