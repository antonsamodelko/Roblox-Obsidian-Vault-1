---
type: game-plan
version: 3
status: draft (awaiting owner approval; design only, nothing built)
date: 2026-12-16
working_title: Skip Stone Sea
audience: younger Roblox players (roughly 8–14), mobile first
previous_versions: ["[[Skip Stone Sea - Game Plan v1 (2026-12-16)]]", "[[Skip Stone Sea - Game Plan v2 (2026-12-16)]]"]
tags: [game-plan, skip-stone, monetization, retention, daily-challenge, progression]
---
# Skip Stone Sea – game plan v3 (fun, fast, built to earn)

> **In one line:** throw stones that skip, bonk and splash across a chaotic beach full of surprises. Every throw pays out, something funny is always happening, your upgrades make you visibly stronger, and a fair Daily Challenge brings everyone back tomorrow.

**The owner's direction for v3:**
- The main goal is a **profitable** game for **younger players**.
- It should be fast, stimulating and funny, with progression and upgrades at its core.
- Throwing still needs some skill.
- Upgrades give about **+40%**, on purpose.
- VIP keeps its **+10% Shells**.
- Monetization is a major priority, kept **transparent and child-safe**.
- It's **not** a serious competitive skill game. The Daily Challenge is the one place where everyone is equal.

**What carries over from v2:**
- The two-input throw (power + angle), grades, PLONK, wind and water.
- The juice: the bounce melody and record moments.
- The first-30-seconds approach, the minimal UI, server-decided throws, and prototype-first.

**What changes:**
- Progression is a pillar again.
- Monetization is fully designed.
- The Daily Challenge becomes a real daily event.
- Ranked boards, duels and serious tournaments become light party fun.
- Many small surprises are added.

> Note: the owner's v3 brief arrived cut off at "Do not solve retention by simply adding dozens of menus, currencies, …". This plan assumes the intent was "keep it to few menus and one soft currency", and §7 follows that.

Vault sources used:
- Pricing: [[Robux Price Points and Offer Design]], [[Limited-Time Offers - Design and Ethics]], [[Battle Pass and Season Design]], [[Subscriptions and Recurring Revenue]].
- Rules and platform: [[Paid Random Items and Odds Disclosure in Practice]], [[Discovery and Monetization Changes 2025-2026]], [[Ads and Rewarded Video]], [[Age Checks and Safety Features]].
- Retention and feel: [[Retention and Return Hooks]], [[Reward Moments and Celebrations]], [[Rarity Ladders and Drop Pacing Math]], [[Progression and Pacing Design]], [[Brainrot and Simulator UI Patterns]], [[Voxel and Brainrot Model Style]].

---

## 1. Pillars (every feature must serve at least one)

1. **Every throw is a little show.** Charge, release, skip melody, splashes, money popping and maybe something flying out of the water.
2. **Always getting stronger.** Shells after every throw, frequent level-ups, upgrades you can feel, new stones and new beaches.
3. **Something surprising every minute.** Discoveries, beach events and funny fails.
4. **Better with friends.** See each other's throws, show off rare finds, party events and a shared Daily Challenge.
5. **A reason to come back tomorrow.** The Daily Challenge streak, the Tide Chest and rotating shop items.

---

## 2. The throw (kept from v2, tuned for kids)

- **Two inputs:**
  - Hold for **power**: the sweet zone is about 80–92%, and overcharging wobbles.
  - Tap for **angle**: the green band is about 20°.
- **Grades:** PERFECT, GREAT, GOOD, WOBBLY, or **PLONK!** (a funny sink).
- **Kid-friendly tuning:**
  - Wide green zones at first.
  - The **Grip** upgrade widens them further, so progression literally makes skill easier.
  - Auto-retry is instant, and nothing ever "fails" without a reward (see §5.5).

**How skill and upgrades combine:**

| Player | Skill grade multiplier | Upgrades | Throw power |
|---|---|---|---|
| New, GOOD throw | ×1.0 | +0% | **1.0** |
| Fully upgraded, GOOD throw | ×1.0 | +40% | **1.4** |
| New, PERFECT throw | ×2.0 | +0% | **2.0** |
| Fully upgraded, PERFECT throw | ×2.0 | +40% | **2.8** |

Upgrades clearly matter: the upgraded player beats everyone else at the same skill. But a great throw is still the biggest single factor. That keeps throwing worth caring about without making progression pointless.

---

