# 產品評審團審查意見：`hive`

> 修繕進度：已於 v003 完成 Top 3 與關鍵 Bug 修繕
> 審閱日期：2026-12-26｜審閱模式：多觀點產品評審團（唯讀審閱，未修改任何程式碼）
> 綜合評分：**82 / 100**（🟡 75-89 堪用待打磨）｜美學 86 · 介面合理性 76 · 極簡 78 · 傳播 80 · 護城河 92
> 一句總評：核心規則與 6 段校準 AI 堪稱精品，但 P2P 錯誤無提示、觀戰狀態斷鏈與禁動／球潮蟲零回饋讓操作質感大打折扣。

---

## 1. 一句總評與五維短評

> **總評**：骨子裡是競技級引擎與校準 AI（92 分硬實力），外殼卻被「無聲失敗的 P2P 狀態機」與「點不動卻不給提示的規則沉默」拖進堪用區。

| 評估維度 | 分數 | 一句短評 |
| --- | :---: | --- |
| 🎨 **美學（Aesthetics）** | **86** | 暖紙苔綠無印氣質與自繪向量蟲紋極佳，但方格點陣底圖、手牌缺蟲紋、狀態列殘留系統方塊 emoji（`⬜`/`⬛`/`👁`）且缺 `tabular-nums`。 |
| 🖐️ **介面合理性（UX / Ergonomics）** | **76** | 單手拇指熱區排布聰明，但 P2P 錯誤／旁觀／重賽有真實斷鏈 Bug，且被 One Hive 釘死或球潮蟲擊暈的棋子點了毫無回饋。 |
| ✂️ **極簡（KISS / Minimalism）** | **78** | 首屏 1 秒開玩且低頻功能收進彈窗，但 `#evalProfileSelect` 常駐佔據主操作列、頂欄語系過搶眼，`↺ 開新局` 與 `☰ 模式 → 單人對戰 AI` 心智重疊。 |
| 🚀 **傳播（Virality）** | **80** | 支援乾淨 URL、QR、`#pos=` 殘局碼與 UHP 匯出入，但勝敗結算後的分享鍵與戰果脫節，且 P2P 連房無狀態回饋直接傷及約戰留存。 |
| 🛡️ **差異化護城河（Moat）** | **92** | 590 KB 單檔離線內建 Tarjan 連通、PLM 全規則、6 段單調校準零 GC AI、題庫打譜與無限六角殘局編輯器，同類純前端幾無對手。 |

---

## 2. 七問直擊

### Q1. 賣點是什麼？（誰在什麼情境下最受益？）
**核心賣點**：「斷網也能與校準分級 AI 練功、且完整支援 PLM 擴充與 UHP 棋譜生態的極簡隨身昆蟲棋道場。」  
最受益族群有兩類：**想從入門練到比賽級的昆蟲棋玩家**（有經典開局庫、猜著詰題、隨開隨評的勝率條與 L1–L6 階梯 AI），以及**線下／通勤想和朋友約戰或復盤的桌遊玩家**（`offline.html` 單檔、QR 掃碼直連殘局或 4 碼 P2P 房）。  
但目前「新手友善度」與「硬核引擎」之間存在斷層：首屏沒有 1 句昆蟲走法速查或禁動原因提示，對剛想入門的新手偏冷漠。

