---
type: game-plan
version: "3.1 (final, for owner review)"
status: awaiting owner approval; design and business plan only, nothing built
date: 2026-12-16
audience: younger Roblox players (about 8–14), mobile first
foundation: "[[Skip Stone Sea - Game Plan (2026-12)]] (V3)"
previous_versions: ["[[Skip Stone Sea - Game Plan v1 (2026-12-16)]]", "[[Skip Stone Sea - Game Plan v2 (2026-12-16)]]"]
tags: [game-plan, business-plan, skip-stone, monetization, retention, daily-challenge, final]
---
# Skip Stone Sea — Final Game Design & Business Plan V3.1

> **In one line:** a chaotic, funny stone-skipping simulator. Every throw is a little show, every few throws something silly happens, your upgrades make your throws visibly stronger, the beach is full of friends and surprises, and a fair Daily Challenge brings everyone back tomorrow.

**How to read this document**
- **Labels:**
  - **Verified**: from official Roblox documentation, Roblox's public APIs or SEC filings, with dates.
  - **Reported**: from third-party sites; unconfirmed.
  - **Assumption**: my estimate.
  - **Decision**: a final design choice.
- **Sources:** all numbers about other games are public data. Nothing about any competitor's revenue or conversion is known, and none is invented here.
- **Foundation:** V3 is the base. Everything strong in it is kept, weak parts are fixed, and every contradiction is resolved in §14.

---

## 1. Game identity and design pillars

### 1.1 What the game is
- **Genre:** a progression simulator (upgrades, zones, collection, boosts) built around an action you actually perform: the throw.
- **Feel:** bright, chunky, cartoony and brainrot-flavoured. Original meme-style sea creatures, loud satisfying effects, and funny fails.
- **Audience:** younger Roblox players on phones. They can understand it in 5 seconds with no reading.
- **Business goal:** profitable through many small, honest purchases and a few strong permanent passes, without feeling like a shop with a game attached.

### 1.2 Pillars (every feature must serve at least one)
1. **Every throw is a little show:** the charge, release, skip melody, splashes, Shells popping, and maybe a creature bursting out.
2. **Always getting stronger:** Shells every throw, levels every few minutes, upgrades you can see and feel, new stones and new beaches.
3. **Something surprising every minute:** discoveries, beach events, seagull chaos and comedy fails.
4. **Better with friends:** see each other's throws, show off rare finds, share server rewards and party events.
5. **A reason to come back tomorrow:** the Daily Challenge and streak, the Tide Chest, shop rotations and weekly updates.

### 1.3 Fixed design decisions (from the owner, confirmed)
- About **+40% upgrade advantage** in the normal game (precise definition in §4.2).
- **VIP stays, with +10% Shells**, plus cosmetic and social perks.
- The normal game is **progression-heavy**.
- The **Daily Challenge** is the only equal-equipment activity: fair, fun and daily. It is not an esports mode.
- **No ranked systems or serious tournaments.** Competition stays light and social.

---

## 2. Market research and competitor analysis

### 2.1 Live data
**Verified:** Roblox public APIs, snapshot **2026-12-16 19:51 UTC** (a weekday afternoon in the US; one moment only, not an average).

| Game | Created | Playing at snapshot | Total visits | Server size | Last update |
|---|---|---|---|---|---|
| Steal a Brainrot | 2025-05-16 | 121,417 | 74.8 B | 8 | 2026-12-15 |
| Fish It! | 2024-10-21 | 84,434 | 4.87 B | 20 | 2026-12-15 |
| Pet Simulator 99 | 2022-02-05 | 67,075 | 2.81 B | 10 | 2026-12-15 |
| Throw Food For Animals | 2026-09-18 | 22,261 | 649 M | 5 | 2026-12-14 |
| Grow a Garden | 2025-03-25 | 14,673 | 36.1 B | 4 | 2026-12-15 |
| **+1 Stone Skipping** (direct competitor) | 2026-09-05 | **398** | 80.9 M | 10 | 2026-12-12 |

**What this tells us:**
- **+1 Stone Skipping has collapsed.**
  - Its peak was reported at about 138K concurrent players in October (Reported, Bloxg). It had 398 at this snapshot.
  - Demand for stone skipping was real: 81M visits in about 3 months. But its passive "+1 per second" loop didn't keep players.
  - Throw Food For Animals shows a similar fade: 119K playing on 2026-11-02 (vault snapshot, different time of day) versus 22K now.
  - **Lesson:** the incremental "___ For X" formula produces spikes, not lasting games. The long-running hits all have deeper loops and constant updates.
- **The long runners update constantly.** Every big game in the table was updated within the last 1–2 days and carries a seasonal tag in its title (🎄, 🎅). A weekly update rhythm is the norm, not an extra.

### 2.2 What successful games sell
**Verified:** Roblox public game-pass API. Fresh data is dated 2026-12-16; vault data is dated 2026-10-29.

| Game | Public game passes (Robux) | What it shows |
|---|---|---|
| Steal a Brainrot (12-16) | VIP 375 · 2× Money 299 · Admin Commands 7,999 | The biggest game sells **only 3 passes**. Most revenue must come from developer products, which aren't public. |
| Fish It! (12-16) | VIP 445 · Double XP 195 · Sell Anywhere 315 · Mini Hoverboat 225 · themed packs 399 ×3 · Hyper Pack 999 · luck passes 50/245/545 · many **limited boats and seasonal packs now off sale** | Themed cosmetic packs and **seasonal items that rotate off sale**. It sells luck, which counts as a paid random modifier and needs odds disclosure. |
| Pet Simulator 99 (12-16) | VIP 400 · Lucky 275 · Ultra Lucky 800 · Auto Farm 175 · Auto Tap 350 · +15 Pets 375 · +15 Eggs 625 · Magic Eggs 1,200 · Super Drops 2,400 · Double Stars 2,400 · Huge Hunter 3,250 | A deep ladder up to 3,250, capacity passes (pet slots) and automation passes. Much of it touches random rolls. |
| Throw Food For Animals (12-16) | ×2 Training Power 149 · ×2 Cash 99 · North Pole Pass (seasonal, off sale) | Cheap doublers and a seasonal pass. |
| +1 Stone Skipping (12-16) | Training Zones 99/249/599 · Pet slots 69/195/499 · multi-hatch 25/145/299 · Aura slots 99/179/299 · Auto Rebirth 149 · Auto Wins 25 | Pure incremental-formula passes. Nothing about **throwing** is for sale. |
| Escape Tsunami for Brainrots (10-29) | VIP 175 · **VIP+ 888** · Speed Boost 129 · Super Speed 329 · tools 160–699 | A **two-tier VIP anchor**; self-only tools. |
| Sol's RNG (10-29) | Starter Pack 49 · VIP 249 · VIP+ 350 · **Season Pass 499** (Season VIII) | A cheap starter, VIP/VIP+ and **recurring seasons** (eight before this one). |
| +1 Speed Keyboard Escape (10-29) | **64 passes**: trails and auras from 19 to 2,999 · ×2 Wins 95 · More Equipped 299 · Sound packs 85 | A **wide cosmetic ladder** where every budget finds something. Spend days count as a discovery signal. |
| Plants vs Brainrots (10-29) | VIP 249 · Extra Inventory 149 | A light pass list; revenue comes from developer products. |
| Ink Game (10-29) | VIP 649 · Custom Player Tag 199 · Emote Pages 199 · Private Server+ 499 | Status and personalisation. |

**Event pattern (Reported):**
- Grow a Garden runs an "Admin Abuse" session before its weekly Saturday update.
- Steal a Brainrot runs scheduled Admin Abuse events with boosted spawns.
- Sources are fan sites; schedules aren't confirmed, and **no source gives retention data** for these events.
- The pattern itself (a scheduled, server-wide live event) is consistent across reports.

**Platform economics (Verified, Roblox Q3 2026 SEC 8-K):**
- About **30M average monthly unique payers**, down 16% year on year.
- Bookings per payer rose about 5%.
- DAU is 138M, down 9%.
- In short: fewer people pay, but each payer spends more. Value-for-money purchases aimed at engaged players matter more than reaching everyone.

### 2.3 Lessons that transfer to Skip Stone Sea
| Lesson | Evidence | How we use it |
|---|---|---|
| Passive incremental loops spike and die | +1 Stone Skipping 138K → 398; Throw Food 119K → 22K | The **throw is active and fun**; progression rewards throws, it doesn't replace them |
| Constant updates and seasonal framing | every long runner updated in the last 1–2 days, with holiday tags | A **weekly update** rhythm, seasonal sets and holiday title tags |
| Few, strong permanent passes + many developer products | Steal a Brainrot (3 passes), Plants vs Brainrots (2) | 5–6 launch passes; repeat revenue from **products and cosmetics** |
| VIP + doubler is the universal core | VIP 175–445 and 2× 99–399 in nearly every game | VIP 249 and 2× Shells 299 |
| Two-tier VIP anchors | Escape Tsunami 175/888, Sol's 249/350 | **VIP+ later** (§10.5) |
| A wide cosmetic ladder catches every budget | Keyboard Escape 19–2,999 | Cosmetics from 25 to 499, with sets up to 799 |
| Seasonal items that rotate off sale | Fish It's off-sale boats and packs; Throw Food's North Pole Pass | Seasonal sets, labelled honestly |
| Season passes recur | Sol's RNG Season VIII | **Tide Pass** after launch, once retention is proven |
| Scheduled live events | Admin Abuse patterns (Reported) | A free weekly **Skip Storm** (§9) |
| Capacity and automation passes sell | PS99 +15 Pets / Auto Farm; Stone Skipping pet slots | Use carefully (§10): no artificial limits created just to sell them |
| Luck selling is common but risky | Fish It and PS99 luck passes need odds disclosure and region gating | **We don't sell luck.** That keeps discoveries free of paid-random rules (Verified policy) |

---

## 3. Core throwing mechanic

### 3.1 The throw (two inputs, about 2 seconds, one thumb)
1. **Hold to charge power.** The meter fills. The **sweet zone is about 80–92%**; going past it wobbles and drops.
2. **Release, then tap to lock the angle.** A needle swings and you tap in the **green band near 20°**. This is based on real physics: a 2004 *Nature* study by Clanet, Hersen and Bocquet found about 20° is the best entry angle.
3. The stone flies and skips. The flight is **simulated** (each bounce loses speed based on angle error, stone and water), so every bounce is real and visible.

### 3.2 Grades and their multipliers (Decision)
| Grade | Condition | Throw multiplier | Feel |
|---|---|---|---|
| **PERFECT** | both inputs in the inner green | ×2.0 | slow-mo frame, gold stamp, bonus glide bounce |
| **GREAT** | both in green | ×1.5 | big stamp, sparkle |
| **GOOD** | one in green | ×1.0 | normal |
| **WOBBLY** | neither in green | ×0.6 | the stone drifts sideways and wobbles comically |
| **PLONK!** | angle far too steep | sinks; minimum Shells and XP | big comic "plonk", a fish face, a joke line |

### 3.3 Conditions
- **Wind:** a flag shows it. A tailwind adds distance; a headwind narrows the power sweet zone.
- **Water:** each beach has a type: calm, choppy, icy, lava-glass or low gravity.

### 3.4 The kid-friendly safety net
- **Beginner's hands:** the first 5 throws get extra-wide green zones.
- **Grip** (an upgrade) permanently widens the zones.
- **Every throw pays something**, even a PLONK, and the retry is instant.

### 3.5 Server authority
- The client sends only **the times it pressed and released**. The server runs the meters on its own clock, simulates the throw and decides everything: distance, skips, grade, Shells and discoveries.
- The same deterministic simulation drives the normal game and the Daily Challenge, so challenge throws can be **replayed and checked** (§7.9).

---

## 4. Progression and upgrades

### 4.1 One soft currency: Shells
- Every throw earns Shells:
  ```
  Shells = (distance + 10 × skips) × grade multiplier × beach value × Shell multipliers (§10.7)
  ```
- **No other currency.** XP isn't spent, and Daily Challenge rewards use Shells, stickers and set pieces.

