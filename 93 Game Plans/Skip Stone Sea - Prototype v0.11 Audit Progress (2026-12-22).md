# Skip Stone Sea - Prototype v0.11 Audit Progress (2026-12-22)

**Status: UNFINISHED.** The extreme playtest and audit stopped because the usage limit was reached. This is a progress
note, not the final report. The final 20-section report still has to be written.

- Audited version: v0.10.0 (the brief named v0.9.0, which was already out of date).
- Work branch: `v0.11-playtest-audit` in `D:\RobloxDev\Projects\SkipStonePrototype`, last commit `62a9b01`, nothing uncommitted.
- Live private game: unchanged, still v0.10.0, place version 7. Nothing was published.
- `Config.Version` still says 0.10.0. `docs/CONTEXT.md`, `docs/decisions.md` and the economy doc do not describe the
  v0.11 changes yet.
- Newest build: `build\SkipStonePrototype.rbxl`.

## Improvements that are committed

| Commit    | What changed                                                                                                     |
| --------- | ---------------------------------------------------------------------------------------------------------------- |
| `6a1ec93` | The economy simulation plays six player types                                                                    |
| `6a8dffb` | Ten confirmed bugs fixed (first one: Space and gamepad A threw you out of throwing mode)                         |
| `384dff7` | Regional hills, lamps, light and landmarks; seamless beaches; floating crates stay whole; the sea can be heard   |
| `5cd762e` | Calmer first ten minutes, clear 1/4 to 4/4 steps, the tutorial ends with a gift egg, at most 3 messages at once  |
| `c8ffbc1` | Rewards keep their worth on far islands, Grip is worth buying, distance and collection goals for the middle game |
| `62a9b01` | Creatures fit their cards, clear mutations, readable menus on a small phone, RESET asks once more                |
|           |                                                                                                                  |

## Checks

**Automated, on the code of `62a9b01` before one last comment-only edit:** 278 + 62 + 46 tests passed, world audit PASS,
Selene 0 errors and 0 warnings, build OK.

**Played in Studio:** the new-player path on desktop and on a simulated iPhone 7; the phone menus Settings, Bucket, Sal's
Sell page, Shop, Zones and Eggs in their final or near-final form; three test players together (older code); save and
reload in Studio (older code).

**Coded but not looked at in the final build:** aquarium floor colour and weaker creature lights (both tried live with the
same values), painted back of the record boards, the shorter "Done! Next:" message.

## Simulated progress, v0.10 to v0.11 (7 seeds, medians, not real players)

Time to own the island. Order: new / average / skilled / completionist / lucky / returning.

| Island | v0.10 | v0.11 |
|---|---|---|
| 2 (min) | 12 / 8 / 6 / 15 / 6 / 8 | 13 / 9 / 6 / 25 / 6 / 9 |
| 10 (h) | 3.3 / 2.8 / 2.0 / 3.8 / 1.7 / 2.3 | 3.1 / 2.4 / 1.7 / 4.8 / 1.5 / 2.0 |
| 20 (h) | 10.4 / 8.4 / 5.9 / 9.4 / 5.3 / 7.0 | 9.5 / 7.5 / 5.4 / 9.9 / 4.9 / 6.1 |
| 30 (h) | 20.3 / 15.9 / 11.0 / 26.7 / 10.3 / 13.4 | 18.4 / 14.8 / 10.1 / 27.3 / 9.3 / 12.0 |

- An area star was worth 3.69 real throws on island 1 but 0.85 on island 30. It is now 3.69 everywhere.
- 94% of simulated play time is throwing. After island 30 nothing grows any more.

## Still to do

1. **Giant sea visitor (designed, no code written).** Every 8 to 12 minutes a huge shadow swims into your lane for about
   100 seconds. Each stone that passes over it makes it more curious: first a shadow, then its back, then it follows the
   wake, and the third stone makes it leap beside your landing. You meet it, you never catch it. One giant per region, a
   "Giants met" row in the Journal. Fits in `Events.luau`, `resolveThrow`, `Lane.marker` and the Mythic leap in `Flight.luau`.
