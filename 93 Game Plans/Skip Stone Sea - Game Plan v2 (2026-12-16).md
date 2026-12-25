---
type: game-plan
version: 2
status: draft (awaiting owner approval; design only, nothing built)
date: 2026-12-16
working_title: Skip Stone Sea
previous_version: "[[Skip Stone Sea - Game Plan v1 (2026-12-16)]]"
tags: [game-plan, skill-game, skip-stone, multiplayer, leaderboard]
---
# Skip Stone Sea – game plan v2 (skill first)

> **In one line:** a stone-skipping game where **your hands decide the throw**. Read the wind, charge the power, release at the right angle, and watch your stone dance across the water while the whole server sees whether you just beat the record.

**What changed from v1:**
- v1 was a brainrot income simulator that happened to involve stones.
- v2 makes **throwing the game**. Competition is the social glue, and collection and progression only exist to give good throws more meaning.
- v1 is kept for reference at [[Skip Stone Sea - Game Plan v1 (2026-12-16)]].

Inputs:
- The owner's playtest of +1 Stone Skipping (2026-12-16).
- The owner's review of v1.
- Vault notes:
  - [[Viral Game Anatomy - Hooks, Loops and Timing]]
  - [[Reward Moments and Celebrations]]
  - [[UI Animation and Juice]]
  - [[Brainrot and Simulator UI Patterns]]
  - [[Voxel and Brainrot Model Style]]
  - [[Progression and Pacing Design]]
  - [[Rarity Ladders and Drop Pacing Math]]
  - [[Skill - Roblox Monetization Compliance]]
  - [[2026-12 Game Opportunity Research]]

---

## 1. Two separate diagnoses

These are different problems with different fixes. Don't mix them up.

### 1a. What the competitor does poorly
Source: the owner's own playtest. I haven't verified these points myself.

| # | Weakness in +1 Stone Skipping | What it means for us |
|---|---|---|
| C1 | Strength rises +1 every second on its own, so you watch numbers rather than play. | Our numbers must come **from throws**, never from a timer. |
| C2 | Throwing isn't interactive enough, so there's little skill. | Two real inputs, readable outcomes, and a skill gap you can feel. |
| C3 | A long opening animation before you can play. | Playable in under 5 seconds, with no cinematic. |
| C4 | A crowded, overstimulating first screen. | A near-empty HUD; UI appears only when it becomes useful. |
| C5 | Progression replaces gameplay. | Progression changes **how** you throw (stone feel, new water), not how much a number grows. |

### 1b. What our own v1 plan got wrong
These are *our* mistakes, separate from the competitor's.

| # | v1 problem | v2 fix |
|---|---|---|
| O1 | The timing ring only gave +1 or +2 bounces; skill was decoration. | Skill multiplies distance and bounces, and decides whether the throw even works. |
| O2 | Brainrots and passive $/s were the centre of the game. | Discoveries are a **bonus for good throws**. There's no passive income at launch. |
| O3 | Multiplayer was announcements and a friend boost, so it was bolted on. | Shared beach, live records, duels, tournaments and a Daily Challenge, so multiplayer is central. |
| O4 | Too many systems before fun was proven: 5 upgrade lines, rebirth, mutations, 24 brainrots, 5 seas, quests, events. | A tiny prototype first. Each extra system has to earn its place in testing (§9). |
| O5 | 2.5–3.5 weeks for all of that was optimistic. | Prototype in about 1 week. Decide from the playtest, then scope the rest. |

### 1c. What v1 got right (kept)
- The concept anyone understands in one second: skip stones across water.
- **Something can splash out of the water**, a surprise on any throw. It becomes a skill reward.
- Server-decided results (anti-cheat), the vault's chunky readable art style, and compliant monetization.
- An original character roster (no meme IP).

---

## 2. The throw (the actual game)

Two inputs, under 2 seconds, one thumb on mobile.

```text
 HOLD ─► power meter fills ─► RELEASE ─► angle needle swings ─► TAP ─► stone flies
        (sweet zone, not max)            (green band ≈ 20°)
```

### Input 1 – Power (hold and release)
- The meter fills while you hold. **It doesn't stop at max:** past the top it wobbles and drops back down.
- The **sweet zone is around 80–92%.** Maxing it out isn't best: overcharged throws are wild, slap hard and lose speed.
- Power sets the stone's launch speed (distance potential).

