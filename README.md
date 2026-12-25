# static-release 项目说明

本仓库集中存放所有可直接上线的静态网页文件与 Nginx 域名配置。服务器会将本仓库拉取到 `/www/static/release/` 目录，各顶层目录下的 `server.conf` 负责把域名映射到对应的静态页面文件夹，并统一设置缓存策略（默认 `index.html` 缓存 5 分钟，其余静态资源缓存 7 天）。

---

## 一、目录总览

仓库的 12 个顶层目录按业务线划分为两类：

| 顶层目录 | 分类 | 包含品牌 / 子站点 | 路由配置 | 作用说明 |
| :--- | :--- | :--- | :--- | :--- |
| `goldnile` | 游戏落地页 | `goldnile`、`cleoGems`、`nileStar`、`pharaohQuest`、`momoSpin`、`himaGold` | `goldnile/server.conf` | 多品牌游戏推广广告页、PWA 商店页、分享页、iOS 引导页 |
| `anubisriches` | 游戏落地页 | `anubisriches`、`mahjongidr`、`win8game`、`bubblepopfun-AR`、`bubblepopfun-ID` | `anubisriches/server.conf` | 游戏推广广告页、分享页与单页站点 |
| `boraGiro` | 游戏落地页 | `boraGiro` | `boraGiro/server.conf` | 巴西葡语市场广告页、PWA 商店页、分享页、iOS 引导页 |
| `ball` | 游戏落地页 | `egyBall` | `ball/server.conf` | 广告页、活动页（`promotion*`）、分享页、iOS 引导页 |
| `enjoy` | 游戏落地页 | `enjoyplusplus`、`tapjoy` | `enjoy/server.conf` | 游戏推广广告页与分享页 |
| `pharaohQuest` | 游戏落地页 | `pharaohQuest` | `pharaohQuest/server.conf` | `pharaohQuest` 独立分组的广告页与 iOS 引导页 |
| `jp` | 游戏落地页 | `jp77.xyz`、`jp168.online`、`jp168.xyz` | `jp/server.conf` | 简单静态单页 |
| `appmgr` | 业务后台 | `dev`、`test`、`prod` | `appmgr/server.conf` | 管理后台前端编译产物 |
| `lgm` | 业务后台 | `dev`、`test`、`prod` | `lgm/server.conf` | 管理后台前端编译产物 |
| `u88Games` | 官网 | `test`、`prod` | `u88Games/server.conf` | 多页面官网，含多语言 `/id/` 路由与自定义 404 |
| `mysticgame` | 官网 | `web` | `mysticgame/server.conf` | MysticGame 官网静态页 |
| `docs` | 工具页 | `html` | `docs/server.conf` | 展示公开 S3 存储桶文件目录的前端列表页 |

---

## 二、落地页形态与目录约定

落地页目录层级统一为 `<分组>/<品牌>/<页面目录>`，页面目录按用途顺延编号命名：`advertisingN`（广告页）、`shareN`（分享页）、`promotionN`（活动页）、`iosDownloadN`（iOS 安装引导页）。

仓库内常见三种落地页模板：

1. **APK 下载页**
   - 参考模板：`goldnile/cleoGems/advertising13`、`boraGiro/boraGiro/advertising11`
   - 常见文件：`index.html`、`favicon.ico`、`ogimage.jpg`、`files/`（背景图、按钮图、`common.js`）
   - 核心逻辑：页面加载上报 `/onshow`；点击下载时把 `fbclid`、`_fbp`、`leadId` 与当前链接写入剪贴板用于归因，然后触发 APK 下载并上报 `/ondownload`。

2. **PWA 仿应用商店页**
   - 参考模板：`goldnile/goldnile/advertising20`、`boraGiro/boraGiro/share2`
   - 常见文件：在普通单页基础上增加 `manifest.json` 和 `sw.js`，以及应用图标与游戏截图
   - 核心逻辑：引导用户添加到手机桌面，并把追踪参数拼接到 `H5_URL`（含 `channel` 渠道号）跳转进入 H5 游戏。

3. **iOS 安装引导页**
   - 参考模板：`boraGiro/boraGiro/iosDownload1`
   - 常见文件：`index.html`、`files/`（背景图与步骤示意图）
   - 核心逻辑：向 iOS 用户展示添加到主屏幕或安装描述文件的图文步骤。

---

## 三、新增落地页操作步骤