2. Version number 0.11.0 and the project docs.
3. Final retest: whole loops on a large phone, tablet and 1366x768; three players and save/reload on the final code; leak
   test and frame times with the new world; toasts while aiming on a phone; gift egg card; collection-goal message; the
   MemoryStore guard; signs of islands 23 and 29; the island 5 waterfall; sea loudness in the running game.
4. Final report with all 20 sections, at least 20 original ideas with their 7 attributes, and the 15 honest answers.
5. Update the hub note and memory when finished. Publishing needs a new, explicit OK.

**Cannot be verified from here:** sound by ear, a real phone, a real gamepad, live DataStore saves and live record boards.

## Corrections to the log below

- "Travelling worst 19.8 ms" is wrong. Measured on arrival at level 21: worst single frames of 21 to 239 ms with the new
  world and 21 to 203 ms before it, usually 0 to 7 slow frames in about 3 seconds.
- The log describes problems as they were found in v0.10. Many are fixed by the commits above.

---

# Working log (raw)

## Audit findings (working log, v0.10.0 @ 7822435, branch v0.11-playtest-audit)

Legend: [O] observed in play, [B] confirmed bug, [M] measured, [S] suspected, [D] design opinion

### Fresh-player session 1 (Studio, real mouse/keyboard, in-memory save, desktop 2376x1170)
Timeline (tool delays included): 12 s on the deck; 68 s first real throw; 277 s first sale; 299 s first upgrade;
387 s tutorial done; 469 s first PERFECT; 791 s first pet; 889 s island 2 bought; 903 s on island 2.
17 throws in total. Flight+result time 3.0-6.2 s per throw. Real thinking/walking would be ~5-6 min.

- F1 [B][O] Space (and gamepad A) throw is broken: the tap also JUMPS (engine PlayerActions.CharacterJump ignores the
  InputContext sink, priority 2000 or 3000 makes no difference), root goes > pad.Y+6, throw mode ends after 0.1 s.
  Every Space press = ejected. Fix proven live: Humanoid:SetStateEnabled(Jumping,false) while aiming, back on after.
  Must be re-enabled when leaving (else you cannot hop out of the water).
- F2 [O] First view blocked by brown lamp post + flat yellow box, name board and banner. Same on island 2 (cyan box).
- F3 [O] Second 0 HUD overload: 8 menu buttons, "!" on Journal, empty records panel, wind plate, same instruction twice.
- F4 [O] Banner "POWER = how far it flies. Tap at the top!" is wrong: bar is horizontal, far end is "too hard", target is purple.
- F5 [O] "Sell a creature to Sal at the shop" but the big orange HUD button "Shop" opens the Robux shop with only COMING SOON.
- F6 [O] Grey stepped "rock" (4 raw stud boxes, 23x43x28 at 35,7,-55) leans into the lighthouse, fills the left third of the aiming view.
- F7 [O] Red/white umbrella stands on the dock->stall path and hides the character (and the new pet) at the stall.
- F8 [O] Hairline seams across the sand (islands 1 and 2).
- F9 [O] Own name plate covers lane, goal and gate labels in the middle of the screen while walking.
- F10 [B] Tutorial shows "2/3" twice... 4 real steps numbered of 3.
- F11 [O] After selling, nothing in the stall points to Upgrades (instruction is hidden behind the panel).
- F12 [O] Arm price jumps 145 -> 1,124 at level 5 (belongs to island 2 prices), no explanation. Looks like a wall.
- F13 [O] Grip: "+0.4% wider target zones" for 100 Shells.
- F14 [O] Tutorial ends flat: one small toast, no reward, the tank with my clam is never shown, pets never mentioned (first egg costs only 160).
- F15 [B][O] SELL ALL sells epic/mutated one-of-a-kind catches instantly, no question (lost a Frozen Friendly Shark).
- F16 [B][O] Space while a reveal card is up throws a stone blind behind the card.
- F17 [B][O] Buying an island flashes a false toast "Objective complete! Next: Save 1.49K more Shells for Coral Coast" (attributes arrive one by one).
- F18 [O] Island card is labelled "LEGENDARY" and shows an emoji; you must then press TELEPORT separately.
- F19 [B][O] Swimming under the deck starts throw mode, character invisible under the deck; catches swimmers again and again.
- F20 [O] A GREAT throw gets the tip "Too soft: a slow, short throw".
- F21 [O] Aquarium: floor is flat blown-out white, open plaza, tiny "Place a creature here" labels.
- F22 [O] Mission rewards say "4 pearls . Shells" (no amount); "New ones at 00:00 UTC".
- F23 [O] Result line of multipliers unreadable (7 factors in tiny text); 4 toasts + result + catch cards at once on a good throw.
- F24 [O] First weather on Sunny Cove was "Ash Fall ... smoke creatures in the Volcanic Waters": meaningless for a newcomer.
- F25 [O] Closing a panel needs the X; clicking outside does nothing [D].
- GOOD [O]: meter panel, tips, catch cards, upgrade screen (NEED 122 MORE), collection page (silhouettes, jokes), egg odds, hatch show,
  zones map, frozen epic shark moment, pet standing next to you, stall opens by walking up, first sale leaves the best catch.

