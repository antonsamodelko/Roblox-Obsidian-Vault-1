---
type: playbook
author: original
status: draft
---
# Economy Balancing

**Upstream research:** [[Retention and Progression Systems]], [[Monetization Patterns]], [[Trading Systems]].

## Model (Original)
- **Faucets** (sources): collect, sell, quests, daily rewards, Robux packs.
- **Sinks**: upgrades, eggs, area gates, rebirth resets.
- A healthy economy has sinks that grow with income. If players sit on unspendable currency, add a sink or raise prices.

## Method
1. Write the target timeline: minute 1 first upgrade, minute 5 area 2, minute 20 first pet, hour 2 first rebirth.
2. Put every value in `Config`. Simulate income per minute with a Lune script (`D:\RobloxDev\Systems\tools\simulate_economy.luau`).
3. Adjust the cost-curve growth until the simulated timeline matches the target.
4. After launch, compare with economy analytics events ([[Game Analytics]]) and retune.

## Pitfalls (Original)
- Multipliers stack multiplicatively. Pets × rebirth × pass can explode. Cap or use additive bonuses.
- Big numbers need formatting (1.2K, 3.4M, 5.6B) and break float precision above about 2^53. Plan the cap early.
- Robux packs should be priced against hours of play saved, and never let paid currency be the only way through a gate.
