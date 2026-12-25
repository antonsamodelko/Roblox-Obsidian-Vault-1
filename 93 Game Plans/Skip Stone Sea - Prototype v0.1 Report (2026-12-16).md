---
type: dev-report
game: Skip Stone Sea
version: prototype 0.1.0
date: 2026-12-16
status: awaiting owner playtest; full-game development NOT approved yet
---
# Skip Stone Sea – Prototype v0.1 Report (2026-12-16)

Design authority: [[Skip Stone Sea - Final Game Design & Business Plan V3.1]]. The goal was only to prove the throw is fun, not to build the game.

- **Project:** `D:\RobloxDev\Projects\SkipStonePrototype` (git, 9 commits on `main`)
- **Play it:** open `build\SkipStonePrototype.rbxl` in Studio → Play. **Hold** Space or THROW, **let go** in the green, **tap** when the arrow is in the green.
- **Full report:** `docs\DEV-REPORT.md` · decisions: `docs\decisions.md` · sound licenses: `docs\ASSETS.md` · screenshots: `docs\screenshots\`
- Not published, no Robux spent, no monetization.

## What works (tested in Studio)

| Feature | Result |
|---|---|
| Beach | Terrain sand and water, rainbow distance buoys every 10 m, palms, umbrella, lighthouse |
| Throw | Hold to charge, release to lock power, tap to set the angle. Real mouse throw: GOOD 27.1 m, 6 bounces |
| Grades | PERFECT 52.5 m / 16 skips · GREAT 37 / 11 · GOOD 26 / 6 · WOBBLY 7 / 4 · PLONK 4 / 0 |
| Feedback | Splashes, rings, rising skip sounds, live skip counter, follow camera. PERFECT: slow-mo + confetti + fanfare. PLONK: fish gag + shake + joke |
| Wind | ±15% distance, headwind narrows the green zone, side wind curves the stone |
| Shells | (distance + 10 × skips) × 0.5; PLONK pays 1–2 |
| Upgrades | Arm/Spin/Grip, +4% × 10 levels. Max Arm + Spin: 30 → 42 m, 7 → 10 skips |
| Personal best | Distance and skips, survives save and reload. A PLONK never counts as a record |
| PC / phone | One Input Action for Space, gamepad and the on-screen button. Emulated iPhone XR touch throw works |
| Anti-cheat | The server decides everything. Fake timings, junk values and spam were rejected |
| Tests | 34 Lune rule tests, Studio smoke test: all pass |

## Still needs work

1. **No throw animation.** The stone just appears; this is the biggest gap in feel.
2. **Tuning untested on people.** The angle needle may be too fast for kids, and WOBBLY (≈8 m) feels much worse than GOOD (≈30 m).
3. The splash ring is a flat disc, and the stone is a grey cylinder.
4. Not tested with two players.

**Ready for outside testing?** Yes, for a small supervised group (3–6 people, private Studio session) after the owner plays it for 10 minutes.

## Decisions made

- Upgrades are compressed from V3.1's +1% × 40 to +4% × 10 for the prototype; the +40% cap is unchanged.
- The stone is a simulated point, not a physics part (see [[Projectiles and Ballistics]]).
- The client sends only how long it held and aimed; the server checks that against its own clock.

## Lessons learned

Saved as a reusable note: [[Timing Meter Throws and MCP Playtesting]].

## Next step (needs owner decision)

- Add a short throw animation. Studio's AI generator would create a permanent asset, so it needs approval.
- Or: the owner playtests first and reports how it feels.
