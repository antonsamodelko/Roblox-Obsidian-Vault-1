# Skip Stone Sea - Size and Rarity Proposal (2026-12-24)

> **Replaced on 2026-12-24 by [[Skip Stone Sea - Aquarium World and Rarity Proposal (2026-12-24)]].** Kept as history; its odds, eggs and the 44 changes are no longer the plan.
>
> **Status: a proposal. It waits for your yes. Nothing of it is in the game.** Nothing was uploaded, published or bought for it, and the six animals you approved are untouched.

**In short:** an animal's size shows its rarity. A Common is as long as your leg, a Mythic is as long as six players are tall. Above Mythic come four new rarities: **Colossal, Celestial, Eternal, Primordial**. The last one is a single animal, the Leviathan: 515 studs long, 210 times the crab.

![[rarity-proposal-sea.jpg]]
*Your game world, in a throwaway copy. Left: the Kraken as a Mythic. Right: the Island Turtle as a Colossal. Behind the sign: the Leviathan as the Primordial.*

**Look at it yourself:** open `D:\RobloxDev\Projects\SkipStonePrototype\build\rarity-preview.html`. It has all pictures, all ten rarities, and a list of all 262 animals. Click one and you see it beside a player.

## 1. What I need from you

1. **The names:** Colossal → Celestial → Eternal → Primordial. Other sets: *Titanborn, Skyborn, Starborn, Worldborn* or *Abyssal, Celestial, Cosmic, Infinite*.
2. **The sizes** (part 2).
3. **The odds** (part 3).
4. **The 44 animals that change rarity** (part 5).
5. **The money changes** (part 8). They are separate: you can say yes to the sizes and no to these.

## 2. The ten rarities and their sizes

You are about 7 studs tall with your hat. "Long" is the longest side.

