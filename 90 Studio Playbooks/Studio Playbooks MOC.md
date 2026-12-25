---
type: moc
author: original (anton's studio, written with Claude)
status: living
---
# Studio Playbooks MOC

Original notes for **anton's Roblox studio**, layered on top of the upstream vault. Each playbook is short, practical and points at:

- **Vault notes** (wikilinks): the sourced upstream research.
- **Official docs**: Roblox Creator Hub pages (links checked 2026-12, may move).
- **Studio rules**: our own decisions, labelled *Original*. These are opinions, not facts.

| # | Playbook | Start here in the upstream vault |
|---|---|---|
| 1 | [[Simulator Game Design]] | [[Core Gameplay Loops]], [[Pet Egg and Gacha Systems]] |
| 2 | [[Tycoon Game Design]] | [[Steal and Collect Tycoon Formula]] |
| 3 | [[Progression Systems]] | [[Retention and Progression Systems]] |
| 4 | [[Retention Mechanics]] | [[Retention and Progression Systems]], [[Live Ops and Update Cadence]] |
| 5 | [[Monetization Playbook]] | [[Monetization Patterns]] |
| 6 | [[Player Psychology]] | [[What Makes a Roblox Game Go Viral]] |
| 7 | [[UI UX Playbook]] | `04 UI and GUI/` |
| 8 | [[Game Analytics]] | [[Roblox Discovery Algorithm and Metrics]] |
| 9 | [[Viral Concepts]] | [[What Makes a Roblox Game Go Viral]], `01 Games/` |
| 10 | [[Thumbnail and Icon Design]] | [[Thumbnails Icons and Titles]] |
| 11 | [[Economy Balancing]] | [[Retention and Progression Systems]] |
| 12 | [[Multiplayer Systems]] | [[Networking and Remotes]], [[Social Features and Multiplayer Hooks]] |
| 13 | [[Performance Playbook]] | [[Code Performance and Optimization]], [[Performance Budgets and Optimization]] |
| 14 | [[AI Assisted Workflow]] | [[Reference Driven Roblox Workflow]] |

## Production (tested setup, 2026-12-15)

| Note | What it covers |
|---|---|
| [[Game Templates]] | Simulator, Tycoon, Clicker, Collection templates, the `new-project.ps1 -Template` command, demo games and their test results |
| [[DataStore Setup]] | the private "RobloxDev Sandbox" experience and verified cross-session saving |
| [[2026-12 Game Opportunity Research]] | 30-game market study, 10 scored concepts, the recommended next game (`92 Market Research/`) |
| [[Decision - Next Game (2026-12)]] | proposed winner: Snap Safari, awaiting approval |
| [[Timing Meter Throws and MCP Playtesting]] | server-validated hold/release/tap meters, one InputAction for all devices, and MCP playtest gotchas (display sleep, Device Simulator offset), from SkipStonePrototype |
| [[AI Asset Generation Results]] | what the Studio AI generators produce (mesh, procedural model, material, texture), and that there is no animation generator |

## Working with Claude Code (2026-12-23)

| Note | What it covers |
|---|---|
| [[Context Retrieval Workflow]] | how to find the two or three notes a task needs: the search command, topics and their words, notes that are old on purpose |
| [[Claude Code Environment Report (2026-12-23)]] | how the setup was checked and improved, before and after, four sample lookups |
| [[Claude Code Workflow and Blender Pipeline Report (2026-12-23)]] | where the usage goes, how to work in short sessions, Blender without a window |

Workstation map: `D:\RobloxDev\CLAUDE.md`; short start for people: `D:\RobloxDev\Docs\workflow\QUICK-START.md`.