### Input 2 – Angle (tap timing)
- After release, a needle swings across a small arc next to the stone. Tap to lock the angle at which the stone meets the water.
- **Green band around 20°.** This is based on real physics: a 2004 *Nature* study by Clanet, Hersen and Bocquet found about 20° is the best entry angle for skipping. That's a nice authentic fact for loading tips and the description.
- Angle sets **how much speed each bounce keeps**, which means how many skips you get.

### Throw quality (readable outcomes)
The two inputs combine into one grade, shown as a big stamp:

| Grade | When | Result |
|---|---|---|
| **PERFECT** | both in the inner green | max skips, a bonus "glide" bounce, the best discovery odds |
| **GREAT** | both in green | strong throw |
| **GOOD** | one in green | ordinary throw |
| **WOBBLY** | both outside green | few skips, a stone that drifts sideways |
| **PLONK!** | angle far too steep, or overcharged and steep | sinks at once with a funny "plonk" sound and a fish that looks at you. **Failure is funny, not punishing.** |

### Conditions: why no two throws are the same
- **Wind:** a flag and an arrow show it each round. A tailwind adds distance; a headwind shrinks the power sweet zone. Reading the wind is a skill.
- **Water:** calm, rippled or choppy. Choppy water makes the angle band narrower. Each beach has its own water.
- The stone's flight path is **simulated** (each bounce loses speed based on angle error, stone shape and water), so a throw is a sequence of real, visible bounces rather than a fake animation.

### Experiment for the prototype (A/B): skip taps
- A small ring flashes as the stone is about to touch the water. Tapping it right on contact = a "clean skip" that keeps more speed, and a combo builds.
- This would make the **flight itself** interactive, the strongest answer to "watching numbers".
- Test it in the prototype both ON and OFF. Keep it only if testers find it fun rather than busy.

### Skill vs stats rule
Skill must always beat upgrades:
- A fully upgraded player with GOOD throws should lose to a new player hitting PERFECT.
- In numbers: skill grade multiplies the throw up to **×3**; all upgrades together are capped at about **+40%**.

---

## 3. Feedback: making every throw satisfying

Based on [[Reward Moments and Celebrations]] and [[UI Animation and Juice]].

- **Power meter:** a rising pitch while charging, a soft click on entering the sweet zone, and a wobble sound when overcharged.
- **Release:** a short hit-pause and a "whip" sound.
- **Every bounce:**
  - a splash ring and water burst;
  - a skip sound that climbs a musical scale, so each bounce is a higher note and a 10-skip throw is a little melody;
  - a bounce counter popping above the stone (`×7`).
- **Camera:** follows the stone low over the water, slightly ahead of it. It pulls back when the throw passes your personal-best buoy.
- **Record moments:**
  - beating your personal best gives a bell, a "NEW BEST!" stamp and confetti;
  - beating the **server record** gives a horn heard by everyone, your name on the record buoy, and a server announcement.
- **Grade stamp:** PERFECT, GREAT and so on, in rarity-style colours with a thick outline and a short pop.
- **The score card** stays on screen for under 2 seconds and is tiny, with only three numbers: `58 m · 14 skips · GREAT`. Then you're ready to throw again.

**Budget:**
- From release to ready-to-throw-again stays at **8 seconds or less** for normal throws.
- A "fast mode" lets the camera skip ahead once your stone passes everyone else's.
- Effects cut back on low-end phones, and there's a flash/shake comfort toggle.

---

## 4. The first 30 seconds

| Time | What the player sees | Why it beats the competitor |
|---|---|---|
| 0:00–0:03 | You spawn **standing at the water's edge**, camera behind you, stone in hand. No intro cinematic. | Fixes C3. |
| 0:03 | One prompt: a pulsing hand icon saying **HOLD**, and nothing else on screen. | Fixes C4: one instruction. |
| 0:05 | First throw. **Beginner's hands:** the green zones are extra wide for the first 3 throws, so it'll probably be GREAT. Satisfying skips, the melody, "NEW BEST!" | Instant success; teaches by doing. |
| 0:10 | The score card shows 3 numbers. Ghost buoys on the water show *other players' best throws* with their names. | The goal appears without any text: "beat that buoy." |
| 0:15–0:25 | Throws 2–3. The zones narrow slightly, and the player notices good and bad throws differ. On a good throw, **something splashes out**: the first discovery, with a cute reveal. | Skill feedback plus the first surprise. |
| 0:30 | A small "Stones" button appears (the first new stone is nearly unlocked), plus a subtle server-leaderboard tab in the corner. | UI arrives when it's useful, not before. |

**Target:** 4–6 throws in the first minute. Every one is a real action; nothing is automatic.