| Rarity | Times a Common | Long | Height, built animals | Bigger than the rarity below | As a pet | Moves at |
|---|---|---|---|---|---|---|
| Common | 1 | about 2.5 (2.2 to 3.1) | 0.7 to 2.4 | – | 2.8 | 100% |
| Uncommon | 1.6 | about 4 (3.6 to 4.8) | 1.7 to 4.4 | 1.6 × | 3.8 | 85% |
| Rare | 2.8 | about 7 (6.4 to 8.6) | 1.4 to 7.8 | 1.75 × | 5.2 | 70% |
| Epic | 5 | about 12 (11 to 15) | 2.8 to 14 | 1.8 × | 7.5 | 57% |
| Legendary | 9 | about 22 (20 to 26) | 8.6 to 20 | 1.8 × | 11 | 46% |
| Mythic | 16 | about 39 (38 to 47) | 24 to 47 | 1.8 × | 16 | 38% |
| **Colossal** | 30 | about 74 | 62 (Island Turtle, today's look) | 1.9 × | 24 | 30% |
| **Celestial** | 56 | about 137 | 66 (Aurora Dragon, today's look) | 1.9 × | 34 | 24% |
| **Eternal** | 105 | about 257 | 138 (Star Whale, today's look) | 1.9 × | 48 | 20% |
| **Primordial** | 210 | about 515 | 258 (Leviathan, today's look) | 2 × | no pet | 15% |

![[rarity-proposal-small.jpg]]
*You, Common, Uncommon, Rare, Epic, and the face of a Legendary. Crab, deer and shark are approved samples: same look, only bigger or the same.*

![[rarity-proposal-middle.jpg]]
*Further back: Common to Celestial. The two on the right still have today's ball look.*

![[rarity-proposal-all.jpg]]
*Everything. You are the dot on the left.*

**Rules behind the numbers**

- **Body shape counts.** A thin eel gets up to 25% longer, a round fish up to 15% shorter, so both feel equally big. Every animal's own size is in `docs\rarity\audit.csv`: length, height, width.
- **Nothing is redrawn.** The whole model is scaled in one go: same shape, same outline, same number of pieces. The size is taken from the measured model, because two of today's ball models are longer than they should be (without that, the Leviathan would be 821 studs).
- **Big animals move slower** ("Moves at"). A giant that wiggles like a crab looks like a toy.
- **Feet and water line** are measured from the scaled model. In the test row all ten stood on the same floor.
- **"Giant" animals** (the lucky 1.5 × version) stay below the next rarity of the same build.
- **515 studs still fits:** the islands are 1,000 to 1,250 studs apart.

**Where size needs care**

| Place | Problem | Proposal |
|---|---|---|
| Aquarium tank | the water is only 5.4 studs wide, giants don't fit | in the tank it fills the glass. From Legendary up it *also* swims at true size in the sea off your island: at most 3, on weak phones 1 |
| Pets | today they walk behind you: a 24-stud pet would fill your camera | big pets walk or fly beside you, fade when they get between you and the camera, and are drawn smaller for other players |
| Catching | a Primordial would leap over the whole island | up to Mythic it leaps at the dock. Bigger ones rise further out, the bigger the further |
| Camera | too close to see a giant | it steps back and looks up. It can be switched off with the existing comfort settings |
| Menus and egg pictures | must stay readable | every picture fits its frame, with a little player shadow beside it and the length in studs |
| Hits, walking, cheating | – | nothing changes: animals have no collision, and size is only drawn on each player's screen, never sent |

![[rarity-proposal-pets.jpg]]
*A Mythic pet (16 studs) and a Colossal pet (24 studs) beside the player, with about the normal camera. Placed by hand, they don't follow yet.*

## 3. The odds

The server rolls the catch. The game would show exactly the same numbers.

| Rarity | Chance per catch, no luck | Best luck (6) | Average player waits | In eggs |
|---|---|---|---|---|
| Legendary (unchanged) | 0.6%, 1 in 170 | – | 20 minutes | as today |
| Mythic (unchanged) | 0.05%, 1 in 2,000 | 0.29% | 4 hours | as today |
| **Colossal** | 0.012%, 1 in 8,300 | 0.069% | 15 hours | 0.002%, 1 in 50,000 |
| **Celestial** | 0.0024%, 1 in 42,000 | 0.014% | 76 hours | 0.0004%, 1 in 250,000 |
| **Eternal** | 0.0004%, 1 in 250,000 | 0.0023% | 460 hours | 0.0001%, 1 in a million |
| **Primordial** | 0.0001%, 1 in a million | 0.0006% | 1,800 hours in its own area | never |

- "Average player": luck 2.3 and 231 catches an hour. A new player waits about 60% longer, a skilled one about half as long.
- A normal player sees a Colossal now and then. Celestial is a story. Eternal is luck of a lifetime for one player, but with 1,000 people playing at once one is caught about every half hour, and everybody hears about it.
- Colossal, Celestial and Eternal bite **in every area**. The Leviathan lives only in Leviathan's Domain (area 28).
- **The Primordial's odds stay secret:** the game says "undisclosed", never an invented number. But if Robux ever buys luck or eggs that can give something, Roblox wants the odds shown. The Primordial is in no egg, so that stays clean.
- **Found on the way:** today the game shows its catch odds nowhere, although a comment in the code says the Journal does. I would add them there.

## 4. How each rarity feels

The lower ones stay calm on purpose. Then the big ones feel big.

| Rarity | Colour | What you see and hear | Who notices |
|---|---|---|---|
| Common, Uncommon, Rare | grey, green, blue | small card, soft blip, as today | you |
| Epic | purple | big card, taller splash | you |
| Legendary | gold | full card with rays and a sting, as today | you |
| Mythic | red-pink | leaps out of the water, purple sky, as today | everyone near you |
| **Colossal** | bronze | the sea bulges, slow leap, soft camera shake, three waves reach the beach, a deep horn | whole server, one line |
| **Celestial** | ice blue | the sky turns to night with stars and an aurora for 12 seconds, the animal rises in a pillar of light | whole server: banner and an arrow to it |
| **Eternal** | ivory and gold | one second of silence, golden sunrise, it circles the island once. The card shows the catcher's name and "number 7 ever caught" | every server: one line |
| **Primordial** | black with a violet edge | the sea goes black, two eyes open under water, it rises behind the horizon and roars, 25 seconds | every server: banner |

- **Name plates:** only the four new rarities get their own frame, and it is still. No glitter on every card.
- **Journal:** new rarities show as a black shape with "?" until somebody on your server has caught one.
- **Eggs:** the egg grows and cracks slower the rarer it is. From Colossal up the camera leaves the shop, because the animal doesn't fit inside.
- **Comfort:** shaking and flashing follow the existing comfort settings. The big shows can be skipped after 3 seconds.
- The effects are designed, **not built and not tested**.

## 5. All 262 animals, checked one by one

| | Common | Uncommon | Rare | Epic | Legendary | Mythic | Colossal | Celestial | Eternal | Primordial |
|---|---|---|---|---|---|---|---|---|---|---|
| Today | 71 | 44 | 49 | 46 | 38 | 14 | – | – | – | – |
| Proposed | 68 | 43 | 47 | 46 | 35 | 14 | 4 | 2 | 2 | 1 |

218 stay. 44 change, each for a reason. **Your six approved animals keep their rarity and their look.** In all, every area still offers the same rarities to catch as today.

**Nine go up into the new rarities**

| Animal | From | To | Why |
|---|---|---|---|
| Island Turtle | Mythic | Colossal | it carries a whole palm island |
| Phantom Whale | Mythic | Colossal | it swallowed a ship, crew and all |
| Magma Titan | Mythic | Colossal | it wears a volcano as a hat |
| Atlas Elephant (egg) | Mythic | Colossal | it held up a city |
| Aurora Dragon | Mythic | Celestial | its breath is the northern lights |
| Galaxy Dragon (egg) | Mythic | Celestial | the night sky follows it |
| Star Whale | Mythic | Eternal | it swam down from the night sky |
| Phoenix King (egg) | Mythic | Eternal | nine hundred birthdays, it never dies |
| Leviathan | Legendary | Primordial | its own text says "the biggest thing in the sea" |

**Eight take the free Mythic places:** Tiki Whale, Kraken, Aurora Whale, Magma Dragon, Unicorn Fish, and from eggs Obsidian Drake, Jade Drake, Pegasus. All were Legendary.

**The animals behind them move up one or two places in the same area:**
- Legendary: Surf Manta, Rust Turtle, Ice Narwhal, Phoenix Fish, Abyss Kraken, Horizon Phoenix
- Epic: Tiki Lizard, Skeleton Fish, Beluga, Ember Ray, Giant Squid, Rainbow Dragon
- Rare: Anglerfish, Salamander
- Uncommon: Penguin, Magma Eel, Sea Serpent

**Five swaps, because the size would look silly otherwise:** Polar Bear with Glacier Worm, Giant Clam with Sea Angel, Spinner Dolphin with Flying Fish, Sky Whale with Sky Starfish, Prism Whale with Prism Minnow.

**Good to know:** the nine giants are not among the 158 rebuilt animals. They still have today's ball look and would need their new look first, before anybody sees them at 100 studs and more.

## 6. Does it run well?

Measured in Studio on this PC, the same animal small and at full size:

| Animal | Size | Triangles | Draw calls | One move |
|---|---|---|---|---|
| Captain Shark | 2.5 → 22 | 7,707 → 7,707 | 31 → 31 | 0.04 ms |
| Island Turtle | 3 → 74 | 15,552 → 15,550 | 1 → 1 | 0.04 ms |
| Leviathan | 4 → 515 | 15,552 → 15,552 | 1 → 1 | 0.07 ms |

- **Size itself costs almost nothing.** No extra triangles, no extra pieces. The limits stay: 6,000 triangles and about 30 pieces for a new model (some built ones have up to 42). Today's ball giants have 15,500, so the new look makes them cheaper.
- **The real problem is distance.** Roblox stops drawing models far away, and how big they are makes no difference:

| Graphics setting | Animals can be seen up to about |
|---|---|
| 1 (weak phone) | 450 studs, gone at 600 |
| 3 | 900, gone at 1,300 |
| 5 to 10 | 1,300, gone at 2,000 |
| 21 (highest) | more than 2,000 |

  So a giant must come up at most about 400 studs away, or a weak phone shows an empty sea. The big picture on top was taken at the highest setting with the Leviathan 620 studs away: that is too far for a weak phone.
- **Limits I would build in:** one show at a time, at most 3 giants swimming in view (weak phones 1), their moves updated less often when far away, no glass, few particles.
- **Not measured:** a real phone, memory, the graphics card, and a giant with the new look (many small pieces mean more draw calls than today's ball look).

## 7. What it does to the pace

I ran the game's own rules for 8 player types, 5 times each, before and after.

| Hours to area 30 | Before | After |
|---|---|---|
| New player | 18.1 | 18.0 |
| Average | 14.6 | 14.4 |
| Skilled | 9.7 | 9.6 |
| Egg farmer | 15.3 | 15.3 |
| Collects everything | 27.5 | 31.1 |

- The pace stays the same. Only the collector needs longer. I can't explain that fully: with 5 runs it may be chance. I would check it again with more runs before building.
- In 1,470 simulated hours: 90 Colossal, 20 Celestial, 3 Eternal, no Primordial. These runs used half of today's proposed chance for the Primordial.
- 45 million rolls with the real code gave the calculated odds.
- Assumptions: an average player makes 231 catches an hour; nobody buys anything with Robux.

## 8. Money changes, separate from the rest

**Nothing here happens without your extra yes.** Egg prices stay as they are.

| What | Today | Proposed |
|---|---|---|
| Worth of a catch, in typical throws | Mythic 120 | Mythic 120, then 300, 600, 1,200, 2,500 |
| Pay in a tank | Mythic 0.8 | Mythic 0.8, then 1.2, 1.8, 2.6, 4 |
| Best pet with all bonuses | Mythic +159% | Colossal +211%, Celestial +281%, Eternal +301% |
| New rarities in Treasure eggs | – | Colossal in region 6, Celestial in region 7, Eternal in region 5 |
| Hatching | no pause on the server | a short pause between hatches |

- **One lucky sale** can buy at most the next one or two areas early in the game, and none from area 20 on.
- **Old pets stay useful:** a normal team gives about the same as before (+357% → +356%), because almost nobody gets a new one.
- **The pause is needed first.** Today cheap eggs from old areas can be hatched thousands of times an hour, so one-in-a-million would not be rare. This is a weakness of the game now, also without this plan.
- **Animals people already own** change rarity with the list: a Leviathan caught earlier becomes a Primordial. Right now that only matters for you and your test players. A Leviathan *pet* from earlier stays a pet, but no new ones hatch.

## 9. If you say yes, in this order

1. Rarity list in one place, sizes in tanks, pets, catches and menus; true odds in the Journal. Automatic tests for the odds and for every size.
2. The hatch pause, then the money part, if you want it.
3. New look for the nine giants, a few at a time, shown to you first.
4. The shows for the four new rarities.
5. Test on a real phone. Then I ask before anything is uploaded or published.

Data and scripts: `D:\RobloxDev\Projects\SkipStonePrototype\docs\rarity\`. Related: [[Skip Stone Sea - New Animals Plan (2026-12-23)]], [[Skip Stone Sea - Optimization and 3D Animals Report (2026-12-23)]]. The Giant Sea Visitors are a different idea and not part of this: [[Skip Stone Sea - Giant Sea Visitor Design (2026-12-23)]].