### Q2. 功能有達到宣稱嗎？（功能核實）
核對 `README.md`、`docs/HANDOFF.md` 與實際程式碼（`engine.js`、`ai.js`、`pvp.js`、`classics.js`、`app.js`）：
- **規則、引擎與 AI 100% 達標**：`engine.js` 的 Tarjan 關節點（One Hive）、地面 `occupied(S1) ^ occupied(S2)` 門禁、甲蟲／瓢蟲高度門禁 `max(zFrom, zTo)`、PLM 球潮蟲傳送與擊暈（`lastMovedPiece`）、自動過手、雙王同圍和局、三次重複與 UHP／HIVE1 編解碼全數實作且與 `audit-engine.mjs` / `audit-mutation.mjs` 對齊；`ai.js` 的 6 段配置（L4–L6 決定性、L3–L6 1-ply 防漏殺防送死、`opponentLevel` 勝率補償）也真實運作。
- **但抓到 4 處真實程式漏洞與半成品接線**：
  1. **P2P 連線狀態與錯誤訊息「全數沉默」**（`app.js` 第 1215–1236 行）：`BoardPvP` 會送出 `'signaling'`、`'waiting'`、`'connecting'` 與 `'error'`（如 `'roomNotFound'`、`'roomTaken'`、`'networkError'`），但 `app.js` 的 `onStatus(status)` **只寫了 `'connected'` 與 `'disconnected'/'closed'`**。加上 `#pvpJoinBtn` 一按就關掉 `#pvpDialog`，輸入錯房號或斷網時，頁面零提示、`#pvpLobbyStatus` 空空如也，玩家只能對著「白方回合」乾等。
  2. **8 人觀戰模式前端狀態機斷鏈**（`app.js` 第 1201、1248、1500 行 vs `pvp.js` 第 253 行）：第 3 人開 `?room=1234` 進來時，`applyUrlParams()` 硬以 `role = 'guest'`（`mode = 'online'`）開房，而房主因已連線會將其轉進 `handleSpectatorOffer` 並發送 `type: 'sync'`（不是 `'init'`）。結果觀戰者**沒切進 `mode = 'spectate'`**、`pvpMySide` 維持 `undefined`，卻仍顯示 `#pvpRulesBtn` 與看似可點的對戰規則／悔棋介面，但房主端會直接丟棄觀戰者所有訊息。
  3. **P2P 客端按「再戰一局（Rematch）」雙端失步**（`app.js` 第 1808 行）：`#pvpActiveRematchBtn` 只在 `pvpRole === 'host'` 時發送 `init`（且沒呼叫 `broadcastSpectatorSync()`），若是 Guest 點再戰，只會把自己本地盤面清空，Host 仍停在終局。
  4. **小處邏輯／文案漏接**：`#pvpLobbyStatus` 第 1785 行硬編碼英文 `'4-digit code required'`；`onStatus` 第 1230 行硬編碼 `'connected'` / `'disconnected'`；URL 帶 `#rules=plm`（無 `#pos=`）且有舊 `localStorage` Base 存檔時，`applyUrlParams()` 沒重跑 `new HiveState(rules)` 導致舊棋盤沒切換成 PLM；`#copyUrlStatus`（`#helpDialog`）與 `#exportStatus`（`#notationDialog`）為孤兒空節點（實際改走 `#appToast`）。

### Q3. 操作方式、任務流程與介面配置合理且最佳化了嗎？
- **做得好的地方**：桌面雙欄、手機單欄配置節奏流暢；手機版「敵方手牌 → 棋盤 → 己方手牌 → 狀態列 → 操作列」正好把**高頻手牌與操控鍵壓在下半部拇指熱區**（實測皆 ≥ 44×44px），不需伸長手指去頂部按；進階模式（題庫打譜、擺殘局、UHP 存取、P2P）收進 `☰ 模式`（`#gameDialog`），不污染日常對局。
- **操作卡點與反直覺處**：
  1. **點棋子「沒反應」卻沒講原因**：`onHexClick` 判斷 `legalMovesCache` 若無該格走法就直接取消選取。新手點到「被 One Hive 卡死不能移的棋」或「剛被球潮蟲推過而暈眩的棋」時，畫面**零回饋**，會誤以為觸控失靈。
  2. **球潮蟲（Pillbug）特殊能力心智模型反轉**：程式將傳送步的 `from` 設為「被搬運的鄰子」，因此玩家點擊自己的球潮蟲只看得到 1 格爬行，**必須去點擊球潮蟲旁邊的對手或己方棋子**才會出現傳送目標（青色虛線格）。沒有視覺提示誰能被誰傳送，幾乎沒有玩家會自己發現「原來要點敵人的棋」。
  3. **擺殘局切換規則直接毀掉心血**（`app.js` 第 1699 行）：在 `#setupBar` 點 `#setupRulesBtn` 切換標準／PLM 時，程式直接 `new E.HiveState(...)`，**無預警清空已擺好的所有棋子**。
  4. **無意義或易誤觸的按鈕**：`#soloAiBtn`（`☰ 模式` 內）一點就立刻重開局、零確認；`#swapBtn`（`⇅ 換邊`）在同機雙人 `local` 模式下沒停用（`disabled`），但 `renderHands()` 在 `local` 模式永遠把白方放下方，按了完全沒反應；對局中按 `↺ 開新局` 其實會彈出選項視窗，但若在 `local` 或 `online` 模式下按了「開新局」確認，會直接把模式強制踢回 `solo` AI 模式。

### Q4. KISS 了嗎？最簡了嗎？
距離真正 80/20 還有 3 個多餘的視覺雜訊：
1. **主操作列 `#playBar` 多了一個常駐下拉選單 `#evalProfileSelect`**：第二排把「◎ 評估」跟「快速 (~0.6s) / 深度 (~2.2s) / 極限 (~6.5s)」並排常駐。80% 的玩家根本很少調評估深度，卻得天天看著這顆佔掉半排寬度的 `<select>`；應該預設隱藏或收進「？」偏好設定，只在開啟評估時才展開（或改為長按／小膠囊切換）。
2. **頂部 `.top-controls` 同時擺兩個 `<select>`（難度＋18 語系）**：在 390px 手機上迫使頂欄固定折成兩行，語系選單（`#language`）在第一次設定後極少更改，與母版對齊雖可理解，但至少手機版可考慮縮窄語系標籤或收進「？」上方，把頂欄還給標題與難度。
3. **工程／術語腔露餡**：畫面右下角 `#ruleTag` 寫 `Base · Tournament`（中文對譯也常混 `PLM`、`UHP`、`HIVE1`）；對一般桌遊玩家，「11 子標準」或「14 子擴充（含蚊／瓢／球）」比「PLM」直覺十倍。

