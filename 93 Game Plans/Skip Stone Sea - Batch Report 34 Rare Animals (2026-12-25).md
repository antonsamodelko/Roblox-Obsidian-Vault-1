# Skip Stone Sea - Batch Report: 34 Rare Animals (2026-12-25)

> Version v0.18, on this PC only. The online private game still has v0.17. Bigger picture: [[Skip Stone Sea - Master Plan Progress v0.18 (2026-12-25)]]

## 1. What changed

- **Animals:** 34 new Blender animals are uploaded to Roblox (1,245 meshes, all Restricted) and built into v0.18. 190 of 262 animals now have the new look, 72 are left.
- `src/client/Animals`: 32 new animal files; Abyss Whale and Aurora Whale replaced by their new look
- `src/client/CreatureModel.luau`: menu pictures
- `src/shared/Looks.luau`: far-away colours of the Surf Tiger and the Phoenix King
- Tools only, not in the game: `upload.mjs`, `designs.mjs`, `docs/aquarium/test_place.luau`

## 2. Features added and bugs fixed

- **Added:** the new look for these 34:

| Rarity | Animals |
|---|---|
| Primordial (1) | Leviathan |
| Eternal (1) | Star Whale |
| Celestial (1) | Aurora Dragon |
| Colossal (3) | Island Turtle, Magma Titan, Phantom Whale |
| Mythic (10) | Galaxy Dragon, Cursed Griffin, Atlas Elephant, Crystal Unicorn, Ice Mammoth, Sun Lion, Phoenix King, Aurora Whale, Prism Kraken, Ocean King's Steed |
| Legendary (10) | Ghost Wolf, Pegasus, Surf Tiger, Hoard Dragon, Reef Phoenix, Pearl Dragon, Abyss Whale, Fjord Serpent, Temple Guardian, Narwhal |
| Epic (8) | Prism Swan, Moon Fox, Ash Phoenix, Thunder Bird, Smoke Serpent, Crystal Bat, Baby Yeti, Tropical Toucan |

- **Fixed:** the Leviathan's head was cut off in its menu picture. 10 more animals touched or passed the edge of their card (worst: Mer Turtle, Abyss Whale, Narwhal). All 190 fit now.
- **Fixed:** the Aquarium test file no longer gave you its animals.

## 3. Watch this in the playtest

- **Slow first look:** an animal shows its old simple model until the new one has loaded. With all 34 asked for at once, one needed between 80 and 119 seconds. Do you ever see an old model in normal play, and for how long?
- **Giants on a weak phone:** up to 12,000 triangles each. Does the Aquarium stutter with several of them?
- **Second account:** can another player see the Restricted animals?
- **Menu pictures:** does any animal still look cut off or too small?

**Tested:** 12 automatic checks; in Studio with one player all 190 animals load without script errors, and the Leviathan and the Star Whale swim in the Aquarium. **Not tested:** a phone, a second account, the online game.
