# 澳門古樹保育研究平台｜導覽

> 這個 Wiki 只做**入口導覽**。正式文件都在 repo 內，會跟程式碼一起版本控制，請以 repo 為準。

## 這是什麼

澳門 658 株受保護古樹的查詢、分析與保育優先排序平台。

- 前端：原生 JavaScript（無框架、無 CDN，可離線）
- 後端：Vercel Serverless Functions
- 資料庫：Neon PostgreSQL（`db/001_schema.sql`）
- 照片：Vercel Blob ／ 站內官方照片 657 張（高解析版）

## 線上入口

| 入口 | 網址 |
|---|---|
| 主站（正式版） | https://old-trees-mylearning.vercel.app |
| 世界地圖（全球 → 珠三角 → 澳門 → 單棵） | https://old-trees-mylearning.vercel.app/#/map |
| 版本紀錄 | https://github.com/RimuruTempest0417/2026_S2C_Trees/releases |

### 開發版（隨每次推送自動更新）

| 入口 | 網址 |
|---|---|
| 開發版首頁 | https://2026s2ctrees-git-develop-mylearning.vercel.app |
| 開發版世界地圖 | https://2026s2ctrees-git-develop-mylearning.vercel.app/#/map |
| 開發版專題導覽 | https://2026s2ctrees-git-develop-mylearning.vercel.app/#/story |

開發版是 `develop` 分支的最新狀態，可能有未完成的功能；正式對外請用上面的主站。

## 文件索引（都在 repo 裡）

| 想了解 | 看這份 |
|---|---|
| 專案總覽與安裝 | [README](https://github.com/RimuruTempest0417/2026_S2C_Trees/blob/main/README.md) |
| 協作規則（分支、PR、分工） | [CONTRIBUTING.md](https://github.com/RimuruTempest0417/2026_S2C_Trees/blob/main/CONTRIBUTING.md) |
| 給 AI 代理的守則 | [AGENTS.md](https://github.com/RimuruTempest0417/2026_S2C_Trees/blob/main/AGENTS.md) |
| 新同學上手指南 | [teammate-brief.md](https://github.com/RimuruTempest0417/2026_S2C_Trees/blob/main/docs/onboarding/teammate-brief.md) |
| PR 怎麼按（按鈕級） | [pr-review-guide.md](https://github.com/RimuruTempest0417/2026_S2C_Trees/blob/main/docs/onboarding/pr-review-guide.md) |
| 安全政策 | [SECURITY.md](https://github.com/RimuruTempest0417/2026_S2C_Trees/blob/main/SECURITY.md) |
| 版本說明 | [docs/releases](https://github.com/RimuruTempest0417/2026_S2C_Trees/tree/main/docs/releases) |

## 資料來源

- 澳門市政署「澳門自然網」古樹名錄：https://www.iam.gov.mo/nature/c/tree
- 第 279/2025 號行政長官批示（658 株受保護古樹）
- 官方數值（分級、胸徑、胸圍、樹齡、健康）一律照官方公布，**不換算、不估算、不自行分級**

## 目前版本

- 正式站：**v1.1.1**
- 開發中：**v1.2.0** — 整合第二名同學的作品：世界地圖模式、657 張高解析照片、專題導覽

## 注意

- 這個 Wiki 是公開的，**不要貼任何金鑰、連線字串或 `.env` 內容**
- 要改文件請改 repo 的 `docs/`，不要只改 Wiki
