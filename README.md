# adapter-newsnow

> [NewsNow](https://github.com/ourongxing/newsnow)（自架新聞熱榜聚合，21.3k★）的 SmallGreen 適配 repo（Path C）。

[![conformance](https://github.com/smallgreen-cloud/adapter-newsnow/actions/workflows/conformance.yml/badge.svg)](https://github.com/smallgreen-cloud/adapter-newsnow/actions/workflows/conformance.yml)

**驗證等級：Discovered**（收錄 ≠ 驗證）

上游程式碼不在本 repo：[UPSTREAM.md](UPSTREAM.md) 鎖定 commit、[.smallgreen/](.smallgreen/) 契約三檔、[patches/](patches/)（wrangler.toml IaC 化——上游僅給 example 且假設 dashboard 點擊設定）、[AGENTS.md](AGENTS.md) 非互動 wrangler 直部署路徑（上游官方為 dashboard git-connected build）。

## 資料流向（信任揭露）

各新聞來源熱榜由 server 端抓取後快取進部署者自己帳號的 D1，瀏覽者不直連來源站。預設不啟用登入；啟用 GitHub OAuth 後使用者偏好同步存 D1。無遙測。

License：MIT（隨上游）。
