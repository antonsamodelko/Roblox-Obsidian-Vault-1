---
type: playbook
author: original
status: draft
---
# Multiplayer Systems

**Upstream research:** [[Networking and Remotes]], [[Security and Anti-Exploit]], [[Social Features and Multiplayer Hooks]], [[Trading Systems]].
**Official docs:** client–server model and remote events, https://create.roblox.com/docs/scripting/events/remote, and security tactics, https://create.roblox.com/docs/scripting/security/security-tactics.

## Server authority rules (required for every game)
1. The client sends **intent** ("buy upgrade 3", "collect node 12"), never results ("set coins to 999").
2. The server checks the request: types, ranges, ownership, distance to the target, cooldown, price.
3. Rate-limit every RemoteEvent per player (a token bucket in `Systems/src/Net`).
4. RemoteFunctions: never call the client from the server with `InvokeClient`; it can hang forever.
5. Anything that matters (currency, inventory, progress, purchases) lives only in server state and DataStores.

## Patterns (Original)
- One `Remotes` folder created by the server at startup; names in a shared constants module.
- Replicate player state with attributes on the Player (simple values) or a small state module with change events.
- Trading: both players confirm, the server re-checks ownership at commit time, and both inventories update in one function. Log every trade.