### From reading the code (before play)
- C1 [B] Prism Stone can never be earned: Meta.unlockStones snap lacks golden count.
- C2 [B?] If the one DataStore probe fails on a live server, the whole server silently uses in-memory saves.
- C3 [B] Beach ambience asset not permitted (Studio and live): the game has no sea sound at all.
- C4 [B] test-project.ps1 FAILED only because of 37 Selene warnings.
- C5 [S] Every attribute change runs refreshStats (JSON decodes) on the client: measure.
- C6 [S] Leaver's last throws may miss the all-time boards (<=2 min).

### World tour (all 30 islands, 7 fixed views each, real travel remote, 2026-12-22)
Sheets: scratchpad\tour\s1..s7.jpg (arrival, overview, sea, back-to-land), i1..i4.jpg (4 eye-height views inland)
- W1 [O] 29 of 30 islands have the same centrepiece: a smooth 2-4 tier "layer cake" of cylinders with one tree/crystal/column on top.
  Smooth textured discs next to studded props = two art styles. Biggest identity problem of the world.
- W2 [O] Arrival view identical on every island: post + flat lamp cube close to the camera, name board, dock. Board is blank from behind,
  so walking back inland you look at a huge empty panel.
- W3 [O] White sand blown out to pure white on 12, 13, 14, 29, 30 (hill) and nearly on 17-19: no texture, no depth.
- W4 [O] Sea view from the dock nearly empty on 4, 5, 6, 8, 9, 11, 13, 14, 16, 18, 21, 25, 29 (1-2 tiny props).
- W5 [O] Hairline seams in the sand on almost every island (disc edges 0.03 apart).
- W6 [O] Landmarks: good = lighthouse, galleon, skull, volcano, rainbow, temple, aurora, trident, floating isles, coral arch.
  Weak = Dragon's Reef (white box with 2 red squares and sticks), Leviathan (green box + lumps), volcano lava = 2 orange sticks.
- W7 [O] Coloured confetti bits (shells?) on every beach read as litter, worst on black sand and snow.
- W8 [O] Back of the two record boards on Sunny Cove = big blank brown walls.
- W9 [O] Name icons: Ashen Isles fog emoji looks like a white square, Cloudbreak cloud nearly invisible.
- W10 [O] No visible sun shadows on props/ground: flat look (check Lighting.GlobalShadows).
- GOOD: night islands (3, 8, 15, 16, 20) have real mood; pirate region 7 is the best island (galleon, skull, wreck, chests);
  egg stall/stall/aquarium always in the same place = easy to learn; water colour changes per region.

