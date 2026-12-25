# Laptop Setup: Apps and Tools (2026-12-25)

Everything the desktop uses to work on the Roblox games. Checked on the desktop, not yet tried on the laptop.

## Apps to install

| App | Version here | For | Command for PowerShell |
|---|---|---|---|
| Roblox Studio | newest | building, testing, publishing | `winget install Roblox.RobloxStudio` |
| Claude (desktop app) | 20.3155 | me, with Claude Code inside | `winget install Anthropic.Claude` |
| Obsidian | 1.15.1 | notes | `winget install Obsidian.Obsidian` |
| Git | 2.56.1 | saves every version | `winget install Git.Git` |
| GitHub Desktop | 4.0.1 | sync with buttons | `winget install GitHub.GitHubDesktop` |
| Node.js | 24.24.0 | runs our scripts | `winget install OpenJS.NodeJS.LTS` (gives a newer one, 26) |
| Blender | 5.3.1 | 3D animals | `winget install BlenderFoundation.Blender` |
| FFmpeg | 9.1 | picture sheets and films | `winget install Gyan.FFmpeg` |
| Rokit | manager for the six tools below | installs them | `winget install Rojo.Rokit` |

On the desktop, Git, Node and Blender also sit inside `D:\RobloxDev\_tools`. Our scripts expect some of them there.

## Small tools, installed through Rokit

| Tool | Version | For |
|---|---|---|
| Rojo | 7.7.1 | turns the code files into the game |
| Lune | 0.11.2 | runs the automatic tests |
| StyLua | 2.7.0 | formats code |
| Selene | 0.33.0 | finds mistakes in code |
| luau-lsp | 1.71.0 | checks types |
| Wally | 0.3.2 | packages, not used at the moment |

## Add-ons

- **Roblox Studio:** the Rojo plugin; the Studio connection to Claude (MCP)
- **Claude:** Ponytail; nine plugins from the vault (coding, game design, UI, cartoony UI, 3D models, animation, VFX, audio, top games); own rules, agents, skills and memory in `C:\Users\anton\.claude`
- **Obsidian (knowledge vault):** Galaxy View, Obsidian Git

## Not on GitHub yet

- **Skip Stone Sea and the seven other games, `Systems`, `Templates`.** They are only on the desktop.
- `C:\Users\anton\.claude` (Claude's rules and memory)
- `_tools\blender`, `_tools\node`, `_tools\git` (big programs, better installed than synced)

On GitHub: the `RobloxDev` folder's rules, scripts and docs, and the knowledge vault.

## Watch out

- Our scripts use the path `D:\RobloxDev`. A laptop without a D: drive needs a workaround first.
- Work on one computer at a time, and sync before you switch.
