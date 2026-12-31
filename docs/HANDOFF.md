# Hive（昆蟲棋）專案交接

## 目標與使用情境
- 全裝置靜態離線二人對戰棋類 Web App（`hive`，MIT），支援標準基礎 11 子與可選 PLM 擴充（14 子），介面與功能對齊 `xiangqi` 母版並完成 R2 規範升級。

## 使用者已確認的偏好、專案例外及原因
- **已確認規則**：預設標準 11 子（`Base`）＋競技規則首手禁放蜂后，提供可選 PLM 擴充（蚊子、瓢蟲、球潮蟲）與開關全鏈路同步。
- **已確認 AI**：純 JS 單一完整版，對標強豪／人類天花板並通過 L1–L6 單調分級校準（`v002` 未改動引擎、AI 與校準）。
- **已確認 2 項適配**：
  1. 公開資訊 P2P 不需 Commit-Reveal，改採雙端嚴格合法步驗證＋防重複／亂序／重放封包。
  2. 擺殘局適配無邊界六角網格與甲蟲堆疊，開打前驗證 One Hive 連通性。

## 檔案分工、資料保存、版本與快取機制
- 核心程式：`engine.js`（規則／Tarjan 關節點／UHP 與 HIVE1 編解碼）、`ai.js`（PVS＋Zobrist TT＋LMR＋opponentLevel 評估）、`classics.js`（名局與詰題）、`app.js`（無邊界 SVG 六角盤／打譜／擺殘局／R053 分享／錯誤逃生／P2P）、`pvp.js`、`qr.js`、`locales.js`（18 語系）。
- 工具與 CI：`tools/verify.mjs`（8 項靜態規則）、`tools/smoke.mjs`（Playwright 桌機＋手機＋`--url` Pages 檢查）、`tools/offline.mjs`、`tools/history.mjs`、`tools/blocked-versions.json`、`.github/workflows/verify.yml`。
- 本機保存：`localStorage` 鍵 `taione_hive_v1`（含 `schemaVersion: 1`，損毀 JSON 或不相容版本自動清除降級）、`taione_hive_lang`（皆包 `try/catch`）。
- 目前版本：**`v004`**（已封存 `v001` 至 `history/v001.html`，來源 commit `20c864e`）。

## 單檔離線版產生與驗收、授權和素材來源
- `node tools/offline.mjs` 已產生 `v002` 單檔 `offline.html`，通過 `tools/verify.mjs`（8/8 PASS）與 `history.mjs` `fixedHTML()` 預檢。
- 圖示由 `tools/icons.mjs` 程式自繪原始幾何向量（`icons/app-180.png`、`192.png`、`512.png`）。

## `v002` 本輪升級重點（對齊 `webapp-kit` `d6540e5`）
- **四層知識庫**：重組 `docs/KNOWLEDGE.md`（≤ 150 行，保留核心憲法、技術真相、關鍵決策與踩坑）。
- **Bug 修復**：修正 `versions.js` 歷史檔名（`xiangqi-` → `hive-`）、`site.js` GoatCounter 提示路徑（`/xiangqi/` → `/hive/`）、補上 `taione_hive_lang` `try/catch` 與 `window.hiveCanApplyUpdate` 防對局中自動重整、補建 `tools/blocked-versions.json`。
- **穩健性與無障礙**：`schemaVersion: 1` 驗證降級、全域 `error` / `unhandledrejection` 逃生出口（`#errorEscapeBar`，支援重載與重設設定）、Design Tokens（`--radius`、`--tap-min: 44px`）、WCAG AA 對比修復（`--muted: #5f584e`、堆疊徽章 `#8f6106`）、`prefers-reduced-motion`、`:focus-visible` 強化、OG meta、18 語系 `quickShare`/`copiedUrl`/`shareAppText`/`errGuard*`。
- **R053 分享與微互動**：頂欄 `#quickShareBtn` 與結算 `#gameOverShareBtn` 優先呼叫 `navigator.share`，不支援時降級複製乾淨正式網址（不洩漏 `#pos=` 或 `?room=`）並顯示 1.8s 不擠動版面淡出 Toast；支援 `?` 開說明、`Esc` 關彈窗／取消選子、`Ctrl/⌘+S` 下載離線單檔。
- **CI 與版本封存**：新增 `.github/workflows/verify.yml` 與 `tools/smoke.mjs`；封存 `v001` 至 `history/v001.html` 與 `history/index.json`。