---

## 5. Multiplayer and competition (the heart of the social game)

- **Shared beach:** up to 10 players throw from side-by-side spots. Everyone's stones skip on the same water, so you *see* big throws happen.
- **Record buoys on the water:** the server record (with name) and your personal best. When a stone passes a buoy, it pings.
- **Duels:** walk up to someone and press **Challenge** for best of 3 throws, same wind. The winner gets a crown above their head until they lose one.
- **Beach Tournament every 10 minutes:**
  - a 60-second window, 3 throws each, and the best throw counts;
  - a live ranking on the beach billboard;
  - the top 3 get a podium moment and a trophy counter on their profile.
  - It gives everyone in the server a shared reason to stay.
- **Daily Challenge (global):**
  - the same beach, wind and water for every player worldwide that day, plus a **standard stone for everyone**;
  - unlimited attempts, best score counts;
  - it's the purest skill leaderboard, and upgrades don't matter here.
- **Leaderboards:**

  | Board | Measures | Fair because |
  |---|---|---|
  | Daily Challenge | best score | everyone has the same stone and conditions |
  | Longest throw (per stone) | distance | split per stone, so new players can top beginner-stone boards |
  | Most skips | skips in one throw | rewards the angle skill |
  | Perfect streak | PERFECT throws in a row | rewards consistency |
  | Weekly server champion | tournament wins | social status |

- **Spectating:** a "Watch" button follows the stone of whoever is about to break the server record.

**Anti-cheat for leaderboards:**
- The client sends only *when* it pressed and released.
- The server runs the meters on its own clock, simulates the whole throw from those inputs, and stores the inputs, so any record can be **replayed and checked**.
- Too-perfect input timing patterns are flagged before the global boards accept them.

---

## 6. Progression (supports throwing, never replaces it)

Five pieces, in this order:

1. **Personal records.** The main long-term goal for skill players. Records are tracked per stone and per beach.
2. **Unlockable stones (sidegrades, not bigger numbers).** Each one *feels different* to throw:

   | Stone | Feel |
   |---|---|
   | Flat Pebble (start) | forgiving, wide green zones |
   | Heavy Slate | needs more power, flies far, fewer skips |
   | Bouncy Stone | lots of skips, short distance, wild |
   | Glass Disc | tiny green zone, huge reward for PERFECT |
   | Lucky Stone | better discovery odds, average throw |
   | Golden Skipper (late) | narrow zones, best distance in the game |

   Stones unlock with **Shells**, which every throw earns, scaled by grade. You earn by throwing well, not by waiting.
3. **Throwing upgrades (small, capped):** Arm (+power range), Grip (a slightly wider angle band) and Spin (stability on choppy water). There are 3 upgrades with about 10 levels each, capped at about +40% total (§2 rule).
4. **New beaches.** Each changes how the throw plays, not just the colours:
   - **Calm Cove** (start) – a gentle beach.
   - **Windy Point** – strong, changing wind.
   - **Ice Lake** – stones slide between skips, so timing changes.
   - **Lava Bay** – later.
   - **Moon Lagoon** – low gravity, very long floaty skips; later.

   Beaches unlock through **skill milestones** (for example, "reach 80 m" or "get 3 GREAT throws"), not grind.
5. **Discoveries (the brainrot-style collectibles, secondary).**
   - Good throws can splash something out of the water: a chunky, funny, original creature with a quick reveal.
   - **Throw quality drives the odds:** PERFECT has the best chance, PLONK never discovers anything.
   - A small album of **about 8 per beach** (about 8 in the prototype, ~40 later), with rarer ones on harder beaches.
   - No passive income at launch. Each completed album page unlocks a cosmetic (a stone skin or splash colour).

**Cut from v1, until testing shows a need:**
- rebirth;
- mutations;
- passive $/s income and dock slots;
- daily quests;
- scheduled events beyond the tournament;
- 24+ creatures at launch.

Each can come back if data says players run out of goals (§9).

---

## 7. UI (minimal by default)

- **While throwing:** only the meter (it appears when you hold), the wind arrow and your PB in small text. Nothing else.
- **Corners:** Stones (bag icon) and Leaderboard (trophy icon). Album appears after the first discovery, and Shop only after the first unlock.
- No permanent currency wall. Shells appear briefly when earned, then fade back to a small counter.
- Style: chunky, bright, cartoony stud-and-voxel look with outlined text ([[Brainrot and Simulator UI Patterns]] palette), but **calm layouts**: big, bright reward moments and a quiet screen the rest of the time.