## 3. Progression (a pillar again)

**One soft currency: Shells.** Every throw earns Shells, scaled by distance, skips and grade. There are no other currencies.

### 3.1 Upgrades (Shells; the +40% cap is intentional)
| Upgrade | Effect at max | Levels | Cost curve |
|---|---|---|---|
| **Arm** | +25% throw power (distance) | 25 | 25 × 1.28ⁿ |
| **Spin** | +15% skips kept per bounce | 25 | 40 × 1.3ⁿ |
| **Grip** | green zones up to 40% wider (easier GREAT/PERFECT) | 20 | 60 × 1.32ⁿ |

Arm and Spin together give about **+40% performance**. Grip is a helping hand rather than raw power. The upgrade button bounces when you can afford something, and every purchase plays a "power up" animation on your character.

### 3.2 Stones (collection + traits)
About 12 stones at launch. Each has a **trait** that changes how the throw plays out, and new stones also get slightly better base stats.

| Stone | How to get it | Trait |
|---|---|---|
| Pebble | start | – |
| Flat Slate | Shells | +1 skip |
| Bouncy Stone | Shells | huge, silly bounces |
| Heavy Rock | Shells | far, few skips, big splash |
| Lucky Clover | album milestone | more discoveries (free, not sold) |
| Ice Cube | Beach 3 | slides between skips |
| Fire Stone | Beach 4 | leaves a burning trail on the water |
| Golden Skipper | Skipper Level 40 | the best free stone |
| **Rocket Stone** | **game pass** | a mid-flight boost with a rocket-sound comedy moment |
| **Rubber Duck** | **game pass** | quacks on every bounce and makes rare duck discoveries |
| Event stones | seasonal | e.g. Snowball (Winter) |

### 3.3 Skipper Level (XP)
- XP comes from every throw.
- Levels arrive fast early (one every 1–2 minutes at first) and slow down gently.
- Each level gives Shells. **Every 5 levels unlocks something**: a stone, beach, title, emote or Tide Chest size.
- A level-up is a full-screen fanfare (short, around 1 second).

### 3.4 Beaches (new places)
| Beach | Unlock | New |
|---|---|---|
| Sunny Cove | start | – |
| Windy Point | Level 8 + Shells | strong wind, kites, seagull thieves |
| Ice Lake | Level 18 | slippery skips, penguin discoveries |
| Lava Bay | Level 30 | fire splashes, lava creature discoveries |
| Moon Lagoon | Level 45 | low gravity, very long floaty throws, space discoveries |

Beaches also raise the Shell multiplier. That's the usual simulator "new zone pays more" step, and it gives purpose to upgrading.

### 3.5 Discoveries (the collection)
- Good throws can splash a creature out of the water: about 8 per beach, around 40 at launch.
- The style is original, chunky, brainrot-flavoured and funny (e.g. *Shrimpo Bananini*, *Sharkuccino*).
- Rarities run Common → Uncommon → Rare → Epic → Legendary → Secret.
- **Throw quality improves the odds.** A PERFECT gives the best chance; a PLONK gives none.
- **Showing off:**
  - Discoveries appear in your **Beach Hut** display, which other players can walk up to and look at.
  - Your rarest one rides on your shoulder or floats behind you.
- Completing a beach's album page gives a permanent **+5% Shells** and a title.
- **Compliance:** discoveries are free random rewards, so they're exempt from paid-random rules. To keep them exempt, **nothing sold for Robux changes discovery odds**: no luck passes or luck boosts, and Shells can never buy random things ([[Paid Random Items and Odds Disclosure in Practice]]).

### 3.6 Later progression (only if the data asks for it)
- **Legend Rank (prestige):** when Arm and Spin are maxed, reset them for a permanent +Shell % and a rank badge. This is for month 2+ veterans.
- **Tide Pass (season pass):** see §4.

---

## 4. Monetization (the full plan)