### Q5. 有更好的做法嗎？
1. **「蟲子能力與禁動原因」一行的微型狀態提示**：在 `#statusText` 或選子氣泡上，當玩家點到不能動的棋子，即時用 `showToast` 或 `#stackBanner` 原位告訴他「此子為蜂巢橋樑（One Hive），移動會斷開蜂巢」或「此子本回合剛移動，受球潮蟲／擊暈限制不可動」；點到球潮蟲時，在可被它傳送的鄰子外框加一圈青色光環，點了球潮蟲就能直接選鄰子傳送，體驗立刻從 76 分跳到 90 分。
2. **盤面視覺去方格化與等寬數字**：把 `#boardWrap` 的方形點陣背景改成極淡的同心六角暗紋或純淨麻布紋；在 `.hand-chip` 手牌膠囊內放入縮小版的 `createInsectGlyph`（取代現在的 8px 小圓點），讓手牌與棋盤形成一體；將 `#statusMeta`、`#evalBarText` 與 `#stackBanner` 的 `⬜`/`⬛` 換成純 CSS/SVG 黑白棋子標記並全站補上 `font-variant-numeric: tabular-nums`。

---

## 3. 六大評審犀利點評

- 🎨 **美學與視覺總監**：棋盤上的向量蟲紋和苔綠配色非常有無印桌遊質感，但手牌區只放一顆 8px 小圓點太偷懶，狀態列的 `⬜`/`⬛` 和棋盤的方形點陣底紋也在偷扣整體工藝分。
- 🖐️ **互動／流程與介面合理性審查員**：`pvp.js` 寫了完整的信令與觀戰傳輸，結果 `app.js` 漏接 `'error'`/`'waiting'` 狀態又沒處理觀戰 `sync` 身分切換，等於把 P2P 最關鍵的連線體驗做成「盲開盲等」；另外點不能走的棋沒任何提示，新手一定以為當機。
- ✂️ **80/20 減法極簡師**：`#evalProfileSelect` 佔掉 `#playBar` 寶貴的黃金拇指區第二排半壁江山，真的沒必要常駐；`☰ 模式 → 單人對戰 AI` 跟 `↺ 開新局` 也是兩個入口做同一件事，還不如把「單人 AI」跟「開新局設定」合併。
- 🚀 **病毒傳播與分享顧問**：頂欄和終局分享鍵只會丟出光禿禿的首頁網址，連「我在 L4 打贏 AI（24 手）」這句戰績文案都沒帶，玩家贏棋按「分享」只會覺得「這跟我剛贏的那局有什麼關係？」。
- 😈 **魔鬼代言人**：你花那麼大功夫通過 12/12 變異測試、跑了 8,350 ply 引擎比對，結果在擺殘局按一下 `#setupRulesBtn` 切換擴充就把我擺了三分鐘的殘局一秒清空，Guest 在 P2P 房按一下 Rematch 就自己開新局放生 Host，這些低級狀態 Bug 不該出現在這種等級的引擎上。
- 🎯 **領域／目標族群專家**：Kun-chong（昆蟲棋）老玩家會愛死它的 Tarjan、UHP、HIVE1 和會用球潮蟲救蜂后的 AI；但連老玩家都得猜半天才能發現「這個 Web 版要用球潮蟲傳送居然要去點對手的棋子」，這是核心機制可發現性（Discoverability）的硬傷。

> ⚡ **評審團觀點衝突點**：**病毒傳播顧問**希望 `#gameOverShareBtn` 至少附帶勝負戰報甚至直接連結殘局碼來刺激社群炫耀；但**安全／極簡規範（R053 與 `KNOWLEDGE.md` 既定決策）**堅持主頁與結算分享鍵絕不自動夾帶 `#pos=` 或 `?room=` 避免隱私外流。折衷解法是維持乾淨 URL，但把 `navigator.share` 的 `text` 動態帶入戰果摘要（如「我在 Hive 第 28 手圍死 Lv.4 AI 蜂后！」），並把按鈕文案改得更明確。

---

## 4. 🏆 Top 3 最該改的高槓桿升級建議

