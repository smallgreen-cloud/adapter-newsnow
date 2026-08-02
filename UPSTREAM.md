# UPSTREAM

| 欄位 | 值 |
|---|---|
| 上游 | [ourongxing/newsnow](https://github.com/ourongxing/newsnow) |
| 鎖定 commit | `2173126f804bec0201769f59d933add6c4632d17` |
| License | MIT |
| 鎖定日期 | 2026-08-01 |

## patches 對照

| patch | 內容 | 為什麼 |
|---|---|---|
| 0001-provision-wrangler-config.patch | 新增 wrangler.toml（依上游 example.wrangler.toml，補 [vars] INIT_TABLE/ENABLE_CACHE 與 database_id 佔位符） | 上游把 wrangler.toml 列入 .gitignore、只給 example 檔且無 vars——README 假設部署者在 dashboard 點擊設定環境變數（B run E32/E47 pattern）。IaC 化後非互動路徑一次到位；database_id 於部署時以 sed 填入 |

## 同步程序

1. `gh api repos/ourongxing/newsnow/commits/main --jq .sha` 取新 commit，與鎖定值 diff 審閱（重點：example.wrangler.toml 資源、nitro.config.ts 的 CF_PAGES preset、env 引用清單）
2. 對新 commit `git apply --check patches/*.patch`
3. 更新本檔與 profile.yaml 的 `upstream.commit`（兩處一致，CON-6 驗證）
