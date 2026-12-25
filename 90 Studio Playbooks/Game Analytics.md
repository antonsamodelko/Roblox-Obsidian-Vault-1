---
type: playbook
author: original
status: draft
---
# Game Analytics

**Upstream research:** [[Roblox Discovery Algorithm and Metrics]].
**Official docs:**
- Analytics overview: https://create.roblox.com/docs/production/analytics
- Funnel events: https://create.roblox.com/docs/production/analytics/funnel-events
- Economy events: https://create.roblox.com/docs/production/analytics/economy-events
- Custom events: https://create.roblox.com/docs/production/analytics/custom-events

All of these are logged with `AnalyticsService` from **server** scripts.

## Minimum events for every game (Original)
| Event | Type | Why |
|---|---|---|
| Onboarding steps (spawn → first collect → first sell → first upgrade) | Funnel (onboarding) | finds where new players quit |
| Currency earned / spent, with a source/sink name | Economy | finds inflation and dead sinks |
| Shop opened → item viewed → purchase | Funnel (recurring) | shop conversion |
| Area unlocked, rebirth | Custom | progression pace |

## Studio rules (Original)
- Wrap logging in `Systems/src/Analytics` so games call `Analytics.economy(player, "Source", "Coins", amount, "SellZone")` and nothing else.
- Decide each event *before* building the feature; it doubles as the feature's acceptance test.
