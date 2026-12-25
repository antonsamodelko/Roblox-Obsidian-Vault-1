---
tags: [game-plan, skip-stone-sea, prototype, report]
date: 2026-12-16
---
# Skip Stone Sea - Prototype v0.2 Report (2026-12-16)

The look-and-feel pass after the first playtest. Project: `D:\RobloxDev\Projects\SkipStonePrototype` (v0.2.0). Full report: `docs/DEV-REPORT.md`. Decisions: `docs/decisions.md`. Screenshots 11–18 are in `docs/screenshots/`.

## What the player asked for → what was built
- **"Graphics atrocious"** → a studded toy-block cove: stepped cliffs, palms, dock with a "SKIP ZONE" arch, a glowing pad with a light pillar, a striped Stone Shop stall with a shopkeeper, a leaderboard board, props, a lighthouse, a sailboat. A new cartoony UI kit (gradient faces, ink outlines, raised extrusions, bounce).
- **"Throw again button / just a circle"** → tap **anywhere** (full-screen catcher bound as the IAS UIButton).
- **"Slider confusing, yellow ≠ good"** → one big red→green gradient bar, a ★ PERFECT slot, a SPLASH zone on the angle bar, and the marker flashes the zone colour.
- **"Can't X out / pops up after 3 s"** → red X Leave, no auto-lock, no auto-throw.
- **"Animation is just a pan" / "more VFX"** → a cutscene: side shot of a code-driven side-arm throw → chase cam with speed lines → foam rings, spray, water column, rainbow trail, slow-mo on PERFECT → orbit of the splash.
- **"Notifications / arrow"** → step banners, flowing ground chevrons plus a marker, "UPGRADE READY!" toast, "!" badge, a sign over the shop.
- **"Shop should be real"** → ProximityPrompt at the stall opens a card menu; the server checks you're at the stall.
- **"Throw from anywhere"** → throws only from the dock pad (server-checked).

## Verified in Studio
Off-pad throw rejected; input throw GREAT 38.1 m and 12 skips; all 5 grades via the hook; the purchase (28 → 3 Shells, Arm level 1); Leave; leaderboard; Shells hidden until landing; iPhone 17 Pro layout. Lune 36/36, Selene 0 errors.

## Lessons (reusable, also in [[Timing Meter Throws and MCP Playtesting]])
- AnimationConstraint `Transform` offsets compound on untracked joints, so save the base.
- Arm sweep = Ry after Rz; Rx does nothing to a sideways arm.
- Gate position rules on the final remote, not the start stamp (replication race).
- `video_capture` + an ffmpeg contact sheet is how to review fast cutscenes.

## Open / next (needs approval)
Portrait and tablet checks; 2+ player test; an animator-made throw instead of the code poses (generate_animation creates a permanent asset, so ask first); anti-macro plausibility for leaderboards. Full-game development is **not** started and waits for approval.
## Published (private), 2026-12-16
On request, v0.2 was published as a **private** experience "Skip Stone Sea (Prototype)" (placeId 75010637376914, universeId 10788915984): only the owner and collaborators can play. Team Create off, AI data sharing off, not released publicly. To update it, publish the rebuilt `build\SkipStonePrototype.rbxl` with File → Publish → "Update existing experience…".