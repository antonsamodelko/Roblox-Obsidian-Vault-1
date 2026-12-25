---
type: playbook
author: original
status: draft
---
# Retention Mechanics

**Upstream research:** [[Retention and Progression Systems]], [[Live Ops and Update Cadence]], [[Social Features and Multiplayer Hooks]].
**Official:** Creator Hub → Analytics → Retention dashboard (https://create.roblox.com/docs/production/analytics/retention).

## Mechanics, from cheapest to most expensive to build (Original ranking)
1. **Clear next goal** always visible (progress bar to the next unlock).
2. **Daily reward** with a streak (claimed on the server, using UTC day numbers).
3. **Offline earnings** (tycoons/idle games).
4. **Quests** – 3 daily + 1 weekly, rotating from a pool.
5. **Collections** – pets or items with a "x/50 discovered" index.
6. **Timed events / weekly updates** – the strongest lever, but needs content production.
7. **Social** – friends join bonus, trading, group rewards.

## What to measure
Day-1 and Day-7 retention, session length, and funnel drop-off in the first 5 minutes. See [[Game Analytics]].

## Studio rules (Original)
- Don't rely on punishing streak loss for retention; a missed day should cost a little, not reset everything.
- Ship onboarding (the first 3 minutes) before adding retention features. A leaky first session makes everything else useless.
