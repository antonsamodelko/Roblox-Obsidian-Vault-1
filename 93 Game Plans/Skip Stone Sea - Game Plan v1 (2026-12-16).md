---
type: game-plan
status: draft (awaiting owner approval)
date: 2026-12-16
working_title: Skip Stones for Brainrots
tags: [game-plan, brainrot, simulator, incremental, skip-stone]
---
# Skip Stone Sea – full game plan (brainrot edition)

> **In one line:** skip a stone across the sea. Every bounce can **splash a brainrot out of the water**. Catch it, put it on your dock, and it earns money every second. Throw farther, reach crazier seas, and splash rarer brainrots.

Built from these vault notes:
- [[2026-12 Game Opportunity Research]] (concept #2)
- [[Brainrot Games Roundup]]
- [[Teardown - Escape Tsunami for Brainrots]]
- [[Viral Game Anatomy - Hooks, Loops and Timing]]
- [[Brainrot and Simulator UI Patterns]]
- [[Voxel and Brainrot Model Style]]
- [[UI Animation and Juice]]
- [[Reward Moments and Celebrations]]
- [[Rarity Ladders and Drop Pacing Math]]
- [[Progression and Pacing Design]]
- [[Simulator Game Design]]
- [[Ads and Rewarded Video]]
- [[Skill - Roblox Monetization Compliance]]

---

## 1. Is it already taken? (checked 2026-12-16)

| Game                                                  | What it is                                                                                                                                                       | Threat                                                                         |
| ----------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **+1 Stone Skipping** (Meow Labs, created 2026-09-05) | Throw a stone; +1 Skill per bounce; 5 zones (Palm Beach → Frost Lake); pets from eggs; rebirth. Peak ~138K players (Bloxg, Oct 2026), 80M+ visits (Roblox page). | **High.** It owns "stone skipping" as a search term and as a "+1" incremental. |
| Skip A Stone                                          | Small (~53K visits).                                                                                                                                             | Low                                                                            |
| Escape Tsunami for Brainrots                          | Collect brainrots, bank them for $/s, dodge waves. Peak ~5M (Jan 2026).                                                                                          | Same audience, different verb.                                                 |
| MemeReef Brainrots                                    | Underwater fishing collection. Little data.                                                                                                                      | Medium: closest "sea + brainrot" idea.                                         |

**Conclusion:** a plain stone-skipping +1 game would be a late clone and would lose. The twist that makes this one different is: **bounces splash brainrots out of the water, and they become your income.** +1 Stone Skipping's reward is a number (Skill) plus pets from eggs. Ours is *the thing you hit*, flying out of the water with a rarity reveal. That's the clip and the thumbnail.

Rules we follow from the vault:
- One new verb, visible in the thumbnail.
- **Invent our own brainrot roster.** The famous Italian-brainrot characters are other people's IP.
- Don't use "+1" in the title; that family is crowded.

---

## 2. The purpose (why players keep playing)

1. **Short term (seconds):** "How many bounces will I get? What will splash out?" Every throw is a small lottery that you influence with skill.
2. **Mid term (minutes):** fill your dock with better brainrots so the $/s number keeps climbing, and buy the next upgrade.
3. **Long term (days):** reach the next sea, complete the **Brainrot Index**, hunt rare mutations (Gold, Diamond, Rainbow…), and rebirth for multipliers.
4. **Social:** everyone in the server throws on the same sea. Legendary splashes are announced to the whole server. A longest-throw board, and friends who boost each other.

---

## 3. Core loop

```text
 THROW (hold → release on the timing ring)
   │  stone skips: each bounce = +$ and a SPLASH roll
   ▼
 SPLASH! a brainrot flies out → rarity reveal ("GOLD SHRIMPO · Rare · +$126/s")
   │  it lands on your DOCK (base slots)
   ▼
 DOCK earns $/s for every brainrot placed (even while you're throwing)
   │
   ▼
 SPEND: Arm (distance) · Stone (more bounces) · Luck · Dock slots
   │
   ▼
 FARTHER throws reach the NEXT SEA (rarer brainrots) ──► REBIRTH (×money, keeps the Index)
```

**Skill element:** a ring shrinks on release.
- **Perfect** = +2 bounces and a "PERFECT!" pop.
- **Good** = +1 bounce.
- Easy to learn, and it makes every throw feel like *your* throw, not a button press.

---

## 4. Fast progress: the first 10 minutes

| Time | What happens |
|---|---|
| 0:05 | You spawn on a dock facing the sea. A big pulsing **THROW** button and a hand icon. No text tutorial. |
| 0:10 | First throw. **Guaranteed splash** of a Common brainrot, with a full reveal animation. It drops onto your dock: `+$1/s`. |
| 0:30 | Money is enough for the first upgrade. The button bounces and glows green. |
| 1:00 | First Uncommon (pity guaranteed by throw 8). |
| 2–3 min | Dock slots full: first "replace the weakest?" choice. |
| ~5 min | First **sea gate** reached: "FIZZY LAGOON UNLOCKED", with a wipe transition and a new colour of water. |
| ~10 min | First Rare+, first mutation chance, rebirth button visible as a **goal** (greyed out with a progress bar). |

The next goal is always on screen: the next upgrade price, the next sea's distance marker floating on the water, and the rebirth bar.

---

## 5. Content (first playable)

### Seas (zones) – distance gates
| # | Sea | Look | Unlock |
|---|---|---|---|
| 1 | **Pebble Pond** | green grass, blue water, studs everywhere | start |
| 2 | **Fizzy Lagoon** | soda-pink water, bubbles | 150 studs |
| 3 | **Noodle Ocean** | ramen-broth water, floating noodles | 600 studs |
| 4 | **Lava Lake** | orange glow, stone splashes flames | 2,500 studs |
| 5 | **Space Sea** | starfield water, low-gravity bounces | 10,000 studs (post-MVP) |

Each sea's markers float on the water. The stone flies *through* seas: a long throw starts in sea 1 and ends in sea 3, so better throws reach rarer water mid-throw.

### Brainrots (original roster, ~24 for MVP)
Sea food × silly object × meme energy. Examples (all original):
- **Shrimpo Bananini** – a shrimp in a banana peel.
- **Toasty Tunacado** – a tuna wearing avocado toast.
- **Jellyjet Wobblino** – a jellyfish with a jetpack.
- **Crabbo Sneakerossi** – a crab in giant sneakers.
- **Octo Pizzaroni** – an octopus tossing pizzas.
- **Sir Clam Spaghetto** – a clam with a spaghetti mustache.
- **Puffer Bombastico** – an inflating pufferfish.
- **Sharkuccino** – a shark in a coffee cup.

Each sea has 6 brainrots across rarities, and the top sea has a Secret.

### Rarity ladder (vault colours)
| Tier | Colour | Base $/s | Splash odds in its home sea | Reveal |
|---|---|---|---|---|
| Common | grey `#B0B0B0` | 1 | 62% | 0.4 s pop |
| Uncommon | green `#55D45A` | 4 | 25% | 0.7 s + colour wash |
| Rare | blue `#3D8BFF` | 15 | 9% | 1.2 s + particles |
| Epic | purple `#A64DFF` | 60 | 3% | 2 s + banner + FOV punch |
| Legendary | gold `#FFB020` | 250 | 0.9% | 3.5 s + flash + server announcement |
| Mythic | red `#FF3B5C` | 1,000 | 0.1% | 5 s + world dims, HUD hides |
| Secret | rainbow stroke | 5,000 | event or Space Sea only | 6 s, full show |

Odds above sum to 100% per sea. Pity: a guaranteed Rare by 40 splashes and an Epic by 150. Numbers are starting points; tune them with the pacing maths in [[Rarity Ladders and Drop Pacing Math]] (median and p90 waits, not averages).

### Mutations (same model, new material + particles)
| Mutation | Multiplier | Chance |
|---|---|---|
| Gold | ×1.5 | 1 in 20 |
| Diamond | ×2 | 1 in 75 |
| Rainbow | ×5 | 1 in 500 |
| Lava | ×3 | Lava Lake only |
| Galaxy | ×10 | events only |

Never model a mutation separately: it's a material swap plus particles ([[Voxel and Brainrot Model Style]]).

---

## 6. Upgrades and economy

| Upgrade | Effect | Cost curve |
|---|---|---|
| **Arm** | +distance per throw | 10 × 1.35ⁿ |
| **Stone** | +1 base bounce (pebble → flat stone → golden → meteor) | tier unlocks: 50 / 2K / 80K / 3M |
| **Luck** | +rarity weight (shown live in the odds panel) | 100 × 1.6ⁿ |
| **Dock Slots** | +1 slot (start 6, max 30) | 75 × 1.5ⁿ |
| **Splash Chance** | +% chance per bounce (start 35%) | 40 × 1.45ⁿ |

- **Money per bounce:** a small instant payout, so every throw pays something. Most money comes from the dock's $/s.
- **Rebirth:** cost starts at 25K and grows ×4.
  - Gives a permanent **money ×1.5 per rebirth**, a bigger dock and new rebirth-only stones.
  - **Resets:** money, Arm, Luck and Splash.
  - **Keeps:** the Index and the best 3 brainrots ("Hall of Fame"), so the reset doesn't feel like losing everything.
- **Pacing goal** (from [[Progression and Pacing Design]]): time per step rises slowly, then drops at each new sea and rebirth (a sawtooth).
- Every number lives in `Config.luau`.

---

## 7. Look and feel (the "brainrot" style)

**Art (matches the reference screenshot):**
- Lego-stud / voxel world: bright grass, checker-stud ground, chunky blocky cliffs and saturated water.
- Brainrots are voxel or low-poly flat-shaded models, 4–8 studs tall, with 8–16 colours each and a clear silhouette. They're made with our AI mesh tools (`generate_mesh`) and the voxel Blender script in [[Voxel and Brainrot Model Style]].
- Every placed brainrot has an **overhead tag**: name, rarity colour and `+$X/s` in green ([[Brainrot and Simulator UI Patterns]], Luau already in the vault).

**UI:**
- Fonts: Fredoka One / Luckiest Guy, with a thick black outline on every number.
- Top: the cash pill with a big green `$X/s` under it. Left: Shop, Index, Rebirth, Upgrades. Bottom centre: a huge **THROW** button.
- Buttons squash on press, panels pop open with Back-Out easing, and numbers count up ([[UI Animation and Juice]] timings).
- Rarity cards use gradients, plus a rotating rainbow stroke for Secret.

**Stimulating effects (the dopamine layer):**
- **Every bounce:** a splash ring, a water burst, a `+$` number popping off the stone, and a rising "skip" sound pitch (bounce 1 → 10 climbs the scale).
- **A splash reveal**, scaled to rarity (table in §5): god rays, confetti and a big outlined name like **"GOLD SHRIMPO"**.
- **The brainrot's flight:** it arcs from the water back to your dock and lands with a squash-and-bounce, coins bursting out.
- **Perfect throw:** a slow-mo frame, a "PERFECT!" stamp and a screen-edge glow.
- **New sea reached:** the water colour wipes, a banner shows, and a short camera pull-back.

**Budgets:**
- Reveal time stays under 10% of playtime, and repeat reveals get an auto-skip ([[Reward Moments and Celebrations]]).
- A flashing/shake comfort toggle in settings.
- Mobile-first: effects cut back on low-end devices ([[Juice on a Budget - Mobile and Low-End]]).

---

## 8. Social and retention hooks

- **Shared sea:** up to 8 players throw side by side, so you see others' giant throws and their brainrots flying.
- **Server announcements** for Legendary+ ("Lucas splashed a MYTHIC Octo Pizzaroni!").
- **Longest throw** and **richest dock** leaderboards (server + global).
- **Friend boost:** +10% money per friend in the server (max +30%), which helps the co-play signal.
- **Events every 30 minutes:**
  - **Golden Hour:** Gold mutation ×5.
  - **Brainrot Storm:** splash chance ×2 and wild weather.
  - A countdown banner keeps people in the server.
- **Daily reward streak** and 3 daily quests ("splash 5 Rares", "get 3 Perfects").
- **Index rewards:** completing a sea's page gives a permanent +10% money.
- Weekly updates: a new brainrot or mutation every week.

---

## 9. Monetization (compliant, no paid random)

| Type | Item | Price idea |
|---|---|---|
| Game pass | 2× Money | 149 R$ |
| Game pass | Auto Throw (throws for you at "Good" timing, never auto-Perfect) | 199 R$ |
| Game pass | +6 Dock Slots | 99 R$ |
| Game pass | VIP (chat tag, +10% money, VIP dock skin) | 249 R$ |
| Dev product | 30-min Money Boost ×2 | 39 R$ |
| Dev product | Skip to next sea's stone tier | varies |
| Rewarded ad | Free 10-min ×2 money | free |
| Cosmetic | Stone skins (trail + splash colour) | 49–199 R$ |

**Rules:**
- **No Robux-bought random rolls.** Robux never buys a splash or a "lucky crate".
- Luck boosts change odds, so the odds panel updates live and `PolicyService` is checked, failing closed.
- Prices come from `GetProductInfoAsync`.
- Use exactly one `ProcessReceipt` ([[Skill - Roblox Monetization Compliance]]).

---

## 10. Tech plan (what we reuse)

| Need | Reuse | New |
|---|---|---|
| Save, money, autosave, rate-limited remotes | `GameServer`, `Currency`, `PlayerData` | – |
| Upgrades, rebirth, index | `Upgrades`, `Rebirth`, `Collection` | – |
| Weighted splash rolls | the `Hatching` weighted-roll logic (free, never paid) | a pity counter |
| HUD, buttons, panels | `UIKit` | cartoony restyle, overhead tags |
| **Throw** | – | server computes the throw from stats + timing; the client only animates it |
| Dock slots, brainrot flight, mutations | – | new |

**Anti-cheat:**
- The client sends only "I released at time T".
- The server checks T against its own ring timing (server clock), so a hacked client can't claim Perfect every time.
- Distance, bounces, splashes, rarity and money are all decided on the server.
- One throw at a time, with a cooldown.

---

## 11. Build plan and milestones

| Milestone | Contents | Est. |
|---|---|---|
| **M0 Greybox** | 1 sea, throw + ring, bounces, splash rolls, dock with 6 slots, $/s, 2 upgrades, save. Grey parts. | 2–3 days |
| **M1 Juice pass** | Splash VFX, bounce sounds, reveal ladder, brainrot flight, cartoony HUD, overhead tags | 3–4 days |
| **M2 Content** | 4 seas, 24 brainrots (AI voxel models), 4 mutations, index, rebirth | 4–5 days |
| **M3 Retention** | events, daily streak, quests, leaderboards, friend boost | 2–3 days |
| **M4 Monetization** | passes, products, rewarded ad, compliance check | 2 days |
| **M5 Private test** | 5–10 testers, analytics funnel, tuning | 3–5 days |

**About 2.5–3.5 weeks to a testable first playable.** Each milestone gets the same live Studio smoke test we used for Word Bridge.

**Before any public release, these gates must pass** (from the research note):
- First-play bounce: below 30%.
- D1 retention: at least 25%.
- D7 retention: at least 8%.
- Average session: at least 15 minutes.
- Like ratio: at least 85%.

**Nothing gets published, spent or advertised without the owner's approval.**

---

## 12. Honest risks

1. **+1 Stone Skipping got there first.** If our twist doesn't read in the thumbnail, players will see us as a copy. *Mitigation:* the thumbnail shows a brainrot exploding out of the water mid-skip, never just a stone.
2. **The brainrot naming family is crowded** ("X for Brainrots"). *Mitigation:* test two titles, e.g. "Skip Stones for Brainrots" vs "Splash a Brainrot".
3. **Trends move fast.** A slow build misses the window. *Mitigation:* reach M2 in 2 weeks and ship weekly content.
4. **Shallow late game.** *Mitigation:* mutations × rarity × seas, plus weekly events.
5. **Meme and IP risk.** We only use our own characters.

Related: [[Decision - Next Game (2026-12)]] · [[Word Bridge Greybox (2026-12)]]
