---
title: Skip Stone Sea - Prototype v0.9 GUI Redesign
date: 2026-12-21
tags: [skip-stone-sea, roblox-ui, report]
---

> Status: finished and committed (e7b9c6c). **Not published yet**: the live private place is still v0.8.0 (version 5).
> Before this: [[Skip Stone Sea - Prototype v0.8 Report (2026-12-18)]]. Style rules: [[Cartoony UI Figma Guide]].

# GUI redesign report, v0.9.0

Date: 2026-12-21. Scope: GUI only. No models, no islands, no economy values and no throwing rules were changed.
The reference screenshots were used for style only; nothing was copied from that game.

## Interfaces redesigned

HUD, throwing meters, counter and results card, tutorial and objective card, toasts and catch cards, reveal pop-ups,
Aquarium, Sal's Stall (Sell, Upgrades, Stones, Style), Journal (Missions, Daily, Sea Life, Treasures, Secrets),
Trophies, Locker (Stones, Trails, Splashes, Titles), My Catch (Bucket, Kept), Zones, Level rewards, Settings, Robux Shop.

Aquarium: a details pane next to the grid, tank number on every card, Shells per minute on every card and in total,
filters (All, In tanks, Unplaced, Mutated), sorting (Income, Rarity, Size, Newest), FILL BEST, swap, take out and place.

## Reusable parts (`src/client/Ui.luau`)

window, headerNote, sideTabs, chunky (button), plate (card), pill, bar, badge, section, toggle, slider, segments,
scroll, grid, picture, rays. Two fonts, one ink outline and one palette for everything. Settings live in `Prefs.luau`.

## Settings

Music volume, Sound effects volume (each 0-100% with a slider and +/-), Camera shake, Reduced effects,
Other players' stones, My record ghost, Friends' ghosts, Reduced motion, No flashing, Reset.
100% is the approved v0.8 balance. The game has no background music: "Music" is the sea ambience and the jingles.

## Tested

**Automated** (final build): build OK, type check OK, lint 0 errors, 263 game tests, 44 meta tests, world audit PASS.
Three of the game tests are new and cover how settings are cleaned and stored.

**Played in Studio with real clicks**
- Desktop: every window and every tab listed above except Locker > Trails was opened and closed.
- Phone (iPhone 14) and tablet (iPad 9): HUD and the main windows on both; a full throw on the phone only.
  Not every tab was opened on both.
- Worked: throw, sell, sell all, upgrade, take out, place, FILL BEST, daily gift, teleport, tutorial steps 2 and 3,
  every setting tried, and Reset. Music at 30% left SFX alone, and the other way round.
- Tutorial step 1 was finished with a real throw in a separate session; steps 2 and 3 started from a test save.

**Not tested**
- Settings after a real rejoin. Studio has no data store access here (owner's security setting), so only the
  in-memory save and the automated tests cover it.
- Real phones and tablets, and gamepad.
- Sound by ear. The volume of the two sound groups was read, not listened to.

## Found and fixed

- Tiny text and thin outlines when the screen size was not known yet at load.
- Phone: thumbstick over Settings, jump button over the side tabs, distance counter over the info line.
- Tablet: the number in a window header ran under the X.
- Small text on the zone details, results card, Daily cards and objective card; overlapping "NEXT" price on the map;
  a missing icon on the Reset row.

## Open problems

1. **White 3D view in Studio (random).** In some play sessions the whole 3D view turns white; menus keep working.
   Seen in 5 desktop sessions on 2026-12-21, one of them the untouched **v0.8 backup**, so this redesign did not
   cause it. It stayed white after hiding the GUI, removing the world and the light effects. One empty test place
   was fine for 63 s, and the same game was also fine in other sessions, so neither Studio nor the game is ruled out.
   Studio reinstalled itself at 17:29 that day. No cause found. Check it in the real Roblox player.
2. **Beach ambience is silent in Studio.** Sound 99082731841653 answers "Requester does not have permission".
   The id is unchanged since v0.8. Not checked in the published game.

## Obsidian usage

Used: the vault's `cartoony-ui` skill for the style rules, and the vault patterns already cited in the code comments
(Onboarding and FTUE, Reward Moments and Celebrations, Camera Shake). Written: the v0.9 note in `93 Game Plans`
and the hub note.