### 1. 创建目录并复制模板

确定目标分组与品牌后，顺延现有编号新建目录（例如 `goldnile/cleoGems/advertising14`），并从同类型的最新页面目录完整复制一份文件作为起点。

### 2. 逐项修改页面配置

复制完成后，核对并更新以下内容：

- **基础与素材**：替换 `favicon.ico`、`ogimage.jpg` 与 `files/` 中的背景图、图标、截图；更新 `<title>`、`lang` 属性与页面文案。
- **社交分享域名**：页面包含 `og:url`、`og:image`、`og:image:secure_url` 时，全部替换为新域名。
- **广告像素**：更新 Meta Pixel ID（`fbq("init", "...")` 及 `<noscript>` 中的 `id=...`）。
- **下载或跳转目标**：
  - APK 页：更新 `APK_NAME`、`APK_BASE`、Telegram 跳转链接（`goToTelegram`），确认打点地址 `API_BASE`。
  - PWA 页：更新 `H5_URL`（核对域名与 `channel` 渠道号），同步修改 `manifest.json` 中的应用名称与图标路径。

### 3. 在 `server.conf` 追加路由

在对应分组的 `server.conf` 末尾追加一个 `server` 块，`root` 路径必须以 `/www/static/release/` 开头，且大小写与仓库目录完全一致：

```nginx
server {
        listen  80;
        server_name  你的新域名;
        root /www/static/release/<分组>/<品牌>/<页面目录>;

        location = /index.html {
            expires 5m;
        }

        location / {
            expires 7d;
        }
}
```

如果新增的是**全新顶层分组**，除了新建 `<分组>/server.conf`，还需要运维在服务器 Nginx 主配置中 `include` 这份文件。

### 4. 同步更新本文档

完成页面与 `server.conf` 修改后，把新页面条目补充到本文档第四节对应的分组表格中（若涉及新分组或新品牌，同步更新第一节总览表）。

### 5. 提交并配合上线

1. 将新增页面目录、修改后的 `server.conf` 与更新后的 `README.md` 一并提交推送（提交信息可参考 `upload cleoGems/advertising14`）。
2. 确认新域名已完成 DNS 解析与 HTTPS/CDN 配置，服务器拉取本仓库到 `/www/static/release` 并重载 Nginx 后生效。

---

## 四、各分组站点与落地页清单

### goldnile（`goldnile/server.conf`）

