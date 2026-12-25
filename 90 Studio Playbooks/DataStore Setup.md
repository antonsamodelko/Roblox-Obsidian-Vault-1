---
tags: [studio-playbook, datastore, production]
updated: 2026-12-15
---
# DataStore Setup (real persistent saving)

## Why DataStores fail by default

DataStores only work when:

- the place is saved to Roblox (it has a PlaceId), and
- **Experience Settings → Security → "Enable Studio Access to API Services"** is on for Studio testing.

Unpublished local `.rbxl` files can't use them. That's why `Systems.GameServer` and CrystalCove fall back to an in-memory store and set `ReplicatedStorage.SaveBackend = "MemoryStore"`.

## What was set up (2026-12-15)

- A **private** experience, **"RobloxDev Sandbox"**: place 108604493674790, universe 10788347354.
  - Created with File → Save to Roblox As → Create new experience.
  - Team Create off. Gen-AI data sharing off.
  - **Not published**, so players can't find or join it.
- Studio Access to API Services: **on**. Everything else in Security stays off, including HTTP requests, third-party sales and teleports, and Mesh/Image APIs.

## Verified result

Test run on the CrystalCove build inside the sandbox:

| Step | Result |
|---|---|
| Playtest 1 | `SaveBackend = DataStore`, data loaded, coins 0 |
| Mined 2 crystals | coins 3 |
| Stopped the playtest | save on leave + BindToClose |
| Playtest 2 (new server) | coins **3**, loaded back from Roblox |
| Raw `GetAsync` on `CrystalCove_PlayerData_v1` | record holds coins 3 and the session-lock field |

Persistence works end to end.

## How to use it

- Testing real saves: open "RobloxDev Sandbox" in Studio (it's in Recents) and sync the game in with Rojo. The DataStore name is `<GameName>_PlayerData_v1`, so games don't collide.
- Each real game should get its **own** experience when it's ready, with the same settings.
- Before launch, raise the store version suffix (`_v1` → `_v2`) only on purpose: it starts everyone fresh.

## Notes found during the test

- The sandbox shows "EditableMesh is not accessible" because **Allow Mesh / Image APIs** is off. CrystalCove falls back to plain parts automatically. That setting has its own terms of use, so turning it on is the owner's decision.
- Studio's playtest user writes to the real DataStore. Use `TestHooks` or the DataStore Manager (Creator Hub) to reset test data.