### 4.2 Upgrades (Decision: the precise definition of "+40%")
| Upgrade | What it does | Levels | Per level | At max |
|---|---|---|---|---|
| **Arm** | throws go farther | 40 | +1% distance | **+40% distance** |
| **Spin** | more skips per throw | 40 | +1% skips | **+40% skips** |
| **Grip** | wider timing zones (easier GREAT/PERFECT) | 20 | +2% zone width | +40% zone width |

**The rule:** with Arm and Spin maxed, a throw goes **40% farther with 40% more skips**, so its score and Shells are **+40% at the same grade**. That's the owner's intended advantage, in a form a 9-year-old understands ("Arm = farther, Spin = more skips").

**Grip doesn't count toward the 40%.** It doesn't change the output of a throw at a given grade; it makes better grades easier to hit. It's a skill assist, which matters for younger players.

**Stones add on top** (§5.1), up to +20% at endgame. So a fully geared player is about ×1.68 over a starter at the same grade (1.4 × 1.2). Skill grade (×0.6 to ×2.0) stays the biggest single factor.

### 4.3 Upgrade pacing (Decision)
- **Gated by beach:** each beach unlocks the next 8 levels of Arm and Spin and 4 of Grip. Upgrades last the whole game instead of maxing in an hour.
- **Cost per level:** `base × 1.35^(level within beach) × 3^(beach − 1)`. Each beach's Shell value is ×3 the previous one, so every beach starts cheap and climbs (a sawtooth).
- **Targets for time to afford the next upgrade** (free player, average GOOD/GREAT throws):

| Stage | Time per upgrade | Note |
|---|---|---|
| first 10 purchases | under 30 s each | fast "I'm getting stronger" early |
| late Sunny Cove | 1–2 min | |
| Windy Point | 2–4 min | |
| Ice Lake | 4–8 min | |
| Lava Bay | 8–12 min | |
| Moon Lagoon | 10–15 min | the endgame grind |

- **Milestones:** every 5 levels of an upgrade is a **TIER UP**. Your arm gets a visible glow (white → green → blue → purple → gold → rainbow), with a fanfare and a small Shell gift. That's 16 tier-ups across Arm and Spin, plus 4 for Grip: very visible progress.
- **Understandable:** the upgrade card shows "Arm 12 → 13: throws +1% farther (now +12%)" and a before/after distance bar.

### 4.4 Skipper Level (XP)
- **XP per throw** = base × grade. It's **only** boosted by Fast Learner (×2) and the Skip Storm event (×1.5); see §10.7.
- **Level-time targets** (free player): L2 at about 20 s, L5 about 5 min, L8 about 15 min, L16 about 1.5–2 h, L26 about 5 h, L38 about 12 h, L50 about 25 h, cap L100 (veterans).
- **Rewards:** Shells every level. **Every 5 levels unlocks something:**

| Level | Unlock |
|---|---|
| 5 | Beach Hut display + first title |
| 8 | **Windy Point** (beach 2) |
| 10 | Tide Chest upgrade (12 h cap) |
| 15 | free cosmetic: Sandy Trail |
| 16 | **Ice Lake** |
| 20 | emote "Skip Dance" |
| 25 | free splash: Snow Puff |
| 26 | **Lava Bay** |
| 30 | Golden Skipper stone |
| 35 | Hut decor set |
| 38 | **Moon Lagoon** |
| 40 | title "Sea Legend" |
| 50 | Legend Rank opens (post-launch prestige, §4.5) |

- **Later levels stay worthwhile:**
  - The 5-level milestones continue to 100 with free cosmetics (one per 5 levels).
  - Level badges on your name tag (★ colours).
  - Larger Tide Chest.

### 4.5 Post-launch progression (only when data says players run out of goals)
- **Legend Rank (prestige):** at Level 50 with max upgrades, reset Arm/Spin/Grip for a permanent **+5% Shells per rank** (max 10 ranks) and a rank badge. It reuses the existing upgrade content.
- **Shiny discoveries:** a 1% free sparkle variant of each creature. It adds collection depth with no new models.

---

## 5. Stones and discoveries

### 5.1 Stones (Decision: 10 at launch, 13 by month 2)
- **Stone Power** is a multiplier on distance and skips of +0% to +20%.
- **Traits** change how the throw plays.
- **Paid stones** are never stronger than the best **free** stone of their tier. You pay for **fun and show**, not domination.

| # | Stone | How to get it | Stone Power | Trait | Phase |
|---|---|---|---|---|---|
| 1 | Pebble | start | +0% | – | Launch |
| 2 | Flat Slate | 300 Shells (Sunny) | +4% | +1 skip | Launch |
| 3 | Bouncy Stone | Shells (Sunny) | +4% | very high, silly bounces | Launch |
| 4 | Heavy Rock | Shells (Windy) | +8% | ignores wind, huge splash | Launch |
| 5 | Skimmer Disc | Shells (Windy) | +8% | +2 skips, wind-sensitive | Launch |
| 6 | Lucky Clover | complete the Sunny album page | +6% | discovery chance +5 points (free only) | Launch |
| 7 | Ice Cube | Shells (Ice) | +12% | slides between skips (longer gaps) | Launch |
| 8 | Crystal Shard | Shells (Ice) | +12% | refracts: rainbow skip trail; +1 skip on PERFECT | Launch |
| 9 | **Rocket Stone** | **pass 199** | +12% | a mid-flight rocket boost with sound gags | Launch |
| 10 | **Rubber Duck** | **pass 149** | +8% | quacks every bounce, duck splash | Launch |
| 11 | Fire Stone | Shells (Lava) | +16% | burning trail, lava splash | Beach 4 update |
| 12 | Golden Skipper | Skipper Level 30 | +16% | golden skips, +10% Shells | Beach 4 update |
| 13 | Moon Rock | Shells (Moon) | +20% | low-gravity floaty bounces | Beach 5 update |

**Keeping paid stones appealing without making free ones pointless:**
- Paid stones have the **most fun traits**: a rocket boost, quacks, unique sound and visuals. Those make clips.
- They arrive **early**: a Rocket Stone at minute 2 feels amazing.
- Free stones **catch up and overtake** them later. The Golden Skipper (L30) and Moon Rock (+20%) are the strongest stones, and they're free.
- Event stones (seasonal) are **free** through events or the Tide Pass free track.

### 5.2 Discoveries (Decision: 27 at launch, 45 by month 2)
- **Launch:** 3 beaches × 8 creatures = 24, plus 1 Secret per beach = **27**.
- **Each new beach** adds 8 + 1 Secret, reaching **45** with 5 beaches.
- **Why not 40 at launch:** each creature needs a model, a reveal and tuning. 27 polished creatures beat 40 rushed ones, and new creatures are what fill weekly updates.
- **Style:** original chunky, voxel or low-poly brainrot-style sea creatures, e.g. *Shrimpo Bananini, Sharkuccino, Crabbo Sneakerossi, Puffer Bombastico*. **No existing meme characters** (IP risk; see vault [[Viral Game Anatomy - Hooks, Loops and Timing]]).

**Discovery chance per throw** (free random; nothing for sale changes it):

| Grade | Chance |
|---|---|
| PERFECT | 40% |
| GREAT | 25% |
| GOOD | 15% |
| WOBBLY | 8% |
| PLONK | 0% |

The Lucky Clover adds 5 percentage points, and beach events can add more (all free).

**Rarity roll** (within the current beach):

| Rarity | Chance | Median wait (about 8 throws/min, ~22% discovery rate) |
|---|---|---|
| Common | 55% | under 1 min |
| Uncommon | 27% | ~1.5 min |
| Rare | 12% | ~3 min |
| Epic | 4.5% | ~8.5 min |
| Legendary | 1.3% | ~30 min |
| Secret | 0.2% | ~3.2 h (p90 ~10.7 h) |

The odds sum to 100%, and median waits follow [[Rarity Ladders and Drop Pacing Math]] (median = 0.69 × N).

**Pity (free):** a guaranteed Rare by your 30th discovery on a beach, and an Epic by the 120th.

**Duplicates are useful:** a duplicate adds a **star** to that creature, up to ★5. Stars show in your hut and give bonus Shells. There's no new currency, but the collection stays deep.

**Making discoveries exciting:** the reveal scales with rarity, using the [[Reward Moments and Celebrations]] ladder:
- **Common:** 0.4 s pop.
- **Epic:** 2 s, with a banner and a camera punch.
- **Legendary:** 3.5 s, with a flash and a server announcement.
- **Secret:** 5 s, the world dims and the whole server sees it.

Repeat reveals auto-shorten, and the total reveal time stays under 10% of playtime.

**Showing off:**
1. Your **rarest creature rides on your shoulder** as a buddy.
2. Your **Beach Hut** displays your top 8, and others can walk up and 👍 it.
3. Legendary and Secret finds get **server announcements**.
4. A star count shows on your name tag.

**Not overwhelming:**
- The album shows **one beach page at a time** (8 + 1 Secret), with silhouettes for missing creatures.
- "1 left on this page!" messages.
- Completing a page gives a permanent **+5% Shells** and a title.

**Compliance (Verified policy):** random rewards earned without Robux don't need odds disclosure. We'll show odds anyway, as a friendly "Odds" button in the album. Discoveries stay outside paid-random rules because nothing paid affects them (§10.8).

---

## 6. Beaches and environments

### 6.1 Five beaches (Decision: 3 at launch, then +1 every ~3 weeks)
| Beach | Unlock (free pace) | Water / physics | Environmental event | Discoveries | Phase |
|---|---|---|---|---|---|
| **Sunny Cove** | start | calm | Golden Wave (×3 Shells for 3 throws) | beach critters | Launch |
| **Windy Point** | L8 + Shells (~15 min) | strong, changing wind | **Seagull Swoop**: a seagull steals your stone mid-flight and drops it far away | birds and kite-fish | Launch |
| **Ice Lake** | L16 + Shells (~1.5–2 h) | icy: the stone slides between skips | **Ice Crack**: a glowing crack line that gives ×2 skips if you hit it | penguins and frost-fish | Launch |
| **Lava Bay** | L26 + Shells (~5 h) | lava-glass, faster | **Eruption**: falling fire rocks give bonus Shells when your stone touches them | lava creatures | +3 weeks |
| **Moon Lagoon** | L38 + Shells (~12 h) | low gravity, long floaty skips | **Meteor Shower**: shooting stars that grant discoveries when hit | space creatures | +6 weeks |

- **Is five enough?** For launch plus two months, yes. Each beach is about 1.5–2× the time of the last, and Legend Rank extends the endgame. New beaches (Candy Coast, Pirate Bay, Toxic Swamp…) are the main **monthly** content beat after that.
- **What makes each beach different:** water physics, wind behaviour, its own event, its own creatures, a colour palette and music, plus a Shell value ×3 the previous beach.
- **Travel:** a portal arch on each beach. Unlocked beaches are always one tap away.

---

## 7. Daily Challenge

### 7.1 Concept (kept from V3, improved)
- Once a day, the **Lighthouse Pier** opens a new challenge. Everyone in the world gets **the same stone, the same upgrade levels, the same wind, water and modifiers, and the same number of official throws**.
- It takes about 4–6 minutes. Every day is weird and different, and it's the only place to earn the **Lighthouse Set** and **stickers**.
- **Daily reset: 06:00 UTC** (Decision). That's 1 am in New York, 10 pm the night before in Los Angeles, and 7 am in Central Europe. A US evening session is never cut in half.

### 7.2 Discovery and announcement
- Every beach has the **Lighthouse Pier**. When a new challenge is live, the lighthouse beam spins and the sign shows **today's name and icons**, your streak flame 🔥, and **friends' best scores today**.
- After your **first throw of the day** (never on spawn), one small card slides in: "🍮 Jelly Tuesday is live! Walk to the lighthouse." A sand arrow points the way.
- At the weekly **reset moment**, players online see a short **lighthouse flash and a horn** across the beach. "A new challenge is ready!" makes it feel like an event.

### 7.3 Entering, the card, and practice
1. Walk onto the pier, then a 1.5 s swoosh with the camera swinging out to sea. You're on the **Challenge Platform**. Friends can watch from the beach.
2. **The Challenge Card** (one screen, icons over text):
   - The name and theme art.
   - **"Everyone uses:"** the challenge stone, plus a fixed kit of **Arm 20 · Spin 20 · Grip 10** (+20% distance, +20% skips, +20% zone width). That's mid-game power, so new players feel strong and veterans gain nothing.
   - Today's wind, water and 1–2 **twists**.
   - **3 objectives.**
   - Official throws: ●●●●● (+1 bonus).
   - The Bronze, Silver and Gold targets.
