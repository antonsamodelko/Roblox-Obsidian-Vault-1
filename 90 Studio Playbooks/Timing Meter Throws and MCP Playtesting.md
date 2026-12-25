---
type: playbook
author: original (anton's studio, written with Claude)
status: tested 2026-12-16 in SkipStonePrototype
---
# Timing Meter Throws and MCP Playtesting

Learned building `D:\RobloxDev\Projects\SkipStonePrototype` (charge-and-aim stone skipping). Applies to any hold/release/tap meter game: golf, bowling, fishing casts, basketball.

## Server-validated timing meters (Original)

- The client sends only **durations** (`chargeSeconds`, `aimSeconds`). The server stamps the start on a `BeginThrow` remote and accepts the claim only if `charge + aim` is within **−0.75 s … +0.25 s** of the time it measured itself. It rejects NaN/inf, non-numbers and out-of-range values first ([[Skill - Roblox Secure Remotes]]).
- The meter maths (ping-pong bars, zones, grade, simulation) lives in one pure shared module that both sides run. The client uses it to predict the grade stamp on the same frame; the server's result always wins.
- Limit: a macro can still hit perfect timings. Global leaderboards need plausibility or replay checks on top.

## One input for every device

- One Bool `InputAction` with bindings `KBM` (Space), `Gamepad` (ButtonA), and `Touch` = `InputBinding.UIButton` pointing at the on-screen button. One handler covers PC, console and phone ([[Rebinding Controls with the Input Action System]]).
- Better than turning jump off: put the action in an `InputContext` that is **enabled only in the action mode** (for example standing on the throw pad). Space jumps everywhere else.
- **Tap anywhere:** a full-screen transparent `TextButton` (ZIndex 0, under every other control) as the `InputBinding.UIButton`. Real buttons above it still sink their own clicks. Players asked for this over a "THROW" circle (v0.2 feedback).

## Playtesting through the Studio MCP

- **`InputAction:Fire(true)` / `:Fire(false)`** drives the real input path (Pressed/Released handlers) from `execute_luau` on the Client. This is the most reliable way to script hold-and-release tests.
- **If the monitor sleeps or the screen locks,** Studio stops rendering: `RenderStepped` gives 0 frames per second, `Heartbeat` keeps 60, `screen_capture` times out, and synthetic mouse and keyboard input are lost. Anything animated in RenderStepped/PreRender freezes and then runs all at once later. A `computer-use` mouse move wakes the display.
- **Device Simulator plus `user_mouse_input`:** touches landed about **47 px left** of the target (iPhone XR, landscape), even with `instance_path`. Log `UserInputService.InputBegan` positions to measure the offset, then add it to x.
- The Device Simulator opens its toolbar and keeps its settings across sessions. Record the start state and restore it afterwards (see the `rbx-device-simulator-lua` skill).
- A Studio-only `BindableFunction` hook (`ThrowTestHook`) that calls the same server function with exact values lets a test cover every grade in one call without timing flakiness.

## Code-driven character animation (no uploaded asset)

- R15 joints are `AnimationConstraint`s. Pose them in client `RunService.PreSimulation` with `joint.Transform = offset * base`.
- **Save the base.** A joint that no playing track drives keeps last frame's Transform, so `offset * joint.Transform` compounds every frame (seen as arms stuck straight out). Keep `written[j]`; if `j.Transform == written[j]`, reuse the saved base. Restore the base on the last frame.
- **Arm axes (shoulder attachment frame):** `Rz(+)` lifts the right arm out sideways; after that, `Ry(+)` sweeps it **forward**, `Ry(-)` back. `Rx` barely moves an arm that already points sideways. `CFrame.Angles(x, y, z)` applies Z first, then Y, then X.
- Check poses **frozen**: run a test PreSimulation loop with a fixed time plus a `BindToRenderStep` camera at a higher priority than your rig, then screenshot each key pose. This is much faster than trying to catch a 1-second animation.

## More MCP playtest lessons (v0.2)

- **Replication race:** a test that sets `HumanoidRootPart.CFrame` and immediately fires a remote reaches the server before the new position. Check position-gated rules on the final action (Throw), not on the start stamp (BeginThrow).
- `execute_luau` **resets `CameraType` to Custom** after it runs if your code changed it. Scripted-camera checks belong in the game code, not in the test snippet.
- Fast sequences (a cutscene under 2 s) are too quick for screenshot round trips. Use `video_capture` start/stop, then `ffmpeg -ss 2.5 -i video.mp4 -vf "fps=5,scale=480:-1,tile=5x4" -frames:v 1 sheet.jpg` gives one contact sheet to read (ffmpeg from winget `Gyan.FFmpeg`).
- Glyphs like ✕ and ➜ do not render in LuckiestGuy or FredokaOne: use a plain "X" and words.
## v0.3 lessons (checked without Studio)

- **Send what you drew.** Draw the meter marker in `RunService:BindToRenderStep(..., Enum.RenderPriority.Last.Value, ...)` and store the meter time used for that frame. On tap, send the stored time, not `os.clock() - start`. Otherwise the server grades a position a frame later than the one the player saw. Freeze the green/PERFECT zones when the charge starts, and have the server use the wind it stamped at `BeginThrow`. (Not yet verified in Studio.)
- **World audit in Lune (no Studio needed):** load the world-builder modules with `luau.load` and a custom environment (a fake `Instance.new` tree, real `@lune/roblox` Vector3/CFrame/Color3/Enum, a small `Random`), turn axis-aligned parts into boxes, and flag pairs whose **same-facing** faces lie on the same plane and overlap in area. That's z-fighting. The same boxes check "walk path clear", "pad clear" and "throw lane clear". It found 27 real overlaps in a fresh build. Project file: `SkipStonePrototype/tests/world_audit.luau`.
- Place decorations by their **bottom face** (`onTop(surfaceY + 0.02)`), and make overlapping trims a little bigger or smaller on every axis: two equal widths always produce coplanar side faces.
Related: [[Projectiles and Ballistics]] (simulated points instead of physics), [[Feedback Timing - Sound Visual and Haptic Sync]], [[Game Templates]].

## v0.4 lessons (feature expansion, still without Studio)
- **Test grade order strictly, not by averages.** v0.3's test compared the middle of each grade's distance range, which hid a GOOD (one green needle, weak power) flying shorter than a WOBBLY. Give each grade its own non-overlapping band for every factor that sets distance, and assert worst(grade) > best(grade below) over the whole meter grid at several upgrade levels.
- **Simulate before you add income.** Every new faucet (streak tiers, treasure, missions) went through the economy simulator first. The first draft halved the game's length because skilled players never leave the top streak tier and treasure paid big Shell multiples. Cap streak multipliers and pay treasure mostly in a side currency.
- **Split data from rules.** `Content.luau` (plain tables) plus `Features.luau` (pure functions with an injected `rand`) keeps every v0.4 rule testable in Lune. The server only orchestrates.
- **Server modules can be Lune-tested too.** Load the file with `luau.load(..., { environment = { game = fakeGame } })` and pass fake wallets, stores and players. That is how claim idempotency was proven without Studio.
- **One JSON "Meta" attribute** carries all menu data (about 1 KB) to the client; the client never writes it. Small, and easy to test for size.