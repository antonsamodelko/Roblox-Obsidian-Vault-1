# SKIP STONE SEA: V0.8 BUILD PROMPT

Work on `D:\RobloxDev\Projects\SkipStonePrototype` (live version: v0.7.0, commit 8579247 plus docs). Build this, test it in Roblox Studio, fix what you find, then publish it privately. Don't stop at a plan. The file names and numbers below were checked in the v0.7 code.

**The goal:** upgrades must feel huge, and every throw must be able to give me something different. Right now each throw goes about the same distance and pays about the same Shells, and that's boring.

Work in the order of the parts. Part 1 matters most: get it working and fun before you start Part 2.

---

## PART 1: THROWING

### 1. Upgrades must make me throw MUCH farther
Today, 30 upgrades spread over the four types take a PERFECT from 47.5 m to 55.5 m. Arm gives only 0.77% speed per level. Retune it to about this (GREAT throw, no wind, levels spread evenly over Arm, Spin, Grip and Polish):

| Upgrades bought | Distance |
|---|---|
| 0 | 40 m |
| 30 | 200 m |
| 60 | 500 m |
| 120 | 1,500 m |
| 240 | 4,000 m |
| all | 10,000 m |

- Every Arm or Spin level adds at least 4 m, and the shop card shows it: "200 m → 214 m".
- **Speed must grow too.** Late-game stones are visibly, ridiculously fast: wind lines, a longer trail, a wider camera view, faster skip sounds and a racing metre counter.
- A throw takes about 4 seconds early on and never more than about 9. Far throws go faster, not longer.
- New distance marks and effects at 100, 250, 500, 1,000, 2,500, 5,000 and 10,000 m.
- **Technical catch:** 1 metre is 3 studs now, so 10,000 m would be 30,000 studs. Shrink the drawn scale for long throws, and create sea and decorations around the stone on the player's screen only. The server still calculates the real distance.
- Retune everything that uses distance: island requirements (42–416 m now), stars, missions, trophies and records. Use a new all-time distance board, because old records are on the old scale.

### 2. PERFECT throws
- Remove the slow motion (`Flight.luau:428`, the first hop drops to 30% speed). Normal speed all the way.
- Remove the chime and music sting on release. I only want to hear the throw itself.
- Do the same for GOOD and GREAT, so PERFECT isn't the only one without a chime. PERFECT can still look special.

### 3. Ghosts
Off by default, both mine and friends'. Add a small Settings window with a switch for them.

### 4. Dock
Remove the circles (`Bay.luau:402`). The whole end of the dock is one clearly marked throwing zone, and I can throw from anywhere in it. Several players must still fit.

---

## PART 2: A REASON TO KEEP THROWING

### 5. New core loop: catch, then keep or sell
Creatures become the main way to earn. Shells paid directly for a throw become a small bonus.

1. **Throw.** The stone finds creatures on its way. **Farther water has rarer creatures**, so distance upgrades lead to better catches.
2. **Catch.** Creatures go into your **bucket**. It has limited space, and you can upgrade it.
3. **Choose.** **Sell** them to Sal at the shop for Shells now, or **keep** them in your aquarium to earn Shells all the time.
4. **Upgrade**, throw farther, find rarer ones.

Each catch has a species, a rarity, a size and sometimes a **mutation**, such as Golden, Frozen, Glowing, Rainbow or Shadow. Size and mutation raise its value, and mutations change how it looks. Rebalance with the economy simulator so that neither selling nor keeping is always the best choice.

### 6. More creatures
- There are 119 now, about 4 per island. Give the first five islands at least 10 each and every other island at least 6.
- Add a **Mythic** rarity above Legendary.
- **Sounds:** each kind (fish, crab, jellyfish, whale and so on) sounds different, and rarer ones sound bigger. Common ones stay soft.
- **Reveals:** Common is a tiny pop-up that never stops play. Legendary is a big moment. **Mythic is insane:** the sky changes, it bursts out of the water, and nearby players can see it.

### 7. Aquarium rebuild
Right now nobody understands it, and the record boards stand right in front of it (boards at −40, 25; aquarium at −52, 44).
- Give it its own open space with a clear entrance and nothing blocking the view.
- **Shells are added to my account automatically.** No collect button. When I come back: "You earned X while away".
- My real creatures swim in the tanks, with mutations visible. Each tank shows its name and Shells per minute. The entrance shows the total.
- Empty tanks say "Place a creature here". One press opens my creatures, best first.
- Players on later islands must not have to travel back each time. Put a small aquarium stand on each island that opens the same tanks.