### 4.1 Reality check: who actually pays
- Most players never spend Robux. Plan on **about 2–4% of monthly players buying anything** (a rule of thumb for this genre; the research note's soft-launch gate is ≥1.5% payer conversion). Revenue comes from: (a) many cheap first purchases, (b) a smaller group of repeat buyers, (c) **rewarded ads** from non-payers.
- **You keep about 70%** of the listed price, and regional pricing can lower what players in some countries pay (to 30–100%) ([[Robux Price Points and Offer Design]]). Roblox Plus members get a discount that Roblox funds, so your share doesn't drop.
- **A hypothetical example, not a forecast:** 50,000 monthly players × 3% buyers × an average 300 R$ = 450,000 R$ spent → about 280–315K Robux earned → about **$1.1–1.2K at the standard $0.0038 DevEx rate**. The game needs scale *and* repeat purchases. One-time passes alone won't get there.
- Most children spend gifted Robux from small balances. So **cheap, clear, good-value items** beat expensive bundles: the first purchase is usually under 100 R$.

### 4.2 Rules we follow (the audience includes children)
1. **No paid random items at all:** no crates, spins or luck boosts for Robux. That's simpler, fully legal everywhere, and avoids region blocks ([[Paid Random Items and Odds Disclosure in Practice]]).
2. **Every price comes from `GetProductInfoAsync`.** Nothing is hard-coded, because of regional pricing and Plus discounts.
3. **Honest timers only.** Shop rotations use real server times. No fake "50% off" from a price nobody paid, no "only 3 left", and no countdown that restarts ([[Limited-Time Offers - Design and Ethics]]).
4. **No purchase pop-ups during play, after a fail or on join.** Shop offers appear in the shop, plus at most one gentle offer card per session at a calm moment (e.g. after a level-up).
5. **Clear descriptions:** what you get, how long it lasts, and whether it's permanent, written in plain words a 9-year-old understands.
6. **Daily Challenge results and leaderboards can never be bought** (§5).
7. A closed or cancelled prompt never shows a guilt message. Parents can limit spending, and the game handles that quietly.

### 4.3 The monetization table

| # | Product | Purchase type | Price (R$) | Player receives | Why they'd buy it | Recurring? | Verdict |
|---|---|---|---|---|---|---|---|
| 1 | **Starter Pack** | Dev product (one per player) | 79 | 1,500 Shells, Sunny stone skin, 30-min 2× Shells | cheap, obvious value; the first purchase most players make | No (once) | **Launch.** The best first-purchase converter. Its 3-day window starts on first view and never resets. |
| 2 | **VIP** | Game pass | 249 | **+10% Shells**, a gold VIP name tag and title, a VIP lounge on every beach (hangout + shop discount *display* only), a gold Beach Hut, a free daily VIP gift (Shells), an exclusive VIP stone skin | status other kids can see, plus a permanent bonus | No | **Launch.** Status passes sell well to this age group. |
| 3 | **2× Shells** | Game pass | 299 | double Shells forever (stacks with VIP) | the classic simulator best-seller: everything progresses twice as fast | No | **Launch.** Expected to be the top earner among passes. |
| 4 | **Rocket Stone** | Game pass | 199 | a stone with a mid-flight rocket boost and comedy effects; stats in line with free mid-tier stones | fun and a show-off moment, not just stats | No | **Launch.** Visible fun sells to kids. |
| 5 | **Rubber Duck Stone** | Game pass | 149 | a quacking stone + its own duck-themed discoveries (cosmetic variants) | funny; clip-worthy | No | **Launch** (cheap 2nd stone pass). |
| 6 | **Bigger Beach Hut** | Game pass | 149 | double display shelves, a hut colour picker, room for your top 20 discoveries | showing off your collection | No | **Later.** Sells only once players have many discoveries. |
| 7 | **Fast Learner (2× XP)** | Game pass | 149 | double Skipper XP | faster unlocks | No | **Launch.** Cheap and stackable with others. |
| 8 | **Auto Throw** | Game pass | 249 | auto throws at GOOD quality while you're idle in the normal game (disabled in the Daily Challenge) | grinding without effort; popular in simulators | No | **Test later.** It sells, but it undermines the core throw and invites AFK. Only add it if retention data is strong. |
| 9 | **Shell Bundles** (ladder) | Dev product | 49 / 149 / 449 / 999 | 1,000 / 3,500 / 12,000 / 30,000 Shells (value per Robux rises with each rung) | skip ahead to the next upgrade, stone or beach | **Yes** | **Launch.** The main repeatable spend. Amounts scale with the player's beach so they stay meaningful. |
| 10 | **2× Shell Boost** | Dev product | 39 (30 min) / 99 (2 h) | timed double Shells (stacks with the pass, ×4 total) | the impulse buy before a play session | **Yes** | **Launch.** Cheap, repeatable and honest. |
| 11 | **Tide Chest Fill** | Dev product | 25 | instantly fills your offline Tide Chest | impatience | Yes | **Skip.** Too close to "pay to skip a timer" pressure for kids, and low value. |
| 12 | **Cosmetics (rotating shop)** | Dev product, durable | 49–249 | stone skins, trails, splash effects, throw/victory emotes, titles, hut decorations (§4.4) | looking cool; everyone sees your splash | **Yes** (new items rotate) | **Launch with ~20 items**, then add 3–5 new items a week (AI-assisted art). |
| 13 | **Themed cosmetic sets** | Dev product, durable | 349–499 | e.g. Volcano Set: skin + trail + splash + title, about 25% cheaper than buying the pieces | a complete look, better value | Yes | **Launch 2 sets.** |
| 14 | **Seasonal / event cosmetics** | Dev product, durable | 99–399 | Winter, Halloween and summer items, sold only during the event | holiday excitement, honest scarcity | **Yes** (each event) | **From the first holiday.** Labelled "seasonal (may return next year)" unless truly exclusive. |
| 15 | **Gift a cosmetic** | Dev product | item price | buy a shop cosmetic for a friend in your server | friends and siblings; it's social | Yes | **Later** (month 2). |
| 16 | **Tide Pass (season pass)** | Dev product per season | 399 | a 30-day season with a free + premium track of about 30 tiers: cosmetics, stone skins, Shells, a season-exclusive capstone stone skin; buying mid-season grants past tiers | a month of goals; the best recurring product in Roblox simulators | **Yes (monthly)** | **Phase 2, after month 1.** The vault rule: only once players already return most days. |
| 17 | **Private Beach** (private server) | Private server subscription | 100/month | a private beach for friends | play with friends only | **Yes (monthly)** | **Launch** (it's free to enable). Roblox also pays creators for Plus members' private servers ([[Discovery and Monetization Changes 2025-2026]]). |
| 18 | **VIP Club subscription** | Experience subscription | ~$4.99/month | a monthly stone skin, daily Shells, a VIP+ badge | ongoing perks | Yes | **Skip for now.** Subscriptions beat passes only if more than ~50% renew in month one. Revisit at scale ([[Subscriptions and Recurring Revenue]]). |
| 19 | **Rewarded ad** | Rewarded video (free) | 0 | 15-min 2× Shells, or a doubled Daily Challenge Shell reward | earns from non-payers; opt-in only | **Yes** | **Launch once eligible** (needs 2,000+ monthly visitors and an approved questionnaire). Max 3 per day. |
| 20 | **Extra Daily Challenge attempts** | – | – | – | – | – | **Never.** That would break fairness. |
| 21 | **Luck / discovery boosts** | – | – | – | – | – | **Never.** It would turn discoveries into paid random items. |
| 22 | **Paid streak restore** | – | – | – | – | – | **Never.** It pressures kids. A free streak freeze exists instead (§5.8). |
| 23 | **Paywalled beaches** | – | – | – | – | – | **Never.** Locking main content splits friends. VIP gets a lounge, not a beach. |

**Expected revenue mix after the first months** (a rule-of-thumb guess to check against real data):
- passes about 35–45%, mostly 2× Shells, VIP and the Starter Pack;
- Shell bundles and boosts about 25–30%;
- cosmetics, sets and seasonal items about 15–25%;
- the Tide Pass about 10–15% once added;
- ads and private servers make up the rest.

### 4.4 Cosmetics catalogue (what sells)
Ranked by how much **other players can see it**, since visibility is what kids pay for:

1. **Splash effects** (99–249): the explosion when your stone lands or skips, e.g. a rainbow splash, coin fountain, galaxy burst or slime. *The most visible and the best seller.*
2. **Skip trails** (79–199): a line on the water behind the stone (fire, hearts, lightning, pixel).
3. **Stone skins** (49–149): pizza, donut, diamond, emoji, gem.
4. **Victory emotes** (99–149): plays after PERFECT or a new best (dance, flex, backflip).
5. **Titles** (49): "Skip Lord", "Plonk Master". Many titles are also free from achievements, so paid ones are funny extras.
6. **Throw effects** (99–199): a charging aura, or a sound pack (e.g. a cartoon "boing" set).
7. **Beach Hut decor** (49–149): flags, lights, a mini lighthouse.
8. **Character cosmetics** in-game only (99–199): captain hat, diving goggles, a floatie ring. These are worn only in this game; they aren't UGC marketplace items.

**Shop rhythm:**
- A **daily** rotation of 4 items, a **weekly** featured set, and seasonal event items.
- Rotations are honest: items say "in the shop today" and come back later. They're never called "limited" unless they truly never return.

### 4.5 VIP perks (so it feels premium)
- +10% Shells (kept, as the owner asked).
- A gold name tag and "VIP" title.
- A VIP lounge on each beach (a hangout spot with a VIP-only cosmetic shopkeeper display).
- A gold Beach Hut skin.
- A free daily VIP gift of Shells, scaled to your beach.
- An exclusive VIP stone skin, plus a VIP-only seasonal skin each season.
- In the Daily Challenge, VIP **does not change scores**. It only gets +10% on the *Shell reward* afterwards, like everywhere else.

---

## 5. The Daily Challenge (a real daily event)

**The idea:** once a day, the **Lighthouse Pier** opens a new challenge. Everyone in the world gets **the same stone, the same upgrade levels, the same wind, water and setup**. It's quick (about 3–5 minutes), crazy, fair, and it's how you get exclusive cosmetics no one can buy.

### 5.1 Discovering it
- Every beach has a **Lighthouse Pier**. When today's challenge is live, the lighthouse beam spins and the pier sign shows today's name, icon and your friends' best scores ("Mia: 412").
- After your **first throw of the day** (never on spawn, so the first 30 seconds stay clean), a small card slides in once: "Today's Challenge: *Jelly Tuesday* 🍮 – walk to the lighthouse!" An arrow on the sand points to the pier.
- The streak counter on the pier glows if today's challenge is not yet done.

### 5.2 Entering
- Walk onto the pier, then a 2-second swoosh. You stand on the **Challenge Platform**, a separate area of the same server, so friends can watch from the beach.
- A **Challenge Card** shows:
  - Today's name and theme.
  - **"Everyone uses:"** the challenge stone, Arm 10, Spin 10, Grip 10.
  - Today's wind, water and special rule.
  - Three **objectives**.
  - Your official throws left: ●●●●●.
- Your own stone and upgrades are put away for the challenge, and you get them back the moment you leave. **Cosmetics still show** (they're visual only), so kids still show off.

### 5.3 How it works
- **5 official throws per day.** The best one is your score. There's also **unlimited practice** on a practice buoy next to the platform, which isn't scored.
- **Why limited?** Five shots make every throw tense and exciting, sessions short, and stop kids grinding for hours. It also means no one can buy or grind an advantage. Practice is unlimited so nobody feels locked out.
- **Daily objectives** (any throw, practice included) give extra rewards. Examples: "Get a GREAT", "Hit the floating hoop", "Bounce off the jelly whale".

### 5.4 Scoring
```text
Score = distance (m)
      + skips × 10
      + grade bonus (PERFECT +100, GREAT +50, GOOD +20)
      + today's special bonus (e.g. +150 for hitting the target island)
```
- After each official throw, the score **counts up piece by piece** (distance, then skips, then grade, then special), with a sound per line. Your best is marked "TODAY'S BEST".
- Some days change the weights. For example, **Skip Saturday** makes skips worth ×3.

### 5.5 Comparing results
The leaderboard opens on the **Friends** tab first, then Server, then Global:
- **Friends:** your friends' best throws today, with their avatars, plus "beat Mia by 12 to pass her!"
- **Server:** everyone here, live on a big billboard at the pier.
- **Global:** the top 100 names plus **"You beat 82% of players today!"** A percentile feels good to a kid; "rank 154,233" doesn't.
- **Ghost buoys:** friends' best throws float on the challenge water as named buoys.
- **"Challenge a friend":** tap a friend in the server, and they get an in-game note ("Leo challenges you: beat 386!").

### 5.6 Rewards
| Milestone | Reward |
|---|---|
| First official throw | Shells + XP (participation always pays) |
| Each objective done (×3) | Shells |
| **Bronze / Silver / Gold** score (fixed thresholds per day, tuned to that day) | growing Shells + a sticker for your Challenge Book; Gold gives a small cosmetic token toward this week's set (§5.8) |
| Top 10% worldwide | "Daily Ace" title and a golden buoy flag for 24 h |
| **#1 worldwide** | name on the lighthouse banner in **every server** the next day (the dream moment) |
| Weekly: best 5 days added up | a weekly crown for the top 100, and a frame for everyone in the top 25% |

- VIP and 2× passes only multiply the **Shell rewards after** the challenge, never the score.
- A rewarded ad can double the Shell reward (optional).

### 5.7 How the challenge changes each day
Each day is built from **pools** with a seed from the date. Everyone worldwide gets the same combination, and there are over 1,000 possible combinations before content updates:
- **Stone (unusual, challenge-only):** Pizza Slice (floppy), Bubble Stone (pops after 8 skips), Ice Cube (shrinks each bounce), Bouncy Ball, Frisbee, Rubber Duck, Watermelon (splits in two mid-flight).
- **Weather:** sunny, storm (lightning strikes the water and gives boosts when you hit them), fog (distance markers hidden), rainbow (rainbow rings give bonuses), snow, night (glowing water).
- **Water:** glass calm, choppy, **jelly** (super bouncy), frozen patches, giant slow waves, low tide (sandbars to skip over).
- **Setup:** floating hoops, a target island, a whale you can bounce off, a coin trail, moving boats to avoid, a giant rubber duck.
- **Weekly rhythm:**
  - Monday: Mayhem (two random modifiers).
  - Tuesday: Jelly.
  - Wednesday: Wind.
  - Thursday: Target.
  - Friday: Fog.
  - **Saturday: Skip Saturday** (skips ×3).
  - **Sunday: Super Sunday** (three modifiers, double rewards).
- **Holiday specials:** e.g. a Snowball stone at Christmas, or a Pumpkin with pumpkin water at Halloween.

### 5.8 Streaks
- **Streak** = the number of days in a row you've made **at least one official throw**. It rewards showing up, not winning, which is kind to younger players.
- A **7-day streak calendar** on the pier:
  - Days 1–6 give growing Shells.
  - **Day 7 gives one piece of this month's Lighthouse Set** (for example, Week 1 Keeper's Hat, Week 2 Lighthouse Stone Skin, Week 3 Beam Trail, Week 4 Foghorn Splash).
  - The full set is **only obtainable by playing**, never sold, so it's real status.
- **Streak freeze:** one free freeze per week, used automatically if you miss a day.
- Missing more than that drops you back to the start of your current week, **not to zero**.
- There's **no paid streak restore**.

### 5.9 Why come back tomorrow
- **A tomorrow teaser** after your last throw, e.g. "Tomorrow: 🍉 Watermelon Stone + 🌫️ Fog." It shows the silhouette and weather icon.
- The streak calendar shows **tomorrow's reward** glowing.
- Yesterday's **#1 name** appears on the lighthouse.
- On join: "Your friend Leo beat your score yesterday – rematch today?"
- The set piece at day 7, 14, 21 and 28.

### 5.10 A full example: Mia's Tuesday
1. **15:02** Mia (10) joins and throws twice on Sunny Cove: GREAT, a Common discovery. The lighthouse beam is spinning. A small card says *"Today: Jelly Tuesday 🍮 – walk to the lighthouse!"*
2. **15:03** She walks onto the pier. Swoosh. The Challenge Card: **Bubble Stone** for everyone, Arm/Spin/Grip 10, light tailwind, **Jelly water** (super bouncy), special: **bounce off the jelly whale for +150**. Objectives: *Get a GREAT · Bounce off the whale · Reach 80 m.* Throws left: ●●●●●.
3. **15:03** Two practice throws: the jelly water flings the stone up comically high. She laughs.
4. **15:04** Official throw 1: GOOD, 64 m, 9 skips → 64 + 90 + 20 = **174**. Bronze! Sticker + Shells.
5. **15:04** Throw 2: PLONK. The bubble pops on the first touch and a jelly fish blinks at her. Score 0, but the funny fail sound and "Plonk count: 1" title progress make it fine.
6. **15:05** Throw 3: GREAT, 88 m, 14 skips, **hits the whale** → 88 + 140 + 50 + 150 = **428**. The count-up plays line by line: Silver! Two objectives done. The server board shows her **#2 in this server**. Her friend Leo is at 451.
7. **15:06** Throws 4–5: one 390, then a PERFECT at 97 m with 17 skips but missing the whale → 97 + 170 + 100 = **367**. Her best stays 428.
8. **15:06** Results: **"You beat 79% of players today!"** and *Silver · 2/3 objectives*. Rewards: Shells (+10% because she has VIP), a sticker, streak **Day 5** 🔥. Calendar: day 7 = **Keeper's Hat**.
9. **15:07** Teaser: *"Tomorrow: 🌬️ Wind Wednesday – Frisbee Stone."* She taps "Challenge Leo": "Beat 428!" Leo already has 451, so she decides to beat him tomorrow.
10. **15:07** Back on the beach with her own stone and upgrades. Total time: about 5 minutes.

### 5.11 Fairness and anti-cheat
- Everyone has identical gear and conditions, and the same 5 official throws. Nothing in the shop affects the score.
- The server runs the meters on its own clock and **simulates every throw from the player's two button timings**. It stores inputs, so the top 100 can be replayed and checked.
- Suspiciously perfect timing patterns are held for review before reaching the global board.

---

## 6. Retention and stimulation (why kids stay)

### 6.1 The first 30 seconds
| Time | What happens |
|---|---|
| 0:00–0:03 | Spawn at the water, stone in hand. No intro and no menus. One pulsing **HOLD** hand. |
| 0:05 | First throw. Beginner's hands make it GREAT. Skip melody, a Shells fountain, "+48 🐚". |
| 0:08 | **Guaranteed first discovery:** a goofy creature bursts out of the water ("NEW! Shrimpo Bananini"), flops onto the sand next to you and waves. |
| 0:12 | Second throw. Another of the server's players does a big throw nearby: a horn and their buoy. |
| 0:20 | **Level 2 fanfare.** "Arm upgrade unlocked!" The first upgrade is **free**, which teaches the button. |
| 0:25–0:30 | Third throw, visibly farther: "NEW BEST!" The Upgrades button glows: the next level is already affordable. |

**By 30 seconds:** 3 throws, a discovery, a level-up, an upgrade, a new best and another player's moment. No text tutorials.

### 6.2 Reward rhythm (targets to tune)
| How often | What |
|---|---|
| Every throw (about 6–8 s) | Shells + XP + the skip melody |
| About every 3 throws | a discovery, a beach event or a "NEW BEST" |
| Every 1–3 min early (slower later) | level-up with a reward |
| About every 5–10 min early | a new stone, upgrade tier or album page |
| About every 30–45 min | a new beach |
| Every 10 min | the **Beach Party** server event (§6.4) |
| Daily | Daily Challenge, streak, Tide Chest, new shop items |

Reward animations stay under about 10% of play time, and repeat reveals auto-shorten ([[Reward Moments and Celebrations]]).

### 6.3 Surprises (the "alive" beach)
Random beach events, free for everyone and never sold:
- **Seagull thief:** a seagull grabs your stone mid-flight and drops it far away. Usually that's a bonus, and it's always funny.
- **Whale surfaces:** bounce your stone off its back for ×2 Shells.
- **Golden wave:** the next 3 throws earn ×3 Shells, for everyone on that beach.
- **Message in a bottle:** it floats to a random player with a gift.
- **Treasure buoy:** whoever hits it pays out Shells to **the whole server**, so everyone cheers the hitter.
- **Crab parade:** walking crabs you can bonk for bonus Shells.

### 6.4 Social: playing together is more fun
- A **shared beach** where you see everyone's throws, splashes and discoveries.
- **Beach Party** every 10 minutes: 60 seconds of "most skips" or "hit the most hoops". **Everyone gets a reward**, and the top 3 get a crown for 10 minutes. It's light and fun, not a ranked mode.
- **Show-off moments:** a server announcement for Legendary+ finds, a rare creature on your shoulder, your hut on display, and victory emotes after PERFECT.
- **Friend boost:** +10% Shells per friend in the server (max +30%). This helps the co-play signal Roblox now ranks on.
- **Combo throws:** when two friends throw within a second of each other, both get a "Double Splash" bonus.
- **Quick duels** (from v2, kept): "throw-off" best of 3 for fun and bragging rights. No ranks.

### 6.5 Funny failures
- **PLONK** has a big comic sound, a fish face and a rotating list of jokes ("The ocean said no.").
- Bonking a crab or seagull gives a "BONK!" sticker and sometimes a bonus.
- A **Plonk counter** earns titles ("Plonk Rookie" → "Plonk Master" → "Lord of Plonk"). Failing is a collection too.
- Every throw, even a PLONK, pays a few Shells and XP. Nothing ever feels like wasted time.

### 6.6 Return hooks (few, strong)
1. **Daily Challenge + streak** (§5), the main one.
2. **Tide Chest:** fills with Shells while you're offline (capped at 8 h, upgraded by level). "Your Tide Chest is full!" on return.
3. **Shop rotation:** new cosmetics every day.
4. **Unfinished goals** always visible: the next upgrade price, the next album page, the next beach's level.
5. **Weekly content:** a new stone, cosmetics or event, every 1–2 weeks (the vault's cadence advice: small updates every 2–4 weeks, big ones every 2–3 months; we aim faster at launch).

---

## 7. UI: keep it clean

- **One soft currency (Shells) plus Robux.** No gems, tokens or tickets. Challenge rewards use Shells, stickers and set pieces.
- **HUD:** the Shells counter, a level bar, and **four buttons**: Upgrades, Stones, Album and Shop.
  - The Daily Challenge is a **place** (the pier), not a button.
  - The Tide Chest and Beach Hut are **objects on the beach**, not menus.
- The meter appears only while you hold.
- Offers live in the shop. At most one gentle offer card per session.
- Style: chunky, bright, cartoony, with thick outlines ([[Brainrot and Simulator UI Patterns]]). Big reward moments, calm screen the rest of the time.

---

## 8. Build plan (still prototype-first)

| Phase | Contents | Est. | Gate to continue |
|---|---|---|---|
| **P1 Prototype** | Sunny Cove, two-input throw + physics, grades/PLONK, juice, Shells, Arm/Spin/Grip, 8 discoveries, levels 1–10, one beach event | ~1.5 weeks | 5–10 testers: 30+ throws unasked, laughing at fails, "one more" |
| **P2 Launch build** | 3 beaches, 10 stones, 24 discoveries, Beach Hut, Daily Challenge (full §5), Beach Party, Tide Chest, shop + 20 cosmetics, Starter Pack, VIP, 2× Shells, 2 stone passes, Fast Learner, Shell bundles, boosts, private servers, analytics funnel | ~3–4 weeks | soft-launch gates below |
| **P3 Live** | beaches 4–5, Tide Pass, seasonal events, gifting, weekly cosmetics, rewarded ads once eligible, Legend Rank if needed | ongoing | real data |

**Soft-launch gates** from [[2026-12 Game Opportunity Research]]:
- First-play bounce: below 30%.
- D1 retention: at least 25%.
- D7 retention: at least 8%.
- Session length: at least 15 minutes.
- Payer conversion: at least 1.5%.
- Like ratio: at least 85%.

**Nothing gets published, spent or advertised without the owner's approval.**

Reuse from our code library: `GameServer` (saving, remotes), `Currency` (Shells), `Upgrades` (Arm/Spin/Grip), `Collection` (album) and `UIKit`. The rewards and receipt patterns are in the vault's worked builds.

---

## 9. Why this beats +1 Stone Skipping

| | +1 Stone Skipping (owner's playtest) | Skip Stone Sea v3 |
|---|---|---|
| Core action | strength +1 per second; watching numbers | every throw is two real inputs and a mini show |
| Progression | the number is the game | strong progression (upgrades, stones, beaches, levels) that **makes your throws better** |
| First 30 s | long intro, crowded screen | 3 throws, a discovery, a level-up and a free upgrade in 30 s |
| Surprises | few | discoveries, seagulls, whales, golden waves, treasure buoys, funny PLONKs |
| Social | side by side | Beach Party, shared server rewards, show-off huts, combo throws, friend boost |
| Daily return | codes, chests | a themed Daily Challenge with streak-only cosmetic sets and a global #1 banner |
| Monetization | (not researched) | 7 launch passes/products + a rotating cosmetics shop + a season pass later, with **no paid randomness** |

---

## 10. Honest risks

1. **Monetizing young players.** It earns well only if it stays trustworthy. One fake timer or pushy pop-up gets the game reported and downvoted. The rules in §4.2 are non-negotiable.
2. **Upgrades vs fairness.** Some kids will feel behind in normal play. The Daily Challenge, Beach Party (everyone gets rewards) and friend boosts soften that.
3. **The content treadmill.** A daily shop, weekly items and monthly sets need a steady stream of cosmetics. AI asset generation makes it possible, but it's ongoing work.
4. **A 3–4 week launch build is a lot.** P1 must prove throwing is fun first. If it isn't, nothing else here saves it.
5. **Revenue is uncertain** until real data exists. The §4.1 example is hypothetical, and ads need eligibility first.
6. **Competitor copying.** Our edge is the throw, the juice, the Daily Challenge community and faster updates.

Related: [[Decision - Next Game (2026-12)]] · [[2026-12 Game Opportunity Research]]
