---
title: Claude Code Environment Report (2026-12-23)
date: 2026-12-23
tags: [playbook, ai-workflow, claude, blender, report]
status: tested
---

# Claude Code environment: report

The working environment of the studio was checked, measured and improved. The game itself was not touched, nothing was published, uploaded or bought. How everything works today: `D:\RobloxDev\Docs\workflow\ENVIRONMENT.md`; short start: `QUICK-START.md` beside it. The first round (morning of the same day): [[Claude Code Workflow and Blender Pipeline Report (2026-12-23)]].

## 1. What was wrong

- **The rules didn't load where the work happens.** A session started in a game's folder got one line ("read AGENTS.md"), not the rules. Claude Code silently skips an import that lies outside the start folder.
- **The vault was never read as a whole**, but the `roblox-*` skills told Claude to read their index first. For coding that is 209 KB, about 52,000 tokens, before the first line of work.
- **A plain word search found too much:** "GUI" 308 notes, "Blender animal" 1,218.
- **The test command ran one of the game's six test files**, and the Studio test had not passed since about v0.5.
- **A second working copy of the game didn't build**, and one test failed there because of Windows line ends.

## 2. Before and after

| | Before | After |
|---|---|---|
| Rules loaded in a game's folder | a pointer of 87 tokens | general rules, map, game file (3.4k tokens) |
| Start of a session, usual vault folder | 44.1k tokens | 43.8k |
| Start of a session, game folder | 43.8k, rules missing | 45.9k, rules there |
| Text the coding skill asks for first | 209 KB | nothing: search |
| Vault search for a GUI question | 308 notes, 4.8 MB | 8 results, about 2,700 characters, 0.3 s |
| Test command | 1 of 6 test files, 16,276 characters of output | all 6, plus lint, format, build: 19 s, 515 characters; without the world audit 4 s |
| Test inside Studio | hung | passes in 33 s, real throws |
| Opening a build in Studio | start, wait, look for it, move the window | one command, 7 to 10 s |
| Blender report | triangles, size, names, materials | also pieces, draw calls, textures, each piece's pivot |
| Second working copy | build fails | all 10 checks pass |

The start of a session can hardly get smaller: 41,000 of the 44,000 tokens are Claude Code's own tools, skills and texts. The real cost is long conversations: 89 % of the usage since 15 December was spent above 150,000 tokens. So the best saving stays "new task, new session".

## 3. Four lookups, before and after

The same four small tasks went to a fresh assistant (Opus 5.6, medium effort, reading only), once with the old rules, once with the new ones. **One run each: an indication, not a proof.** What was read comes from the record, not from its own words.

| | Old rules | New rules |
|---|---|---|
| Vault: searches and reads | 20 calls, 31,600 characters | 9 calls, 23,300 characters |
| All results together | 193,900 characters | 159,500 (16,200 of them the rules, read by hand) |
| Tokens read for the first time | 164,000 | 112,000 |
| Time | 131 s | 123 s |

| Task | Words searched in the vault | Read | Fitting? |
|---|---|---|---|
| Leave button centred at the bottom | anchor point · center/align · safe area | [[Safe Areas and Insets]] 1-60 | yes: also names the power meter that is in the way |
| One more animal, the Clam | draw call · triangle budget · blender | [[Mesh Optimization for Mobile]] 4-25, the game's `docs/animals/README.md` | yes: noticed that clams belong to round 2 and need an OK |
| Island 16 to 17 too slow | price curve · time to next · simulation | [[Balancing with Spreadsheets and Data]] 4-23 | yes: the numbers, what was tried, how to test |
| Two players buy the same egg | race condition/yield · session lock · refund | [[Debugging Race Conditions and Yield Order]] 210-260 | yes: the old run searched one folder and found nothing on this |

Left out each time: creature notes for the GUI task, economy for the model, UI for the economy, and all old reports. No index and no folder was read whole, in neither run.

## 4. How to find something here

`node D:\RobloxDev\_tools\vault-search\search.mjs "two or three" "specific phrases"`, then only the lines it names. Topics, their words and the list of old notes: [[Context Retrieval Workflow]].

## 5. Blender without a window

`node D:\RobloxDev\Assets\_pipeline\blender\blend.mjs build testblock` builds, checks, draws and exports a test block (BLEND, FBX, GLB) and opens the files again: 1.6 s. The crab and the Magma Bull, built again from their recipes, are identical to the files in the game. Eight kinds of mistakes were tried: a clear message each time, no Blender left running. The upload to Roblox stays a separate step with the owner's OK.

## 6. Lessons

- Test how instructions load. "It's in the file" does not mean "it's in the session": `/context` shows it.
- A skill's first sentence decides how much is read. "Start with the index" is expensive.
- Studio draws nothing while the display is off (Windows: after 5 minutes). Then keyboard tests hang too. `_tools\studio\wake.ps1` helps.
- A test nobody runs breaks unseen. One command for all tests with one line each gets used.
- An economy note and the code differ slightly (138 or 145 throws for island 17); it is in the game's `KNOWN-ISSUES.md`. The prices in the game were not changed.

## 7. Limits

- A saving over a whole real task is not proven. Compare after a few normal sessions: `_tools\claude-usage\usage.mjs`.
- The search finds words, not meanings: add synonyms with `|`.
- Not tried: the app's own worktree switch with the changed location, a real phone, real saving.

## References

- No outside sources. Measured on this PC on 2026-12-23. Raw notes: `D:\RobloxDev\Docs\sessions\env-2026-12-23-worklog.md` and `env-2026-12-23-worklog-2.md`. Old versions of all changed files: `D:\RobloxDev\Docs\backups\claude-config-2026-12-23-evening\README.md`.

Links: [[Context Retrieval Workflow]] · [[AI Assisted Workflow]] · [[Studio Playbooks MOC]]