### Simulation (tests/economy_sim.luau extended, 7 seeds, medians; real rules and prices, estimated human timing) [M/E]
Timing model: tap error SD 130-170 ms = new, 100 ms = average, 55 ms = skilled. Matches the assumed grade odds.
Own island | new | average | skilled | completionist | lucky | returning (40 min/day)
2: 12m 8m 6m 15m 6m 8m | 5: 1.0h 50m 33m 1.3h 30m 40m | 10: 3.3h 2.8h 2.0h 3.8h 1.7h 2.3h | 20: 10.4h 8.4h 5.9h 9.4h 5.3h 7.0h | 30: 20.3h 15.9h 11.0h 26.7h 10.3h 13.4h
- E1 [M] New things per island (average player): 20 in 8 min (island 1) ... 14 in 45 min (18-24). Longest wait for something new:
  2-3 min (1-3), 10 min (10), 15-24 min (18-24), 60 min after island 30. Rare catches fill part of it (then 7-11 min).
- E2 [M] 93% of the time is throwing, 3% Sal, 3% hatching, 0.4% travelling: the world has almost no part in the loop.
- E3 [M] Grip: a whole tier (4 levels) costs the most (12-22 throws) and adds +0.6-0.8% income. Pays back in 1,450-3,760 throws;
  Polish 16-460, Arm/Spin 125-1,200. A trap purchase.
- E4 [M] Rewards measured in "typical throws" (stars, missions, daily, secrets, streak tiers, firsts, buoys, Drive) shrink against
  real income: 1 typical throw = 0.25 real throws on island 1, 0.12 on 10, 0.08 on 20, 0.06 on 30. Missions+daily = 0.4% of income,
  stars 0.3%, streak tiers 0.0-0.4%, treasure 0.3%. A star on island 20 pays about one throw.
- E5 [M] Region gates (stars, creatures) never make anyone wait: 0 min for every profile. Record gate 8-40 min in total. Shells 580-1,110 min.
- E6 [M] Away income: 8 h of tanks = 50-120 throws = 40-126% of the next island. Good reason to come back.
- E7 [M] After island 30 (16 h average) nothing grows: 194 -> 195 creatures and 79 -> 80 stars in the next 20 h.
- E8 [M] Area 1 page (10 species) needs about 80-230 throws; the first page usually comes on island 2-5.

### Security / exploit tests (Studio, real remotes) [confirmed OK]
- S1 1,188 garbage calls on 18 remotes at full speed + 480 slow ones (nan, inf, tables, instances, huge strings): no save change, no server error.
- S2 Race: Shells for exactly one Arm level, 40x BuyUpgrade+BuyEgg+Bucket in one frame -> one level. 40x Sell, 20x same code, 30x ClaimDaily, 90x ClaimMission -> one payout each.
- S3 Forged BuyZone(5/31), ZoneTravel(31), BuyEgg(-3 / 1e9), Equip not owned, AquariumPlace(-1): all refused.

### Visual, found at high graphics quality (Studio play quality was stuck on level 1, so all older visual checks saw the lowest quality!)
- V1 [confirmed, P1] At graphics level 21 the open sea is GREY-BEIGE (WaterTransparency .8 shows the brown terrain sand 16 studs down). Levels 1-15 blue.
  Shots: before 1797971548467-c2r35w, after (teal bed) 1797971572715-b2c9gl. Fix: Terrain:SetMaterialColor(Sand, water colour) on server + per island on client (Coast.setWaterZone).
- V2 [confirmed, P1] Lighting.GlobalShadows is FALSE by accident (Rojo default, never set). Docs: then OutdoorAmbient is ignored -> all night/region/weather ambient colours in Coast do nothing, no shadows, flat look.
- V3 [confirmed] Brightness 3 + Ambient .5 clips every light surface to pure white (aquarium floor, islands 12-14, 17-19, 29, 30). With Brightness 2.2, Ambient (105,110,125), Outdoor (140,145,160), shadows on: sand texture back.
  Pearlwater before 1797971604154-0fg2d0, after 1797971607025-e190p1.