## 本機預覽、測試、建置及發布指令
- 預覽：`node tools/preview.mjs 4215`
- 測試驗收：`node --test tools/verify.mjs`、`node tools/audit-engine.mjs`、`node tools/audit-mutation.mjs`、`node tools/audit-p2p.mjs`

## GitHub 儲存庫、分支、Pages 來源、正式網址
- **本機 Git**：獨立儲存庫 `main` 分支已完成 `v002` 提交（`origin` 尚未建立，狀態 `remote_pending`，前次因並行建庫觸發 GitHub `createRepository` 限流）。
- **恢復發布指令（待限流解除後執行）**：
  ```powershell
  cd C:\projects\webApp\hive
  gh repo create peterkuo/hive --public --source=. --remote=origin --push --description "Offline two-player Hive hexagonal strategy game (Base + optional PLM expansion) with 6-level AI, UHP notation, study mode, endgame setup, and WebRTC P2P rooms." --homepage "https://peterkuo.github.io/hive/"
  gh api -X POST repos/peterkuo/hive/pages -f build_type=legacy -f "source[branch]=main" -f "source[path]=/"
  ```
- **公開目錄 `webApps`**：依協調安排，本對話未修改 `webApps`（由協調者統一批次同步）。

## 已測項目與結果、實機待測項目
- `node --test tools/verify.mjs`：**8/8 PASS**。
- `node tools/audit-engine.mjs`：**300 局 / 8,350 ply 0 差異、對稱性與戰術回歸全過**。
- `node tools/audit-mutation.mjs`：**12/12 KILLED (100%)**。
- `node tools/audit-p2p.mjs`：**100% PASS**。
- **真實 Edge Headless CDP E2E**：桌機 `1280×800` 與手機 `390×844` 0 `console.error`/`pageerror`/失敗請求、0px 溢出、全主按鍵 ≥ 44×44px 且手機 `#playBar` 完整位於首屏內（bottom 766/844）、R053 `navigator.share` 與降級複製乾淨網址＋1.8s Toast、`?`/`Esc` 快捷鍵、落子→AI 回應→重整還原、損毀 JSON 與錯誤 `schemaVersion` 自動降級、`file://` 離線單檔 `v002` 與封存 `history/v001.html` 全數 PASS。
- 實機待測：建立 GitHub Pages 遠端後，於手機／平板驗證 `navigator.share` 原生面板、PWA 加入主畫面更新與跨網 P2P 連線。