3. **Practice buoy:** unlimited practice throws that aren't scored. The first throw of the day is *suggested* as practice ("Try a practice throw first!").
4. Your own stone and upgrades are put away and returned when you leave. **Cosmetics still show**: your splash effect, trail, hat and buddy.

### 7.4 Attempts (Decision: 5 official + 1 earned bonus throw)
| Option | For | Against | Verdict |
|---|---|---|---|
| 3 official | every throw tense | one PLONK ruins a kid's day | ✗ too harsh |
| **5 official** | tension with room for 1–2 fails | – | ✓ base |
| Unlimited, best counts | no frustration | grinders dominate; kids feel they must play for hours; no "event" feel | ✗ |
| **5 + 1 Bonus Throw for completing all 3 objectives** | objectives teach today's twist in practice and reward everyone equally | – | ✓ **chosen** |

- Objectives count in practice too, so every player can earn the bonus throw in a few minutes. It's **never sold**.
- Attempts are counted **on the server per account per challenge day**, so rejoining doesn't reset them.

### 7.5 Scoring (easy to understand)
```text
SCORE = distance (m)
      + skips × 10
      + grade bonus      (PERFECT +100 · GREAT +50 · GOOD +20 · WOBBLY 0 · PLONK = no score)
      + twist bonus      (e.g. +150 for bouncing off the whale)
      × day rule         (shown on the card; e.g. Skip Saturday: skips ×3 in the formula)
```
- **The score count-up:** each line appears with its own icon and sound (📏 distance → 🔁 skips → ⭐ grade → 🎯 twist), then the total slams in. Kids can see *why* they scored that.
- **Bronze, Silver and Gold targets** come from the simulation. The server simulates the day's setup with a GOOD throw (= **Bronze**), a GREAT throw (= **Silver**) and a PERFECT throw (= **Gold**). The targets are always fair for that day's weirdness, with no manual tuning.

### 7.6 Daily modifiers
All modifiers are **parameter changes on the same throw simulation** (gravity, drag, bounce kept, wind vector, zone width, sink rules) plus a few **simple props with collision volumes** in the simulation (hoops, whale, boats, islands). That keeps them technically cheap and deterministic.

**Challenge stones (14):**

| Stone | Effect |
|---|---|
| Bubble Stone | pops after 8 skips |
| Watermelon | splits into 2 at bounce 3; the best half counts |
| Rubber Duck | floaty, quacks |
| Ice Cube | shrinks each bounce, so the last skips are tiny and fast |
| Pizza Slice | floppy, curves left |
| Bouncy Ball | huge hops, short distance |
| Frisbee | glides far, few skips |
| Pancake | very flat: +skips, little power |
| Donut | rolls on landing for bonus distance |
| Boomerang | curves back; scored on total path |
| Snowball | holiday; grows as it skips |
| Pumpkin | holiday; heavy |
| Golden Egg | cracks if WOBBLY |
| Tiny Pebble | tiny zones, big multiplier |

**Weather (8):** sunny · windy gusts · **storm** (lightning strikes the water; touching a strike = +100) · **fog** (distance markers hidden) · **rainbow** (rainbow rings = +50 each) · snow (slower stone) · night (glowing water, bioluminescent bonus) · heatwave (mirage buoys).

**Water (8):** glass calm · choppy · **jelly** (super bouncy) · frozen patches · giant slow waves · low tide (sandbars to skip over) · whirlpool (curves the stone) · bubble water (random bubbles boost skips).

**Setup props (10):** floating hoops · target island · **jelly whale** (bounce off it) · moving boats (hitting one ends the throw) · coin trail · giant rubber duck (bounce for points) · lily pads · narrow canal · ramp rock (launch boost) · shark fin (avoid).

**Twist rules (8):** skips ×3 · distance ×2 · hoops only (score = hoops × 100) · "exactly 10 skips" bonus · mirror controls (angle band on the other side) · tiny zones but ×2 · double grade bonus · "no PLONK = +200 at the end".

**Combination rules:**
- Max **1 stone, 1 weather, 1 water, 1 setup and 0–1 twist**.
- A compatibility table bans bad pairs: fog + target island (unfair), whirlpool + boomerang (chaos), mirror controls on Monday (too confusing to start a week).
- A **simulation sanity check** runs before each day is published: GOOD must beat 0 and PERFECT must be clearly above GOOD.
- 14 × 8 × 8 × 10 × 9 gives tens of thousands of combinations. The **weekly themes** below keep each day recognisable.

**Weekly schedule:**

| Day | Theme | Rule |
|---|---|---|
| Monday | **Mystery Monday** | the stone is revealed only when you step onto the pier |
| Tuesday | **Jelly Tuesday** | always a special water (jelly, bubble, whirlpool…) |
| Wednesday | **Windy Wednesday** | strong wind + a wind-loving stone |
| Thursday | **Target Thursday** | a setup prop day (hoops, island, whale) |
| Friday | **Freaky Friday** | silly stones (watermelon, pizza, donut, duck) |
| Saturday | **Skip Saturday** | skips ×3 in the score |
| Sunday | **Super Sunday** | 2 twists, double Shell rewards, the week's sticker page completes |

Holidays override the theme, e.g. 🎃 Pumpkin Patch Day or ❄️ Snowball Showdown.

### 7.7 Leaderboards and friends (social, not serious)
- The board opens on **Friends** (default), then **Server**, then **Global**.
- **Friends:** avatars and today's best, plus a helpful nudge: "12 more points to pass Mia!"
- **Server:** a live billboard at the pier.
- **Global:** the top 100, plus **"You beat 82% of players today!"** A percentile is fun for kids; a raw rank of 154,233 isn't.
- **Personal bests:** today's best, your best for this theme (e.g. best Jelly Tuesday ever) and your all-time best.
- **Ghost buoys:** friends' best throws today float on the challenge water as named buoys.
- **Friend challenges:** tap a friend in the server, "Beat my 428!", and they see a card when they enter.
- **Weekly:** "You played 5 of 7 days!" rather than a weekly ranking. The weekly crown for top players is **cut** (too competitive; see §14).

**How it's built:**
- An `OrderedDataStore` per challenge day, written only when a player improves (max 6 writes per player per day).
- Percentiles come from a **score histogram**: per-day bucket counters, so no full sort is needed.
- Friends' scores are read only for friends who are in the server or recently played.

### 7.8 Rewards
| Trigger | Reward | Everyone equal? |
|---|---|---|
| First official throw | Shells + XP + **today's sticker** | ✓ |
| Each objective (×3) | Shells | ✓ |
| All 3 objectives | the **Bonus Throw** | ✓ |
| Bronze / Silver / Gold | growing Shells + XP; Gold adds a **gold sticker frame** | ✓ |
| Top 10% worldwide | "Daily Ace" title + a golden buoy flag for 24 h | ✓ (skill) |
| #1 worldwide | name on the lighthouse banner in all servers the next day (after the replay check) | ✓ (skill) |
| Play 5 of 7 days | **weekly chest**: Shells + a hut decoration | ✓ |
| Streak day 7 / 14 / 21 / 28 | Lighthouse Set pieces (§7.9) | ✓ |

- **Stickers:** one unique sticker per day, a free collectible in the **Sticker Book**. A completed **week page** (7 stickers) unlocks a small cosmetic: a trail colour, a hut sign or a title.
- **Shell multipliers** (VIP, 2× Shells, boosts) apply to the *Shell rewards* exactly as everywhere else (Decision; §10.7), because Shells are a normal-game resource. They **never** affect the score, ranks, stickers, set pieces or titles.

### 7.9 Streaks and the monthly set
- **Streak** = days in a row with **at least one official throw**. It rewards showing up, not winning.
- **7-day calendar** on the pier:
  - Days 1–6 give growing Shells and XP.
  - **Day 7 gives one piece of this month's set.**
- **The monthly earned-only set** (never sold, for real status). Month 1 is the **Lighthouse Set**:
  - Week 1: Keeper's Hat.
  - Week 2: Lighthouse Stone Skin.
  - Week 3: Beam Trail.
  - Week 4: Foghorn Splash.
  - All 4: the **Golden Lamp** hut trophy and a "Lighthouse Keeper" title.
- **Later months rotate the theme:** a Pirate Set, then a Coral Set, and so on. Old sets return later as a "Collector's Week" catch-up, so missing a month isn't a permanent loss.
- **Long-term milestones:**
  - 14 days: a title.
  - 30 days: a "Monthly Skipper" name-tag flair.
  - 60 days: a hut statue.
  - 100 days: a **rainbow aura**, the rarest earned effect.
- **Free streak freeze:**
  - 1 per week, banked up to 2, used automatically.
  - Missing more than that drops you to the **start of your current week**, not to zero.
  - **No paid restore** and no "your streak is in danger!" pop-ups. The streak simply shows on the pier.

### 7.10 Anti-cheat for the global boards
1. **Server-authoritative:** the server runs the meters and simulation, and the client sends only two timings.
2. **Attempt limits on the server**, per account per day key, saved immediately.
3. **Input logs** for every official throw in the global top 1,000; the top 100 are **re-simulated** to confirm the score.
4. **Plausibility checks:** timing accuracy patterns (a near-constant perfect release across many throws, or impossibly low variance) are held back from the global board until reviewed.
5. **Account rules for the top 100:** account age 7+ days, so fresh throwaway accounts can't take #1.
6. The **#1 banner** goes out only after the automated replay check passes.

Friends and server boards update instantly. Only the global board waits for checks.

### 7.11 Example day: Leo (11) on Jelly Tuesday
1. **16:40.** Leo joins Windy Point. His first throw is GREAT: 61 m, 9 skips and a Crabbo Sneakerossi pops out. The lighthouse beam is spinning, and the pier sign shows 🍮 **Jelly Tuesday**, his streak 🔥4, and "Mia: 431 · Sam: 288".
2. **16:41.** A small card: "Jelly Tuesday is live!" He walks onto the pier. Swoosh. The **card** says: everyone uses **Bubble Stone**, Arm 20 · Spin 20 · Grip 10; **Jelly water** (super bouncy); light tailwind; **twist: bounce off the jelly whale +150**. Objectives: ① get a GREAT, ② hit the whale, ③ reach 90 m. Targets: Bronze 210 · Silver 330 · Gold 470. Throws ●●●●● (+1).
3. **16:41.** **Practice:** the jelly water flings the bubble high into the air. He laughs, then gets a GREAT (objective ① ✓). On the third practice he clips the whale (objective ② ✓).
4. **16:42.** **Official throw 1:** GOOD, 72 m, 11 skips. The count-up: 📏 72 → 🔁 +110 → ⭐ +20 = **202**. "So close to Bronze!" He sees exactly what was missing.
5. **16:43.** **Official throw 2:** he overcharges and the angle is too steep: **PLONK!** The bubble pops on the first touch and a jellyfish blinks at him. "The jelly said no." There's no score, but his **Plonk counter** ticks (2 more for the "Plonk Rookie" title). It's funny, not painful.
6. **16:43.** **Official throw 3:** PERFECT. A slow-mo frame and a gold stamp. 96 m (objective ③ ✓ → **Bonus Throw unlocked!**), 15 skips, and the bubble bounces off the whale: 📏 96 → 🔁 +150 → ⭐ +100 → 🎯 +150 = **496 → GOLD!** Gold sticker frame, the Gold fanfare, and the server billboard puts him **#1 in this server**. He's passed Mia's ghost buoy and her name pings.
7. **16:44.** Throws 4, 5 and the bonus: 388, 412 and 455. His best stays **496**.
8. **16:45.** **Results:** "You beat **91%** of players today! 🏅 Daily Ace!" Friends tab: **Leo 496 · Mia 431 · Sam 288**. He taps **Challenge Mia: "Beat 496!"**
9. **Rewards:**
   - Shells: participation + 3 objectives + Gold. He has VIP, so +10% on Shells only.
   - XP and today's **Jelly sticker**, with a gold frame.
   - Daily Ace title for 24 h.
   - Streak **🔥5**. The calendar glows: "**2 days to the Keeper's Hat**".
