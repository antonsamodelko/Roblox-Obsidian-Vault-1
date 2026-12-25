---
tags: [studio-playbook, ai, assets, production]
updated: 2026-12-15
---
# Roblox AI Asset Generation – test results

Tested through the Studio MCP on 2026-12-15 in the private "RobloxDev Sandbox" place. **No Robux was spent**; the generators are free to use. Screenshot: `D:\RobloxDev\Docs\screenshots\04-ai-generated-chest-tree-material.jpeg`.

| Tool | Prompt | Result | Verdict |
|---|---|---|---|
| `generate_mesh` | stylized low-poly wooden treasure chest with gold trim, `segmentation: explicit`, parts `base, lid` | Model with two MeshParts, `base_geom` and `lid_geom`, textured. Tagged `RBX_AI_GENERATED`. It is also uploaded as an asset to the account (id 71707912807169). | ✅ Works. Segmented parts can be scripted (e.g. hinge the lid). |
| `generate_procedural_model` | stylized low-poly tree with trunk height, canopy size, layers, colours | `ProceduralModel` "LowPolyTree" (trunk plus 4 tiers). Attributes: `TrunkHeight`, `CanopyLayers`, `ColorLeafDark`, `ColorLeafLight`, `ColorTrunk`, `Material`. Changing an attribute regenerates the model. | ✅ Works. Best for variations: one generation, many trees. |
| `generate_material` | mossy stylized cobblestone (base Cobblestone, Organic) | MaterialVariant `MossyCobble` in `MaterialService.AssistantMaterials`. Applied to a part via `Material = Cobblestone, MaterialVariant = "MossyCobble"`. | ✅ Works. |
| `generate_texture` | re-texture the chest: weathered dark oak and gold trim (Fast mode) | New `TextureContent` on both chest MeshParts | ✅ Works. Quality mode gives 4K PBR. |
| Animation | — | The MCP has **no animation generator**. | ❌ Not available. Write KeyframeSequences in code (CrystalCove `MineAnimation.luau`, verified), use the Animation Editor, or use `auto_setup_avatar` / `generate_avatar` for rigged avatars (not tested yet). |

## How to call them

- Pass `async: true`, then call `wait_job_finished` with the jobId. External clients are capped at 45 s per wait, so repeat the wait if the job is still running. Each generation took about 30–90 s.
- Results land in Workspace (models) or MaterialService (materials). Move them into the game's asset folder and record each one in `D:\RobloxDev\Assets\ASSET_SOURCES.md`, with source "Roblox AI generation", the prompt and the date.

## Licensing and ownership

Generated assets belong to the account that generated them, under Roblox's terms. Read Roblox's current AI terms before selling AI-made items as UGC.

## Not tested yet

`generate_scene`, `generate_avatar`, `segment_mesh`, `auto_setup_avatar`.