| 页面目录 | 绑定域名 | 类型 |
| :--- | :--- | :--- |
| `goldnile/goldnile/advertising1` | `fun.goldnile.xyz` | APK 落地页 |
| `goldnile/goldnile/advertising2` | `goldnile.dg91.uk` | APK 落地页 |
| `goldnile/goldnile/advertising3` | `nile.dg91.uk` | APK 落地页 |
| `goldnile/goldnile/advertising4` | `hig.goldnile.xyz` | APK 落地页 |
| `goldnile/goldnile/advertising5` | `goldnile88.dg91.uk` | APK 落地页 |
| `goldnile/goldnile/advertising6` | `spin.goldnile.xyz` | APK 落地页 |
| `goldnile/goldnile/advertising7` | `spin.momospin.com` | APK 落地页 |
| `goldnile/goldnile/advertising8` | `promo.momospin.com` | APK 落地页 |
| `goldnile/goldnile/advertising9` | `event.goldnile.xyz` | APK 落地页 |
| `goldnile/goldnile/advertising10` | `portal.goldnile.xyz` | APK 落地页 |
| `goldnile/goldnile/advertising11` | `www.goldniles.com` | APK 落地页 |
| `goldnile/goldnile/advertising12` | `promo.goldniles.com` | PWA 落地页 |
| `goldnile/goldnile/advertising13` | `gift.goldniles.com` | PWA 落地页 |
| `goldnile/goldnile/advertising14` | `pwa.goldniles.com` | PWA 落地页 |
| `goldnile/goldnile/advertising15` | `spin.goldniles.com` | PWA 落地页 |
| `goldnile/goldnile/advertising16` | `play.goldnilegames.com` | PWA 落地页 |
| `goldnile/goldnile/advertising17` | `spin.playgoldnile.net` | PWA 落地页 |
| `goldnile/goldnile/advertising18` | `play.playgoldnile.net` | PWA 落地页 |
| `goldnile/goldnile/advertising19` | `club.goldnilefun.com` | PWA 落地页 |
| `goldnile/goldnile/advertising20` | `gold.pharaohquestfun.com` | PWA 落地页 |
| `goldnile/goldnile/iosDownload` | `iosdownloads.goldniles.com` | iOS 引导页 |
| `goldnile/goldnile/iosDownload2` | `pwadownloads.goldniles.com` | iOS 引导页 |
| `goldnile/goldnile/share1` | `app.goldnile.xyz` | 分享页 |
| `goldnile/goldnile/shareTest` | `test_share.momospin.com` | 测试分享页 |
| `goldnile/momoSpin/advertising1` | `joy.momospin.com` | APK 落地页 |
| `goldnile/momoSpin/advertising2` | `app.momospin.com` | APK 落地页 |
| `goldnile/momoSpin/share` | 未配置路由 | 历史分享页目录 |
| `goldnile/nileStar/advertising1` | `promo.nile-star.com` | APK 落地页 |
| `goldnile/nileStar/advertising2` | `play.nile-star.com` | APK 落地页 |
| `goldnile/nileStar/advertising3` | `club.nile-star.com` | APK 落地页 |
| `goldnile/nileStar/advertising4` | `nilestar.pharaohquestfun.com` | APK 落地页 |
| `goldnile/nileStar/advertising5` | `spin.nilestarfun.com` | APK 落地页 |
| `goldnile/nileStar/advertising6` | `play.nilestarfun.com` | PWA 落地页 |
| `goldnile/nileStar/iosDownload` | `pwadownloads.nilestarfun.com` | iOS 引导页 |
| `goldnile/nileStar/share` | `www.nile-star.com` | 分享页 |
| `goldnile/nileStar/share2` | `spin.nile-star.com` | 分享页 |
| `goldnile/pharaohQuest/advertising1` | `start.pharaohquest.com` | APK 落地页 |
| `goldnile/pharaohQuest/advertising2` | `club.pharaohquest.com` | APK 落地页 |
| `goldnile/pharaohQuest/advertising3` | `spin.pharaohquest.com` | APK 落地页 |
| `goldnile/pharaohQuest/advertising4` | `play.pharaohquest.net` | APK 落地页 |
| `goldnile/pharaohQuest/advertising5` | `spin.pharaohquest.net` | APK 落地页 |
| `goldnile/pharaohQuest/advertising6` | `start.pharaohquestfun.com` | APK 落地页 |
| `goldnile/pharaohQuest/share` | `www.pharaohquest.com` | 分享页 |
| `goldnile/cleoGems/advertising1` | `gold.cleogems.com` | APK 落地页 |
| `goldnile/cleoGems/advertising2` | `gift.cleogems.com` | APK 落地页 |
| `goldnile/cleoGems/advertising3` | `spin.cleogems.com` | APK 落地页 |
| `goldnile/cleoGems/advertising4` | `play.cleogemsfun.com` | APK 落地页 |
| `goldnile/cleoGems/advertising5` | `spin.cleogemsfun.com` | APK 落地页 |
| `goldnile/cleoGems/advertising6` | `club.cleogemsfun.com` | APK 落地页 |
| `goldnile/cleoGems/advertising7` | `spin.pharaohquestfun.com` | APK 落地页 |
| `goldnile/cleoGems/advertising8` | `play.cleogemsgame.com` | APK 落地页 |
| `goldnile/cleoGems/advertising9` | `gold.jufnexa.com` | APK 落地页 |
| `goldnile/cleoGems/advertising10` | `gift.pesviko.com` | APK 落地页 |
| `goldnile/cleoGems/advertising11` | `club.fenqavro.com` | APK 落地页 |
| `goldnile/cleoGems/advertising12` | `play.xomderia.com` | APK 落地页 |
| `goldnile/cleoGems/advertising13` | `club.jomxelira.com` | APK 落地页 |
| `goldnile/cleoGems/share` | `www.cleogems.com` | 分享页 |
| `goldnile/himaGold/advertising1` | `play.himagold.net` | APK 落地页 |

### anubisriches（`anubisriches/server.conf`）