---

## 8. Monetization (later, never pay-to-win)

Not in the prototype. When it comes:
- **Cosmetics:** stone skins, skip trails, splash colours, victory emotes and duel crowns.
- **VIP pass:** a chat tag, a beach hut and +10% Shells. It never affects throw distance.
- **Rewarded ad:** double Shells for 10 minutes.
- **Never sold:** stones or upgrades that change throw strength in ranked modes. The Daily Challenge uses a standard stone, so leaderboards can't be bought.
- No paid random items. If cosmetic crates ever exist, they follow [[Skill - Roblox Monetization Compliance]]: odds shown and PolicyService checked.

*Honest trade-off:* a skill game monetizes less than an incremental with paid boosts. We earn by **retention and cosmetics**, which only works if the throwing is genuinely fun. That's why the prototype test (§9) decides everything.

---

## 9. Prototype first (about 1 week), then decide

| Feature | Prototype |
|---|---|
| Environment | One good-looking beach (Calm Cove) |
| Throwing | Power + angle inputs, grades, PLONK, wind |
| Physics | Simulated skipping trajectory (server-decided, client-animated) |
| Scoring | Distance, skips, grade; personal best |
| Competition | Server record buoy, server leaderboard, a simple duel |
| Rewards | About 8 discoveries with quick reveals |
| Progression | Minimal: 3 stones, unlocked by Shells |
| Experiment | Skip taps ON vs OFF |
| Juice | Bounce melody, grade stamps, NEW BEST, record horn |

**The fun test: does throwing hold up with no progression at all?** Play with 5–10 people and watch for:
- Do they throw **30+ times without being asked**?
- Does their personal best **improve** during the session, so they feel they're getting better?
- Do they **say "one more"**, or challenge each other?
- Do they cheer or groan at a PLONK (good), or get annoyed (bad)?
- Do they react to someone else's record?

**Then decide:**
- **Throwing is fun:** add beaches, more stones, the tournament, the Daily Challenge, more discoveries, then cosmetics. Re-estimate the schedule then.
- **Throwing is OK but not gripping:** try the skip-tap version, stronger wind play or shorter cycles before adding systems.
- **Not fun:** stop here. We've lost a week, not a month.

Technical notes:
- Reuse `GameServer` (saving, rate-limited remotes), `Currency` (Shells), `Collection` (album) and `UIKit`.
- New pieces: the throw simulation module (pure Luau, unit-tested with Lune, deterministic from inputs), meters on the server clock, record buoys and the leaderboard.

---

## 10. Why this beats +1 Stone Skipping

| | +1 Stone Skipping (owner's playtest) | Skip Stone Sea v2 |
|---|---|---|
| What you do | watch Strength go +1 per second | every throw is two real inputs; the flight is something to watch and maybe tap |
| Skill | little | a ×3 gap between a PLONK-prone beginner and a PERFECT player; skill always beats upgrades |
| First 30 s | long intro animation, crowded screen | throwing within 5 s, one prompt, a GREAT first throw, others' buoys as instant goals |
| Failure | rare and meaningless | PLONK! is funny and teaches the angle |
| Social | players beside each other | records, duels, 10-minute tournaments and a global Daily Challenge |
| Progression | the number is the game | stones change how throwing feels; beaches change the physics |
| Leaderboards | likely measures grind time | measures skill (same stone, same conditions) |
| Clip potential | a number going up | a 30-skip PERFECT melody, a PLONK fail, the server-record horn |

**The core bet:** players who find +1 Stone Skipping boring are exactly the ones looking for a stone-skipping game you actually *play*. Short skill loops with visible records are what keep challenge games like Tower of Hell sticky, and they suit streamers ("can you beat my throw?").

---

## 11. Honest risks

1. **Skill games lose impatient players.** Some of Roblox's young, mobile audience prefers no-fail progress. *Mitigation:* beginner's hands, generous early zones, funny failure, and small rewards on every throw.
2. **The feel is everything, and it's hard.** If skipping doesn't *feel* physical, the game fails. That's why the prototype tests only this.
3. **Lower monetization** than incremental simulators (see §8).
4. **The competitor could copy our mechanics.** Our defence is execution, social competition and the Daily Challenge community, not the idea alone.
5. **Leaderboard cheating** needs the server-side simulation from day one.

Related: [[Decision - Next Game (2026-12)]] · [[2026-12 Game Opportunity Research]] · [[Word Bridge Greybox (2026-12)]]