10. **Tomorrow teaser:** a silhouette of a frisbee and wind lines: "**Windy Wednesday: Frisbee Stone** 🌬️." He wants the hat in 2 days and to see whether Mia beats his score.
11. **16:46.** A swoosh back to Windy Point with his own Rocket Stone and upgrades. About 6 minutes in total.

---

## 8. Retention and the first-session experience

### 8.1 What keeps younger players (vault research + market lessons)
- **The core verb in under 10 seconds.** Roblox now ranks on **first-play bounce** and 28-day retention (Verified, Roblox discovery update, June 2026).
- **A reward every few seconds, a surprise every minute, a visible next goal at all times.**
- **Failure is funny, never punishing.**
- **Other players act as the tutorial and the show.**
- **Reasons to return** on day 2, day 7 and day 30 are different hooks ([[Retention and Return Hooks]]: D1 = first session and an unfinished goal; D7 = progression and collection; D30 = updates, events and social).

### 8.2 First 30 seconds
| Time | Moment | Type |
|---|---|---|
| 0:00 | Spawn at the water's edge, stone in hand. **No intro, no menu, no text.** One pulsing **HOLD** hand. | – |
| 0:04 | **First throw.** Beginner's hands, so GREAT. Skip melody, a Shells fountain "+48 🐚". | first reward |
| 0:08 | **Guaranteed first discovery:** Shrimpo Bananini bursts out ("NEW!"), flops onto the sand beside you and waves. It becomes your shoulder buddy. | first discovery |
| 0:14 | Second throw. A nearby player does a huge throw: a horn and their buoy "Sam 88 m" appears on the water. | first social |
| 0:20 | **Level 2 fanfare.** "Arm upgrade unlocked!" The first Arm level is **free**, a one-tap lesson. | first upgrade |
| 0:28 | Third throw, visibly farther: "**NEW BEST!**" The Upgrades button glows because Arm 2 is affordable. | first "I'm stronger" |

### 8.3 First 2 minutes
- About 12–16 throws, 3–4 discoveries (Rare pity is close), and Levels 3–4.
- **4–6 upgrades** bought (each under 30 s).
- **First stone purchase** (Flat Slate, 300 Shells) at about 1:30: "+1 skip!"
- **The first beach event** (Golden Wave) is scheduled at about 1:45 for new players: "×3 Shells for 3 throws!"
- **Visible goals:** the next upgrade price, album "4/9 Sunny Cove", "Windy Point: Level 8".
- **Introduced naturally:** the Upgrades button (glow), Locker (new stone), Album (after discovery 2). The Shop appears at about minute 3.

### 8.4 First 5 minutes
- **Level 5:** Beach Hut display unlocks, and your creatures walk into your hut (an animation). First title: "Splash Rookie".
- **The Lighthouse beam turns on** for the first time: "Today's Challenge is open! 🔥 Start your streak." Doing it gives **streak day 1**, the most important D1 hook.
- **A Beach Party** (10-minute cycle) has likely run once. Everyone got a reward.
- **Visible goals:** Bouncy Stone price, Windy Point (Level 8, about 10 minutes away), album 6/9, the Daily Challenge.
- **Rewards so far:** about 8 levels' worth of fanfares, 5–7 discoveries, 8–10 upgrades and 1–2 stones.

### 8.5 First 10 minutes
- **Unlocked:** Bouncy Stone, Arm/Spin about level 6–7 (first **TIER UP** at 5, arm glows green), a Beach Hut with 6+ creatures, the Daily Challenge tried (Bronze is likely), the first Epic likely (median ~8.5 min).
- **Working toward:**
  - **Windy Point** at Level 8, about 5 minutes away, with a teaser portal showing seagulls.
  - Completing the Sunny Cove page (+5% Shells and the Lucky Clover).
  - Tomorrow's streak day 2.
- **Why continue:** a big unlock is minutes away, the next creature silhouette is visible, and friends or other players are doing funny things around you.
- **Shop exposure:** only the shop button, plus **one** calm offer card after the first Level-5 fanfare ("Starter Pack, 79 R$"). Never during a throw.

### 8.6 Returning players
| Return after | What greets them | Hooks |
|---|---|---|
| **1 day** | "Welcome back! 🌊 Your **Tide Chest** is full" (Shells piled up offline, 8 h cap) · the streak card "Day 2 🔥" · a new Daily Challenge · today's shop items · "Mia beat your score yesterday!" | streak, chest, a fresh challenge, friend rivalry |
| **1 week** | Day-7 **Keeper's Hat** waiting (if the streak held) · **"What's new"** card: this week's update (new stone, creature or cosmetics) · **Skip Storm Saturday** live event · probably near Ice Lake | set piece, update, live event |
| **1 month** | Lighthouse Set complete (if consistent) · the new monthly set starts · Lava Bay / Moon Lagoon updates · Tide Pass Season 1 (post-launch) · Legend Rank for maxed players | new content and a new season |
| **Lapsed (14+ days)** | A **welcome-back gift** scaled to their beach, a single "What's new" card, a streak gently restarted, **no guilt messages** | low friction |

### 8.7 Reward rhythm targets
| Frequency | What |
|---|---|
| every throw (~7 s) | Shells, XP, skip melody |
| ~every 3 throws | a discovery, NEW BEST or a mini event |
| every 1–3 min early | a level-up |
| every 5 levels | an unlock |
| every 5 upgrade levels | a TIER UP |
| every 10 min | Beach Party |
| ~every 15 min early / 1–5 h later | a new beach |
| daily | Daily Challenge, sticker, streak, Tide Chest, shop rotation |
| weekly | an update + Skip Storm Saturday + a set piece |

**Keeping the screen calm:**
- Only one big celebration at a time, with a queue.
- Small rewards use corner pops.
- Full-screen moments are reserved for Legendary+ discoveries, beach unlocks and Gold challenge results.
- A comfort toggle reduces flashes and shake ([[Reward Moments and Celebrations]]).

---

## 9. Social features and live events

Each feature below is rated on fun, retention and implementation difficulty (1 = easy, 5 = hard).

| Feature | How it works | Why it's fun | Retention effect | Difficulty | Phase |
|---|---|---|---|---|---|
| **Shared beach** | 8–10 players throw side by side; everyone sees every stone, splash and discovery | big throws are a show | others act as the tutorial; makes the server feel alive | 2 (built into the core) | P1–2 |
| **Record buoys and spotlight** | server and personal best buoys on the water; beating the server record plays a horn and shows the name on a buoy | "I'm the best on this beach" | stay to defend your record | 1 | P2 |
| **Friend boost** | +10% Shells per friend in the server (max +30%) | playing together pays | co-play days are a Roblox ranking signal (Verified) | 1 | P2 |
| **Double Splash** | two players throwing within 1 s of each other both get a combo bonus and a double-splash effect | spontaneous teamwork | a reason to throw together | 1 | P2 |
| **Beach Hut visits and 👍** | walk into others' huts and 👍 them; likes give the owner a few Shells (capped per day); "Hut of the Server" sign | showing off; seeing rare creatures | a reason to collect and decorate | 2 | P2 |
| **Shoulder buddy** | your rarest creature rides on you | instant show-off | collection motivation | 2 | P2 |
| **Server Goal bar** | a shared counter: "Beach skips: 1,640/2,000". At 100% → **Treasure Rain** (Shells raining for everyone, 30 s) | everyone contributes | stay to see it fill; group feeling | 2 | P3 |
| **Beach Party** (every 10 min) | 60-second mini-event rotating between Most Skips, Hoop Frenzy and Seagull Bonk; **everyone gets a reward**; the top 3 wear a crown for 10 min | short, chaotic, inclusive | a "one more party" loop; a reason to stay 10 min | 3 | P3 |
| **Skip Storm Saturday** (weekly live event) | at a fixed weekly time (announced in-game): 30 minutes of chaos (all beach events more often, ×1.5 XP, event-only **Storm variants** of creatures as free shiny overlays, a lightning Golden Wave) | a scheduled party | concurrency spikes; YouTube and Discord moments; "be online Saturday" | 3 | P3 |
| **Treasure Buoy** | a random gold buoy; whoever hits it triggers Shells **for the whole server** | the hitter is a hero | social glue | 1 | P3 |
| **Rare find announcements** | Legendary and Secret banners for the server; Secret finds get a short world dim and a light beam over the finder | hype | aspiration | 1 | P2 |
| **Emote wheel** | 6 free emotes + earned/paid ones | expression | low | 1 | P2 |
| **Quick throw-off** | tap a nearby player → best of 3 with the same wind, using their own gear (fun only) | friendly bragging | small | 3 | P4 |
| **Gifting** | buy a cosmetic or pass for a friend in the server (§10) | generosity | social and revenue | 3 | P4 |

**Avoided (complexity without enough fun, or risk for kids):**
- **Trading:** scams, duplication exploits and moderation load.
- **Clans:** heavy systems needing critical mass.
- **Ranked duels:** too competitive.
- **Anything that harms another player's progress.**
- **Chat-dependent features:** chat is age-gated (Verified).

---

## 10. Complete monetization strategy

### 10.1 Principles
1. **Many budgets:** 25–79 impulse, 99–299 core, 349–799 premium and sets, 999 the biggest Shell bundle. Nothing above 999 at launch (a young audience; see §16).
2. **Permanent value** (passes) for first-time buyers, plus **repeatable value** (boosts, bundles, cosmetics, server products) for returning payers.
3. **Most revenue should come from products people want to see or feel:** effects others see, faster progress, social moments.
4. **Child-safe and transparent** (§10.8). This is non-negotiable.

### 10.2 Game passes: evaluation
Appeal is rated 1–5.