| 页面目录 | 绑定域名 | 类型 |
| :--- | :--- | :--- |
| `anubisriches/anubisriches/advertising1` | `anubisriches.topapp.uk` | APK 落地页 |
| `anubisriches/anubisriches/advertising4` | `vip.anubisriches.com` | APK 落地页 |
| `anubisriches/anubisriches/advertising7` | `event.momospin.com` | APK 落地页 |
| `anubisriches/anubisriches/advertising8` | `anubisriches66.herovv.uk` | APK 落地页 |
| `anubisriches/anubisriches/advertising9` | `wheel.anubisriches.com` | APK 落地页 |
| `anubisriches/anubisriches/advertising10` | `wheel.playwellfit.com` | APK 落地页 |
| `anubisriches/anubisriches/advertising11` | `spin.pyramidfuns.com` | APK 落地页 |
| `anubisriches/anubisriches/advertising12` | `gold.pyramidfuns.com` | APK 落地页 |
| `anubisriches/anubisriches/advertising13` | `gold.zovkelumi.com` | APK 落地页 |
| `anubisriches/anubisriches/advertising14` | `gitf.tamxuvori.com` | APK 落地页 |
| `anubisriches/anubisriches/share1` | `www.anubisriches.com`、`anubisriches.com` | 分享页 |
| `anubisriches/mahjongidr/advertising21` | `mah.21th.uk` | APK 落地页 |
| `anubisriches/mahjongidr/advertising22` | `mahjong.goodggs.com` | APK 落地页 |
| `anubisriches/mahjongidr/advertising23` | `club.playwellfit.com` | APK 落地页 |
| `anubisriches/mahjongidr/share1` | `mahjongidr.afbgaming.app` | 分享页 |
| `anubisriches/win8game/advertising2` | `win8game.herovv.uk` | APK 落地页 |
| `anubisriches/win8game/advertising7` | `event.playwellfit.com` | APK 落地页 |
| `anubisriches/win8game/share1` | `win8.vip88b.net` | 分享页 |
| `anubisriches/bubblepopfun-AR` | `game.21th.uk` | 阿语单页 |
| `anubisriches/bubblepopfun-ID` | `play.21th.uk` | 印尼语单页 |

### boraGiro（`boraGiro/server.conf`）

| 页面目录 | 绑定域名 | 类型 |
| :--- | :--- | :--- |
| `boraGiro/boraGiro/advertising1` | `spin.boragiro.net` | PWA 落地页 |
| `boraGiro/boraGiro/advertising2` | `play.boragiro.net` | APK 落地页 |
| `boraGiro/boraGiro/advertising3` | `club.boragiro.com` | APK 落地页 |
| `boraGiro/boraGiro/advertising4` | `win.boragiro.com` | PWA 落地页 |
| `boraGiro/boraGiro/advertising5` | `play.gameboragiro.com` | APK 落地页 |
| `boraGiro/boraGiro/advertising6` | `spin.gameboragiro.com` | PWA 落地页 |
| `boraGiro/boraGiro/advertising7` | `spin.douraplay.com` | PWA 落地页 |
| `boraGiro/boraGiro/advertising8` | `gitf.solargame.net` | PWA 落地页 |
| `boraGiro/boraGiro/advertising9` | `boragiro.velora88.net` | APK 落地页 |
| `boraGiro/boraGiro/advertising10` | `play.solvixa.net` | APK 落地页 |
| `boraGiro/boraGiro/advertising11` | `spin.zoravixo.com` | APK 落地页 |
| `boraGiro/boraGiro/iosDownload1` | `pwadownloads.boragiro.net` | iOS 引导页 |
| `boraGiro/boraGiro/share1` | `app.boragiro.net` | 分享页 |
| `boraGiro/boraGiro/share2` | `games.zoravixo.com` | PWA 分享页 |

### ball（`ball/server.conf`）

| 页面目录 | 绑定域名 | 类型 |
| :--- | :--- | :--- |
| `ball/egyBall/advertising1` | `ball.luckykingegy.com` | 广告落地页 |
| `ball/egyBall/advertising2` | `box.luckykingegy.com` | 广告落地页 |
| `ball/egyBall/advertising3` | `goal.luckykingegy.com` | 广告落地页 |
| `ball/egyBall/advertising4` | `ball.luckykings66.com` | 广告落地页 |
| `ball/egyBall/advertising5` | `play.luckykings66.com` | 广告落地页 |
| `ball/egyBall/iosDownload` | `iosegyball.luckykingegy.com` | iOS 引导页 |
| `ball/egyBall/promotion1` | `egyball1.luckykingegy.com` | 活动页 |
| `ball/egyBall/promotion2` | `egyball2.luckykingegy.com` | 活动页 |
| `ball/egyBall/promotion3` | `egyball3.luckykingegy.com` | 活动页 |
| `ball/egyBall/promotion4` | `bet777.luckykingegy.com` | 活动页 |
| `ball/egyBall/share1` | `egyball.luckykingegy.com` | 分享页 |

