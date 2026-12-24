# Hive（昆蟲棋）專案交接

## 目標與使用情境
- 全裝置靜態離線二人對戰棋類 Web App（`hive`，MIT），支援標準基礎 11 子與可選 PLM 擴充（14 子），介面與功能完整對齊 `xiangqi` 母版。

## 使用者已確認的偏好、專案例外及原因
- **已確認規則**：預設標準 11 子（`Base`）＋競技規則首手禁放蜂后，提供可選 PLM 擴充（蚊子、瓢蟲、球潮蟲）與開關全鏈路同步。
- **已確認 AI**：純 JS 單一完整版，對標強豪／人類天花板並通過 L1–L6 單調分級校準。
- **已確認 2 項適配**：
  1. 公開資訊 P2P 不需 Commit-Reveal，改採雙端嚴格合法步驗證＋防重複／亂序／重放封包。
  2. 擺殘局適配無邊界六角網格與甲蟲堆疊，開打前驗證 One Hive 連通性。

## 檔案分工、資料保存、版本與快取機制
- 核心程式：`engine.js`（規則／Tarjan 關節點／UHP 與 HIVE1 編解碼）、`ai.js`（PVS＋Zobrist TT＋LMR＋opponentLevel 評估）、`classics.js`（名局與詰題）、`app.js`（無邊界自動置中縮放 SVG 六角盤／打譜／擺殘局／分享／P2P）、`pvp.js`、`qr.js`、`locales.js`（18 語系）。
- 本機保存：`localStorage` 鍵 `taione_hive_v1`、`taione_hive_lang`。
- 目前版本：`v001`（尚未初始化 Git、未提交、未發布）。

## 單檔離線版產生與驗收、授權和素材來源
- `node tools/offline.mjs` 已產生單檔 `offline.html`，通過 `tools/verify.mjs`（7/7 PASS，含 18 語系、零外部連結、完整 MIT 授權）。
- 圖示由 `tools/icons.mjs` 程式自繪原始幾何向量（`icons/app-180.png`、`192.png`、`512.png`）。

## 本機預覽、測試、建置及發布指令
- 區網預覽（執行中）：`http://192.168.1.25:4215`（`node tools/preview.mjs 4215 --lan 192.168.1.25`）
- 測試驗收：`node --test tools/verify.mjs`、`node tools/audit-engine.mjs`、`node tools/audit-mutation.mjs`、`node tools/audit-p2p.mjs`、`node tools/calibrate-levels.mjs`

## GitHub 儲存庫、分支、Pages 來源、正式網址
- **本機 Git**：已完成獨立儲存庫初始化與 `v001` 首次提交（分支 `main`，commit `36e7e82`，含 `site.js` GoatCounter `/hive/` 與 7/7 `verify.mjs` 通過）。
- **GitHub 遠端與 Pages（暫時受限流阻擋）**：因同一時段工作區多個新 App 同時建庫，觸發 GitHub `createRepository` 速率限制（`You have created too many repositories, too quickly`），尚未建立 `peterkuo/hive` 與啟用 Pages，亦尚未寫入公開目錄 `webApps`。
- **恢復發布指令（待數分鐘 GitHub 限流解除後執行）**：
  ```powershell
  cd C:\projects\webApp\hive
  gh repo create peterkuo/hive --public --source=. --remote=origin --push --description "Offline two-player Hive hexagonal strategy game (Base + optional PLM expansion) with 6-level AI, UHP notation, study mode, endgame setup, and WebRTC P2P rooms." --homepage "https://peterkuo.github.io/hive/"
  gh api -X POST repos/peterkuo/hive/pages -f build_type=legacy -f "source[branch]=main" -f "source[path]=/"
  node C:\projects\webApp\webapp-kit\tools\publish-app.mjs hive --sync
  ```

## 已測項目與結果、實機待測項目
- 已通過全部 6 道品質驗收、L1–L6 分級校準、桌機 `1280×800` 與手機 `390×844` 真實 Edge CDP E2E（0 錯誤、0px 溢出、QR `<svg>` 188×188 實機渲染、落子／AI／評估／UHP 匯入／打譜／擺殘局／重整還原全過）。
- 待使用者於區網實機試玩確認手感與規則後，再決定是否進行 `git` / `gh` 發布。
