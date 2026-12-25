---
tags: [studio-playbook, templates, production]
updated: 2026-12-15
---
# Game Templates

Four genre templates that start a new game in one command, all built on the shared **Systems** library (`D:\RobloxDev\Systems`). Each was used to create a demo game, which passed both the offline checks and a live Studio playtest.

```powershell
powershell -File D:\RobloxDev\_tools\new-project.ps1 -Name MyGame -Template Simulator   # or Tycoon, Clicker, Collection, Game
powershell -File D:\RobloxDev\_tools\test-project.ps1 -Project MyGame -Studio
```

`new-project.ps1` refuses to touch an existing folder. It copies `Templates\GameTemplate` (configs, Rojo project, tooling), lays the genre folder over it, swaps in the game name, runs `git init` and a first commit, and builds `build\MyGame.rbxl`.

## What every template gets from Systems

`Systems.GameServer.start{...}` does the plumbing, so a template's `Main.server.luau` holds only game rules:

- Saving:
  - DataStore when the place is saved to Roblox with API access on; otherwise a MemoryStore fallback.
  - The `SaveBackend` attribute on ReplicatedStorage says which one is in use.
- Load-or-kick and a session lock.
- Save on leave, autosave, and save on BindToClose.
- Leaderstats.
- State is copied to player attributes, so the client UI only reads attributes.
- `server.remote(name, perSecond, handler)`: a rate-limited RemoteEvent that runs only for players whose data has loaded.
- `server.notify(player, text)`: a toast on that player's screen.
- Studio-only `ServerScriptService.TestHooks`, used by the smoke tests:
  - `SaveReload`: saves, reloads and compares the data.
  - `Grant`: gives test currency.
  - `Data`: dumps the player's data.

`SharedSystems.UIKit` is the client side. It builds the cartoony, mobile-first HUD: labels, juicy buttons, a thumb-zone button column, panels with scroll lists, shop rows, toasts and pop effects.

## The four templates

| Template | Core loop | Systems used | Demo project | Live test result |
|---|---|---|---|---|
| Simulator | collect at nodes → backpack fills → touch sell pad → upgrades → rebirth | GameServer, Upgrades, Rebirth, RateLimiter | `Projects\OreRush` | collect, sell, UI upgrade, rebirth (x1.5), exploits rejected, save→reload identical |
| Tycoon | claim plot → step on pads → buildings + droppers → passive income | GameServer, TycoonPlot | `Projects\BrickBay` | free dropper, unlock graph, locked pad ignored, income 2→7/s, save→reload identical |
| Clicker | click → click power + auto-clickers → rebirth | GameServer, Upgrades, Rebirth | `Projects\TapTorrent` | UI clicks counted, **200-click macro capped at 15/s**, UI upgrades, auto income, save→reload identical |
| Collection | pick up coins → hatch eggs (odds shown) → fill index | GameServer, Hatching, Collection, Inventory | `Projects\CritterCamp` | pickups, bad egg ids rejected, 2 UI hatches, index 2/6, odds row shown, save→reload identical |

Screenshots are in `D:\RobloxDev\Docs\screenshots\05`–`09`.

## Making a real game from one

1. Edit `src/shared/Config.luau` first: names, prices, curves, rewards. Every tunable number lives there.
2. Replace the placeholder world built in `Main.server.luau` with a real map, and keep the same instance names (or update the smoke test).
3. Add features as Systems modules with Lune specs. Never copy logic into a game.
4. Extend `tests/studio-smoke.json` for each feature: do the player action, check the server state, then send bad input and check that nothing changed.
5. See [[Simulator Game Design]], [[Tycoon Game Design]], [[Economy Balancing]], [[Monetization Playbook]] (paid random items must show their odds; the Collection template already does this).

## Known limits (by design, for now)

- Tycoon droppers pay income directly; there are no physical drops or conveyor.
- The demo games are unpublished, so they save to MemoryStore. Real DataStores are covered in [[DataStore Setup]].
- There are no monetization hooks yet. The next Systems module should be `Monetization` (`ProcessReceipt` with purchase-id dedupe, game passes).
