# Hive（昆蟲棋）專案規範

- 本專案為 `C:\projects\webApp` 底下的獨立二人對戰棋類靜態 Web App（MIT 授權），完整遵循 [webapp-kit 共用規範](../webapp-kit/AGENTS.md) 與 [二人對戰類共通規範](../webapp-kit/docs/TWO-PLAYER-GAME-SPEC.md)。
- **規則與變體**：預設標準基礎 11 子（`Base`）＋競技規則首手禁放蜂后（Tournament Rule）；提供可選 **PLM 擴充（14 子：`Base+MLP`）** 與首手可放蜂后開關，並全鏈路同步 UHP 棋譜、HIVE1 盤面碼、分享連結、P2P 開房與 AI 引擎。
- **專案例外／適配（已獲使用者確認）**：
  1. 昆蟲棋屬完全公開資訊遊戲，線上 P2P 不需 Commit-Reveal，改採雙端完整合法步驗證＋開局規則同步＋重複／亂序／舊局重放防呆。
  2. 擺殘局適配無邊界六角網格與甲蟲堆疊：選取手牌點六角格放置、點已佔格疊放甲蟲／蚊子、點已放棋子移除，開打前驗證 One Hive 單一連通性。
- **常用指令**：
  - 預覽：`node tools/preview.mjs 4215 --lan 192.168.1.25`
  - 打包離線單檔：`node tools/offline.mjs`
  - 基本驗證：`node --test tools/verify.mjs`
  - 6 道品質驗收：`node tools/audit-engine.mjs`、`node tools/audit-mutation.mjs`、`node tools/audit-p2p.mjs`、`node tools/calibrate-levels.mjs`
