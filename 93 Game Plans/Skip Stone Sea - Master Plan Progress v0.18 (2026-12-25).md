# Skip Stone Sea - Master Plan Progress v0.18 (2026-12-25)

> **Status: LIVE in the private game since 2026-12-25, as part of v0.19** ([[Skip Stone Sea - Polish & Fixes v0.19 (2026-12-25)]]). Follows [[Skip Stone Sea - Aquarium v0.17 (2026-12-24)]]. The plan itself is in the project: `docs/MASTER_BRIEF.md`, the list of steps in `docs/MASTER_DEVELOPMENT_ROADMAP.md`.

## What is new

| Part | Now |
|---|---|
| Simpler game | Pearls are gone. Fewer, clearer achievements and trophies |
| Aquarium | Six connected areas: Tropical Reef, Great Blue, Sunken Ruins, Volcanic Depths, Deep Trench, Crystal Caverns |
| Ten rarities | Common, Uncommon, Rare, Epic, Legendary, Mythic, and the new Colossal, Celestial, Eternal, Primordial. 33 animals changed their rarity. Animals you already own keep theirs |
| Rare catches | Each of the four rarest has its own show with sky and sea. Other players near you see it too |
| Honest odds | The Journal shows the real chance. For the four rarest it says "???", never an invented number |
| Saving | An old save can no longer overwrite a newer one. You get a message when Roblox can't save |
| Speed of the game | Less waiting: an average player reaches island 30 in about 10 hours, before it was 15 (computed, not played) |
| Tapping | Tap while the stone flies to speed it up |
| Shop | Green: buy it. Blue: you can, but you are saving for the next island. Grey: not enough |
| Smoothness | About half as many far island parts are loaded, the view looks the same |
| Your collection | Every card shows how long the animal is. SAVE an animal and it swims in your Aquarium at once. "DIVE IN" on the Saved page takes you there |
| Sound | The sea goes quiet when a Primordial comes up. In the Aquarium the waves are a deep, slow rumble |
| Huge numbers | "1No Shells" looked like "no Shells". It is now "1Nn" |

## Real chances per catch (first island, no luck bonus)

| Rarity | Chance |
|---|---|
| Common | 60.2 % |
| Uncommon | 26.1 % |
| Rare | 10.0 % |
| Epic | 3.0 % |
| Legendary | 0.60 % |
| Mythic | 0.030 % |
| Colossal | 0.015 % |
| Celestial | 0.005 % |
| Eternal | 0.0025 % |
| Primordial | 0.00125 % |

## How it was tested

- **Automatic tests:** all 12 checks pass on the finished version.
- **In Studio, more than one player:** three players throwing at once (17 throws accepted, 1 cheat throw refused, no server errors); two in the Aquarium; two for the shows of rare catches.
- **In Studio, one player:** throwing, buying, daily gift, saving, shop colours, quest window on five screen sizes, all new shows.
- **Looked at in Studio:** 24 window pages side by side (one style, nothing to change), the sea lanes of islands 1, 2, 3 and 7, the beaches of islands 15, 24 and 28. Pictures: `D:\RobloxDev\Projects\SkipStonePrototype\build\v0.18-windows-1.jpg`, `v0.18-windows-2.jpg`, `v0.18-rare-catches.jpg`.
- **Speed in the Aquarium:** 48 animals on screen take 1.2 of the 16.7 milliseconds of a frame on this PC. On a phone: not measured.
- **Not tested:** the new sounds by ear, a real phone, a gamepad, saving on a real online server. No person has played this version.

## Known small things

- The server needs about 5 seconds to build the sea when it starts (v0.17: about 3). Who wants to dive in that short time has to try again.

## Waiting for you

1. **A private publish of v0.18.** The 34 new rare animals are done: you approved them, they are uploaded (Restricted) and built in. List with rarities and what to watch: [[Skip Stone Sea - Batch Report 34 Rare Animals (2026-12-25)]].
2. Then a test on your phone, and a look with a second account.
3. Before the game goes public: should the test saves be reset?