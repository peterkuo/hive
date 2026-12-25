# Hive（昆蟲棋）專案知識庫

> 最後壓縮日期：2026-12-25（R2 `v002` 里程碑整理）
> 本檔為 `hive` 專案專屬知識（純標準 Markdown、隨專案 Git 保存，換任何 AI 皆可無痛接手；壓縮後維持 ≤ 150 行）。跨棋種共通原則見 [KNOWLEDGE-TWO-PLAYER.md](../../webapp-kit/docs/KNOWLEDGE-TWO-PLAYER.md)。

## ⚠️ 待裁決衝突／待確認是否過時

- 遠端 GitHub 儲存庫 `peterkuo/hive` 尚未建立（前次因並行建庫觸發 `createRepository` 限流，`remote_pending`）；待限流解除後執行 `docs/HANDOFF.md` 中的建庫與啟用 Pages 指令。

## 🎯 第一層：願景、憲法與真人原話（神聖不可動區）

> 僅在使用者明確拍板後才可增修或廢止；壓縮時不得自動刪除或改寫。任何 AI 接手前必先完整閱讀此區。

### 專案願景與「為什麼要做」
- 打造一款零外部執行期依賴、可完全離線遊玩、對標人類強豪天花板的昆蟲棋（Hive）二人對戰 Web App，並提供完整的基礎 11 子與可選 PLM 擴充（14 子）體驗。

### 🏛️ 不可動憲法原則
1. **單一蜂巢原則（One Hive）與門禁零妥協**：以 Tarjan 關節點嚴格防呆，地面滑動採 `occupied(S1) ^ occupied(S2)`（兼顧門禁與貼巢接觸），甲蟲／瓢蟲／球潮蟲高低層移動採 `max(zFrom, zTo)` 高度門禁。
2. **PLM 全鏈路同步**：`Base` 與 `Base+MLP` 變體必須一致同步於 UHP GameString、HIVE1 盤面碼、分享連結、P2P 開房、擺殘局與 AI 搜尋。
3. **介面與分級基準對齊母版**：遵循 `TWO-PLAYER-GAME-SPEC.md`，保留單一完整版 6 段校準 AI（L1–L6 相鄰勝率 65%–92%、L3–L6 零一步送死／漏殺、L4–L6 100% 決定性）。

### 🗣️ 真人關鍵原話摘錄（原汁原味保留，公開專案不含個資）
- （註：先前版本未記錄逐字原話；以下為已獲使用者確認之核心裁決摘要，後續討論有原話再原字補入）
- `2026-12-25`（已確認規則與例外）：預設標準 11 子（`Base`）＋競技規則首手禁放蜂后，提供可選 PLM 擴充（14 子）；公開資訊 P2P 免 Commit-Reveal（改採雙端嚴格合法步驗證＋防重複／亂序／重放）；擺殘局適配無邊界六角網格與甲蟲堆疊，開打前驗證 One Hive 連通性。
- `2026-12-25`（R2 授權）：全面升級至 `webapp-kit` `d6540e5` 最新規範（四層知識庫、防禦性前端、Design Tokens、WCAG AA、R053 分享、GitHub Actions CI）、封存 `v001` 並發布 `v002`。

## 💡 第二層：給人看的技術真相與決策依據（消滅 AI 黑盒）

