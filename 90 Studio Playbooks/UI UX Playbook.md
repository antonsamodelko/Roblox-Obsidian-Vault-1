---
type: playbook
author: original
status: draft
---
# UI / UX Playbook

**Upstream research:** `04 UI and GUI/` (top-game UI breakdowns, patterns, Luau UI components), the `cartoony-ui` skill.
**Official docs:** UI overview https://create.roblox.com/docs/ui, plus the UI pages on layout and constraints.

## Rules for every screen (Original)
- **Mobile first.** Most Roblox players are on phones. Test with Studio's device emulator at phone size before you call a screen done.
- Use **Scale** sizing, plus `UIAspectRatioConstraint` on buttons and panels, and `UISizeConstraint` to cap size on desktop.
- Thumb zones: primary buttons bottom-right, HUD currency top-left/top-centre, menus open in the centre.
- At least 44×44 px tap targets at phone size.
- One `ScreenGui` per feature (HUD, Shop, Inventory), with `ResetOnSpawn = false`.
- Every button gets hover/press tween feedback (scale 1 → 0.95 → 1) and a click sound.

## Code structure (Original)
- UI scripts only *display* state and *request* actions. All validation happens on the server (see [[Multiplayer Systems]]).
- Data flows server → client through attributes or a replicated state module; the UI listens for changes and re-renders.
- Reusable components (Button, Panel, ItemCard, Notification) live in `D:\RobloxDev\Systems\src\UI`.
