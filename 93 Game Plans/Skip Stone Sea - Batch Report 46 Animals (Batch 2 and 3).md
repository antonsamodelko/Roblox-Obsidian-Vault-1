Playtest Cycle: 3 / 4 (Next full Studio + phone playtest on prompt 4)

# Skip Stone Sea - Batch Report 46 Animals (Batch 2 and 3)

> **Status (2026-12-25): the last 46 are built, on this PC only.** Nothing of them is uploaded or published, no Robux spent. They wait for your look at the sheets and your "Yes, upload."
> With them all 262 animals have a new model. Branch `v0.22-animals-batch-1`. Follows [[Skip Stone Sea - Batch Report 25 Animals (Batch 1)]] (those 25 are uploaded, not published).

## 1. What changed

21 new Pets and 25 new Aquarium creatures, each with three movements.

### Batch 2 (25)

| Animal | Goes to | Triangles | Pieces | Special move |
|---|---|---|---|---|
| Berry Hedgehog | Pet | 4,996 | 11 | rolls over once, then has four berries |
| Crystal Bunny | Pet | 4,438 | 14 | taps its crystal ears together |
| Nebula Panther | Pet | 5,761 | 18 | creeps low, leaps through a cloud of stars |
| Snow Bunny | Pet | 4,935 | 16 | rolls up into a snowball, hops out |
| Arctic Husky | Pet | 4,700 | 14 | digs in its paws and pulls |
| Snow Leopard | Pet | 5,070 | 14 | wraps itself in its tail and yawns |
| Ember Fox | Pet | 4,680 | 18 | chases its own burning tail |
| Rose Drake | Pet | 5,985 | 23 | breathes a storm of petals |
| Frost Drake | Pet | 5,873 | 25 | sneezes a small snowstorm |
| Map Parrot | Aquarium | 4,344 | 12 | rolls out its map and points at a spot |
| Lagoon Flamingo (file: Flamingo) | Aquarium | 4,076 | 12 | changes legs and wobbles |
| Night Owl | Aquarium | 4,148 | 11 | turns its head all the way round |
| Puffin | Aquarium | 3,736 | 11 | throws a fish up and catches it |
| Frost Gull | Aquarium | 4,644 | 13 | shakes off its snow, new snow falls |
| Penguin | Aquarium | 2,880 | 8 | slides around on its belly |
| Snow Owl | Aquarium | 4,990 | 13 | opens its wings, snowflakes drift down |
| Ash Moth | Aquarium | 4,738 | 23 | beats its wings, dust floats down |
| Snow Fox | Aquarium | 4,858 | 16 | jumps and lands nose-first in the snow |
| Polar Bear | Aquarium | 4,370 | 13 | sits down and holds up a 10 |
| Glacier Worm | Aquarium | 3,944 | 12 | drills into the ground, comes up elsewhere |
| Fire Newt | Aquarium | 4,734 | 16 | stretches out, its spots light up |
| Salamander | Aquarium | 4,974 | 15 | stands proudly in a small fire |
| Prism Sea Dragon (file: PrismDragon) | Aquarium | 5,983 | 25 | breathes out a rainbow |
| Magma Dragon | Aquarium | 5,947 | 26 | belly shines, then it blows fire |
| Bone Dragon | Aquarium | 5,804 | 21 | roars until its jaw falls off |

### Batch 3 (21)

| Animal | Goes to | Triangles | Pieces | Special move |
|---|---|---|---|---|
| Soot Boar | Pet | 4,982 | 14 | rolls in ash |
| Cinder Hound | Pet | 4,664 | 23 | sits, gives a paw, wags sparks |
| Temple Cat | Pet | 4,018 | 14 | licks one paw and looks down on you |
| Stone Ram | Pet | 3,358 | 11 | runs head first, little stones roll off |
| Sphinx Cub | Pet | 4,812 | 14 | starts a riddle, scratches its head |
| Cloud Sheep | Pet | 4,848 | 14 | shakes itself, it rains a little |
| Star Hamster | Pet | 4,934 | 22 | fills its cheeks, a star shoots out |
| Rainbow Pony | Pet | 5,152 | 13 | trots on the spot, a rainbow grows |
| Moon Rabbit | Pet | 4,730 | 14 | jumps very high and sinks slowly |
| Golden Scarab (file: Scarab) | Pet | 4,296 | 17 | rolls its gold ball around itself |
| Obsidian Drake | Pet | 4,854 | 19 | polishes one wing |
| Jade Drake | Pet | 5,995 | 18 | wakes up and stretches, leaves fall off |
| Dragonet | Aquarium | 4,928 | 16 | bites a stone, checks its teeth |
| Sea Dragon | Aquarium | 5,802 | 17 | swims in a circle, a whirlpool of light turns |
| Vine Lizard | Aquarium | 4,786 | 16 | rolls its tail up, lets it spring open |
| Jade Snake | Aquarium | 3,216 | 14 | its blocks click round one by one |
| Stone Serpent | Aquarium | 3,802 | 19 | turns into a statue, signs light up |
| Sky Serpent | Aquarium | 5,630 | 19 | ties itself into a bow |
| Rainbow Dragon | Aquarium | 5,884 | 15 | jumps, its path stays as a rainbow |
| Horizon Swan | Aquarium | 5,010 | 12 | the sun sets and rises between its wings |
| Horizon Phoenix (file: Peacock) | Aquarium | 5,668 | 20 | opens its whole fan and shakes it |

## 2. What was tested

- All 12 automatic checks pass, 0 failures (animal data: 2,390). luau-lsp: only old notes, none in the animal files.
- All 46 looked at from four sides and in movement, as pictures from Blender.
- Card size: calculated, not seen in the game. All 46 stay inside the card.
- Not tested: the 46 inside Roblox, on a phone, or next to other animals. That needs the upload first.

Good to know:
- Until the upload these 46 keep their old simple look in the game.
- The Penguin has 8 pieces and four others have 11, below your 12. That is lighter for phones and nothing is missing.
- The Magma Dragon has 26 pieces, your upper limit. The Frost Drake and the Prism Sea Dragon have 25.
- 14 are above 5,000 triangles, all Rare or higher. All stay below your 6,000.

## 3. What is next

1. You look at the sheets and say what to change, or "Yes, upload."
2. The next prompt is number 4 of the cycle: full playtest in Studio and on the emulated phone.
3. Publishing needs its own yes.

## Contact sheets

All in `D:\RobloxDev\Projects\SkipStonePrototype\build\animals\`:

- `batch2-1-pets.png`
- `batch2-2-birds.png`
- `batch2-3-dragons-and-more.png`
- `batch2-all-movements.png`
- `batch3-1-pets.png`
- `batch3-2-aquarium.png`
- `batch3-all-movements.png`

In the movement sheets: row 1 rest, row 2 moving, rows 3 and 4 the special move.