### enjoy（`enjoy/server.conf`）

| 页面目录 | 绑定域名 | 类型 |
| :--- | :--- | :--- |
| `enjoy/enjoyplusplus/advertising5` | `game.enjoygg.com` | 广告落地页 |
| `enjoy/enjoyplusplus/advertising6` | `play.enjoygg.com` | 广告落地页 |
| `enjoy/enjoyplusplus/advertising7` | `spin.funmeditate.com` | 广告落地页 |
| `enjoy/enjoyplusplus/advertising8` | `club.funmeditate.com` | 广告落地页 |
| `enjoy/enjoyplusplus/advertising9` | `promo.shop888.uk` | 广告落地页 |
| `enjoy/enjoyplusplus/share1` | `www.enjoyplusplus.com` | 分享页 |
| `enjoy/tapjoy/advertising1` | `spin.tapok.uk` | 广告落地页 |
| `enjoy/tapjoy/advertising2` | `checkin.fashionsgame.com` | 广告落地页 |
| `enjoy/tapjoy/advertising3` | `tapjoy.tapok.uk` | 广告落地页 |
| `enjoy/tapjoy/advertising4` | `play.tapok.uk` | 广告落地页 |
| `enjoy/tapjoy/advertising5` | `promo.tapok.uk` | 广告落地页 |
| `enjoy/tapjoy/share1` | `www.fashionsgame.com` | 分享页 |

### pharaohQuest（`pharaohQuest/server.conf`）

| 页面目录 | 绑定域名 | 类型 |
| :--- | :--- | :--- |
| `pharaohQuest/pharaohQuest/advertising7` | `spin.downloadpharaohquest.com` | PWA 落地页 |
| `pharaohQuest/pharaohQuest/advertising8` | `play.downloadpharaohquest.com` | APK 落地页 |
| `pharaohQuest/pharaohQuest/iosDownload1` | `pwa.downloadpharaohquest.com` | iOS 引导页 |

### jp（`jp/server.conf`）

| 页面目录 | 绑定域名 | 类型 |
| :--- | :--- | :--- |
| `jp/jp77.xyz` | `jp77.xyz`、`www.jp77.xyz` | 静态单页 |
| `jp/jp168.online` | `jp168.online`、`www.jp168.online` | 静态单页 |
| `jp/jp168.xyz` | `jp168.xyz`、`www.jp168.xyz` | 静态单页 |

### 业务后台、官网与工具页

| 页面目录 | 绑定域名 | 配置文件 | 说明 |
| :--- | :--- | :--- | :--- |
| `appmgr/dev` | `devdash.afbgaming.app` | `appmgr/server.conf` | AppMgr 开发环境 |
| `appmgr/test` | `testdash.afbgaming.app`、`testdash.icgoffice.xyz`、`testdash.ligaoffice.xyz` | `appmgr/server.conf` | AppMgr 测试环境 |
| `appmgr/prod` | `dash.afbgaming.app`、`dash.icgoffice.xyz`、`dash.ligaoffice.xyz` | `appmgr/server.conf` | AppMgr 生产环境 |
| `lgm/dev` | `dash.luckyinc.net` | `lgm/server.conf` | LGM 开发环境 |
| `lgm/test` | `testdash.afbok.com` | `lgm/server.conf` | LGM 测试环境 |
| `lgm/prod` | `dash.afbok.com`、`m.afbok.com`、`nm.afbok.com` | `lgm/server.conf` | LGM 生产环境 |
| `u88Games/prod` | `www.u88games.co` | `u88Games/server.conf` | U88Games 生产官网 |
| `u88Games/test` | `www.momospin.com` | `u88Games/server.conf` | U88Games 测试官网 |
| `mysticgame/web` | `mysticgame.net`、`www.mysticgame.net` | `mysticgame/server.conf` | MysticGame 官网 |
| `docs/html` | `docs.afbgaming.net`、`docs.afbgaming.co` | `docs/server.conf` | S3 文件列表页 |