- V4 [confirmed] Bloom .6/1.6/24 turns every Neon lamp into a big white ball at level 21.
- V5 [confirmed] Sand/grass disc seams show as dark cracks at level 21 (4p2n17).
- V6 [confirmed bug] Tank name plates get a second, third... text on top each time an island streams back in (Tanks.track -> face() always makes a new SurfaceGui). Unreadable plate on Pearlwater: 1797971620251-fyyal2.

### Creatures / pets (all 220 + 238 looked at in sheets lveomx, g9wids, o3ntrm, no6bf5, rfpmok, hdxerm)
- All recognisable animals with a face; no placeholders. 24 body kinds; crab x15, shrimp x10, whale x10, turtle x9 share bodies but differ in colour/props.
- C7 [bug] Mutations skip every pure-white part (treated as eye): shark/dolphin bellies stay white on Golden/Rainbow and turn neon pink on Shadow.
- C8 [weak] Glowing = flat white shape (Neon, near white). Rainbow = random flat patches without shading.
- C9 [weak] Rays (Manta, StarRay, SurfManta, MoonRay, DragonRay) are thin slivers on cards: camera too low for flat animals.
- C10 [bug] Black tips float beside the body on Reef Shark and Dock Gull (extra "tips" uses ray wing positions).
- C11 [weak] Treasure egg: two white gems + dot look like a face. Eggs otherwise good and different per island.

### Menus (desktop)
- U1 Secrets tab icon (dark key) nearly invisible on blue; Trophies header icon yellow on yellow.
- U2 "Legendary"/"Uncommon" smaller than the other rarity names in the egg odds.
- U3 VIP picture shows the avatar's back; tiny black glyph in its corner. All Robux items "COMING SOON".
- U4 HUD: 8 buttons + objective + wind + empty records box, also while walking in the aquarium.
- Good: Trophies, Locker, Stones, Settings, Codes, Pets, Collection, Treasures, Secrets clues: clear, consistent, no dead buttons found.

### Audio (measured with AudioAnalyzer on the Master bus in Studio, 2026-12-22)
- 24 sound names, 46 pooled players: 23 load, 1 does not: `ambience` 99082731841653 (DistroKid, not permitted for this place). [confirmed] The sea is silent since v0.7.
- Levels (peak / RMS dB): ui click -27/-50, window -35/-48, skip -27/-48, meter lock -23/-40, landing -24/-37, release -19/-35, coins -18/-32, purchase -16/-31, treasure -14/-30, level -22/-37, streak -23/-39, creature card common -22/-35 ... legendary -13/-27, new island -10/-26, personal best -11/-29, mission -21/-33. Everything at once -11/-29 -> no clipping. Loudness follows importance: v0.8 mix is fine, keep it.
- Same sound within 0.08 s is dropped, stings share one lane: no double playback found.
- Replacement candidates (free, load in this place): 9120570661 ProSoundEffects "Water Lap Active 2" 34.5 s, RMS -41 (very even, quiet, real dock lapping) = best fit; 9117131996 "Oahu Surf On Rocks" 111.6 s RMS -28 (louder surf).
- Not judged by ear: I can measure level/length, not taste.

### Menus, second round
- J [confirmed bug, P2] My Creatures > In Tanks > AQUARIUM: the window opens and closes itself 23 ms later if you opened the aquarium earlier at another table (Main.client 1109: `aquariumAt` stays at the old table, you are > 34 studs away). Button looks dead.
- U5 [weak] Settings RESET (red) resets all settings at once, no second press (SELL on a rare creature does ask twice).
- U6 [tiny] EQUIPPED is grey under Titles, teal under Stones/Splashes.
- Opened with real clicks and fine: Levels, My Creatures (For Sale, Saved, In Tanks), Aquarium (Tanks, Creatures, detail card), Settings (Graphics, Game, Access), Locker (Titles, Splashes).

