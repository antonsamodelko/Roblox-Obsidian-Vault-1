---
type: playbook
author: original
status: draft
---
# Performance Playbook

**Upstream research:** [[Code Performance and Optimization]], [[Performance Budgets and Optimization]] (art budgets).
**Official docs:** performance optimization, https://create.roblox.com/docs/performance-optimization (MicroProfiler, Developer Console, streaming).

## Checklist before every playtest (Original)
- **StreamingEnabled on** for any map bigger than one room; design client code to cope with parts not existing yet (`WaitForChild` with a timeout, or `ChildAdded`).
- Anchor everything that doesn't need physics.
- No `while true do wait()` loops per object. Use one central loop, `Heartbeat` connections or `task.delay`.
- Disconnect events and `Destroy()` objects when finished (memory leaks show in the Developer Console → Memory).
- Few unique meshes and textures; reuse via packages. Keep triangle counts within the vault's art budgets.
- Particle emitters: keep `Rate` and `Lifetime` low; disable when off-screen.

## How to profile
1. Play with phone emulation; open the Developer Console (F9) and check Memory and Scripts.
2. Ctrl+F6 opens the MicroProfiler to find frame spikes.
3. Record the numbers in the project's `docs/test-log.md`.
