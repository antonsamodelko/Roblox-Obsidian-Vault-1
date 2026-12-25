---
type: playbook
author: original
status: draft
---
# AI-Assisted Workflow

**Upstream research:** [[Reference Driven Roblox Workflow]], [[Feature Triage and Build Contract]], [[Evidence and Quality Review]].
**Official docs:** Roblox Studio MCP server, https://create.roblox.com/docs/studio/mcp.

## The loop for any feature (Original)
1. **Brief** – the AI reads the relevant playbook and vault notes (Claude Code also loads the vault's `roblox-*` skills).
2. **Contract** – write the acceptance tests in plain words (what the player does, what must happen, what must not).
3. **Code** – in the Rojo project's `src/`, reusing `D:\RobloxDev\Systems` modules.
4. **Unit test** – pure-logic modules tested with Lune (`lune run tests`), no Studio needed.
5. **Studio test** – through the Studio MCP: sync with Rojo, start a playtest, read the output, check for errors, take a screenshot.
6. **Commit** – a git commit with a clear message. Record decisions in the project's `docs/decisions.md`.

## Tool roles
| Tool | Role |
|---|---|
| Claude Code | main agent: code, tests, git, files |
| Roblox Studio MCP | inspect and edit the live place, run Luau, playtests, console output, screenshots |
| Rojo | files on disk ↔ Studio scripts |
| Obsidian vault | knowledge the agent reads before building |
| Blender (CLI) | scripted low-poly asset generation and FBX/glTF export |

## Studio rules (Original)
- The AI must read existing code before changing it, and must test instead of assuming.
- Studio MCP's `execute_luau` runs arbitrary code in the open place; review destructive code and save first.