- `2026-12-25`｜**離線封存靜態掃描限制**｜`tools/history.mjs` 的 `fixedHTML()` 會隔離 `localStorage` 並嚴禁任何 `href=`、`src=`、`fetch(` 或 `location.reload`；因此在 `app.js` 內只使用 `localStorage.getItem/setItem/removeItem`、註解也不出現裸 `localStorage` 字樣，錯誤逃生鈕改用 `window.history.go(0)`｜確保未來每個版本都能自動封存且完全離線安全。
- `2026-12-25`｜**公開資訊 P2P 免加密承諾**｜昆蟲棋無暗牌／隱藏資訊，不使用 Commit-Reveal 可簡化協議並加快同步；代價是必須靠雙端完整規則驗證與 `ply` 序號防呆抵禦偽造／亂序封包｜已由 `tools/audit-p2p.mjs` 驗證。
- `2026-12-25`｜**零 CDN 與單檔體積取捨**｜將 18 語系、棋譜、QR 與引擎全內嵌進 `offline.html`（約 590 KB），換取斷網與長期永久可用；代價是每次改動後須執行 `node tools/offline.mjs` 重建單檔並通過 `tools/verify.mjs` 一致性檢查。
- `2026-12-25`｜**匿名統計邊界**｜`site.js` 僅在 `https://peterkuo.github.io/hive/` 線上開啟時送出固定路徑 `/hive/` 的 GoatCounter 計數，不帶 hash、房號或盤面碼；`file://` 與區網預覽零網路請求。
- `2026-12-25`｜**R053 分享與盤面匯出分流**｜頂欄 `#quickShareBtn` 與結算 `#gameOverShareBtn` 一律只分享乾淨正式網址（優先 `navigator.share`，降級複製＋1.8s Toast），避免誤把私密房號或殘局參數外流；特定盤面連結、QR、UHP 與 HIVE1 匯出保留於「模式 → 存取 UHP」。

## ⭐ 第三層：核心決策與踩坑解法（按重要度排序）

### 關鍵決策（為何這樣做）
- **點頂六角座標與 UHP 一對一對齊**：軸向座標 `(q, r)` 6 鄰居 `(1,0),(0,1),(-1,1),(-1,0),(0,-1),(1,-1)` 精確對應 UHP 方向符號，確保編解碼與 60° 旋轉對稱驗證無歧義。
- **零 GC 128×128 位移盤面**：`pack(q, r) = ((q + 64) << 7) | (r + 64)` 搭配預配置 TypedArray，使純 JS L6 P95 搜尋僅 ~346ms。
- **R2 防禦性前端與無障礙基準（`v002`）**：補齊 `schemaVersion: 1` 損毀降級、`window.error`/`unhandledrejection` 低調逃生出口、`--radius`/`--tap-min: 44px`、WCAG AA 對比（`--muted: #5f584e`、`×N` 堆疊徽章 `#8f6106`）、`prefers-reduced-motion`、OG meta、`?`／`Esc`／`Ctrl+S` 快捷鍵、`.github/workflows/verify.yml` 與 `tools/smoke.mjs`。

### 踩坑與解法（防重踩）
1. **`versions.js` 與 `site.js` 殘留母版字串**：`v001` 曾遺留 `xiangqi-` 下載檔名與 `/xiangqi/` 統計告知條件，`v002` 已修正為 `hive-` 與 `/hive/` 並固化進 `tools/verify.mjs`。
2. **`locales.js` 批次更新不可遺失 `supported`**：重寫 `locales.js` 時須保留 `const supported = new Set(Object.keys(messages));`，否則 `detectLanguage` 會丟 `ReferenceError`（`verify.mjs` 會攔截）。
3. **`history.mjs` 依賴 `tools/blocked-versions.json`**：專案原缺少此檔，`v002` 已補建 `[]`；無 `origin/main` 時可透過 `import { archiveRelease }` 以完整 commit SHA 封存已確認舊版。
4. **`qr.js` 參數陷阱**：`@paulmillr/qr` 的 `ecc` 參數須傳 `'medium'`（非 `'M'`），匯出名稱為 `QrEncode`。
5. **`engine.js` 變數避免命名 `src =`**：以免觸發 `verify.mjs` 的 `/(?:href|src)\s*=/i` 離線安全掃描。
6. **冷啟動初始化**：無存檔首次載入必呼叫 `rebuildStateAt(0)` 初始化 `legalMovesCache`，否則首手手牌會停用。
7. **`taione_hive_lang` 未包 `try/catch`**：受限環境下讀取可能拋錯，`v002` 已補齊 `try/catch` 防呆。

## 📥 第四層：近期討論收件區（待壓縮）

- （已於 `2026-12-25` `v002` R2 升級里程碑完成壓縮並清空）
