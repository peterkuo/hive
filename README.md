# Hive (昆蟲棋)

**Live App**: https://peterkuo.github.io/hive/ · **App Directory**: https://peterkuo.github.io/webApps/

A calm, offline-first two-player hexagonal strategy game (**Base 11 pieces** + optional **PLM 14-piece expansion**: Mosquito, Ladybug, Pillbug) built in pure HTML/CSS/JS with zero external runtime dependencies.

## Features
- **Complete Official Rules**: One Hive connectivity (Tarjan articulation points), Freedom to Move ground & elevated Beetle gates, Turn-4 mandatory Queen, Tournament Rule (no Turn-1 Queen, toggleable), auto-pass, simultaneous double-surround draw, threefold repetition, and full PLM expansion (including Pillbug warp + stun rule).
- **6-Level Calibrated AI**: Pure-JS zero-GC axial board, Alpha-Beta PVS + Zobrist Transposition Table + LMR + Queen freedom / pinning / Beetle crown / Pillbug defense evaluation. Calibrated via `tools/calibrate-levels.mjs` (65%–92% adjacent win rates, 0% 1-move Queen-kill/defense blunder for L3–L6, 100% determinism for L4–L6).
- **Study Mode & Endgame Setup**: Built-in verified openings, PLM formations, and tactical puzzles; interactive hex endgame editor with One Hive validation and QR sharing.
- **UHP Notation & P2P Online Rooms**: Standard Universal Hive Protocol (UHP) export/import (manual paste or `.txt`), HIVE1 position codes, 4-digit WebRTC P2P rooms with QR invite, mutual-consent AI assist, and up to 8 read-only spectators.
- **Offline & 18 Languages**: Single-file `offline.html` (`Ctrl+S` / `⌘S`), PWA Home Screen install (Safari: Share → Add to Home Screen; Chrome: ⋮ → Install / Add to Home screen), and 18 languages.

## Privacy & Analytics
- Game state and preferences are stored locally in `localStorage`.
- Public page visits on `https://peterkuo.github.io/hive/` send a single anonymous GoatCounter page-view ping with fixed path `/hive/` (no URL fragments, room codes, or personal data). Offline/local usage sends no network requests.

## Local Development & Verification
```powershell
node tools/preview.mjs 4215
node tools/offline.mjs
node --test tools/verify.mjs
node tools/audit-engine.mjs
node tools/audit-mutation.mjs
node tools/audit-p2p.mjs
node tools/calibrate-levels.mjs
```

## License
MIT License © 2026 TaiOne