| Pass | Price | Appeal | Value clear? | Would sell? | Overlap | Worth building? | Phase |
|---|---|---|---|---|---|---|---|
| **VIP** (+10% Shells, gold tag, VIP lounge, daily VIP gift, VIP stone skin, gold hut) | 249 | 5 | yes | **yes**; universal | none | yes | **Launch** |
| **2× Shells** | 299 | 5 | yes | **yes**; the top seller in the genre | stacks with VIP (defined) | yes | **Launch** |
| **Fast Learner** (2× XP) | 149 | 3 | yes | yes; cheap | speeds beach unlocks | yes | **Launch** |
| **Rocket Stone** | 199 | 4 | yes (seen in clips) | yes | other stone passes | yes | **Launch** |
| **Rubber Duck Stone** | 149 | 4 | yes | yes; funny | – | yes | **Launch** |
| **Bigger Beach Hut** (top 20 display + hut colour picker + 2 extra decor slots) | 149 | 2 | yes | only for collectors | cosmetics | later | **P4** |
| **VIP+** (all of VIP + a rainbow name tag, VIP+ lounge throne, a monthly VIP+ trail, +1 daily VIP gift; **no extra Shell %**) | 599 | 3 | yes | yes for big spenders (anchor; see Escape Tsunami and Sol's) | VIP | yes, once VIP sells | **P4** |
| **Custom Name Tag** (text filtered by TextService) | 199 | 3 | yes | yes (Ink Game sells this at 199) | titles | yes | **P4** |
| **Auto Skipper** (auto throws at GOOD while idle; normal game only; disabled in Challenge and Beach Party) | 249 | 4 | yes | **yes**; automation sells well (PS99 Auto Farm 175 / Auto Tap 350) | undermines the core verb | **test** with an A/B experiment; ship only if D7 doesn't drop | **P4 test** |
| Extra stone loadout slots | 99 | 1 | weak | no; nobody needs it | Locker | no | **Avoid** |
| Extra inventory capacity | – | – | – | – | – | **no**: we have no inventory limit, and inventing one to sell it is a dark pattern | **Avoid** |
| Extra permanent +% Shells passes | – | – | – | – | stacks into absurd multipliers | no | **Avoid** |
| Premium throw animations / effects as passes | – | – | – | – | – | sell as **cosmetics** (developer products), not passes (§11) | – |
| Admin-commands style pass | – | – | – | – | – | no: affects other players | **Avoid** |
| Paid beach access | – | – | – | – | – | no: splits friends | **Avoid** |

**Launch pass count: 5.** Fewer, stronger passes, matching Steal a Brainrot and Plants vs Brainrots. Themed cosmetic packs are added as passes for **store-page visibility** (§10.3).

### 10.3 Developer products: repeatable purchases
| Product | Price | Exact benefit | Why repeat? | Phase |
|---|---|---|---|---|
| **Starter Pack** (once per player; shown 3 days from first view, never resets) | 79 | Shells (= 2 Sunny upgrades' worth), Sunny stone skin, 30 min 2× Shells | the first purchase | **Launch** |
| **Shell Bundles** ×5 | 25 / 79 / 199 / 499 / 999 | 400 / 1,400 / 4,000 / 11,000 / 24,000 Shells **× your beach value** (value per Robux rises with each rung, from +0% to +50% bonus; shown in Shells) | progress at every stage | **Launch** |
| **2× Shell Boost** | 39 (30 min) / 99 (2 h) / 249 (6 h) | double Shells; **counts down only while you play** | the session-start impulse | **Launch** |
| **Golden Tide** (server-wide) | 149 | **everyone in the server** gets +50% Shells for 15 min; the buyer gets a golden splash, a "Tide Bringer" title for the session and a thank-you banner; more purchases **extend the time**, not the size | hero moment; social; repeatable | **Launch** |
| **Splash Party** (server celebration) | 99 | the buyer's next 10 throws trigger fireworks; everyone nearby gets a small Shell gift per throw | show-off + generosity | **P4** |
| **Cosmetics** (durable, direct sale) | 25–249 | §11 | daily rotation | **Launch** (40 items) |
| **Themed sets** | 349–499 (799 for the season's big set) | 4–6 matching pieces, ~25% cheaper than separately | a complete look | **Launch** (3 sets) |
| **Weekly Featured Bundle** | 299 | 2 cosmetics + a 2 h boost + Shells | a weekly reason to check the shop | **P4** |
| **Holiday event bundles** | 199–499 | event cosmetics + Shells | seasonal excitement | **P4** (first holiday after launch) |
| **Tide Pass** (season pass, per season) | 399 | a premium track of ~30 tiers: exclusive cosmetics, a capstone stone skin and Shells; buying mid-season grants past tiers retroactively | the best recurring product in the genre (Sol's RNG on Season VIII) | **P4** (after ~1 month of retention data) |
| **Tide Pass tier skip** | 49 per tier / 399 for 10 | advance tiers | completionists | **P4** |
| **Gift a cosmetic / pass** | item price | a friend in your server receives it (with a gift animation) | friends and siblings; birthdays | **P4** |
| ~~Tide Chest instant refill~~ | – | – | – | **Avoid:** pay-to-skip-a-timer pressure for kids |
| ~~Extra challenge attempts~~ | – | – | – | **Never** |
| ~~Streak restore~~ | – | – | – | **Never** |
| ~~Luck or discovery boosts~~ | – | – | – | **Never:** that turns discoveries into paid random items |

### 10.4 Other channels
| Channel | Facts (Verified, Creator Hub 2026-12-16) | Decision |
|---|---|---|
| **Private servers** | creators can charge a monthly Robux fee; Roblox Plus subscribers get paid private servers free, and creators "still earn up to 100 Robux per subscriber each month". The creator share % isn't stated on the page; players under 13 may not be able to join depending on settings | **Launch at 99 R$/month** ("Private Beach") |
| **Rewarded video ads** | publisher must be 13+, ID-verified with 2FA; the game must be public, with at least **2,000 unique visitors per month** and a completed maturity questionnaire; rewards must be developer products, not Robux or randomized items; viewer age rules aren't stated, so availability must be checked per player before showing the button | **Build in P3; it activates automatically once eligible.** Rewards: 15 min 2× Shells, or a double Daily Challenge Shell reward. Max 3 a day, always opt-in. |
| **Experience subscriptions** | Robux pricing open to all creators (min 49 R$); local-currency tiers $2.99–$14.99 need ID or phone verification and aren't available in some countries; payout 70% every month (Robux) or 70% then 100% (local currency) | **Skip at launch.** Evaluate a "Skipper Club" at $2.99 in P4 only if D30 is strong; it only beats a pass if more than ~50% renew in month one ([[Subscriptions and Recurring Revenue]]) |
| **Roblox Plus sign-up bonus** | 250 R$ per month for 3 months per subscriber who signs up through the game's prompt (Verified, April 2026) | **Skip.** Don't push a real-money subscription prompt at a young audience. |
| **Creator Rewards** | 5 R$ per day per qualifying Active Spender who plays 10+ min, plus audience-expansion rewards (Verified, July 2025) | passive; no design work, just retention |

### 10.5 Fifteen-plus additional ideas, ranked
Scores are 1–5. For retention risk, 5 means no risk. Total = revenue + likelihood + (6 − difficulty) + repeat + retention-safety.

| # | Idea | Revenue | Likely to buy | Difficulty | Repeat | Retention-safe | Total | Recommendation |
|---|---|---|---|---|---|---|---|---|
| 1 | **Golden Tide** server boost (149) | 4 | 4 | 2 | 5 | 5 | **22** | **Launch** |
| 2 | **Tide Pass** season (399) + tier skips | 5 | 4 | 4 | 5 | 4 | **20** | P4 |
| 3 | **Themed cosmetic sets** (349–799) | 4 | 4 | 3 | 4 | 5 | **20** | **Launch** (3) |
| 4 | **Weekly Featured Bundle** (299) | 3 | 3 | 2 | 5 | 5 | **19** | P4 |
| 5 | **Splash Party** celebration (99) | 3 | 4 | 2 | 4 | 5 | **19** | P4 |
| 6 | **Holiday event bundles** | 4 | 4 | 3 | 4 | 5 | **19** | P4 |
| 7 | **Buddy skins** (golden or costume variants of creatures *you already found*, direct sale 149–249; never adds album entries) | 4 | 4 | 3 | 3 | 5 | **18** | P4 |
| 8 | **Private Beach** server (99/month) | 2 | 3 | 1 | 5 | 5 | **18** | **Launch** |
| 9 | **VIP+** (599, no extra %) | 3 | 3 | 2 | 1 | 5 | **15** | P4 |
| 10 | **Custom Name Tag** (199) | 2 | 3 | 2 | 1 | 5 | **14** | P4 |
| 11 | **Sound packs** (99): bounce sounds become boings, kazoo or squeaky toy | 2 | 3 | 2 | 2 | 5 | **15** | P4 |
| 12 | **Gifting** | 3 | 3 | 3 | 4 | 5 | **17** | P4 |
| 13 | **Hut decor packs** (149) | 2 | 2 | 2 | 3 | 5 | **14** | P4 |
| 14 | **Auto Skipper** (249) | 4 | 4 | 2 | 1 | **2** | 15 | P4 **A/B test only** |
| 15 | **Victory emote packs** (149) | 2 | 3 | 2 | 3 | 5 | **15** | Launch (singles), P4 (packs) |
| 16 | **Skipper Club subscription** ($2.99) | 3 | 2 | 4 | 5 | 4 | **16** | P4 evaluate |
| 17 | **Rewarded ads** (free) | 2 | 5 | 2 | 5 | 4 | **18** | P3 build, active when eligible |
| 18 | Paid luck / discovery boosts | 4 | 4 | 3 | 5 | 1 | – | **Avoid** (paid-random policy and child trust) |
| 19 | Paid Daily Challenge advantages | – | – | – | – | 1 | – | **Never** |
| 20 | Countdown flash sales / "only X left" | – | – | – | – | 1 | – | **Never** (Roblox guidance on fake scarcity) |

### 10.6 Final monetization table
| Product | Type | Price (R$) | Exact benefits | Why players buy | Permanent / temporary | Repeat revenue | Dev difficulty | Phase |
|---|---|---|---|---|---|---|---|---|
| VIP | Game pass | 249 | +10% Shells; gold name tag + "VIP" title; VIP lounge on each beach; daily VIP gift (Shells scaled to beach); VIP stone skin; gold hut | status + bonus | permanent | no | 2 | **Launch** |
| 2× Shells | Game pass | 299 | Shells ×2 (stacking per §10.7) | progress twice as fast | permanent | no | 1 | **Launch** |
| Fast Learner | Game pass | 149 | XP ×2 | faster levels and beach unlocks | permanent | no | 1 | **Launch** |
| Rocket Stone | Game pass | 199 | stone (+12%, rocket boost trait, effects) | fun + show-off | permanent | no | 3 | **Launch** |
| Rubber Duck Stone | Game pass | 149 | stone (+8%, quack trait, duck splash) | funny | permanent | no | 2 | **Launch** |
| Starter Pack | Dev product (×1) | 79 | Shells + Sunny skin + 30 min 2× | cheap value | mixed | no | 1 | **Launch** |
| Shell Bundles (5) | Dev product | 25 / 79 / 199 / 499 / 999 | 400 / 1,400 / 4,000 / 11,000 / 24,000 × beach value | skip ahead | consumable | **yes** | 1 | **Launch** |
| 2× Shell Boost (3) | Dev product | 39 / 99 / 249 | 2× Shells for 30 min / 2 h / 6 h of playtime | session impulse | temporary | **yes** | 1 | **Launch** |
| Golden Tide | Dev product | 149 | server +50% Shells, 15 min; buyer recognition | hero moment | temporary | **yes** | 2 | **Launch** |
| Cosmetics (40) | Dev product (durable) | 25–249 | §11 | look cool | permanent | **yes** (rotation) | 3 (art) | **Launch** |
| Themed sets (3) | Dev product (durable) | 349–499 | 4–6 items, ~25% off the parts | complete look | permanent | yes | 2 | **Launch** |
| Private Beach | Private server | 99 / month | private server | friends only | monthly | **yes** | 1 | **Launch** |
| Rewarded ad | AdService (free) | 0 | 15 min 2× Shells or a double challenge Shell reward | free bonus | temporary | yes (ad revenue) | 2 | **P3, active when eligible** |
| Tide Pass | Dev product per season | 399 | premium season track (~30 tiers) | a month of goals | per season | **yes** | 4 | P4 |
| Tier skips | Dev product | 49 / 399 (10) | advance tiers | completion | consumable | yes | 2 | P4 |
| Weekly Featured Bundle | Dev product | 299 | 2 cosmetics + 2 h boost + Shells | weekly check-in | mixed | yes | 1 | P4 |
| Holiday bundles | Dev product | 199–499 | event cosmetics + Shells | holiday hype | permanent items | yes | 3 | P4 |
| Splash Party | Dev product | 99 | server celebration + gifts to nearby players | show-off | temporary | yes | 2 | P4 |
| Buddy skins | Dev product (durable) | 149–249 | costume or golden variant of a found creature | pet love | permanent | yes | 3 | P4 |
| Gifting | Dev product | item price | gift to a friend in the server | social | – | yes | 3 | P4 |
| VIP+ | Game pass | 599 | VIP perks + rainbow tag, throne, monthly VIP+ trail, 2nd daily gift; no extra % | top status | permanent | no | 2 | P4 |
| Custom Name Tag | Game pass | 199 | own name-tag text (filtered) | identity | permanent | no | 2 | P4 |
| Sound packs | Dev product (durable) | 99 | alternate bounce sounds | funny | permanent | yes | 2 | P4 |
| Bigger Beach Hut | Game pass | 149 | 20 display spots + colour picker | collectors | permanent | no | 2 | P4 |
| Auto Skipper | Game pass | 249 | idle auto throws (GOOD), normal game only | grinding | permanent | no | 2 | **P4 A/B test only** |
| Skipper Club | Subscription | $2.99/month | daily Shells + monthly skin + club tag | ongoing perks | monthly | yes | 4 | P4 evaluate |

**Avoid list:**
- Luck or discovery boosts.
- Paid random crates or spins.
- Extra challenge attempts.
- Streak restore.
- Tide Chest refill.
- Inventory or loadout slots.
- Extra permanent +% passes.
- Paid beaches.
- Admin-command passes.
- Flash sales and fake scarcity.
- Purchase pop-ups during play or after a fail.
- Roblox Plus sign-up prompts.

### 10.7 Stacking rules (Decision)
```text
Shells per throw = BaseThrowShells × BeachValue × PermanentBonus × PassMultiplier × TemporaryMultiplier

BaseThrowShells     = (distance + 10 × skips) × grade multiplier × 0.5   (performance already includes upgrades and stone)
BeachValue          = 1 · 3 · 9 · 27 · 81 (Sunny → Moon)
PermanentBonus      = 1 + VIP 0.10 + album pages 0.05 each (max 0.25) + Legend Rank 0.05 each (max 0.50, post-launch)
                      + friend boost 0.10 per friend (max 0.30)                                     [additive, max 2.15]
PassMultiplier      = 2 with the 2× Shells pass, else 1                                              [multiplicative]
TemporaryMultiplier = 1 + personal boost 1.0 + Golden Tide 0.5 + beach event bonus (Golden Wave 2.0 / Skip Storm 0.5)
                      [additive within the group, CAPPED at 3.0]
Overall safety cap:  total multiplier ≤ ×10 (excluding BeachValue)
```

**Worked examples:**

| Player | Permanent | Pass | Temporary | Total multiplier |
|---|---|---|---|---|
| Free, alone | 1.00 | 1 | 1 | **×1.0** |
| Free, 2 friends, 2 album pages | 1.30 | 1 | 1 | **×1.3** |
| VIP only | 1.10 | 1 | 1 | **×1.1** |
| VIP + 2× Shells | 1.10 | 2 | 1 | **×2.2** |
| VIP + 2× Shells + 2× boost | 1.10 | 2 | 2.0 | **×4.4** |
| VIP + 2× + boost + Golden Tide in the server | 1.10 | 2 | 2.5 | **×5.5** |
| VIP + 2× + boost + Golden Tide + Golden Wave | 1.10 | 2 | 3.0 (capped from 4.5) | **×6.6** |
| Absolute max (VIP, 5 pages, 10 Legend ranks, 3 friends, 2×, capped temporary) | 2.15 | 2 | 3.0 | 12.9 → **capped ×10** |

**Why the economy stays meaningful:**
1. **Beach unlocks need a Skipper Level as well as Shells.** XP is only boosted by Fast Learner (×2) and Skip Storm (×1.5, capped at ×3 in total), so even the biggest spender can't skip through all the content in an hour. That gate is the main protection.
2. **Upgrade levels are capped by beach** (§4.3). Shells can't buy power beyond your beach.
3. **Shell bundles scale with your beach**, so they're always "about 2–20 upgrades' worth", never "everything".
4. **Temporary boosts are capped** at ×3 together.
5. **Tuning baseline:** costs are tuned for a **free player at ×1.0–1.3**. A typical payer (×2.2) goes about twice as fast on Shells and is still level-gated.

**Other multipliers:**
- **XP:** base × grade × Fast Learner (×2) × Skip Storm (×1.5), with a total XP cap of ×3. VIP, Shell passes and boosts **don't** affect XP.
- **Stones:** Stone Power (+0% to +20%) affects **performance** (distance and skips), not Shell multipliers. Its effect on Shells comes only through a longer throw. Golden Skipper's "+10% Shells" counts as a *permanent bonus* (additive group).
- **Daily Challenge:** **score uses the fixed kit only**; every multiplier above is ignored for scoring. **Shell rewards** from the challenge use the player's normal Shell multiplier. Stickers, set pieces, titles and the bonus throw are identical for everyone.

### 10.8 Child-safety and policy rules (Verified basis + Decision)
1. **No paid random items anywhere.** Nothing bought with Robux or Shells has a random outcome, and nothing paid changes discovery odds. Discoveries therefore stay "randomness earned without Robux", which doesn't need disclosure (Verified, paid-random-items page). We show odds anyway.
2. **Prices from `GetProductInfoAsync`.** Never hard-coded, because of regional pricing and Plus discounts.
3. **Honest time limits:** server-stored end times, never re-armed. "Seasonal" vs "exclusive" is labelled truthfully, with no fake reference prices ([[Limited-Time Offers - Design and Ethics]]).
4. **No purchase prompts** on join, during a throw, after a PLONK or on a streak screen. At most **one** calm offer card per session.
5. **Plain-language item cards:** what you get, how long it lasts, permanent or not.
6. A cancelled or failed purchase (including parental spending limits) closes silently with no guilt text.
7. **Receipts:** one `ProcessReceipt`, grant and purchase ID saved together, `PurchaseGranted` only after saving ([[Skill - Roblox Monetization Compliance]]).
8. **Nothing purchasable** affects Daily Challenge scores, ranks or earned-only rewards.

### 10.9 Realistic spending expectations
- Most players never spend. Platform-wide, 30M people pay on Roblox each month (Verified, Q3 2026), spread across every game and the avatar shop.
- Within one game, our **assumption** is that **1–5% of monthly players buy something** (§12).
- **Expected revenue mix after 2–3 months** (Assumption, to be checked against data):
  - Passes (VIP, 2× and the stones): 35–45%.
  - Shell bundles and boosts: 20–30%.
  - Cosmetics and sets: 15–25%.
  - Tide Pass (once added): 10–15%.
  - Golden Tide, private servers and ads: 5–10%.

---

## 11. Cosmetic catalog

### 11.1 Slots (one **Locker** menu with tabs)
| Slot | Seen by others? | Price range | Notes |
|---|---|---|---|
| **Splash effect** (on every skip and the final splash) | **very** | 99–249 | the best seller: big, loud, everyone sees it |
| **Skip trail** (line on the water) | **very** | 79–199 | |
| **Stone skin** | yes | 49–149 | applies to any stone's look |
| **Throw effect** (charge aura + release burst) | yes | 99–199 | |
| **Victory emote** (after PERFECT / NEW BEST) | yes | 99–149 | |
| **Hat / accessory** (in-game only) | yes | 99–199 | captain hat, goggles, floatie, crown |
| **Title** | yes (name tag) | 25–49 | many free from achievements |
| **Buddy skin** (shoulder creature) | yes | 149–249 | P4 |
| **Hut decoration** | yes (visitors) | 49–149 | |
| **Sound pack** | yes (nearby) | 99 | P4 |
| **Discovery display effect** (how *your* discoveries pop out) | yes | 99–199 | e.g. confetti cannon, disco ball |

### 11.2 Themed collections
| Collection | Pieces | Availability | Set price |
|---|---|---|---|
| **Volcano** | lava splash, magma trail, ember skin, fire aura throw, volcano hat | permanent shop | 499 |
| **Galaxy** | star-burst splash, nebula trail, planet skin, cosmic release, astronaut helmet | permanent shop | 499 |
| **Slime** | slime splat splash, goo trail, jelly skin, slime emote | rotating | 349 |
| **Brainrot Meme** | "NOOO" splash, meme-face skin, airhorn release, sigma emote (all original, no real memes or IP) | rotating | 399 |
| **Ocean** | wave splash, bubble trail, pearl skin, diving goggles | permanent | 349 |
| **Candy** | sprinkle splash, rainbow-sugar trail, lollipop skin | rotating | 349 |
| **Halloween** | pumpkin splash, ghost trail, candy-corn skin, witch hat | **seasonal** (October; "may return next year") | 499 |
| **Winter** | snowflake splash, aurora trail, snowball skin, scarf | **seasonal** (December) | 499 |
| **Lighthouse** | Keeper's Hat, Lighthouse skin, Beam trail, Foghorn splash | **earned only** (Daily Challenge streak) | – |
| **Pirate** | – | **earned only** (month 2 streak set) | – |
| **Royal VIP** | VIP stone skin, gold hut, gold tag | **VIP-exclusive** | via VIP |
| **Season sets** | capstone stone skin + trail | **Tide Pass** (premium + one free piece) | via pass |

### 11.3 Availability rules (Decision)
- **Permanent shop:** about 15 core items + Volcano, Galaxy and Ocean, always available so new players find good-looking items.
- **Daily rotation:** 4 items from the rotating pool. Labelled "in the shop today, returns later".
- **Weekly featured:** one set or bundle.
- **Seasonal:** only during the event. Labelled "seasonal" (may return next year) unless it's truly a one-off ("exclusive"), and that promise is kept.
- **Earned (free):** streak sets, Skipper Level milestones (one cosmetic every 5 levels), album completion, sticker pages, achievements (Plonk Master, 1,000 skips) and Beach Party crowns. **About 30% of all cosmetics are free**, including some of the best-looking (the rainbow aura at 100 streak days, the Lighthouse Set).
- **VIP-exclusive:** the Royal VIP items only.
- **Bundles:** every themed set is also sold piece by piece; the set is cheaper.

### 11.4 Content needs
- **Launch:** 40 paid items, 12 free earned items and 3 sets.
- **After launch:** 3–5 new items per week, plus one seasonal set per holiday.
- Built with the AI asset pipeline (`generate_mesh`, textures, materials) plus effects work in Studio.
- **Effects are the real cost:** particles, beams and sound. Budget about half a day per strong splash or trail.

---

## 12. Financial projections

### 12.1 Platform economics (Verified, Creator Hub and filings, 2026-12-16)
- **DevEx:** **$0.0038 per Earned Robux** (standard rate). Minimum **30,000 Earned Robux** to cash out. Must be **13+**, with a verified email, a DevEx portal account and tax forms (W-9/W-8). One request per month.
- **US 18+ rate ($0.0054):** requires R15-only avatars and US 18+ verified players. It **doesn't apply** to our young audience; ignore it.
- **Creator share of pass and product sales:** **70%** of the price (vault, Roblox docs as of October 2026; not restated on the current pass page). Regional pricing can lower what some players pay (30–100% of the default).
- **Planning factor:** creator earnings ≈ **0.63 × player spending** (0.70 × an assumed 0.90 regional average).

### 12.2 Assumptions (all Assumption, not data)
| Scenario | Monthly payer conversion (of MAU) | Avg Robux per payer per month |
|---|---|---|
| **Low** | 1.0% | 150 |
| **Medium** | 2.5% | 300 |
| **High** | 5.0% | 500 |

- **Why these ranges:** platform-wide spending per payer is about **$18.7 per quarter** (Reported from filings via secondary sites), which is about $6/month across *all* games and avatar items. That's roughly 500 R$ at typical bundle prices. One game capturing 150–500 R$ per payer per month is a plausible band, with the high case being a game people love. Conversion bands are conservative guesses for a kid-focused simulator; **no public per-game data exists**.

### 12.3 Monthly scenarios
Total spend = MAU × conversion × spend per payer. Earned = spend × 0.63. DevEx = Earned × $0.0038.

| MAU | Case | Payers | Player spending (R$) | Creator Earned (R$) | DevEx value (USD) |
|---|---|---|---|---|---|
| **1,000** | Low | 10 | 1,500 | 945 | $3.59 |
| | Medium | 25 | 7,500 | 4,725 | $17.96 |
| | High | 50 | 25,000 | 15,750 | $59.85 |
| **5,000** | Low | 50 | 7,500 | 4,725 | $17.96 |
| | Medium | 125 | 37,500 | 23,625 | $89.78 |
| | High | 250 | 125,000 | 78,750 | $299.25 |
| **10,000** | Low | 100 | 15,000 | 9,450 | $35.91 |
| | Medium | 250 | 75,000 | 47,250 | $179.55 |
| | High | 500 | 250,000 | 157,500 | $598.50 |
| **50,000** | Low | 500 | 75,000 | 47,250 | $179.55 |
| | Medium | 1,250 | 375,000 | 236,250 | $897.75 |
| | High | 2,500 | 1,250,000 | 787,500 | $2,992.50 |
| **100,000** | Low | 1,000 | 150,000 | 94,500 | $359.10 |
| | Medium | 2,500 | 750,000 | 472,500 | $1,795.50 |
| | High | 5,000 | 2,500,000 | 1,575,000 | $5,985.00 |

**How to read this:**
- **Player spending** is what players pay in Robux. **Creator earnings** is what lands in our account. **DevEx** is the cash value at the standard rate, and only if eligible and above the 30,000 minimum. At 1K–5K MAU, monthly earnings stay **below the 30,000 cash-out minimum** and accumulate until they reach it.
- **Not included:** rewarded-ad income (unknown EPM; the docs give no number), Creator Rewards, private-server Plus payouts. These are small upsides.
- **Scale is everything.** A modest hit has **1M+ MAU**, which is 10× the 100K row: about $3.6K–60K a month at these assumptions. The games in §2.1 reach tens of thousands *concurrently*, which implies MAU in the millions. **None of this is guaranteed.** Most Roblox games never reach 10K MAU.
- **Costs to set against it:** development time, optional ad spend (Ads Manager), and possibly Robux spent on sponsored placements. None of that is spent without the owner's approval.
- **Timing:** sale earnings are held about 5 days before they're available; subscription and local-currency income has a longer hold.

### 12.4 What drives the numbers (sensitivity)
- Doubling **D7 retention** roughly doubles monthly active payers, because repeat buyers come from retained players.
- Raising **conversion** from 2.5% to 3.5% is +40% revenue. The best levers are the Starter Pack (79), the visible VIP/2× value, and cosmetics that are seen in play.
- Raising **spend per payer** comes mostly from **repeatable** products: boosts, Golden Tide, cosmetics, and the Tide Pass later.

---

## 13. Analytics and success metrics

**Benchmarks (Reported, GameAnalytics 2025 mobile data, published early 2026; mobile games in general, not Roblox):**
- D1: median about 22%, top quartile about 30%+, top 10% about 40%.
- D7: median about 3.4–4%, top quartile about 7–8%, top 10% about 11–12%.
- D30: median about 0.7%.
- Sources disagree slightly. **Roblox doesn't publish public retention benchmarks**; Creator Analytics shows peer benchmarks inside the dashboard.

| Metric | Definition | Our target (Assumption / proposed goal) | Basis |
|---|---|---|---|
| **First-session abandonment** | share leaving within 60 s of first play | **< 30%** | research-note gate; Roblox ranks on first-play bounce (Verified) |
| **D1 retention** | return the next day | **≥ 25%** gate, **30%** goal | above the mobile median (~22%), near top quartile |
| **D7 retention** | return on day 7 | **≥ 8%** gate, **10%** goal | about top quartile on mobile |
| **D30 retention** | return on day 30 | **≥ 3%** | well above the mobile median (0.7%); needed for 28-day ranking |
| **Average session** | minutes per session | **≥ 15 min** | genre norm (Assumption) |
| **Payer conversion** | % of MAU buying in 30 days | **≥ 1.5%** gate, **2.5%** goal | research-note gate (Assumption) |
| **ARPPU** | Robux per paying user per month | **≥ 250 R$** | §12 medium case |
| **Repeat purchase rate** | payers with 2+ purchases in 30 days | **≥ 30%** | Assumption; proves repeatable products work |
| **Game-pass conversion** | % of MAU owning any pass | **≥ 1%** | Assumption |
| **Daily Challenge participation** | % of DAU making ≥1 official throw | **≥ 35%** | Assumption; the core return hook |
| **Streak 3+ days** | % of DAU on a streak of 3+ | **≥ 15%** | Assumption |
| **Throws per session** | median | **≥ 60** | the core loop is working |
| **Funnel steps** | first throw, discovery, upgrade, Level 5, Windy Point, Challenge | **≥ 90% reach the first throw within 15 s** | onboarding |

**Tracking:** AnalyticsService funnel events (onboarding steps), economy events (Shell sources and sinks) and custom events (grades, PLONK rate, challenge attempts). Track **spend days** too, since they're a ranking signal (Verified).

**Decision rules after soft launch:**
- **D1 < 20%:** fix the first 10 minutes before anything else.
- **D7 < 5%:** progression or goals are thin. Add the next beach or Legend Rank sooner.
- **Conversion < 1%:** review offer placement and value (never more pressure).
- **Challenge participation < 20%:** make the pier more visible and the rewards clearer.

---

## 14. Inconsistency audit and final decisions

| # | Original issue (V3) | Why it matters | Resolution | Final decision |
|---|---|---|---|---|
| 1 | Discoveries "~40 at launch" vs "24" in the roadmap | the content budget and schedule depend on it | art cost and update cadence | **27 at launch** (3 beaches × 8 + 3 Secrets), **45 by month 2** |
| 2 | Stones "~12" vs "10" in the roadmap | same | separate launch from later | **10 at launch** (8 free + 2 paid), **13 by month 2** |
| 3 | Arm +25% / Spin +15% "≈ +40%" mixed units (distance vs skips) | the "+40%" promise was ambiguous | one rule kids understand | **Arm +40% distance, Spin +40% skips, so +40% score and Shells at the same grade** |
| 4 | Grip "up to 40% wider" counted or not? | double-counting the advantage | separate output from accuracy | **Grip doesn't count toward +40%.** It's a skill assist (wider zones) |
| 5 | Shell stacking undefined ("×4 total") | risk of absurd multipliers | explicit formula, groups and caps | **§10.7:** permanent additive; 2× multiplies; temporary additive capped ×3; total cap ×10 |
| 6 | Daily Challenge rewards vs VIP/2× unclear | fairness perception | separate score from rewards | **Score uses the fixed kit only; Shell rewards use the normal multipliers; all other rewards equal** |
| 7 | Roadmap mixed prototype and launch features | false schedule expectations | four phases with completion criteria | **§15** |
| 8 | Rewarded ads assumed available | they may never serve | verified on the official page | **Build in P3, active once eligible** (2,000+ monthly visitors, questionnaire, ID + 2FA); never in revenue projections |
| 9 | Private servers / subscriptions unverified | wrong revenue expectations | verified | **Private Beach 99/month at launch** (Plus payouts up to 100 R$/subscriber); **subscription deferred** |
| 10 | Rubber Duck pass "with its own duck discoveries" | selling access to random outcomes = **paid random item** | remove the paid link to discoveries | **The duck stone has only cosmetic quack/splash traits.** No exclusive discoveries |
| 11 | Stones gave "slightly better stats" on top of +40% | total advantage unstated | quantify | **Stone Power 0–20%**; full gear ≈ ×1.68 at the same grade; paid stones ≤ the best free stone of their tier |
| 12 | Upgrade levels 25/25/20 with no pacing across beaches | max in an hour, then nothing | gate by beach | **Arm/Spin 40 levels, Grip 20, unlocked 8/8/4 per beach** |
| 13 | "Beaches raise the Shell multiplier" without numbers | economy undefined | define | **Beach value ×3 per beach** (1, 3, 9, 27, 81); costs scale with it |
| 14 | Challenge kit "Arm 10, Spin 10, Grip 10" on the old scale | meaning changed | re-express | **Arm 20 / Spin 20 / Grip 10** = +20% / +20% / +20% zones |
| 15 | Weekly crown for the top 100 | contradicts "not competitive" | replace | **Weekly participation chest** (5 of 7 days); percentile and Daily Ace remain |
| 16 | "VIP lounge… shop discount display" | implied a VIP discount that doesn't exist | remove | the lounge is a **hangout + VIP shopkeeper**, no discount claim |
| 17 | 2× XP pass speeds beach unlocks | a hidden pay-acceleration | accept and state | **Accepted:** Fast Learner = up to 2× faster level gates (XP total cap ×3) |
| 18 | Revenue example with 50K MAU at 3% | a single point, easy to misread | full scenario table | **§12**, low/medium/high, clearly hypothetical |
| 19 | Reset time of the daily challenge unstated | US evening split | choose | **06:00 UTC** |
| 20 | 5 official throws vs frustration | kids and PLONKs | evaluated | **5 + 1 earned bonus throw** |
| 21 | Bronze/Silver/Gold "tuned per day" by hand | daily manual work and errors | automate | **Simulated par: GOOD / GREAT / PERFECT** |
| 22 | "No second currency" vs challenge "stickers/tokens" | possible hidden currency | define | stickers are **collectibles, not spendable**; the set comes from the streak; **Shells remain the only currency** |
| 23 | Quick duels in V3 social *and* "no ranks" | scope creep | move | duels become a **P4 "throw-off"**, fun only |
| 24 | Auto Throw "later if retention strong" | vague | define the test | **A/B test in P4; ship only if D7 isn't harmed** |
| 25 | Starter Pack "3-day window" | must be honest | define | the timer starts **on first view**, is stored on the server and never re-arms |
| 26 | Friend boost "+10% per friend" group unclear | stacking | define | **permanent additive group**, max +30% |
| 27 | First beach unlock "~30–45 min" (V3 §6.2) vs a stronger early hook | slow first big unlock | faster first beach | **Windy Point ≈ 15 min (L8)** |
| 28 | The +1 Stone Skipping threat (V1/V2) | the market changed | re-checked | it has **collapsed to ~400 CCU**. The risk now is **genre-fad risk**, not a strong incumbent |

---

## 15. Development roadmap

**Assumptions:**
- One developer directing AI agents, using the existing environment: Studio + MCP, Rojo, Git, Lune/StyLua/Selene, Blender, and the Systems library (GameServer, Currency, Upgrades, Collection, UIKit).
- Times are **focused working weeks**, padded for tuning. Game feel is the hardest part and isn't sped up much by tooling.

### Phase 1: Core prototype (2–3 weeks)
- **Features:**
  - Sunny Cove (greybox, then a first art pass).
  - Two-input throw with server-clock meters.
  - Deterministic skip simulation (pure Luau, Lune-tested).
  - Camera follow, the full juice set (melody, splashes, stamps, PLONK).
  - Shells; Arm/Spin/Grip (Sunny levels).
  - Skipper Levels 1–10.
  - 8 discoveries with reveals; 3 stones.
  - Saving through GameServer.
- **Dependencies:** none (the Systems library already exists).
- **Testing:**
  - Lune unit tests for the simulation (determinism, grade boundaries, PLONK).
  - Studio MCP smoke tests (UI paths, exploits: spam, fake timings).
  - **5–10 human playtesters.**
- **Completion criteria:**
  - Testers throw **30+ times unasked**.
  - They laugh at PLONKs.
  - They say "one more".
  - Server-side throws can't be forged.
- **Biggest risk:** the throw doesn't *feel* good. **Kill or pivot here** if it fails after tuning.

### Phase 2: Playable game (3–4 weeks)
- **Features:**
  - Windy Point.
  - 8 stones.
  - 17 discoveries (with stars and pity).
  - Levels to 20 and the full upgrade pacing for beaches 1–2.
  - Beach Hut + likes; shoulder buddy.
  - Shared-beach social: record buoys, friend boost, Double Splash, announcements.
  - Golden Wave and Seagull Swoop events.
  - Locker + basic Shells shop.
  - Tide Chest.
  - **Analytics funnel and economy events.**
- **Dependencies:** P1 passed.
- **Testing:**
  - Economy simulation (time-to-unlock tables vs targets).
  - A 10-player server test (performance, replication).
  - Mobile device tests.
  - First retention read with 20–40 testers over a week (private).
- **Completion criteria:**
  - Testers voluntarily return on day 2.
  - The first 10 minutes hit §8 milestones.
  - Steady 60 FPS on mid-range mobile.
- **Biggest risk:** progression pacing feels grindy or too fast. Mitigated by the economy sim + config tuning.

### Phase 3: Launch candidate (4–6 weeks)
- **Features:**
  - **The full Daily Challenge** (pier, card, practice, 5+1 throws, modifiers pool v1 with ~40 modifiers, scoring count-up, simulated par, stickers, streak + freeze, Lighthouse Set, friends/server/global boards, percentile histogram, anti-cheat replay).
  - **Ice Lake**, 10 stones, **27 discoveries**.
  - **Launch monetization** (§16-C), with receipts, `GetProductInfoAsync` prices and the compliance check.
  - Rewarded ads code (dormant until eligible).
  - Beach Party, Server Goal, Treasure Buoy, Skip Storm.
  - Onboarding polish (first 30 s / 2 / 5 / 10 min).
  - Performance optimisation (streaming, effect budgets, low-end mode).
  - **Security testing:** remote fuzzing, receipt replay, attempt-limit bypass, timing forgery, DataStore failure.
  - Thumbnails and icon; maturity questionnaire.
- **Dependencies:** P2. The leaderboard and anti-cheat need the deterministic simulation from P1.
- **Testing:**
  - A full purchase test in Studio (test receipts).
  - A Daily Challenge rollover test across UTC 06:00.
  - Leaderboard load test with mock data.
  - An exploit checklist.
  - A **private soft-launch** (friends and testers) for 1–2 weeks.
- **Completion criteria:**
  - Soft-launch metrics approach the §13 gates.
  - No duplication or receipt bugs.
  - Challenge scores verified by replay.
- **Biggest risk:** scope. The Daily Challenge plus monetization plus a third beach is the heaviest phase. **Cut order if late:** Skip Storm → Server Goal → global percentile (keep friends/server) → Ice Lake (ship with 2 beaches).

**Total to public launch: about 9–13 weeks.** Publishing requires the owner's explicit approval.

### Phase 4: Live operations (ongoing)
- **Weekly:** 3–5 cosmetics; 1–2 creatures or a stone; balance tweaks; Skip Storm.
- **+3 weeks:** Lava Bay. **+6 weeks:** Moon Lagoon.
- **Month 1–2:** Tide Pass Season 1 (if D7 ≥ 8%), Weekly Featured Bundle, holiday bundles, gifting, VIP+, buddy skins, Legend Rank (when players hit the cap), the Auto Skipper A/B test.
- **Monthly:** a new earned streak set; a new beach every 1–2 months.
- **Data-driven balancing:** time-to-unlock vs targets, Shell inflation (sources/sinks), PLONK rate, challenge par accuracy.
- **Biggest risk:** the content treadmill and burnout. Mitigation: a modifier and cosmetic pipeline built for reuse, an AI asset pipeline, and an honest pace.

### Priority (impact vs cost)
1. Throw feel and juice (fun).
2. First 10 minutes (retention).
3. Upgrades, stones and discoveries (progression).
4. Daily Challenge + streak (retention).
5. VIP / 2× / Starter / bundles / boosts (revenue, cheap to build).
6. Social and events (retention).
7. Cosmetics catalogue (revenue, art cost).
8. Tide Pass, VIP+, gifting (post-launch revenue).

---

## 16. Risks and recommendations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| The throw doesn't feel fun | medium | fatal | P1 is a pure feel test with a kill/pivot decision |
| Genre fad (stone-skipping interest already peaked: +1 Stone Skipping 138K → 398) | medium-high | high | our hook is creatures, chaos and the daily event, not "stone skipping" alone. **The thumbnail must show the chaos** (creature bursting out, rainbow splash, PLONK face) |
| Monetizing kids damages trust or breaks rules | low (if rules followed) | high | §10.8; no paid randomness; honest timers; compliance check before launch |
| Pay advantage annoys free players | medium | medium | free players progress well; the Daily Challenge is equal; Golden Tide and Treasure Buoy share rewards |
| Content treadmill (weekly cosmetics, monthly sets, new beaches) | high | medium | reusable effect templates, AI asset pipeline, modifier pools |
| Scope or schedule overrun | high | medium | cut list in P3; ship with 2 beaches if needed |
| Leaderboard cheating | medium | medium | server simulation, replay checks, account-age rule, delayed #1 |
| Discovery (Roblox algorithm) | high (for every new game) | high | thumbnail A/B tests, first-play bounce focus, a co-play design; optional paid ads only with owner approval |
| Revenue lower than hoped | high | medium | the scenario table is honest; success needs scale, and the plan maximizes retention first |

**Recommendations:**
1. **Approve Phase 1 only** first: 2–3 weeks, a feel test with a kill/pivot gate.
2. Keep the **monetization launch list small and strong** (§16-C). Add the rest with data.
3. Treat **weekly updates** as part of the product from day one. Every long-running hit does.
4. Build the **Daily Challenge** before more beaches. It's the cheapest strong retention feature.
5. Don't publish, run ads or spend Robux without explicit approval.

---

## A. Final launch feature list (first public version)
- **Beaches:** Sunny Cove, Windy Point, Ice Lake.
- **Throw:** two inputs, 5 grades, PLONK, wind, beach water types, server-simulated.
- **Upgrades:** Arm/Spin (levels 1–24 across 3 beaches), Grip (1–12), TIER UPs.
- **Stones:** 10 (8 free + Rocket + Duck).
- **Discoveries:** 27 with stars, pity, album pages (+5%), shoulder buddy, announcements.
- **Skipper Levels:** 1–40 with milestone unlocks (content-limited past L30).
- **Beach Hut** with likes.
- **Tide Chest.**
- **Beach events:** Golden Wave, Seagull Swoop, Ice Crack, Treasure Buoy.
- **Social:** shared beach, record buoys, friend boost, Double Splash, Beach Party (3 modes), Server Goal/Treasure Rain, emotes.
- **Skip Storm Saturday** live event.
- **Daily Challenge:** full §7 (≈40 modifiers, weekly themes, 5+1 throws, scoring count-up, simulated par, stickers, streak + freeze, Lighthouse Set, friends/server/global + percentile, ghost buoys, friend challenges, replay anti-cheat).
- **Locker and Shop:** 40 paid + 12 earned cosmetics, 3 themed sets, daily rotation.
- **Onboarding:** §8 scripted first 10 minutes; returning-player cards.
- **Analytics** funnel and economy events. **Comfort toggle**; low-end mode.

## B. Post-launch feature list (wait for players and data)
- **Content:** Lava Bay (+3 wk), Moon Lagoon (+6 wk), Fire, Golden Skipper and Moon Rock stones, 18 more discoveries.
- **Seasons and events:** Tide Pass + tier skips, monthly streak sets (Pirate, Coral…), holiday events and bundles, Weekly Featured Bundle.
- **Social and paid extras:** gifting, VIP+, Custom Name Tag, buddy skins, Splash Party, sound packs, Bigger Beach Hut, throw-off duels.
- **Progression:** Legend Rank, Shiny variants.
- **Tests and evaluations:** Auto Skipper A/B test; Skipper Club subscription evaluation.
- **Activated when eligible:** rewarded ads.

## C. Monetization launch list (day one)
| Product | Price (R$) |
|---|---|
| VIP | 249 |
| 2× Shells | 299 |
| Fast Learner (2× XP) | 149 |
| Rocket Stone | 199 |
| Rubber Duck Stone | 149 |
| Starter Pack | 79 |
| Shell Bundles | 25 / 79 / 199 / 499 / 999 |
| 2× Shell Boost | 39 / 99 / 249 |
| Golden Tide (server boost) | 149 |
| 40 cosmetics | 25–249 |
| 3 themed sets | 349–499 |
| Private Beach server | 99 / month |
| Rewarded ads | free; code shipped, active once eligible |

## D. Final design decisions
1. One soft currency: **Shells**. XP isn't spent. Stickers are collectibles.
2. **+40% upgrade advantage** = Arm (+40% distance) and Spin (+40% skips). Grip widens zones and isn't counted. Stones add up to +20%.
3. Grade multipliers: PERFECT ×2.0 · GREAT ×1.5 · GOOD ×1.0 · WOBBLY ×0.6 · PLONK = sink.
4. Upgrades are gated by beach (8/8/4 levels per beach). Beach value is ×3 per beach.
5. **VIP +10% Shells** stays, with cosmetic and social perks. VIP+ (no extra %) comes post-launch.
6. Stacking: permanent additive (max 2.15) × 2× pass × temporary (additive, cap ×3); total cap ×10. XP cap ×3.
7. Paid stones are never stronger than the best free stone of their tier. The strongest stones are free.
8. **No paid random items, luck boosts or paid discovery effects. Ever.**
9. The Daily Challenge resets at **06:00 UTC**. It uses the fixed kit (Arm 20 / Spin 20 / Grip 10) and the same stone and conditions for all, with **5 official throws + 1 earned bonus throw** and unlimited practice.
10. Challenge score = distance + 10×skips + grade bonus + twist bonus (× the day rule). Bronze/Silver/Gold = simulated GOOD/GREAT/PERFECT.
11. Purchases never affect challenge scores, ranks or earned rewards. Shell rewards use the normal multipliers.
12. The streak counts participation. One free freeze per week (bank 2). A miss resets to the start of the week. **No paid restore.**
13. A monthly **earned-only** streak set; old sets return in catch-up weeks.
14. Leaderboards are friendly: friends first, a percentile, ghost buoys. No weekly ranked crown and no ranked modes.
15. Launch content: 3 beaches, 10 stones, 27 discoveries, 40 + 12 cosmetics.
16. Weekly updates from launch; a new beach every 3–6 weeks at first.
17. Nothing is published, advertised or purchased without the owner's approval.

## E. Honest assessment
| Area | Score /10 | Why |
|---|---|---|
| Gameplay potential | **7** | A real, satisfying action plus chaos and creatures. Unproven until the P1 feel test. |
| Retention potential | **7** | A strong daily hook, collection, beaches and social. Content cadence decides D30. |
| Monetization potential | **6** | Proven pass and product formats, many budgets, repeatable products. Limited by choosing no paid randomness (the genre's biggest earner) and a young audience with small balances. |
| Development feasibility | **7** | The environment and Systems library cover a lot. The throw feel and Daily Challenge are real work; 9–13 weeks is realistic, not fast. |
| **Overall business potential** | **6.5** | A solid, honest bet with real upside if the throw is fun and updates are steady. Not a guaranteed hit. |

- **The biggest reason it could succeed:** it gives players what the collapsed competitor didn't, an **actual fun action** wrapped in the proven simulator progression kids love, plus a fair **daily event** that creates habits and friend rivalry.
- **The biggest reason it could fail:** **discovery and genre fatigue.** Stone skipping already had its spike. If the thumbnail and first 60 seconds don't instantly show "chaotic, funny, creatures flying out of the water", players won't click or stay long enough to find out the throw is fun.

---

### Sources
- **Roblox public APIs** (games, game passes, universes), read 2026-12-16 19:51 UTC; vault teardown snapshot 2026-10-29 ([[Viral Game Anatomy - Hooks, Loops and Timing]] and the teardown notes in `11 LihFolk V2/59 Viral and Trend Game Teardowns`).
- **Roblox Creator Hub**, read 2026-12-16:
  - Developer Exchange: https://create.roblox.com/docs/en-us/production/monetization/developer-exchange
  - US 18+ DevEx rate: https://create.roblox.com/docs/en-us/production/monetization/18-plus-devex-rate
  - Private servers: https://create.roblox.com/docs/production/monetization/private-servers
  - Subscriptions: https://create.roblox.com/docs/production/monetization/subscriptions
  - Rewarded video ads: https://create.roblox.com/docs/en-us/production/promotion/rewarded-video-ads
  - Developer products: https://create.roblox.com/docs/production/monetization/developer-products
  - Passes: https://create.roblox.com/docs/production/monetization/passes
  - Paid random items: https://create.roblox.com/docs/production/monetization/paid-random-items
- **Roblox Q3 2026 Form 8-K** (payers, bookings): https://www.sec.gov/Archives/edgar/data/0001315098/000162828026068235/ex991-q32026earningsshar.htm
- **Secondary figures** on bookings per payer (Reported): https://www.virtwave.com/industry-news/roblox-statistics
- **GameAnalytics 2025 benchmarks** (Reported via summaries):
  - https://www.gamigion.com/2026-mobile-pc-gaming-benchmarks-report-by-gameanalytics/
  - https://gamegrowthadvisor.com/blog/2026-03-17-mobile-game-kpis-benchmarks-2026/
- **+1 Stone Skipping peak** (Reported): https://bloxg.com/games/1-stone-skipping
- **Admin Abuse event patterns** (Reported, fan sites):
  - https://www.sportskeeda.com/roblox-news/when-admin-abuse-start-grow-garden
  - https://driffle.com/blog/steal-a-brainrot-admin-abuse-guide/
- **Physics of the 20° skip angle:** Clanet, Hersen & Bocquet, *Nature* 427, 29 (2004).
- **Vault notes:**
  - [[Robux Price Points and Offer Design]]
  - [[Limited-Time Offers - Design and Ethics]]
  - [[Battle Pass and Season Design]]
  - [[Subscriptions and Recurring Revenue]]
  - [[Paid Random Items and Odds Disclosure in Practice]]
  - [[Discovery and Monetization Changes 2025-2026]]
  - [[Ads and Rewarded Video]]
  - [[Age Checks and Safety Features]]
  - [[Retention and Return Hooks]]
  - [[Reward Moments and Celebrations]]
  - [[Rarity Ladders and Drop Pacing Math]]
  - [[Progression and Pacing Design]]

Related: [[Decision - Next Game (2026-12)]] · [[Skip Stone Sea - Game Plan (2026-12)]] (V3)
