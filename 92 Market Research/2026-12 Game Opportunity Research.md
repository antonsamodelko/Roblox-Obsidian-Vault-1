---
type: research
status: decision-ready
date: 2026-12-15
author: original (anton's studio, researched with Claude)
tags: [market-research, game-concepts, decision]
---
# Game Opportunity Research – December 2026

**Question:** Which Roblox game should a very small, AI-assisted team build next to maximize the chance of significant Robux revenue?

**Answer (TL;DR):**
- **Build [[#1. Snap Safari|Snap Safari]].** It's a non-violent "range → collect → passive income" photography game.
- **Runner-up to prototype:** [[#3. Word Bridge|Word Bridge]].
- **Third:** [[#5. Don't Drop the Cake|Don't Drop the Cake]].
- The full reasoning is in [[#8. Recommendation]]. The decision record is [[Decision - Next Game (2026-12)]].

> [!warning] How to read the numbers
> - Player counts come from Roblox's own posts and from trackers that read Roblox's public API (Statroblox, GGRecon). Trackers disagree on exact numbers, so treat them as snapshots.
> - **No game publishes its revenue.** Every per-game revenue figure online is modelled from player counts. None are used here as evidence.
> - Scores in §6 are our judgement, not measurements.

---

## 1. The platform in late 2026 (official data)

| Fact | Value | Source |
|---|---|---|
| Daily active users, Q3 2026 | 138M (−9% YoY, +12% QoQ). Hours ~34B (−15% YoY). | Roblox Q3 2026 shareholder letter |
| Monthly unique payers | 30M (−16% YoY). Bookings per payer +5%. | Q3 letter |
| Bookings, Q3 2026 | $1.70B (−12% YoY) | Q3 coverage of the letter |
| DevEx paid to creators, Q3 | $403M | Q3 letter |
| New games break through fast | ~40% of the weekly RFY top 100 (by impressions) were created in the last 3 months | Q3 letter |
| AI is now normal | >80% of the top 100 games used AI tools. *Break and Steal an Egg* and *Huss Valley* were "created almost entirely with AI" and reached the top 20. Roblox's prompt-to-game tool *Build* has 500K users and 70K published games. Daily MCP users up ~5x. | Q3 letter |
| Discovery algorithm (since 15 Jun 2026) | Recommended For You now uses **28-day retention**. "Most important" signals: play-through rate, **first-play bounce rate** (<60 s and 61–180 s), play days per user, playtime per user. "Important": intentional **co-play** days, qualified sessions, spend days, Robux spent. | Roblox newsroom, Jun 2026; Dubit summary of the DevForum post |
| Adults are the growth cohort | US 18–34 users are growing >50% YoY and monetize 50% higher than under-18s. **+42% DevEx** on spend from age-checked US 18+ players in eligible R15 games (from 8 Jun 2026). Under-18 share: O18 users are 29% of global age-checked DAU. | Roblox newsroom, Apr 2026; Q3 letter |
| Standout Games section | Prime Home placement for "novel" games, with a nomination form | Roblox newsroom, Apr 2026 |
| Ads | Rewarded video ads are open to all eligible creators (public game, >2,000 monthly unique visitors, no free-form user creation or AI interaction). Rewards must be developer products. | DevForum, Feb 2026 |
| Paid random items | Must be region- and age-gated (PolicyService). Odds must be disclosed. Restricted in several markets, including Brazil under-18 from March 2026. | Creator docs, DevForum |

**2026 Replay highlights** (Roblox, 15 Dec 2026):
- Top games by hours: Brookhaven RP, Steal An Egg, 99 Nights in the Forest, Blox Fruits, Adopt Me!.
- Fastest-growing genres by playtime: action, shooter, RPG.
- Four top games by CCU were created in Dec 2025–2026: +1 Speed Keyboard Escape, Escape Tsunami for Brainrots!, Kick a Lucky Block, Steal An Egg.
- Steal An Egg peaked above **14M CCU** eight weeks after launch.
- "Horror" searches are up 24%. Volleyball Legends is the #1 sports game. Soccer is predicted to keep trending into 2027 (Women's World Cup, Brazil).
- Players try ~18 new games a month.
- **Family co-play** is a stated 2027 prediction.

---

## 2. Thirty successful experiences

Ranked by **average concurrent players, 7 Aug – 14 Dec 2026** (Statroblox; peaks are the highest daily CCU in that window). ★ = launched in the last ~5 months.

| # | Game | Avg CCU | Peak | Core loop | Retention / progression | Monetization (observed) | Art | Build complexity |
|---|---|---|---|---|---|---|---|---|
| 1 | Steal An Egg ★ (Jul 2026) | 1,265,519 | 14,293,524 | steal eggs → hatch pets → pets pay income → upgrade, rebirth | passive income, rebirth, social theft | rewarded ads to hatch faster (Bloomberg), passes, products | bright cartoony | low–medium |
| 2 | Brookhaven RP | 369,228 | 721,500 | free-form town roleplay | social, houses, vehicles | premium vehicles/houses passes | clean semi-realistic | medium |
| 3 | Murder Mystery 2 | 327,401 | 2,241,381 | short social-deduction rounds | weapon-skin collection, trading | skins, seasonal events | classic low-poly | low–medium |
| 4 | Blox Fruits | 286,725 | 2,241,416 | anime RPG grind, fruits, bosses | levels, rare drops, raids | fruits, passes | anime | high |
| 5 | Anime Pixel Legends ★ (5 Nov 2026) | 281,315 | 1,535,223 | anime hero collecting and gear (fan wikis) | heroes, value list, fast updates | (not verified) | pixel/anime | medium–high |
| 6 | Adopt Me! | 258,977 | 2,074,446 | raise and trade pets | limited events, trading | pets, eggs, events | cute cartoony | high (live ops) |
| 7 | 99 Nights in the Forest | 198,776 | 2,148,307 | co-op survival over 99 nights | classes, co-op | classes/items | stylized | medium–high |
| 8 | RIVALS | 170,694 | 678,992 | 1v1–5v5 shooter duels | skill, cosmetics | weapon skins | clean stylized | medium–high |
| 9 | Throw Food For Animals ★ | 145,912 | 2,465,648 | throw far → attract animals → animals earn → better food, throw training | distance stat gates zones, collection | passes, products | cartoony | **low** |
| 10 | +1 Speed Keyboard Escape (Dec 2025) | 142,558 | 5,545,040 | walk = +1 speed → clear keyboard-themed stages | rebirths, stages | codes, boosts | simple themed | **low** |
| 11 | Steal a Brainrot | 139,252 | 2,047,773 | steal brainrots → base income | rebirth, social theft, live events (12.8M CCU concert record) | passes, products | meme | low–medium |
| 12 | Snipe For Animals ★ (Nov 2026) | 124,344 | 1,165,050 | snipe animals at range → pen → cash → better rifle and Range | range gates biomes, Equip Best | x2 Cash 99 R$, x2 Scope 149 R$ | cartoony | **low** |
| 13 | Jujutsu Shenanigans | 119,958 | 696,837 | anime battlegrounds PvP | mastery, characters | cosmetics/passes | anime | high |
| 14 | Fish It! | 86,115 | 215,837 | fish → collect → sell → better rods | collection, events, co-play title (Replay) | rods/boosts | cartoony | medium |
| 15 | Hyper Realistic Ragdoll ★ | 83,885 | 201,332 | physics ragdoll chaos | sandbox, social clips | — | realistic-ish | medium |
| 16 | Dandy's World | 79,278 | 797,261 | co-op horror runs | characters, seasons | characters | stylized toon horror | high |
| 17 | Fisch | 78,461 | 747,600 | fishing RPG | rods, bestiary, events | boosts, passes | stylized | medium–high |
| 18 | Pet Simulator 99 | 76,068 | 281,852 | pet RNG collection | huge index, trading | heavy (eggs, boosts) | cartoony | high |
| 19 | Dress To Impress | 67,129 | 542,448 | fashion round + voting | cosmetics, social | VIP, items | stylized fashion | medium |
| 20 | Break and Steal an Egg ★ | 66,176 | 1,309,459 | pickaxe eggs, steal, base income | upgrade pickaxe, rebirth | — | cartoony | low; **built almost entirely with AI** (Q3 letter) |
| 21 | Animal Hospital (Anomaly) | 61,004 | 570,255 | cozy job + anomaly horror | chapters, co-op (Replay co-play list) | — | stylized | medium |
| 22 | Forsaken | 57,532 | 382,358 | asymmetric horror | killers/survivors, skins | skins | stylized | high |
| 23 | Ride A Pet ★ | 50,053 | 1,557,097 | find eggs → hatch → ride faster mounts → rarer eggs | speed stat, mutations, rebirth, shared mount | — | cartoony | low–medium |
| 24 | Volleyball Legends | 42,876 | 201,280 | anime-style volleyball | styles, ranked | style spins/passes | anime | medium–high |
| 25 | DONT SPLASH ★ (Oct 2026) | 40,562 | 167,215 | quiet liminal "poolrooms" horror, 10-player servers | short runs, tension | — | liminal realism | medium |
| 26 | Illegal Soccer ★ (Aug 2026) | 39,289 | 81,475 | chaotic soccer | — | — | stylized | medium |
| 27 | Huss Valley ★ (Aug 2026) | 37,342 | 174,802 | tag arena: caught runners join the chasers | gems, abilities | — | simple | low; **built almost entirely with AI** |
| 28 | Survive Your Ideas ★ (Oct 2026) | 28,012 | 107,915 | a random "writer" types a word → it becomes a hazard for everyone | cash, Meta Words, spins | spins | simple | low–medium |
| 29 | Kick a Lucky Block (2026) | 22,439 | 532,794 | kick lucky blocks for rewards | — | — | simple | low |
| 30 | Sell Fries! [Anomaly] ★ | 22,146 | 112,040 | cozy fry shop by day, anomaly at night | chapters | — | cozy stylized | low–medium |

**Fast risers on the GGRecon list** (visits/day for games launched since 1 Sep, snapshot 2 Nov 2026), not in the table above:
- **Backseat Rally:** 2.1M/day, two-player rally where one drives and one calls the pace notes.
- **RoWorld:** 2.25M/day, 55-player territory strategy.
- **Cat Battles:** 3.9M/day, cat sumo PvP.
- **Turbo Soccer:** 3.1M/day, car soccer aimed at Brazil and LatAm.
- **Fake an Egg:** counter-programming against the egg-stealing games.
- **Kukirin Life** and **Bike Universe:** scooter and bike sims.
- **+1 Spider Arm:** a +1 incremental with a 97% like ratio.

Also rising (Statroblox): Throw An Egg Into Space, Shoot Arrows For Animals, Jump for Animals!, Climb For Animals Eggs, Draw Me!, Speed Draw!, Build an AI, Chop a Tree and Grow an Egg.

---

## 3. What the winners have in common

1. **One verb, one number, one map:**
   - Throw / snipe / walk / kick, and a single stat that grows (distance, range, speed). That stat **gates the next zone**.
   - New players understand it in under 30 seconds. That matters because first-play bounce rate is now a top signal.
2. **Collect → passive income → upgrade the verb:**
   - Throw Food, Snipe, Shoot Arrows, Jump and Climb "For Animals", plus Steal An Egg and Ride A Pet.
   - Animals or pets you collect earn money while you do the main action, and the money upgrades the action.
3. **Rebirth plus a "+1" curve:** cheap long-term retention. Every top incremental has it.
4. **Social pressure or co-op:**
   - Stealing (Steal An Egg/Brainrot), or a counter-game (Fake an Egg).
   - Co-op dependence (99 Nights, Backseat Rally, Dandy's World).
   - Co-play is an explicit algorithm signal.
5. **A viral hook visible in one clip or thumbnail:**
   - Stealing an egg while parents chase you.
   - A word becoming a tsunami.
   - A 10-person silent pool.
6. **AI-built games already win:** two top-20 games were "almost entirely" AI-built. Speed of execution beats polish in the incremental genres.
7. **Art is simple, bright and readable on phones.** Only the RPG, shooter and horror leaders need high-fidelity art.

Typical monetization in this tier:
- 2x currency / 2x stat passes (99–149 R$ class).
- Auto-collect / auto-action passes.
- Luck boosts and skip-timers as developer products.
- **Rewarded video ads** (Steal An Egg uses them to hatch faster).
- Seasonal limited cosmetics.

---

## 4. Where the opportunities are (and aren't)

| Space | Evidence | Read |
|---|---|---|
| Steal-a-thing base games | #1 game of 2026, plus many clones (Break and Steal an Egg, Fake an Egg, Steal with Spider Arms) | **Saturated.** AI makes clones cheap, and the leader has a huge head start. Avoid copying; borrow the passive-income mechanic only. |
| "Action For Animals" range-collectors | Throw Food (2.47M peak), Snipe (1.17M peak in 19 days), Shoot Arrows, Jump, Climb, Throw An Egg Into Space | **Hot, young and still expanding.** Every entry so far is aggressive (snipe, shoot) or generic (throw). A **non-violent, family- and ads-friendly** twist with a strong collection index is open. |
| "+1" incrementals | +1 Speed Keyboard Escape 5.5M peak, +1 Spider Arm, +1 Venom | Proven but formulaic. Fine as a *component*, weak as a whole identity. |
| Typed-word / prompt party games | Survive Your Ideas (28K avg), Draw Me!, Speed Draw! | **Underserved.** Novel enough for Standout Games, very streamable, and only a handful of entries. |
| Co-op for two (friends, siblings, parent + child) | Backseat Rally 2.1M visits/day; Roblox predicts family game night; co-play is an algorithm signal | **Underserved.** Most hits are solo-with-others, not truly co-op. |
| Cozy job + anomaly | Animal Hospital (570K peak), Sell Fries!, Scary Shawarma Kiosk (56M "shawarma" searches) | Growing fast and filling up. It needs constant story content, which hurts 28-day retention unless it's paired with progression. |
| Ragdoll / physics comedy | 12 of 127 new games had "ragdoll" in the title; Hyper Realistic Ragdoll 84K avg | Crowded and drifting gory. A non-gory physics *goal* (carry, balance) is open. |
| Soccer | 3 of top-4 sports games; Illegal Soccer, Turbo Soccer aimed at LatAm; Women's World Cup in Brazil, summer 2027 | A timely window. Competitive soccer is hard; a soccer **incremental** is easy. |
| Adult (18+) novel, high-fidelity games | +42% DevEx, Standout Games, a 50% higher-monetizing cohort | The most money per player, but **high fidelity and R15 depth don't suit a tiny team yet**. Revisit after the first hit. |

Platform risks for any choice:
- DAU and bookings fell year over year in Q3. Spending per payer rose, so fewer people are paying more each.
- The algorithm now punishes games that win the click but don't keep players for 28 days.
- Paid random items are restricted in several regions. **Eggs bought directly with Robux are a compliance risk.** Sell boosts and passes, not paid rolls.

---

## 5. Ten original concepts

Each concept borrows a *proven mechanic* and adds an *original theme or twist* ("evolution beats revolution"). It doesn't clone a specific game.

### 1. Snap Safari
**Pitch:** You're a wildlife photographer. Point, zoom, snap.
- Better lenses reach farther, wilder zones (savanna → jungle → glacier → volcano → sky islands).
- Each photo is scored for **distance, framing and action** (jumping, sleeping, fighting, rare shiny variant). Your best shot of each creature fills the **Album** (index).
- Your Gallery earns "views" (passive income) from every photo on display. Spend it on lenses, tripods (steadier), film (faster shots) and a guide jeep.
- **Rebirth** = "Publish a book": you keep a permanent multiplier.
- **Co-op twist:** a friend can throw bait to make a creature do a rare pose, and both of you get the shot.

**Why:** It's the hottest young loop ("___ For Animals": range stat → zones → collect → passive income) with a **non-violent, family- and ads-friendly** theme nobody has taken. The Album gives 28-day retention, and screenshots are naturally shareable.

### 2. Skip Stone Sea
**Pitch:** Skip a stone across a lake. Every bounce can splash a sea creature into your aquarium. Skip count and distance unlock deeper waters, and the aquarium earns income. Train your arm, buy better stones (flat, golden, meteor). **Why:** a throw-distance loop with a calm, satisfying physics hook. Simpler than Snap Safari but less deep.

### 3. Word Bridge
**Pitch:** The water rises every round. Type words from your **vocabulary** to make objects appear ("ladder", "balloon", "trampoline", "boat"…) and survive or reach the top. Rare words are discovered in word packs you earn by playing (collection), and words combine ("fire" + "balloon" = hot-air balloon). Rounds have 4–12 players, with cooperative and chaos modes. **Why:** typed-word games are viral and underserved (Survive Your Ideas). Words come from a fixed list with autocomplete, so there's **no free-form text** (safe, ad-eligible). Our AI mesh pipeline can produce the 100+ object library cheaply.

### 4. Night Shift: Lost & Found
**Pitch:** By day you run a theme park's lost-and-found desk: match items to visitors' descriptions (a fast deduction puzzle). By night, some items are *anomalies*; spot them before they move. Four-player co-op. **Why:** it rides the cozy-job + anomaly + horror-search trend with an original premise. **Risk:** it's content-hungry.

### 5. Don't Drop the Cake
**Pitch:** Carry an ever-taller wobbling stack of cakes through a ragdoll obstacle course to the party. Stack height multiplies the payout, and you upgrade balance, shoes and trays. Bad falls are hilarious; passing the stack to a friend gives co-op bonuses. **Why:** the ragdoll/physics trend with a *non-gory goal*, a huge fail-clip potential, and a one-line pitch.

### 6. Freekick Frenzy
**Pitch:** A soccer free-kick incremental. Every kick adds +1 power or curve, so you can bend the ball around ever-bigger defender walls and past boss keepers in bigger stadiums. You collect original player cards, and the timing targets the 2027 Women's World Cup (Brazil) and LatAm audiences. **Why:** the soccer trend plus the +1 formula, simple to build. **Risk:** sports audiences churn after the event.

### 7. Duo Dig
**Pitch:** Two players run one drill rig: one steers, one sorts ore and repairs. You go deeper for rarer minerals and upgrade the rig; solo players get an AI buddy. Depth leaderboards. **Why:** true co-op (an algorithm signal and a Roblox prediction) with a simple incremental core. **Risk:** two-player dependence makes the first session harder.

### 8. Pillow Fort Siege
**Pitch:** Build a pillow fort with friends or family. At night silly (non-scary) "tickle monsters" attack in waves; survive, earn fluff, unlock fort parts. **Why:** fits the family co-play prediction. **Risk:** building systems take longer to make, and the theme skews young.

### 9. Scooter Pizza Rush
**Pitch:** Deliver pizzas through a city on a scooter: tips, wheelie tricks, speed upgrades, collectible scooters. **Why:** it rides the scooter and bike wave (Kukirin Life, Bike Universe). **Risk:** vehicle physics and a city map are heavy work, and the space is filling.

### 10. Frontier Nations (18+)
**Pitch:** A 40-player real-time territory strategy game with a novel, higher-fidelity look, targeting the 18+ cohort's +42% DevEx. **Why:** RoWorld's growth and the adult cohort are both real. **Risk:** far too complex for a tiny team's first game. It's listed as a benchmark.

---

## 6. Scores

1–10, **higher is always better**. Competition 10 = little competition. Difficulty 10 = easiest to build. AI fit 10 = our toolchain does most of the work: templates, Systems, Studio MCP, AI mesh generation, Blender.

| Concept | Market opportunity | Competition | Dev difficulty (ease) | Retention | Monetization | AI fit | **Total /60** |
|---|---|---|---|---|---|---|---|
| **Snap Safari** | 9 | 6 | 8 | 8 | 8 | 9 | **48** |
| **Word Bridge** | 7 | 8 | 6 | 8 | 7 | 8 | **44** |
| Skip Stone Sea | 7 | 5 | 8 | 6 | 7 | 9 | 42 |
| **Don't Drop the Cake** | 7 | 7 | 7 | 6 | 6 | 8 | **41** |
| Freekick Frenzy | 7 | 6 | 7 | 6 | 7 | 8 | 41 |
| Duo Dig | 6 | 8 | 6 | 7 | 7 | 7 | 41 |
| Pillow Fort Siege | 6 | 8 | 5 | 7 | 6 | 6 | 38 |
| Night Shift: Lost & Found | 7 | 5 | 6 | 5 | 5 | 7 | 35 |
| Frontier Nations | 7 | 7 | 2 | 8 | 8 | 3 | 35 |
| Scooter Pizza Rush | 6 | 5 | 5 | 6 | 6 | 6 | 34 |

Ties at 41: Cake is third because it has the strongest viral clip potential of the three and the cheapest first playable. Freekick depends on a 2027 event window. Duo Dig's two-player dependence raises first-session bounce risk.

Why Skip Stone Sea (42) is not in the top three despite outscoring Cake: it's a thinner version of Snap Safari's loop in the same niche. Building both would compete with ourselves. Don't Drop the Cake covers a *different* trend (physics comedy), which spreads risk.

---

## 7. First playable version: scope and time

Estimates assume one person directing AI agents on this workstation, reusing the GameServer, Upgrades, Rebirth, Collection and UIKit systems already built and tested. "Days" are focused working days. Everything is tested privately; nothing is published without the owner's approval.

| Concept | First playable (internal test) | Content | New systems | Estimate |
|---|---|---|---|---|
| Snap Safari | 2 zones, 16 creatures + 4 shiny variants, 3 lenses, Album, Gallery income, rebirth, 2 passes, rewarded-ad hook | creatures via `generate_mesh` (segmented for animation), zones via AI material and procedural models | camera aim/zoom/shutter, photo scoring, creature wandering AI, Album UI, ad reward | **10–14 days** to first playable; +2–3 weeks for a soft-launch build (5 zones, 40 creatures, onboarding, analytics) |
| Word Bridge | 1 map, rising-water round loop, 40 words → objects, vocabulary collection, 2 modes | 40 objects via AI meshes plus physics tuning | word input with autocomplete from a fixed list, object spawner, round manager, combinations | **14–20 days** |
| Don't Drop the Cake | 1 course, stack physics, payout by height, 3 upgrade lines | course parts, cake stack meshes | stack balance physics, ragdoll fall, course checkpoints | **10–15 days** |

Soft-launch gates before spending real effort on growth, measured in Creator Analytics on a private/limited release:
- First-play bounce under 60 s: **below 30%**.
- D1 retention: **≥ 25%**.
- D7 retention: **≥ 8%**.
- Average session: **≥ 15 min**.
- Payer conversion: **≥ 1.5%**.
- Like ratio: **≥ 85%**.

These targets are our own estimates for this genre, not published Roblox benchmarks. Refine them after the first test.

---

## 8. Recommendation

### Top three

1. **Snap Safari (48)**
   - The only concept that combines the **hottest proven young loop** (Throw Food For Animals 2.47M peak; Snipe For Animals 1.17M peak within 19 days of launch) with an **open angle**: every current entry throws, shoots or snipes.
   - Photography is non-violent. That widens the audience to families and younger players and keeps the game ad-eligible, and the Album is a natural 28-day retention hook.
   - It's mostly built already: our Collection template gives the index, passive income and egg-free collection, and Upgrades and Rebirth already exist.
   - **Viral hook:** "rate my photo" screenshots and rare-creature hunts make thumbnails and YouTube clips by themselves.
2. **Word Bridge (44)**
   - The most **novel** concept, so it's the best Standout Games candidate. The typed-word format is proven (Survive Your Ideas) but has few competitors.
   - Rounds are made to be streamed.
   - It's riskier: object physics need balancing, and fun depends on the word list. It's the best *second* game, or a 3-day prototype run in parallel.
3. **Don't Drop the Cake (41)**
   - It catches the ragdoll/physics wave without the gore, and fail clips spread themselves.
   - Retention is thinner, so it needs strong upgrade and cosmetic loops. It's a good low-cost bet if the first two stall.

### Overall winner: **Snap Safari**

It has the best ratio of evidence to effort. The loop is validated by several 1M+ peak games launched in the last three months. Our toolchain covers most of the work, so the first playable is about two weeks away. The non-violent photography twist gives it its own identity, and both the 28-day algorithm and parents favour it.

**Main risks and mitigations:**

| Risk | Mitigation |
|---|---|
| The "For Animals" wave could cool before launch | Ship the first playable fast (≤ 2 weeks), soft-launch, and judge on the gates in §7. Not on hope. |
| Clones of us | Win on the photo-scoring feel, the creature behaviours (rare poses) and weekly Album seasons. |
| Monetization compliance | No Robux-bought random rolls. Sell lenses, boosts, auto-snap and Album pages. |

**Before committing:** build a **3-day greybox** of Snap Safari (one zone, six creatures, camera and scoring) and a 3-day greybox of Word Bridge. Playtest both privately, then decide. That costs about a week and protects the bigger investment.

---

## Sources

Official:
- Roblox Newsroom, *The 2026 Roblox Replay* (15 Dec 2026): https://about.roblox.com/newsroom/2026/12/the-2026-roblox-replay-what-players-searched-wore-and-watched-and-what-comes-next
- Roblox Newsroom, *Optimizing Discovery* (15 Jun 2026): https://about.roblox.com/newsroom/2026/06/optimizing-discovery-great-games-reach-millions-players-roblox
- Roblox Newsroom, *Over-18 games, +42% DevEx* (30 Apr 2026): https://about.roblox.com/newsroom/2026/04/roblox-fuels-high-fidelity-games-over-18-players-increases-qualifying-devex-rate-42
- Roblox Q3 2026 shareholder letter (SEC exhibit 99.1): https://www.sec.gov/Archives/edgar/data/1315098/000162828026068235/ex991-q32026earningsshar.htm
- Roblox Q2 2026 shareholder letter: https://s27.q4cdn.com/984876518/files/doc_financials/2026/q2/Roblox-Q2-2026-Earnings-Shareholder-Letter.pdf
- DevForum, *Rewarded Video ads available to all eligible creators*: https://devforum.roblox.com/t/rewarded-video-ads-are-now-available-to-all-ads-eligible-creators/4063278
- Creator docs, content maturity and paid random items: https://github.com/Roblox/creator-docs/blob/main/content/en-us/production/promotion/content-maturity.md
- Creator docs, *Monetize your games*: https://create.roblox.com/docs/monetize-experiences

Data trackers and press:
- Statroblox, *Top 100 Roblox games of 2026* (Aug 7 – Dec 14): https://statroblox.com/top-100/2026
- GGRecon, *10 fastest-growing new Roblox games (Nov 2026)*: https://www.ggrecon.com/articles/fastest-growing-new-roblox-games-november-2026/
- Dubit, *What makes a new Roblox game take off?*: https://dubit.io/library/what-makes-a-new-roblox-game-take-off
- Bloomberg, *Roblox hit Steal An Egg tests company's advertising strategy* (18 Nov 2026): https://www.bloomberg.com/news/articles/2026-11-18/roblox-hit-steal-an-egg-tests-company-s-advertising-strategy
- Q3 coverage (bookings, payers): https://en.shiftdelete.net/roblox-q3-earnings/ , https://tradune.com/earnings/roblox-q3-2026/

Per-game detail (fan wikis and guides; secondary):
- Throw Food For Animals: https://bloxbuzz.com/roblox-games/throw-food-for-animals
- Snipe For Animals: https://snipeforanimals.org/
- Huss Valley: https://beebom.com/huss-valley-beginners-guide/
- Survive Your Ideas: https://allthings.how/survive-your-ideas-starter-guide-how-writer-turns-and-hazards-work/
- Ride A Pet: https://beebom.com/ride-a-pet-wiki/
- +1 Speed Keyboard Escape: https://www.pcgamesn.com/speed-keyboard-escape/codes
- Anime Pixel Legends: https://anime-pixel-legends.fandom.com/wiki/Update_Log
- Steal An Egg: https://bloxinformer.com/wikis/steal-an-egg/
- Speed Draw! / Draw Me!: https://www.roblox.com/games/7074772062/Speed-Draw , https://www.roblox.com/games/80898524797320/Draw-Me

**Not verified:**
- Revenue for any individual game.
- Monetization details for games marked "—" in the table.
- Anime Pixel Legends' exact genre.

Facts about long-running games (Brookhaven, MM2, Blox Fruits, Adopt Me!, RIVALS and others) come from general knowledge of their well-documented designs. Their player counts come from Statroblox.
