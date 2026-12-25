---
type: playbook
author: original
status: draft
---
# Progression Systems

**Upstream research:** [[Retention and Progression Systems]], [[Onboarding and First Session]].

## Progression layers (Original)
| Layer | Timescale | Examples |
|---|---|---|
| Moment | seconds | hit feedback, number pop-ups |
| Session | minutes | upgrade levels, quests, area unlocks |
| Long-term | days | rebirths, collections (pets), achievements, titles |
| Social | ongoing | leaderboards, trading, showing off rare items |

## Cost curves
- Exponential costs (`base * growth^level`) with `growth` around **1.12–1.5** are the usual simulator choice; reward grows roughly linearly or slightly faster.
- Pick a **target time-to-unlock** for each gate (e.g. area 2 at about 5 min, area 3 at about 20 min) and solve for the price. Don't guess prices.
- Put the curve in `Config` and test it with a quick Lune script that simulates N minutes of play (see `D:\RobloxDev\Systems\tools`).

## Studio rules (Original)
- The server owns all progress values. The client asks to purchase, and the server checks the price and the requirements.
- Every new unlock should change what the player *does* or *sees*, not just a number.
