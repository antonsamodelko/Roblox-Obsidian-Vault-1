---
tags: [skip-stone-sea, prototype, report]
date: 2026-12-17
project: D:\RobloxDev\Projects\SkipStonePrototype
commit: 408fedd
status: built locally, playtested in Studio, NOT published
---

# Skip Stone Sea: Prototype v0.5 report (2026-12-17)

Full report in the project: `docs/PROTOTYPE-V0.5-REPORT.md` (requirement → status → verification for every item
in the owner's v0.5 brief). Previous: [[Skip Stone Sea - Prototype v0.4 Report (2026-12-16)]].

## What changed

- **World:** one open ocean, 5 islands (Pirate's Reach and Crystal Lagoon built), boardwalks, lighthouse, sea decor,
  no gates. Record boards in 7 styles spread over the islands.
- **Zones are bought** with Shells (PB requirement + price 15K / 3M / 600M / 120B). **Ocean Map** window with a live
  3D preview of each island, theme, finds, requirements, status, BUY and GO THERE.
- **Aquarium** pavilion on Sunny Cove: 8 tanks, rarity-based passive Shells, offline half rate capped at 8 h.
- **Trophy Case:** 37 achievements in 7 categories with progress bars, claimed for Pearls.
- **Journal field guide:** picture cards, rarity ribbons, black silhouettes for undiscovered creatures/treasures.
- **Shop:** storefront look, 5 tabs, upgrade cards with Now → Next and a purchase animation.
- **Throwing:** meters say what they do and keep the locked result; angle shapes the flight.
- **Sound:** 15 new Roblox-licensed library sounds (ProSoundEffects, APM), layered moments, pitch variation.

## Verified in Studio (via the Studio MCP tools)

Trophy claim, Journal tabs, Aquarium (E, place, remove, collect, walk-away close, creatures in tanks), island purchase
and fast travel, Shop anywhere + upgrade purchase, a real client throw, S to walk away, an exploit-style locked-island
throw refused by the server, iPhone 6 Plus layouts, all 22 sounds load, offline aquarium cap.
6 bugs found and fixed during the playtest.

## Not verified

Sounds not heard; no 2-player session; DataStore saves; Robux prompts (ids are 0); Sal's stall re-test; Space key.

## Lessons

- **Glass material hides transparent parts and BillboardGuis behind it.** Tank water and creatures were invisible
  until the tank was switched to SmoothPlastic.
- **MCP mouse clicks by x/y missed** (screenshots are scaled from the real viewport). Clicking by `instance_path`
  worked every time; name buttons uniquely so paths resolve.
- **Synthetic Space presses did not reach the Input Action System**; the on-screen tap binding did.
- **Pixel-sized grid cards need a screen-height scale** or phones show only two cards.
- Pacing from the simulator: island 2 at 11–25 min, island 5 at 4–10.5 h.

## Waiting on the owner

- Playtest v0.5 by hand (sound mix, phone feel).
- Create passes/products and set their ids to switch the store on (steps in the report).
- Approval before any full-game work or publishing.
