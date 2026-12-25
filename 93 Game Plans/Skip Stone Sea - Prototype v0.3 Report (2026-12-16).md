---
tags: [game-plan, skip-stone-sea, prototype, report]
date: 2026-12-16
---
# Skip Stone Sea - Prototype v0.3 Report (2026-12-16)

The 16-objective overhaul. Project: `D:\RobloxDev\Projects\SkipStonePrototype` (v0.3.0). Full report: `docs/PROTOTYPE-V0.3-REPORT.md`. Also in `docs/`: `ECONOMY-BALANCING.md`, `ZONES.md`, `IDEAS-BACKLOG.md`, `LAUNCH-CANDIDATE-CHECKLIST.md`, `decisions.md`.

> [!warning] Built without Studio
> The owner asked for no desktop control during this task. v0.3 was checked only with Lune tests, a Lune world audit, the economy simulator, luau-lsp, Selene and a Rojo build. **Nothing in v0.3 has been playtested.** Not published.

## What was built
- **Physics:** a low, flat skip model. Grade distance bands never overlap (level 0: PERFECT 45–48 m, GREAT 39–43, GOOD 8–36, WOBBLY 5–21). PLONK only below 12% power, or 40°+ **and** under 55% power. A tip comes with every throw.
- **Meters:** the tap sends the meter time of the frame on screen (render-step recorded); zones are frozen per throw; the server uses the wind stamped at BeginThrow. Purple PERFECT slot; POWER 1/2 vs ANGLE 2/2 styling.
- **Water:** ripple rings (`CylinderHandleAdornment` with InnerRadius) + splash, scaled by impact speed and angle.
- **PB:** a client-only PB buoy and line in your lane, "x m to your best", a celebration on passing it.
- **Buoys:** meaningful distances per bay, 4 visual tiers, golden gate buoys naming the next zone, one-time bonus.
- **Shop:** opens at 13 studs, closes at 18 (hysteresis), E / prompt / X, 4 upgrades with per-zone caps; Sal the shopkeeper (part-built, animated on the client).
- **Map:** 3 bays (Sunny Cove, Coral Coast, Jellyfish Bay), cliff bands with gates, Hall of Records, boundaries, no water behind the land; the "SKIP ZONE" arch is removed.
- **Hall of Records:** 7 boards (THIS SERVER + ALL-TIME OrderedDataStore), personal achievement wall (22).
- **Economy:** skips pay progressively; multipliers grade × zone (×40 per zone) × Polish × level × streak; sextillions in ~20 h (simulated); Shells centred; cap 1e30.
- **Zones:** 10 designed, 3 built, unlocked by PB (52, 68, 89 … 454 m).

## Checks
Lune 88/88 · world audit PASS (0 z-fighting pairs after fixing 27) · luau-lsp clean · Selene 0 errors · Rojo build OK.

## Lessons (reusable)
- **A world audit in Lune catches z-fighting without Studio:** build the map with a fake Instance tree (`luau.load` with a custom environment, real `@lune/roblox` datatypes), turn axis-aligned parts into boxes, and flag same-facing faces on the same plane that overlap. It found 27 real problems (coplanar rail/post ends, shore vs cliff faces, a collar on a torso top).
- **Meter fairness:** record the value you DRAW (BindToRenderStep) and send that; never re-read the clock on tap.
- **Zone gate rule for skill-relevant progression:** each gate sits between "GREAT with all current upgrades" (passes) and "PERFECT with one zone fewer" / "GOOD at full" (fail). Keep it as a unit test so balance changes can't break it.
- **Big numbers on Roblox:** doubles are fine for display at 3 significant digits; store leaderboard values as `round(log10(v)·1e6)` in OrderedDataStore; show leaderstats as short text.

## Waiting on the owner
1. A Studio playtest (checklist in the report, ~20 minutes).
2. Approval before any publish/update and before full-game development.
