---
type: playtest
status: greybox playable (private, Studio only)
date: 2026-12-15
project: D:\RobloxDev\Projects\WordBridge
tags: [greybox, playtest, word-bridge]
---
# Word Bridge – greybox results (2026-12-15)

The owner chose to **focus on Word Bridge first**. The Snap Safari greybox is built (`D:\RobloxDev\Projects\SnapSafari`, offline checks pass) but has **not been playtested in Studio yet**.

## What is in the greybox
- **Round loop:**
  - 8 s lobby (a high platform).
  - Teleport into the arena.
  - A 5 s grace period, then the water rises from -6 to 84 studs over the rest of the 90 s round.
  - The goal platform is at 72.
- **Words → objects:**
  - Words: plank, stairs, ladder, bridge, trampoline, boat, balloon, pillar, cloud.
  - Each object builds in front of the player, from the server's view of the character.
  - Objects: max 8 per player, last 30 s, and are cleared every round.
- **Input:**
  - Type a word and press Enter, with autocomplete (a unique prefix is enough; T focuses the box).
  - Or tap a word button.
  - Only a word id from the fixed list reaches the server; typed text is never sent or shown to others.
- **Vocabulary:**
  - Starts with plank, stairs and ladder.
  - Word Packs cost 40 coins earned in play (no Robux), and their odds are shown in the Words panel.
  - Words index x/9.
- **Rewards:** participation 5 + 1 per 10 s survived; survive +20; top of the tower +30. Rounds and Wins are saved.

## Verified live in Studio (MCP smoke test)
| Check | Result |
|---|---|
| Data loads; starter words granted | inventory plank/stairs/ladder, words 3/9 |
| Word said in the lobby | ignored (0 objects at round start) |
| Tap the **stairs** button (real UI click) | stairs built (4 parts) |
| Unowned word, a table argument, wrong case, 10× spam | only 1 plank accepted; no cloud |
| Type "lad" + Enter | suggestion "ladder", then ladder built |
| 2 Word Packs via the UI button | coins 106 → 26, +2 new words, new buttons appear |
| Water rising | 8.7 → 10.8 in 2 s |
| Drop below the water | out of the round, back to the lobby, Rounds +1, coins paid |
| Save → reload | identical (MemoryStore in an unpublished place) |
| Console | no script errors |

Screenshots: `D:\RobloxDev\Docs\screenshots\10-wordbridge-round.jpeg`, `11-wordbridge-vocabulary.jpeg`.

## Bugs the playtest caught (fixed, commit 439d101)
1. **Starter words were never given.** `local server = GameServer.start({...})` is not in scope inside its own callbacks in Luau, so `onPlayerReady` errored. Fix: declare `local server` first. *Same pattern to watch in every project.*
2. **Rounds felt over in ~9 s.** The water rose 1 stud/s from the first frame, and you counted as out when it reached your waist. Fix: a 5 s grace period, and drowning only at head height.

Test-tool note: Studio MCP `user_keyboard_input` does not type characters into TextBoxes. The smoke test clicks the box (focus verified), then sets the text and submits with Enter via `ReleaseFocus(true)`.

## Not yet known (needs real people)
- Is it fun? Does typing under pressure feel exciting or stressful? That needs 3–5 real players, especially younger ones and mobile.
- Mobile: the word buttons work, but the layout hasn't been checked on a phone-sized screen.
- Balance: are 90 s rounds and the water speed right? Do the starter words alone reach the top?
- Multiplayer: no test yet with 2+ players (shared objects, griefing by blocking others).

## Suggested next steps
1. Private playtest with 2–4 real players (Studio Team Test or a private place), and note when they laugh, get stuck or quit.
2. Add the party-game hook from the research: a shared round with everyone in it and a "last one standing" winner.
3. Then decide: continue to a first playable, or switch to Snap Safari.

Related: [[Decision - Next Game (2026-12)]] · [[2026-12 Game Opportunity Research]]
