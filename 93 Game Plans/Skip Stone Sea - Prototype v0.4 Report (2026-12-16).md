---
tags: [game-plan, skip-stone-sea, prototype, report]
date: 2026-12-16
---
# Skip Stone Sea - Prototype v0.4 Report (2026-12-16)

Feature expansion plus audit fixes. Project: `D:\RobloxDev\Projects\SkipStonePrototype` (v0.4.0).

Full report: `docs/PROTOTYPE-V0.4-REPORT.md`. Per-feature table: `docs/FEATURE-STATUS.md`. Also updated: `ECONOMY-BALANCING.md`, `IDEAS-BACKLOG.md`, `LAUNCH-CANDIDATE-CHECKLIST.md`, `DEV-REPORT.md`, `decisions.md`, `ASSETS.md`.

Previous: [[Skip Stone Sea - Prototype v0.3 Report (2026-12-16)]] · Design: [[Skip Stone Sea - Final Game Design & Business Plan V3.1]]

> [!warning] Built without Studio
> The owner asked again for no PC control during this task. v0.4 was checked with Lune tests, the economy simulator, the world audit, luau-lsp, Selene and a Rojo build. **Nothing in v0.4 has been playtested.** Not published. The Robux store is coded but switched off (ids = 0).

## Audit fixes

- **Grade overlap:** GOOD 8–36 m vs WOBBLY 5–21 m happened because raw power drove speed across grades, and GOOD only needs one green needle. Now each grade has non-overlapping bands for speed, retention and tilt, filled by one closeness number. Level 0: PERFECT 47.1–47.5, GREAT 39.7–40.8, GOOD 22.5–29.1, WOBBLY 8.1–13.5 m. Tested strictly at 5 upgrade levels.
- **Gates** recalibrated to 52/67/88/114/150/196/258/339/448 m. The gate rule is tested with every stone.
- **Economy:** new income made the game about twice as short. Treasure was cut to 10–15 % of Shells, heat tiers capped at ×1.3, CostRamp 3.9 → 4.5. Zone 10 now takes about 21 h casual, 14 h skilled, 10.7 h expert and 7.9 h skilled with the 2× pass (all zones assumed built).
- **Exploits:** `tests/meta_test.luau` (33 tests) shows claims, purchases and equips can't be doubled, faked or used on unowned items. Robux receipts are idempotent and saved before `PurchaseGranted`.

## New systems

- **Streak heat:** GOOD +1, GREAT +2, PERFECT +3, WOBBLY −1, PLONK resets. Tiers WARM, HOT, ON FIRE, INFERNO at 3/6/12/24 heat, plus a PERFECT combo.
- **Treasure:** 8 kinds in 5 rarities, gated by distance and zone, server-rolled, popping out at a hop.
- **Stones (7):** side-grades (0.91–1.03× distance) with mastery and their own look.
- **Sea creatures (18):** a Sea Life book, +5 % per full zone page, creatures leap out of the landing splash.
- **Missions:** 3 daily + 1 weekly, deterministic per player and UTC day. Plus a 7-day calendar that never resets.
- **Zones:** traits for Sunny, Coral and Jelly; `Content.ZoneTraits` is ready for zones 4–10.
- **Weather (6):** snapshotted per throw. Plus the **Skip Drive** server event.
- **Distance firsts:** 25–450 m, announced to the server, with titles.
- **Ghosts:** your PB, plus a faster friend in the server.
- **Cosmetics:** Pearls currency, trails, splashes, titles above the head.
- **UI:** the Journal and Locker windows, a reveal-card queue, status chips (heat, weather, boost, Skip Drive).

## Monetization decision

1. First: the 2× Shells pass.
2. Then: VIP (status only) and the cosmetic Trail Pack.
3. Products: a 15-min 2× boost (banked, max 60 min) and Pearl packs.

No luck boosts and nothing random for Robux. Purchases never change distance, grades, gates or distance boards. The owner must create the products before anything is for sale.

## Checks

Lune 129/129 + 33/33 · world audit PASS · luau-lsp clean · Selene 0 errors · Rojo build OK.

## Next

1. Studio playtest of v0.4 (`tests/studio-smoke.json` has the v0.4 steps).
2. Build zones 4–5. Only 3 zones exist, so the real game still runs out early.
3. Analytics events.
4. Then the owner creates the 2× Shells and VIP products.

## Honest verdict

A much more complete design than v0.3, correct on paper, and more replayable in structure. It is **not proven** more fun until someone plays it. The commercial limit is still content (3 zones) and art.
