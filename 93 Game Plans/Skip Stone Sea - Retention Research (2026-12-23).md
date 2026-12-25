---
tags: [skip-stone-sea, retention, research]
---
# Skip Stone Sea - Retention Research (2026-12-23)

Question: why do players keep playing or quit games like this, and which lessons fit?

Marks: **[evidence]** = data, official doc or study. **[community]** = opinion of players, developers or blogs. **[hypothesis]** = our guess. No mark says the game has this problem. That needs our own data or a playtest.

Limits of this research:
- The studies on near misses, uncertain rewards, goal gradient, endowed progress and motivation were read only as search summaries, not in full.
- The GameAnalytics session-length numbers are a link between two things. They do not prove that longer sessions cause retention. The report gives no genre numbers.
- Roblox docs give no official D1 or D7 target numbers (our vault note [[Retention and Return Hooks]]).
- No source with real data on why players quit this kind of game was found. No study on habituation to repeated game rewards was found.

## 1. What is known per moment

### First 30 seconds
- **[evidence]** Roblox ranks games partly on "first play bounce rate": how often users leave after a short play session. High bounce counts against the game. [Discovery](https://create.roblox.com/docs/discovery)
- **[community]** Developers report players leaving because of long loading, an unclear first step, a shop pop-up before play, too many buttons, or broken mobile UI. [Loading thread and others](https://devforum.roblox.com/t/stuck-on-low-retention-players-leave-before-playing-the-tutorial/4557364), [tutorial feedback](https://devforum.roblox.com/t/players-leaving-during-tutorial-feedback-needed/3147818)
- **[hypothesis]** For us: the first throw should start within seconds, with one clear prompt and no pop-up.

### First 2 minutes
- **[evidence]** Teach controls and the core loop. Players must know what to do and why. Show value fast with progress, social cues and starter items or currency. [Onboarding](https://create.roblox.com/docs/production/game-design/onboarding)
- **[evidence]** Avoid long tutorials. Use short tutorials or hints in context. Give a joyful moment after the first finished core loop, and preview the progress that more loops bring. [Retention](https://create.roblox.com/docs/production/analytics/retention)
- **[hypothesis]** Our first full loop is throw, catch, sell or keep, buy. All of it should fit in the first 2 minutes.

### First 5 minutes
- **[evidence]** Get players to the fun "ideally in 5 minutes or less". [Retention](https://create.roblox.com/docs/production/analytics/retention)
- **[evidence]** A sharp drop in the first-session retention chart, for example at minute 5, can point to an onboarding problem. [Engagement](https://create.roblox.com/docs/production/analytics/engagement)
- **[evidence]** Keep early level or upgrade steps cheap, so players feel progress at once. [Onboarding](https://create.roblox.com/docs/production/game-design/onboarding)

### First 10 minutes
- **[evidence]** By the end of onboarding, players should know the range of content, see short, mid and long goals, and end on a planned moment of joy. [Onboarding](https://create.roblox.com/docs/production/game-design/onboarding)
- **[evidence]** Games with 0-3 minute average sessions have median D1 4.31%. Games with 7-12 minutes have 7.91%. [GameAnalytics 2025](https://www.gameanalytics.com/reports/2025-roblox-report)
- **[hypothesis]** A first rare creature or a first new island in this window gives a reason to stay.

### First 30 minutes
- **[evidence]** Median D1 / D7 / D30 by average session: 13-18 min 10.24% / 1.20% / 0.34%. 19-24 min 11.46% / 1.61% / 0.46%. 25+ min 10.76% / 1.82% / 0.50%. [GameAnalytics 2025](https://www.gameanalytics.com/reports/2025-roblox-report)
- **[evidence]** Without a progression engine a core loop gets repetitive and shallow. [Core loops](https://create.roblox.com/docs/production/game-design/core-loops)
- **[hypothesis]** This is where one throw starts to feel like the last one. Something must change: target, place, weather, stone, pet or goal.

### First hour
- **[evidence]** Balance matters both ways. Too fast and players run out of content. Too slow and they get frustrated. Measure how long each step takes. [Retention](https://create.roblox.com/docs/production/analytics/retention)
- **[evidence]** Discovery counts playtime only up to 60 minutes per user per day. [Discovery](https://create.roblox.com/docs/discovery)

### Coming back
- **[evidence]** Recommendations use play days per user (D1, D2-7, D8-28) and days played with friends (co-play). [Discovery](https://create.roblox.com/docs/discovery)
- **[evidence]** D7 depends on progression: clear short and long goals, variety, balanced difficulty. [Retention](https://create.roblox.com/docs/production/analytics/retention)
- **[community]** Grow a Garden: growth while offline, weekly updates at a fixed time, a calm non-competitive loop, gifts from veterans to new players. [GameDiscoverCo](https://newsletter.gamediscover.co/p/what-grow-a-gardens-89-million-ccu)
- **[community]** Too many claim screens make hooks feel like homework. See our vault note [[Retention and Return Hooks]], section 9.

### Long term
- **[evidence]** For D30, Roblox advises regular content (small updates every 2-4 weeks, larger every 2-3 months) and social systems (trading, parties, competitions, leaderboards). [Retention](https://create.roblox.com/docs/production/analytics/retention)
- **[community]** The Fisch developer: players stay when there are several end goals (all fish, best stats, competition). Rods have different uses, with no single best one. [Creator spotlight](https://devforum.roblox.com/t/creator-spotlight-woozynate-makes-a-splash-with-fisch/3269481)
- **[evidence]** Competence, autonomy and relatedness each predicted enjoyment and future play. [Ryan, Rigby, Przybylski 2006](https://doi.org/10.1007/s11031-006-9051-8)

## 2. Why players quit (ranked)

The order is our judgement. Rank is by strength of support and how early it hits.

| # | Reason | Level |
|---|---|---|
| 1 | Slow path to fun, long or forced tutorial | [evidence] Roblox docs |
| 2 | Unclear what to do next, or why | [evidence] Roblox onboarding doc; [community] forums |
| 3 | Lag, crashes, broken or crowded mobile UI | [evidence] docs name performance; [community] forums |
| 4 | Loop gets repetitive, progression does not change it | [evidence] core loop and retention docs |
| 5 | Progress too slow (frustration) or too fast (nothing left) | [evidence] retention doc |
| 6 | No clear mid or long goal | [evidence] retention and engagement docs |
| 7 | Nothing new after some weeks | [evidence] D30 advice |
| 8 | No friends or social reason | [evidence] discovery and SDT, but indirect |
| 9 | Shop pressure early, or later monetization changes | [community] forums |
| 10 | Hooks feel like chores | [community] |

## 3. Mechanics from other games

"Fits?" and size are our judgement **[hypothesis]**. The evidence column is about why the mechanic works. Many games below are examples from general knowledge and were not checked in this research.

| Mechanic (example) | What it does | Why players engage | Motivation | Fits Skip Stone Sea? | Size | Retention benefit | Downside | Evidence |
|---|---|---|---|---|---|---|---|---|
| Visible next target (obbies, throw-distance games) | Shows the next distance line or island in the world | Goal feels closer each try | Competence | Yes. Marker on the water for next catch tier | S | Reason for one more throw | Clutter | [evidence] [goal gradient](https://business.columbia.edu/faculty/research/goal-gradient-hypothesis-resurrected-purchase-acceleration-illusionary-goal) |
| Honest "just short" feedback (Candy Crush) | Says how far you missed the next tier | Urge to try again | Competence | Yes, only with true numbers | S | More retries | Frustration, boredom; gambling-like if faked | [evidence] mixed: [cycling game](https://doi.org/10.1007/s11469-019-00070-9), [Candy Crush](https://doi.org/10.1007/s10899-016-9633-7) |
| Personal best and server best (obbies) | Keeps your record, announces new ones | Beating yourself and others | Competence, relatedness | Yes | S | Skill goal that never ends | Weak players feel behind | [hypothesis] |
| Perfect-timing bonus and streak (Fisch minigame) | Good input gives a visible extra | Skill has a result | Competence | Yes, on the two-tap meter | S-M | Throw stays interesting | Punishes slow devices | [community] Fisch dev on difficulty balance |
| Uncertain catch, shown at once (fishing games) | Random result right after each try | Anticipation | Curiosity | Already there. Improve the reveal | S | More repeats | Luck can beat skill | [evidence] [uncertainty with instant result](https://static1.squarespace.com/static/5466fcd7e4b0d83293697c8b/t/5b6a6539f950b70e700d7dd1/1533699387624/2018_ShenHseeTalloen_UncertaintyResolution_RepetitionDecision_JCR.pdf) (not a game study) |
| Size and mutation variants (Fisch, Grow a Garden) | Same creature, many looks and weights | Old content stays fresh | Collection, pride | Yes, on existing creatures | M | Long chase | Inventory and tank complexity | [community] Fisch dev |
| Journal with silhouettes and hints (fishing bestiaries) | Shows what is missing and where to get it | Gaps want filling | Competence, autonomy | Yes, journal exists | S | Own goals per island | Hints can spoil discovery | [hypothesis] |
| Set progress with a head start (loyalty cards) | "3 of 8 on this island", first ones come fast | Started sets get finished | Competence | Yes, per island | S | Finish one more set | Feels fake if forced | [evidence] [endowed progress](https://msbfile03.usc.edu/digitalmeasures/jnunes/intellcont/Endowed%20Progress%20Effect-1.pdf) |
| Timed world events (Grow a Garden weather) | Short window changes what you can catch | Now is special | Curiosity, social | Yes, weather exists. Announce it and say what it does | S-M | Breaks repetition | Fear of missing out | [community] GameDiscoverCo |
| Fixed weekly update time (Grow a Garden) | Players know when new things come | Habit and anticipation | Curiosity | Yes, with 30 islands and few creatures per update | M, ongoing | Return days | Heavy work; broken promise hurts | [community]; cadence [evidence] retention doc |
| Server-wide rare catch notice | Others see your rare catch | Status, dreaming | Relatedness | Yes, players share docks | S | Shows what is possible | Spam | [hypothesis] |
| Watching others and showing off (Dress to Impress) | Others' results are part of play | Being seen | Relatedness | Yes, others' throws and tanks | S-M | Social reason to stay | Jealousy | [hypothesis] |
| Shared server goal (co-op events) | All throws fill one bar, all get a bonus | Helping each other | Relatedness | Maybe, reuse quests and weather | M | Friend sessions | Dead on empty servers | [hypothesis] |
| Gifting (Grow a Garden) | Veterans give to new players | Generosity, welcome | Relatedness | Maybe, later | M | New-player pull | Scams, economy abuse | [community] |
| Different stones with different strengths (Fisch rods) | Choice by goal, not only a ladder | Own strategy | Autonomy | Yes if upgrades exist as items | M | More ways to play | Balance work | [community] Fisch dev |
| Knowledge to master (Doors) | Players learn tells and patterns | Learning feels good | Competence | Partly: wind, waves, best power per weather | M | Skill growth | Too hidden for young players | [hypothesis] |
| One next-goal line (tycoons, Pet Simulator style) | HUD always shows one goal and its reward | No decision stall | Competence | Yes, use existing quests | S | Less "what now" | Feels guided | [evidence] goals advice in [Onboarding](https://create.roblox.com/docs/production/game-design/onboarding) |

## 4. Six lessons for this game

The game already has many systems. So make them clearer and more rewarding before adding more.

1. **Fast, clear first loop.** First throw in seconds. First catch celebrated. First upgrade cheap. No pop-up before play. Check each step with a funnel and the first-session chart. **[evidence]** [Retention](https://create.roblox.com/docs/production/analytics/retention), [Onboarding](https://create.roblox.com/docs/production/game-design/onboarding)
2. **Every throw points to a next target.** Show the next distance tier, what lives there, and how far you were from it. Use true numbers only. **[evidence]** goal gradient; near miss is mixed
3. **One next goal on screen, at three lengths.** This throw, this island, the journal. Feed it from quests and journal that already exist. **[evidence]** [Onboarding](https://create.roblox.com/docs/production/game-design/onboarding)
4. **Skill must be felt.** Better taps give a visible, audible, better result. Luck adds surprise on top and is revealed at once. **[evidence]** competence and instant resolution; the fit to our meter is **[hypothesis]**
5. **Make variety loud.** New island, weather, rare catch and new journal entry should look and sound different, and say what changed. Early unlocks come often. **[evidence]** progression doc; the effect of presentation is **[hypothesis]**
6. **Make other players count.** Show their throws, rare catches and records. Make playing with friends easy. **[evidence]** co-play is a discovery signal; which feature raises it is **[hypothesis]**

## 5. What to measure

First-session retention at 1, 5, 10 and 15 minutes. A funnel: join, first throw, first catch, first sell or keep, first upgrade, second island. Then D1 and D7. Watch a few new players on a phone. **[evidence]** [Engagement](https://create.roblox.com/docs/production/analytics/engagement)

## Connected notes

[[Onboarding and First Session]] · [[Retention and Progression Systems]] · [[Retention and Return Hooks]] · [[2026-12 Game Opportunity Research]]
