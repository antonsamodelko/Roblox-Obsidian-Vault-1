Playtest Cycle: 2 / 4 (Next full Studio + phone playtest on prompt 4)

# Skip Stone Sea - Batch Report 25 Animals (Batch 1)

> **Status (2026-12-25): all 25 are built and, after your "Yes, upload", uploaded as Restricted.** Not published, no Robux spent. The other 46: [[Skip Stone Sea - Batch Report 46 Animals (Batch 2 and 3)]].
> Branch `v0.22-animals-batch-1`, way back: tag `backup-before-animals-batch1`. Follows [[Skip Stone Sea - Throw Feel, Reveals & Luck v0.21 (2026-12-25)]].

## 1. What changed

19 new Aquarium creatures and 6 new Pets. Each has its own shape, raised bumps, and three movements.

| Animal | Goes to | Triangles | Pieces | Special move |
|---|---|---|---|---|
| Deck Rat | Aquarium | 4,214 | 13 | takes a quick bite, looks round, hides the rest |
| Island Kitten | Pet | 4,928 | 13 | gets a fright, tail thick as a brush |
| Deck Goat | Pet | 4,044 | 12 | chews and swallows the map, burps |
| Harbor Rat | Aquarium | 4,184 | 15 | waves with its ticket |
| Ship Mouse | Pet | 3,654 | 12 | runs off in a hurry and comes back |
| Masked Raccoon | Pet | 4,454 | 13 | hides its ring, looks innocent |
| Coconut Monkey | Pet | 4,168 | 12 | drums on its coconut hat |
| Buccaneer Bear | Pet | 3,801 | 11 | opens its arms for a bear hug |
| Smuggler Fox | Aquarium | 4,622 | 14 | tosses a coin, looks round |
| Sloth | Aquarium | 3,810 | 11 | waves very slowly |
| Hammock Otter | Aquarium | 3,790 | 12 | drinks from a coconut |
| Otter | Aquarium | 4,118 | 15 | juggles pebbles |
| Pond Heron | Aquarium | 3,778 | 10 | stands still, then stabs |
| Palm Parrot | Aquarium | 4,490 | 11 | calls out, head bobs with every word |
| Parrot | Aquarium | 3,952 | 10 | repeats everything, head left and right |
| Dock Gull | Aquarium | 3,840 | 11 | throws its fry up and eats it |
| Cave Bat | Aquarium | 2,596 | 11 | hangs upside down |
| Lagoon Croc | Aquarium | 5,438 | 11 | smiles wider, clacks its jaws |
| Croc (in the game: Wreck Crocodile) | Aquarium | 5,028 | 11 | huge yawn, falls asleep |
| Tiki Lizard | Aquarium | 5,010 | 12 | lifts its mask, tongue out |
| Coral Dragon | Aquarium | 5,887 | 17 | lies still like a reef |
| Lotus Dragon | Aquarium | 5,898 | 24 | flower closes, opens and shines |
| Glowworm | Aquarium | 4,836 | 13 | light rolls from tail to head |
| Dolphin | Aquarium | 2,200 | 12 | races round, jumps, looks back |
| Shark | Aquarium | 3,488 | 17 | waves a fin, blows a heart |

## 2. What was tested

- All 12 automatic checks pass, 0 failures. Selene has 0 errors, Rojo builds. luau-lsp shows 37 old notes in game code that this batch did not touch.
- All 25 looked at from four sides and in movement, as pictures from Blender.
- Card size: calculated, not seen in the game. All 25 stay inside the card.
- Not tested: the 25 inside Roblox, on a phone, or next to other animals. That needs the upload first.

Good to know:
- In the game the 25 still have their old simple look until the meshes are uploaded. After that each needs one data file; the game then finds it by its name.
- Nine animals have 10 or 11 pieces, below your 12. That is lighter for phones and nothing is missing.
- Five are above 5,000 triangles: Lagoon Croc, Croc (Rare), Tiki Lizard (Epic), Coral Dragon, Lotus Dragon (Legendary). Your limit for these is 6,000.

## 3. What is next

**46 animals are left.**

- **Batch 2 (25):** MapParrot, Flamingo, PrismDragon, BerryHedgehog, CrystalBunny, NebulaPanther, RoseDrake, NightOwl, Puffin, SnowFox, PolarBear, GlacierWorm, FrostGull, Penguin, SnowOwl, SnowBunny, ArcticHusky, SnowLeopard, FrostDrake, FireNewt, Salamander, MagmaDragon, AshMoth, BoneDragon, EmberFox
- **Batch 3 (21):** Dragonet, SeaDragon, SootBoar, CinderHound, ObsidianDrake, VineLizard, JadeSnake, StoneSerpent, Scarab, TempleCat, StoneRam, SphinxCub, JadeDrake, SkySerpent, RainbowDragon, HorizonSwan, Peacock, CloudSheep, StarHamster, RainbowPony, MoonRabbit

## Contact sheets

All in `D:\RobloxDev\Projects\SkipStonePrototype\build\animals\`:

- `batch1-1-four-legs-and-loungers.png`
- `batch1-2-upright.png`
- `batch1-3-birds-and-bat.png`
- `batch1-4-reptiles-and-dragons.png`
- `batch1-5-sea-and-glowworm.png`
- `batch1-all-movements.png` (row 1 rest, row 2 moving, rows 3 and 4 the special move)