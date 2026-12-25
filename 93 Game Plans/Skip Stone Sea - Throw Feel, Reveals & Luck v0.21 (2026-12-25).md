Playtest Cycle: 1 / 4 (Next full Studio + phone playtest on prompt 4)

# Skip Stone Sea - Throw Feel, Reveals & Luck v0.21 (2026-12-25)

> **Status: live in your private game** (place version 14, 2026-12-25 21:53 UTC, still private). It got a short Studio check before publishing, not the full playtest. No Robux spent, nothing uploaded, none of the other 71 animals built.
> Follows [[Skip Stone Sea - Overhaul v0.20 (2026-12-25)]]. Your brief: `docs/MASTER_BRIEF-V0.21.md` (branch `v0.21-feel-and-luck`, way back: tag `backup-before-v0.21`).

## 1. What changed

**Throw**
- Power and Angle are two separate sliders now. Each has its own purple zone, and the first one is cleared before the second one shows.
- The stone gets slower over its last three hops, splashes, tips over and sinks with bubbles.

**Catches**
- One animal per throw at most.
- Every rarity has its own show and card:

| Rarity | Show | Card |
|---|---|---|
| Common | bubbles, small hop | tiny, at the side |
| Uncommon | green ring, flip | small, at the side |
| Rare | blue water spout, sparkles | framed, with size, distance, Luck |
| Epic | purple whirlpool, camera zoom | glowing, with numbers |
| Legendary | gold water pillar, light beam, line in the chat | full card with rays |
| Mythic | purple sky, lightning, high jump | film card with black bars |
| Colossal | swell, deep horn, water blast, banner | big card |
| Celestial | night sky with stars, rings of light, banner | card with stars |
| Eternal | 1 s of silence, golden sunrise, message to all servers | card with a gold frame |
| Primordial | black silent sea, two eyes, cracks of light, explosion | full screen: PRIMORDIAL FOUND! |

- Cards from Legendary on show size, mutation, distance, Luck and "#n in this server". The big shows can be skipped after 3 seconds. Reduce Motion and No Flashing work for all of them.

**Luck**
- Pets give Luck. You see it as `🍀 1.45× Luck` on the screen and on the pet cards.
- Every metre makes rare animals a little more likely. The Journal shows the same odds the server uses.

| Chance per catch | Legendary | Mythic | Primordial |
|---|---|---|---|
| 50 m, no pets | 1 in 136 | 1 in 2,700 | 1 in 64,000 |
| 5,000 m, no pets | 1 in 71 | 1 in 1,300 | 1 in 31,000 |
| 5,000 m, a usual pet team (+71 %) | 1 in 45 | 1 in 780 | 1 in 19,000 |

(Island 1, no other bonus. Stones, weather, streak and levels come on top.)

**Mutations**
- 13 of 100 catches instead of 9.
- Frozen animals have no ice block any more. They swim and move, with a blue frosty tint, snowflakes and cold mist.

**Aquarium**
- "Move to" is gone. The button is called PLACE ALL.
- Animals that disappeared: I found several causes in the code and fixed them (a clean-up that could take animals out after joining, a list that was not sent again, a late step that emptied the water after a quick dive). I could not make the bug happen myself, so please check it.

## 2. Pace (simulated hours to Island 30)

| Player | v0.20 | v0.21 |
|---|---|---|
| Average | 9.7 | 9.9 |
| New | 14.7 | 14.8 |
| Skilled | 6.5 | 7.6 |
| Buys every upgrade | 19.7 | 17.2 |

- Islands cost a little less, because the second catch is gone.
- A Legendary comes about once in 31 catches over the first 24 hours (before: once in 64).
- **To think about:** eggs no longer make you reach islands faster. They only bring rarer animals.

## 3. Tests

- **Automatic:** all 12 checks pass (2,460 single tests, world audit, Selene, StyLua, Rojo build). luau-lsp shows nothing new.
- **Studio, short check before publishing:** all ten shows ran from real throws without script errors. The Primordial card and the Epic side card with a Frozen turtle look right. Three dives in a row showed the same animals.
- **Not tested:** how the shows look in motion and sound, the other eight cards, phones, two players, the message between servers, saving on a real server.

## 4. Next

1. The other 71 animals (your next prompt).
2. Full Studio and phone playtest on prompt 4 of the cycle.
3. The next publish needs a new yes from you.
