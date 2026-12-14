# LOL Atlas

<p align="center"><img src="logo/dark-bg/lol-atlas-logo-256.png" alt="LOL Atlas" width="72" height="72"></p>

<p align="center">
  <a href="https://lol-atlas.xswt.fyi"><img src="docs/assets/lol-atlas-banner.png" alt="LOL Atlas" width="100%"></a>
</p>

<p align="center">
  <a href="https://lol-atlas.xswt.fyi"><img src="https://img.shields.io/badge/Cloudflare-在线-F38020?logo=cloudflare&logoColor=white" alt="Cloudflare"></a>
  <a href="https://lol-atlas.xswt.fyi"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Flol-atlas.xswt.fyi%2Fdata%2Fmeta.json&query=%24.version&label=patch&color=D6AB54" alt="Patch"></a>
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=111827" alt="React">
</p>

<p align="center">一个围绕《英雄联盟》资料整理与浏览的小型站点：英雄、装备、符文、召唤师技能与配装。</p>

<p align="center"><a href="README.en.md">English</a> · <a href="https://lol-atlas.xswt.fyi">在线访问</a></p>

## 功能

- 英雄索引、搜索、基础属性、技能与说明
- 装备搜索、属性、合成路线和升级关系
- 符文树、符文槽位和属性碎片
- 召唤师技能资料
- 六格配装器，支持重复装备与分享链接
- URL 保留当前模块、选中条目、搜索与配装，可直接分享

数据按 League patch 整理。

## 开发

```bash
npm ci
npm run dev     # 本地开发
npm run check   # typecheck + lint + data:validate + test
npm run build   # 产出 dist/
```

## 部署

合并到 `main` 会触发站点部署。应用版本和数据补丁分别使用 `vX.Y.Z` 与 `patch-X.Y.Z` 标签；两种标签的校验、artifact 和 GitHub Release 行为不同。数据发布依赖匹配补丁版本的 SQLite 库，完整步骤及仓库当前限制见[发布与部署说明](docs/DEPLOYMENT.md)。

工作流需要 `CLOUDFLARE_API_TOKEN` 和 `CLOUDFLARE_ACCOUNT_ID` 两个 repository secret。

数据来自 Riot Data Dragon `zh_CN` 与腾讯官方 CDN。本项目与 Riot Games 无隶属或背书关系。
