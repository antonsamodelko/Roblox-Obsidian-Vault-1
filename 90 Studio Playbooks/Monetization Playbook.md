---
type: playbook
author: original
status: draft
---
# Monetization Playbook

**Upstream research:** [[Monetization Patterns]].
**Official docs:**
- Passes: https://create.roblox.com/docs/production/monetization/game-passes
- Developer products: https://create.roblox.com/docs/production/monetization/developer-products
- Subscriptions: https://create.roblox.com/docs/production/monetization/subscriptions
- Policy on paid random items: https://create.roblox.com/docs/production/monetization/paid-random-items

## Product types
| Type | Bought | Use for |
|---|---|---|
| Game pass | once | 2x cash, VIP area, extra pet slot, auto-collect |
| Developer product | repeatedly | currency packs, instant hatches, boosts |
| Subscription | monthly | daily stipend, permanent boost while subscribed |

## Implementation rules (required)
- Grant developer products only in `MarketplaceService.ProcessReceipt` on the **server**. Save the grant **before** returning `PurchaseGranted`, and keep a record of `PurchaseId` so the same purchase is never granted twice.
- Check passes with `UserOwnsGamePassAsync` on the server, cache the result for the session, and listen to `PromptGamePassPurchaseFinished` for in-session buys.
- Never let a RemoteEvent from the client grant anything paid.
- Paid random items (eggs bought with Robux) must show odds, per Roblox policy. Link from the egg UI.

## Studio rules (Original)
- Offer value that saves time, not that blocks content. Every pass should still feel fair to free players.
- Put the shop button on the HUD from day one, but keep the first purchase prompt off the first 3 minutes of play.
