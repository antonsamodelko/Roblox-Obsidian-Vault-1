---
title: Claude Code Workflow and Blender Pipeline Report (2026-12-23)
date: 2026-12-23
tags: [playbook, ai-workflow, blender, report]
status: tested
---

# Claude Code workflow and headless Blender: report

Two results: a leaner way of working with Claude Code, and a Blender pipeline that runs without opening Blender. How to use them: `D:\RobloxDev\Docs\workflow\README.md` and `D:\RobloxDev\Assets\_pipeline\blender\README.md`. See also [[Context Retrieval Workflow]].

## 1. What used up the usage

Measured on three long sessions, 2,471 calls (`D:\RobloxDev\_tools\claude-usage\usage.mjs`):

- **90.9%** was spent while the conversation was already longer than 150,000 tokens. Every call pays again for everything before it.
- About 69,000 tokens are loaded in every call, most of it tool descriptions of connectors.
- 99 files were read again without a change; about 800 pictures of some 3,200 tokens each.
- Rebuilding the cache after long breaks: 8 to 15%.

## 2. Loading context

Five steps in `C:\Users\anton\.claude\CLAUDE.md`: state (`docs/PROGRESS.md`), map (`docs/CONTEXT.md`), keyword search, parts of files, and deeper only with a reason. Before every change: who uses this code, and was there an earlier decision.

## 3. Instructions and documentation

`D:\RobloxDev\AGENTS.md` shortened from 8,287 to 3,795 bytes; details moved to `D:\RobloxDev\Docs\workflow\` (`OWNER-RULES.md`, `STUDIO-MCP.md`, `PROGRESS-TEMPLATE.md`, `README.md`). The project got `KNOWN-ISSUES.md`, `PROGRESS.md`, `STUDIO-TESTING.md`. Nothing was deleted; the old versions are in `D:\RobloxDev\Docs\backups\claude-config-2026-12-23\`.

## 4. Subagents

`C:\Users\anton\.claude\agents\scout.md` (looks things up) and `studio-tester.md` (works through a test list). Rule: only for big, separate questions, because each agent starts by loading about 50,000 tokens. **Neither has been tried yet**: they only exist in sessions started after they were written.

## 5. Studio (MCP)

Text before pictures, one script instead of many calls. New: `D:\RobloxDev\_tools\studio\ui-check.luau` finds text that is too small, cut off or overlapping. Used for real on the Quests window: 59 findings on five screen sizes went down to 12 small ones (part of that because the check itself first measured some texts too small).

## 6. Sessions

A hook (`D:\RobloxDev\_tools\claude-workflow\session.mjs`) shows at the start where each project stands, seen working after every compaction, and saves a note when a session stops. `/handoff` writes the state down. The conversation is shortened earlier (250,000 instead of about 400,000 tokens).

## 7. Effort

low: questions and small changes · medium: normal work (the default) · high: new systems, saves, economy, security, unclear bugs · xhigh: one expensive decision · max: not needed.

## 8. Blender

Blender 5.3.1 in `D:\RobloxDev\_tools\blender`, started without a window by `node blend.mjs …` with a time limit, a log and a clear error code.

## 9. Architecture

`blend.mjs` (command line) → `job.py` (inside Blender: build, clean, colour, check, picture, export, reopen) → `kit/` (tools) + `models/` (one file per kind of model).

## 10. Modelling kit

Bodies from width and height curves, tubes, fins, lathe, cutting, bevel, decimate, fuse, mirror, painting by position, vertex colours, palette texture, UV. Every number of a model is a parameter.

## 11. Export and checks

FBX, GLB, OBJ with Roblox's axes and scale. Refused when it has holes, flipped faces, loose parts, wrong size or too many triangles. Every export is opened again and compared.

## 12. Demonstration

A shark (6,882 triangles, 4 s) and a jellyfish (5,268, 2 s), each looked at and improved. 48 variants in 51 s: 47 built, 1 correctly refused for too many triangles. Self-test: 0 failed.

## 13. Roblox

The shark was built in Studio from its data (EditableMesh): 6,882 faces, 0 refused, right size, right way up, right colours. **The normal Import 3D window was not tested:** it uploads a permanent asset, which needs the owner's OK.

## 14. Limits

- No proven saving yet (point 16).
- Blender: no rigs, no animation. A green check means a valid file, not a nice model: always look at the picture.
- The fixed cost of connectors is still there; only the owner should switch connectors off.

## 15. Recommended way of working

1. One task, one session. Start fresh for the next task; the state is in the files.
2. End with `/handoff`.
3. Put the whole wish in one message.
4. Effort medium, high for hard things.
5. Switch off connectors you don't use in that session.

## 16. Before and after

| | Before | After |
|---|---|---|
| Same small task A | 355,751 units | 332,135 (-6.6%) |
| Same small task B | 321,247 units | 344,650 (+7.3%) |
| Long main session, units per call | 58,600 | 58,100 |
| Average size of a file read there | 10,600 characters | 5,000 |

**So: files are read in smaller pieces, but the total has not measurably gone down.** The long session began before the changes, which is why the biggest lever, short sessions, could not show up. A fair test is one normal task in a new session, measured with `usage.mjs --since <time>`.