### Performance (measured in Studio play, this PC, viewport 2376x1170, 44 min old session, island 14) [measured]
- 60 fps (Studio cap), worst frame in 4 s 19 ms. MicroProfiler 53 frames: all game scripts (client + server) 0.65 ms per frame ("Main"), all Heartbeats 0.96 ms, UI vertices 1.06 ms with the Locker open. Camera module .09.
- Level 21: GPU 6.3 ms, render CPU 4.2 ms, 797 draw calls, 689K triangles. Level 10: GPU 2.8 ms, 681 draws.
- Real shadows (GlobalShadows): +0.15 ms GPU at level 21, +0.9 ms at level 10, no CPU. Cheap -> safe to switch on.
- Leak test: 100 throws in 41 s: workspace 12,743 -> 12,743 client, 20,322 -> 20,322 server, GUI 10,129 -> 10,129, sounds 108 -> 108. No leak.
- V6 is wide: 15 of the tank plates loaded in this session carry stacked texts.

### Phones and tablet (Studio device simulator, real taps through the simulator) [observed]
- iPhone 7 (667x375): full throw loop by tapping works (power, angle, flight, result, leave). Tap on the jump button's spot while aiming locks the meter, no jump (bug A is only Space / gamepad A).
- Windows opened: Zones, Journal (Missions, Sea Life), Pets/Eggs, My Creatures, Sal's Stall (Sell, Upgrades). Nothing off screen, X and tabs reachable, thumbstick and jump button never under a HUD button.
- iPhone 16 Pro Max (956x440): HUD stays inside the notch area. iPad 9 (1080x810): HUD, throw view and stall fine. Landscape only (LandscapeSensor).
- M1 [weak] Texts of 7-8 px on the small phone: Zones card (region line, "Shells x8", stars), egg odds "Uncommon"/"Legendary", Grip text, bucket hint, long toasts (~7 px).
- M2 [weak] Zones: island buttons are 24x24 px on the small phone (44 recommended). HUD buttons 41x38, records button 28 high.
- M3 [weak] First view on the phone: XP bar + info line + banner + own name plate + world labels all in the middle top, on top of the island sign.
- M4 [bug, tiny] "PERFECT" under the power bar stands left of the purple zone (label pushed away by "too hard"), seen on phone, tablet.
- N1 [confusing] The stall's sign says STONE SHOP, the window SAL'S STALL, the tutorial "Sal at the shop", and the HUD button Shop is the Robux page: 4 names, 2 places.
- Not a bug: "Open my Aquarium" prompt IS visible to players (checked on the real screen); the test tool's captures leave prompts out.
- Not tested: a real phone or tablet, heat/battery, real touch latency.

### Multiplayer, saves, input, frame times (v0.10 baseline)
- Multiplayer script, 3 clients: 16 accepted, 2 rejected (expected 17/1). Extra rejection: round 1, Player3 NotOnPad, 0.8 s after joining (test start-up, position not replicated yet). Rounds 2-5: everyone sees all 3 throws. Beach cheater refused.
- SaveReload (in-memory store, real save code): 204 fields, 0 differences.
- Gamepad A (simulated key): locks the meter, no jump seen (no real pad connected, so not proof). R2 simulated: no reaction (analog trigger, tool limit). Real pad untested.
- Frame times at level 21: during 8 throws median 16.6, p99 18.9, worst 21.1 ms; travelling worst 19.8 ms; 0 frames over 33 ms.
- Q1 [weak] A creature id in a save that Content doesn't know (I injected "FriendlyShark") breaks the whole My Creatures and Sell page (Panels:395 nil rarity). Would hit every player who owns a creature we ever rename or remove.
- V1 again: at level 21 the very first throw view on Sunny Cove is grey-brown sea (1797972516407-xza66m).