| 優先序 | 改造項目 | 具體位置與改法 | 預期體感提升 |
| :---: | --- | --- | --- |
| **1** | **補齊「禁動原因回饋」與「球潮蟲傳送引導」** | 在 `app.js` `onHexClick`：點到不能動的己方棋子時，比對 `_artMark` 與 `lastMovedPiece`，用 `showToast` 提示「斷開單一蜂巢（One Hive）不可移」或「剛移動過本回合不可動」；點到未暈眩的己方球潮蟲 `P`（或鄰接 `P` 的 `M`）時，將可被傳送的鄰子描青色虛線框並提示「可點選青框鄰子進行傳送」。 | 消滅 90% 新手「以為卡死／找不到球潮蟲技能」的挫折，改動不到 40 行。 |
| **2** | **修補 P2P 連線回饋、觀戰模式切換與客端再戰** | ① `openOnlineSession` 的 `onStatus` 補接 `signaling`/`waiting`/`connecting`/`error`，即時更新 `#pvpLobbyStatus` 與 `#statusText`（並把 `'4-digit code required'` 進多語系）；② `handlePvpMessage` 收到 `msg.type === 'sync'` 且 `pvpRole !== 'host'` 時，將 `mode` 轉為 `'spectate'` 並隱藏玩家專屬按鈕；③ 禁用或雙向協商 Guest 的 `#pvpActiveRematchBtn`。 | 讓已寫好的 WebRTC P2P 與 8 人觀戰真正從「紙面規格」變成「零迷惘可用」。 |
| **3** | **瘦身 `#playBar` 與修復擺殘局誤清** | ① `#evalProfileSelect` 預設 `[hidden]`（只在 `evalOn === true` 時顯示，或收進 `#helpDialog` 偏好設定）；② `local` 模式下禁用 `#swapBtn`；③ `#setupRulesBtn` 切換 Base↔PLM 時保留現有座標棋子（僅濾除停用的 M/L/P 子），不再整盤清空。 | 主操作列視覺立刻減重 25%，同時堵住擺殘局最痛的資料遺失地雷。 |

---

## 5. 💎 最值得保留、千萬別改壞的原亮點

1. **純 JS 零 GC 引擎與 L1–L6 嚴格單調校準 AI（`engine.js`、`ai.js`）**：128×128 位移棋盤、`opponentLevel` 勝率補償模型、L3–L6 零一步漏殺／送死保護與 12/12 變異測試防護網是本案靈魂，任何 UI 改版都不可動搖其核心驗證鏈。
2. **無邊界自動適配相機與手機拇指熱區排序（`app.js` + `style.css`）**：自動包圍盒縮放（`updateCameraAuto`）、自由拖曳＋`⌖ 置中` 復位，以及手機版把 `#handBottom` 與 `#playBar` 緊貼下半螢幕的排版非常順手。
3. **無印大地色系與向量蟲紋設計（`createInsectGlyph`）**：低彩度暖紙色盤、`#fffdf7`／`#2b2c2f` 棋子對比與自繪幾何昆蟲圖騰耐看不刺眼，比貼 emoji 質感高出好幾個檔次。
4. **經典名局猜著模式與離線安全架構（`classics.js`、`offline.html`）**：題庫可一步步打譜也能隨時接手對弈、並附一鍵「↩ 回到打譜」退路，加上 590 KB 零外部請求單檔，是極高品質的基礎設施。

---

## 6. 📋 給開發窗口的討論起手式（精準改版指令）

> 請針對 `hive`（目前 `v002`）安排一次精準的 **UX 與 P2P 狀態機打磨（目標 `v003`，嚴禁改動 `engine.js` 核心規則與 `ai.js` 棋力校準）**，依序處理以下項目並重跑 `verify.mjs`、`audit-p2p.mjs`、`offline.mjs` 與真機/Headless 驗收：
> 1. **互動回饋**：在 `app.js` `onHexClick` 補上「受 One Hive 限制／剛被移動擊暈」的 `showToast` 原因提示；點擊己方球潮蟲（或貼鄰球潮蟲的蚊子）時，標示可被傳送的鄰子外框，讓球潮蟲能力可被直覺發現。
> 2. **P2P 斷鏈修復**：`openOnlineSession` 的 `onStatus` 補齊 `waiting`／`connecting`／`error` 狀態與多語系錯誤提示（消除 `'4-digit code required'` 等硬編碼英文）；`handlePvpMessage` 收到 `sync` 且非 `host` 時正確切換為 `mode = 'spectate'`；修正 Guest 點擊 `#pvpActiveRematchBtn` 導致雙端不同步的問題。
> 3. **防呆與減法**：`#setupRulesBtn` 切換 Base/PLM 時保留盤面合法棋子勿整盤清空；`local` 模式下停用無效的 `#swapBtn`；將 `#evalProfileSelect` 改為僅在 `evalOn` 開啟時顯示（或移入 `#helpDialog` 偏好設定）以精簡 `#playBar`；並於 `.hand-chip` 補上迷你向量蟲紋、將狀態列 `⬜`/`⬛` 換為純 CSS/SVG 標記並加上 `tabular-nums`。
