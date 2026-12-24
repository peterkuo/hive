# Hive（昆蟲棋）專案知識庫

> 最後更新：2026-12-25
> 跨棋種共通原則見 [KNOWLEDGE-TWO-PLAYER.md](../../webapp-kit/docs/KNOWLEDGE-TWO-PLAYER.md)；本檔僅記錄昆蟲棋獨有規則與技術細節。

## 🏛️ 第一層：本專案憲法原則（不可動底線）
1. **單一蜂巢原則（One Hive）與門禁零妥協**：以 Tarjan 關節點嚴格防呆，地面滑動採 `occupied(S1) ^ occupied(S2)`（兼顧門禁與貼巢接觸），甲蟲／瓢蟲／球潮蟲高低層移動採 `max(zFrom, zTo)` 高度門禁。
2. **PLM 全鏈路同步**：`Base` 與 `Base+MLP` 變體必須一致同步於 UHP GameString、HIVE1 盤面碼、分享連結、P2P 開房、擺殘局與 AI 搜尋。

## ⭐ 第二層：核心重點與實作決策
- **點頂六角座標與 UHP 一對一對齊**：尖頂六角軸向座標 `(q, r)` 的 6 鄰居方向 `(1,0), (0,1), (-1,1), (-1,0), (0,-1), (1,-1)` 精確對應 UHP 的 `P-`, `P\`, `/P`, `-P`, `\P`, `P/`，讓 UHP 編解碼與 60° 旋轉對稱驗證完全無歧義。
- **零 GC 128×128 位移盤面**：`pack(q, r) = ((q + 64) << 7) | (r + 64)` 搭配預配置 TypedArray（`cellHeight`, `cellTop`, `piecePos`, `pieceBelow`, `pieceLevel`）使 Tarjan、BFS 與 PVS 搜尋在純 JS 下 L6 P95 僅 ~346ms。
- **踩坑紀錄**：
  1. `qr.js` 內 `@paulmillr/qr` 的 `ecc` 參數須傳 `'medium'`（不是 `'M'`），且匯出名稱為 `QrEncode`。
  2. `engine.js` 變數避免命名為 `src = ...`，否則會觸發 `verify.mjs` 的 `/(?:href|src)\s*=/i` 離線安全掃描。
  3. 首次載入無 `localStorage` 時必呼叫 `rebuildStateAt(0)` 初始化 `legalMovesCache`，否則首手手牌按鈕會維持停用。

## 📥 第三層：近期討論收件區
- （清空）
