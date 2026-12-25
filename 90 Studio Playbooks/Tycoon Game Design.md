---
type: playbook
author: original
status: draft
---
# Tycoon Game Design

**Upstream research:** [[Steal and Collect Tycoon Formula]], [[Steal and Base Systems]], [[Core Gameplay Loops]].

## Structure (Original)
- **Plot claim:** each player gets a plot on join; it's released on leave.
- **Droppers → conveyor → collector:** produces passive income; the player walks to a pad to bank it.
- **Buy buttons:** each one unlocks the next 1–3 buttons, so there are always a few cheap choices visible.
- **Milestones:** walls, floors and decorations. Visual payoff matters more than the numbers.
- **Rebirth:** wipe the plot for a permanent income multiplier.

## Implementation notes (Original)
- Store the plot as a **list of purchased button IDs**, not as parts. Rebuild from the list on load.
- Buttons are data (`id, price, requires, unlocks`) in a module; one generic script handles all of them.
- Income ticks on the **server** (e.g. every 1 s); the client only displays it.
- Offline earnings: save `os.time()` on leave and grant capped income on return.

## Pitfalls
- Hundreds of unanchored dropped parts kill performance. Pool them or use a visual-only client effect.
- Make sure plots can't be griefed (no collisions or touch events from other players' items).