## 補推與公開上架紀錄（2026-12-26）
- **GitHub 儲存庫**：[peterkuo/hive](https://github.com/peterkuo/hive)（public，`main`）
- **正式網址 / Pages**：[https://peterkuo.github.io/hive/](https://peterkuo.github.io/hive/)（`main` / `/` 已啟用）
- **交付版本**：`v002`（程式提交 `6254ce877f18461b3fd7dee44ed36169b5838357`，純交接紀錄不升版）
- **公開目錄佇列**：已投遞進 `webapp-kit` `directory-queue`，待全批補推完成後合批同步至 `webApps`。

## `v003` 審查修繕紀錄（2026-12-26，依 `docs/REVIEW.md`）
- **未改動核心**：`engine.js` 規則引擎與 `ai.js` 6 段校準 AI 零改動。
- **Top 1 互動回饋與球潮蟲引導**：
  - `app.js` `onHexClick` 補齊禁動原因診斷與 Top Layer Toast（未放蜂后、上一手剛移動擊暈、單一蜂巢橋樑 One Hive 釘死、滑行受阻）。
  - 點選己方球潮蟲（或貼鄰球潮蟲之蚊子，即使自身被釘死亦可選取）時，於所有可被傳送之鄰子外框繪製青色虛線光環並提示操作引導。
- **Top 2 P2P 狀態機、觀戰模式與再戰同步**：
  - `openOnlineSession` `onStatus` 完整承接 `signaling`/`waiting`/`connecting`/`connected`/`disconnected`/`error`，同步更新 `#pvpLobbyStatus`、`#statusText` 與多語系錯誤提示，移除硬編碼英文；`#pvpJoinBtn` 連線中保留視窗顯示即時狀態，連上自動關閉。
  - `handlePvpMessage` 收到 `sync` 且非 `host` 時正確切換為 `mode = 'spectate'`、`pvpRole = 'spectator'` 並隱藏玩家專屬按鈕。
  - 修正雙端再戰（`rematch-request` / `rematch-accept` 雙向協商並由 Host 重設發 `init` + `broadcastSpectatorSync()`），補齊 `decline` 回應與 `applyUrlParams` `#rules=plm` 切換重建。
- **Top 3 介面減法、防呆與美學打磨**：
  - `#evalProfileSelect` 預設 `[hidden]`（僅於開啟評估時展開），`local` 模式停用無效 `#swapBtn`，`#soloAiBtn` 於對局進行中轉開新局設定視窗防誤清。
  - `#setupRulesBtn` 切換 Base↔PLM 保留現有座標與甲蟲堆疊，僅濾除停用的擴充棋子；移除孤兒空節點 `#copyUrlStatus` / `#exportStatus`。
  - `.hand-chip` 改用迷你向量蟲紋（`createInsectGlyph`），狀態列與評估條移除系統方塊 emoji（`⬜`/`⬛`/`👁`）改以純 CSS 棋子標記並補齊 `tabular-nums`，棋盤背景去方格點陣，結算分享鍵在維持 R053 乾淨網址下動態帶入戰果文案。
  - `locales.js` 18 語系同步補齊 8 個新鍵值，重建 `offline.html`（`v003`）。
- **測試驗收結果**：
  - `node --test tools/verify.mjs`：**8/8 PASS**
  - `node tools/audit-p2p.mjs`：**100% PASS**
  - `node C:\projects\webApp\webapp-kit\tools\stability-lint.mjs hive`：**0 error, 0 warn**
  - `node C:\projects\webApp\webapp-kit\tools\stability-smoke.mjs hive`：**5/5 gates PASS**

## `v004` Wave 2 對齊紀錄（2026-12-27，`TWO-PLAYER-GAME-SPEC.md` v2＋`R163` 護眼配色）
- **頂列單行與 `R100` 收斂**：將 `<select id="language">` 移入 `#helpDialog` `.prefs-box` 清除 `R100/R127` lint 警告；手機 `≤820px` 隱藏版本號與模式徽章、鎖 `.topbar` 單行 `≤ 52px`（`#playBar button` 高 `44–56px`）。
- **`R163` 護眼背景與功能區配色**：於「？」偏好設定新增 6 組校準色票與自訂 `<input type="color">`（WCAG 亮度推導 `--surface`/`--btn`/`--line`/`--ink`/`--danger` 及棋盤／徽章／輸入框／浮層膠囊變數），持久化至 `taione_hive_v1`，深色模式同步微降棋盤亮度濾鏡並附 18 語系 `evalBasisNote`。
- **`v2` 體驗防護（保留 `engine.js`/`ai.js`/`classics.js` 零更動）**：補齊猜招模式防洩題（暫停評估並停用 `#studyEvalBtn`，退出／接手自動恢復）、線上認輸 3 秒二次確認（`R099`）與 18 語系 10 個新鍵值，重建 `offline.html`（`v004`）。
- **驗收結果**：`node --test tools/verify.mjs` **8/8 PASS**、`stability-lint` **0 error, 0 warn**、`stability-smoke` **8/8 gates PASS**。

## v005 回歸檢查

切桌時撤銷單人 AI，防止舊局干預新局。R252 檢查局面與控制權，保留正常單人回合。

## 2026-12-29 · wave5 HIVE-P2-001

已修正「同機未確認就回退」。Chrome 本機與離線版回測及專案驗證 8 項通過，靜態檢查無新增項目。v006 僅本機預覽，未提交、未發布。

## T5 靜態回測 · v006

已處理 clipboard-missing-execcommand、hardware-missing-pagehide、lifecycle-audio、moreapps-id-nonstandard。Chrome 網頁與離線版、專案測試 8 項及 strict 通過。沿用本機候選，未提交、未發布。