### 8. Levels need a purpose
Now each level quietly gives +2% Shells, up to level 100.
- Pressing the level badge opens a reward track: what I have, what's next, and how to earn XP.
- Every level says what it gave me. Every 5 levels unlocks something real: a tank, bucket space, better luck, a trail or a title.

### 9. Fewer, harder trophies
There are 63. Cut them to about 20 that are difficult and really different from each other. They pay out by themselves, with no claiming or spam clicking. Show one small notice, and join several into one. Nobody loses a trophy reward they already earned: pay anything unclaimed automatically.

---

## PART 3: WORLD, SHOP AND GUIDANCE

### 10. Scatter the islands
Now they form one diagonal line, about 300–450 studs apart.
- Spread them over the ocean: one far out to the left, one to the right, some nearer, some farther. No line and no regular zigzag.
- Put at least 1,000 studs between neighbours, so swimming takes over a minute. Keep sending players back from islands they don't own.
- The next island should still be visible on the horizon.
- No throw may fly through another island. Docks can face different directions if that helps.

### 11. More variety in the ocean
Most islands repeat the same one or two sea props. Give each island at least 5 kinds, with different sizes, turns and spacing, plus one thing you only see there. Add life between islands: boats, whales, birds, reefs, wrecks. No evenly spaced rows.

### 12. Inspect every island by eye
Walk and fly around **all 30** in Studio, not only with the automatic audit. Take a picture of each and fix:
- gaps in the ground, floating or overlapping parts, and decorations that make no sense there;
- signs that are cut off, off-centre, backwards or hidden. The Sunny Cove sign must be centred and readable from the spawn point;
- buildings that block each other. Every island needs clear paths to the dock, shop and aquarium stand;
- lighting: after island 3 the islands look flat and dark. Add lamps, glow and a mood that fits each one.

### 13. Zones map
Every row must read left to right, like a page. Now every second row runs backwards (`ZoneMenu.luau:55`), so the next island looks like it jumps from millions to trillions. Number the islands, mark "NEXT", and show each price.

### 14. Two separate shops
- **Physical shop (Sal's stall):** upgrades, stones, cosmetics and selling creatures. You must walk there.
- **Shop button on the screen:** only Robux items, on **one scrolling page with no tabs**.
- Make the Robux page exciting: a big featured item, moving previews, my own avatar wearing the item, and a clear line about what each item does for me.
- Rethink the current six items, which don't make sense to me, and suggest a better set with prices.
- Be honest with players, many are children: no fake discounts, fake timers or paid random boxes.
- Item ids are still 0. Show those as "Coming soon" and give me a list of what to create. Never invent ids.

### 15. Short tutorial with arrows
For new players, under a minute, one short sentence per step, with a big arrow on the ground and over the target:
1. Go to the dock and throw.
2. Go to the shop, sell your catch and buy an upgrade.
3. Go to the aquarium and place a creature.

The first throws must guarantee a creature to sell and one to keep. Later, show an arrow only when something new is ready. Players with an old save skip the tutorial.

---

## RULES

- **Saves:** nobody loses Shells, Pearls, islands, upgrades, creatures, cosmetics or levels. Back up first, and test with a v0.7 save and a new player.
- The server decides every distance, catch, mutation, sale, purchase and payout.
- Keep it smooth on phones. Measure the fastest late-game throw.
- Keep what I like: the island shapes, the sound levels from v0.7, and throwing with two taps.
- Never spend Robux, make the game public, or upload or generate paid assets. Don't change `../../Systems` or the templates.
- If you must choose between features, make fewer things but finish them.

## TEST, THEN PUBLISH

1. Run all automatic tests and the economy simulator. Add tests for the distance table, mutations, selling, aquarium income and the save upgrade.
2. Play it in Studio as a new player, a mid-game player and a late-game player. Throw at 0, 30, 60, 120 and 240 upgrades and write down the real distances and flight times.
3. Test 3 players at once and a phone screen.
4. Ask honestly after 20 throws: was it still fun? If not, change it.
5. Publish privately to placeId 75010637376914, check that it's still private, and log it in `docs/PRIVATE-PUBLISH-LOG.md`.
6. Report every numbered item as done, partly done or not done, with how you tested it. Don't claim anything you didn't test. Update the docs and Obsidian notes.
