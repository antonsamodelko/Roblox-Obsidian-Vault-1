---
type: playbook
author: original
status: draft
---
# Simulator Game Design

**Upstream research:** [[Core Gameplay Loops]], [[Pet Egg and Gacha Systems]], [[Genre Playbooks]], [[Retention and Progression Systems]].

## The loop (Original)
1. **Act** – click, swing or walk to gather a resource (seconds).
2. **Convert** – sell the resource at a zone for currency (tens of seconds).
3. **Upgrade** – spend on tools, capacity, pets or multipliers (minutes).
4. **Unlock** – new area with higher-value resources behind a price or level gate (tens of minutes).
5. **Rebirth** – reset progress for a permanent multiplier (hours).

Each step should be faster than the one after it, and the next goal should always be on screen.

## Build order for a new simulator (Original)
1. Resource node + collect action + currency (server-validated).
2. Sell zone + capacity limit (creates the "go back to sell" rhythm).
3. Upgrade shop (tool power, capacity).
4. Second area with a gate.
5. Saving (do this before playtesters touch it).
6. Pets/eggs, rebirth, daily rewards, quests – only once the core loop feels good.

## Studio rules (Original)
- Every number lives in one `Config` module, so balancing never means editing logic.
- Use the reusable systems in `D:\RobloxDev\Systems` (Currency, DataStore wrapper) instead of rewriting them.
- Prototype the loop with grey parts before making any art.
