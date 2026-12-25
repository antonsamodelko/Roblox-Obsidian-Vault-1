---
title: Context Retrieval Workflow
aliases: [Vault Index]
date: 2026-12-23
tags: [playbook, ai-workflow, index]
status: verified
---

The index of this vault. It says how to find the two or three notes a task needs. Nobody reads the vault as a whole: it has more than 1,500 notes.

## How to search

1. Say what the task needs, in 3 to 6 words or phrases ("anchor point", "safe area"), not more.
2. Search: `node D:\RobloxDev\_tools\vault-search\search.mjs "anchor point" "safe area" "center|centre"`. It looks into the text of every note and of the active game's `docs/`, and gives at most 8 results with the lines to read.
3. Read only those lines of the best one to three results.
4. Still open? Follow a link (`--note "Name"` shows headings and links), use other words, or add `--topic`. Stop when the question is answered.
5. Searching with Grep instead? One numbered folder, never the whole vault: `.plugins` holds a second copy of the notes.

The search needs no list to be kept up to date: it reads the notes themselves. The script reads the two tables below, so a new topic or an outdated note is one line here.

## What counts more

Running code, then the game's own `docs/`, then our playbooks (90), then the reference notes (01 to 10), then the LihFolk library (11). A result marked `[history]` describes an old version: good for "why did we", wrong for "how is it now".

## Topics

`11/05` means folder 05 inside `11 LihFolk V2`.

| Topic | Start here | Words that belong to it | Folders |
|---|---|---|---|
| `ui` | [[UI UX Playbook]], [[UI Implementation in Luau]] | gui, ui, hud, menu, button, frame, anchor point, layout, responsive, safe area, font, text label, scroll, tooltip | 04, 11/05, 11/21, 11/42, 11/58 |
| `models` | [[Characters Pets and Creatures]], [[Modeling for Roblox]] | blender, mesh, model, creature, animal, fbx, gltf, triangles, polygon, texture, uv, low poly, voxel | 03, 11/06, 11/14, 11/17, 11/44, 11/45, 11/53, 11/54, 11/55 |
| `animation` | [[Animation MOC]] | animation, animate, bone, rig, keyframe, idle, walk, cutscene, camera, tween | 05, 11/08, 11/18 |
| `vfx` | [[VFX MOC]] | vfx, particle, beam, trail, effect, explosion, weather, lighting, atmosphere | 07, 11/07 |
| `audio` | [[Audio MOC]] | sound, sfx, music, audio, volume, ambience | 06, 11/07 |
| `economy` | [[Economy Balancing]], [[Progression Systems]] | economy, price, cost, currency, reward, multiplier, balancing, progression, upgrade, inflation, sink, income | 02, 11/48, 11/10 |
| `money` | [[Monetization Playbook]] | robux, game pass, developer product, monetization, purchase, receipt, premium | 11/11 |
| `multiplayer` | [[Multiplayer Systems]], [[Networking and Remotes]] | multiplayer, remote, replication, race condition, desync, server, latency, network, exploit, cheat, rate limit, trading | 08, 11/03, 11/22, 11/23, 11/41 |
| `saving` | [[DataStore Setup]], [[Data Saving and Player Profiles]] | data store, save, session lock, profile, migration, backup, leaderboard | 08, 11/04 |
| `speed` | [[Performance Playbook]] | performance, fps, lag, memory, draw call, streaming, level of detail, mobile | 11/12 |
| `bugs` | [[Troubleshooting Index]] | bug, error, nil, broken, stuck, twice, crash, debug, symptom | 11/12, 11/23, 11/56 |
| `players` | [[Retention Mechanics]], [[Player Psychology]] | retention, onboarding, tutorial, quest, daily, streak, engagement, churn, analytics, funnel | 02, 11/10, 11/38 |
| `launch` | [[Thumbnail and Icon Design]], [[Viral Concepts]] | thumbnail, icon, title, viral, marketing, launch, algorithm, ads, community | 02, 11/27, 11/61 |
| `world` | [[Environment and Map Design]] | island, map, terrain, level design, prop, environment, skybox, zone | 03, 11/06, 11/33, 11/34 |
| `games` | [[Games MOC]] | competitor, top game, teardown, case study, market | 01, 92, 11/32, 11/59, 11/60 |
| `workflow` | [[AI Assisted Workflow]], [[Timing Meter Throws and MCP Playtesting]] | claude, mcp, agent, studio, rojo, playtest, git, automation, test | 10, 11/01, 11/15, 11/16, 11/39 |

## Old on purpose

Kept because they explain how we got here. The search marks them `[history]` and puts them last. All prototype reports except the newest count as old by themselves.

- History, first designs, partly replaced by the owner's feedback: `Skip Stone Sea - Game Plan*`, `Skip Stone Sea - Final Game Design*`
- History, work notes of finished versions: `Skip Stone Sea - v0.8*`, `Word Bridge Greybox*`

The game's own list is the line "- History" in its `docs/CONTEXT.md`. A single note is marked old with `status: superseded` in its header.

## References

- No outside sources. Measured results: [[Claude Code Environment Report (2026-12-23)]]

Links: [[Studio Playbooks MOC]] · [[AI Assisted Workflow]] · [[00 Home]]
