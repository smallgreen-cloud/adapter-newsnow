# AGENTS.md — NewsNow 部署引導（跨 CLI）

你是導遊不是裁判：每一關綠燈由機械驗證判定。同一步驟失敗 3 次即停，記錄卡點。使用者確認不超過 3 次。

## 前置

- node 20+、pnpm；`CLOUDFLARE_API_TOKEN`＋`CLOUDFLARE_ACCOUNT_ID` 環境變數（Workers/Pages＋D1 Edit 權限）
- 帳號需已註冊 workers.dev 子網域（Pages 部署 URL 用）
- 上游官方路徑是 dashboard git-connected build（fork＋Pages 匯入點擊流程）；本 adapter 提供非互動 wrangler 直部署路徑（適合 agent 與 CI）

## 步驟

### 1. 說明與同意（確認 1）

讀 `.smallgreen/profile.yaml` 向使用者說明：這是新聞熱榜聚合站（40+ 來源）；來源快取存自己帳號的 D1（可重建、非珍貴資料）；預設不啟用登入（GitHub OAuth 為選配）；server 端外連僅各新聞來源站點的抓取請求，訪客資料不外流、無遙測。

### 2. 組裝

```bash
git clone https://github.com/ourongxing/newsnow.git newsnow && cd newsnow
git checkout 2173126f804bec0201769f59d933add6c4632d17   # 與 UPSTREAM.md 一致
git apply <本repo>/patches/0001-provision-wrangler-config.patch
pnpm install   # 上游有 pnpm-lock.yaml，安裝可重現
```

### 3. 建 D1 並填入 id

```bash
npx wrangler d1 create newsnow-db
# 從輸出取 database_id（或 npx wrangler d1 list 查），填入 wrangler.toml：
sed -i '' 's/REPLACE_WITH_D1_DATABASE_ID/<database_id>/' wrangler.toml   # macOS；Linux 去掉 ''
```

生成後驗證 TOML 仍可解析（踩雷紀錄：patch/sed 改 TOML 後不驗證會把錯誤帶進部署）：
`python3 -c "import tomllib; tomllib.load(open('wrangler.toml','rb'))"`

### 4. 建置＋部署（確認 2）

```bash
npx wrangler pages project create newsnow --production-branch main
CF_PAGES=1 pnpm run build && npx wrangler pages deploy dist/output/public --branch main
```

注意：build 必須經 `pnpm run build` 的完整鏈（內含 CF_PAGES=1）；deploy 一定帶 `--branch main`——鎖定 commit 的 checkout 是 detached HEAD，wrangler 會把 branch 推斷成 "head" 而落成 preview 部署、production URL 404（C run 1 實測）。上游的 `pnpm run deploy` 只在正常 branch checkout 下等效。

- **CF_PAGES=1 是 build 期必要開關**（nitro.config.ts 據此切 cloudflare-pages preset＋D1 connector；`pnpm run build` 不含它——要嘛用上游 `pnpm run deploy` 的 cross-env 鏈、要嘛顯式 `CF_PAGES=1 pnpm run build`）；漏掉會產出 node-server 版、部署後全站 500（B run E32 實測）
- Pages 專案名必須與 wrangler.toml `name` 一致（newsnow）——名稱不一致是 8000007 錯誤的已知來源
- 不啟用登入就不設任何 secret；要啟用 OAuth 登入時：`printf "%s" "<值>" | npx wrangler pages secret put G_CLIENT_ID --project-name newsnow`（G_CLIENT_SECRET、JWT_SECRET 同法），設定後重新部署生效

### 5. 驗收（確認 3）

照 `.smallgreen/acceptance.yaml`：

1. 首頁 `GET /` → 200
2. `GET /api/s?id=hackernews` → 200 且 items ≥1（單一來源 5xx 屬來源側波動，換來源重試，不計部署失敗）
3. 60 秒內重打同來源 → updatedTime 不變（D1 快取生效）
4. 未設 OAuth 時 `GET /api/enable-login` → 506（登入自動停用，設計行為非故障）

全過才算完成（Build 成功不算）。

## 維護與移除

照 `.smallgreen/maintenance.yaml`。移除＝刪 Pages 專案＋D1＋repo 副本；D1 內容以快取為主，無需先匯出（有使用者偏好要保留時先 d1 export）。
