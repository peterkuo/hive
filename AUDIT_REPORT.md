# Hive (`v001`) 6-Stage Quality & AI Calibration Audit Report

Date: 2026-12-25

| Gate | Command / Scope | Result | Key Metrics |
| --- | --- | --- | --- |
| **1. Independent Reference Model Differential** | `node tools/audit-engine.mjs` | **PASS** | 300 Base+PLM games, **8,350 plies**, 798 stacked checks, **0 mismatches**, UHP round-trip 100% |
| **2. Property-Based Invariants & Symmetry** | `node tools/audit-engine.mjs` | **PASS** | One Hive connectivity, piece conservation, `makeMove`/`undoMove` Zobrist symmetry, **60° hex rotational symmetry**, simultaneous double-surround draw, HIVE1 round-trip |
| **3. Tactical & `opponentLevel` Regression** | `node tools/audit-engine.mjs` | **PASS** | L3–L6 100% solve Ant/Grasshopper/Beetle mate-in-1 & Queen defense; `opponentLevel` L1 winrate > L6 winrate |
| **4. Isolated 12-Mutant Mutation Testing** | `node tools/audit-mutation.mjs` | **PASS** | **12 / 12 KILLED (100%)** in isolated temp dir (Tarjan, gates, Turn-4 Q, Tournament Q1, Grasshopper, Spider, Draw, Pillbug stun/stack, Mosquito, Ladybug) |
| **5. P2P Fault Injection & Adversarial** | `node tools/audit-p2p.mjs` | **PASS** | Rules normalization, AI assist gating, duplicate/out-of-order/stale/illegal packet rejection |
| **6. `webapp-kit` + 18 Locales + Offline + Real Browser E2E** | `node --test tools/verify.mjs` + Edge CDP | **PASS** | `verify.mjs` 7/7 PASS; Desktop `1280×800` & Mobile `390×844`: **0 console/page/network errors, 0px overflow**, QR `<svg>` 188×188 rendered, play/AI/eval/UHP import/study/setup/reload all PASS |
| **AI L1–L6 Monotonic Calibration** | `node tools/calibrate-levels.mjs` | **PASS** | L2vL1 **77.5%**, L3vL2 **85.0%**, L4vL3 **65.0%**, L5vL4 **72.5%**, L6vL5 **85.0%** (all in 65–92%); L3–L6 1-ply guard **0 failures**; L4–L6 determinism **100%**; P95: L1–L5 **0.9–15.0ms** (≤400ms), L6 **345.9ms** (≤1000ms) |
