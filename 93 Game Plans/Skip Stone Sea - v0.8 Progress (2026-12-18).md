> **Outdated:** v0.8 is finished and published privately. See [[Skip Stone Sea - Prototype v0.8 Report (2026-12-18)]].

# Skip Stone Sea - v0.8 progress (2026-12-18)

Spec: [[Skip Stone Sea - v0.8 Build Prompt (2026-12-18)]]. Project: `D:\RobloxDev\Projects\SkipStonePrototype`.

**State: half built. It does not run yet and is not published.** The live private version is still v0.7.0 (place version 4).
v0.7 backup: git tag `v0.7-backup`, `build\SkipStonePrototype-v0.7-backup.rbxl`.

## Written
- Rules (checked with Lune scripts and the economy sim, not in Studio): throw distances 40 m to 10,000 m, 220 creatures, sizes, mutations, bucket, sell/keep, tank income, level rewards, save upgrade.
- Server: catches, selling, keeping, aquarium, trophies that pay by themselves. Type-checked earlier, never run in Studio.
- World: 30 scattered islands (closest two 1,005 studs), painted throwing zone, name banner, lamps, clear paths, aquarium plaza with 28 tanks, a stand on every other island, sea life and wrecks between islands. Audit script: 1 problem left (two Outcrop rocks overlap).
- Client modules, never run: Lane, Flight, CameraRig, Coast (PB buoy), CreatureModel, Tanks, RobuxShop.

## Left, in order
1. `Main.client.luau` still calls the old code. Create `Lane.new(Config, Content)`, pass it to Flight and Coast, build the lane when the island changes, reset the scroll when aiming. `coast.setPB` no longer takes a zone. Remove `Sfx.grade` on release. Ghosts only when `Set_Ghosts` is on. Live metre counter, gate effects at the 7 distances, speed lines from the real speed.
2. `Lane.build` clears the `drifting` list, which would drop Flight's splash parts: fix that.
3. Coast: remove the old tank code (`setAquarium`, `setWings`, swimmers), use Tanks.luau; move models with a `Roam` attribute in slow circles.
4. Panels: rewrite Trophies (no claim, no categories), Aquarium (real creatures, best first), Sea Life page; add sell/keep, level track, Settings.
5. ShopMenu: 5 upgrade cards, "200 m → 214 m", Sell tab, no Robux tabs. HUD Shop button opens RobuxShop.
6. Reveal and Sfx: catch pop-ups by rarity, Mythic moment, sounds per creature kind.
7. ZoneMenu: rows left to right, numbers, NEXT, prices. Tutorial arrows with Guide.luau.
8. Rewrite `tests/run.luau` and `tests/meta_test.luau`, add the new tests, then luau-lsp, selene, rojo build.
9. Studio play tests (0/30/60/120/240 upgrades, new and old save, 3 players, phone, all 30 islands by eye), then private publish and report.

Temporary files to delete at the end: `build/t-*.luau`, `build/edit.luau`, `build/audit.txt`, `build/old.luau`, `build/sim.txt`.
