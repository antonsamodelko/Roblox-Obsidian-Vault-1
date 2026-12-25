---
title: Skip Stone Sea - Giant Sea Visitor Design
type: design
status: waiting for the owner
created: 2026-12-23
game: Skip Stone Sea
tags: [skip-stone-sea, design, event, giant]
---

# Giant Sea Visitor: design and technical plan

**Nothing of this is built.** No model, no script, no placeholder. It waits for your OK, and you design the creatures yourself. This note says what the encounter does, how it stays fair, and where it fits in the code. Everything about looks is an empty sheet for you (section 7).

Numbers marked *calculated* come from the game's own rules and the throw rhythm of the economy simulator (one throw about every 12.4 seconds). No real player has tested any of this.

## 1. The idea in five lines

1. Every so often a giant shadow glides into the lane you throw in.
2. Your stones make it curious. Each stone that skips over it brings it closer to the surface.
3. It follows the wake of your stone.
4. One last good throw, and it leaps beside your landing.
5. You **meet** it. You never catch, sell or fight it. The Journal remembers it.

Why it fits: 94% of play time is throwing. The research note ranks "nothing surprises me any more" among the main reasons to stop. This changes what a throw *means* for a minute and a half and needs no new controls.

## 2. Your earlier ideas, checked

| Idea | Verdict | Why |
|---|---|---|
| Every 8 to 12 minutes | **Keep, with two rules** | *Calculated:* somebody who stays 10 minutes meets one with at least a minute left in about 83% of visits. Rule 1: the first one comes 4 to 6 minutes after a new player finishes the tutorial, so a first visit nearly always has one. Rule 2: never two of the same kind in a row for one player. |
| About 100 seconds | **Keep** | About 8 throws. *Calculated:* an average thrower gets 3 stones over it in 99.6% of encounters, a beginner in 95%. At 60 seconds (5 throws) the beginner drops to 68%. |
| First stone overhead raises curiosity | **Keep** | Easy to read: the shadow turns towards the splash. |
| Shadow, then back, then following the wake, then the leap | **Keep the order, make it 3 stones** | Shadow (always) → stone 1: it turns and rises → stone 2: its back shows and it follows the wake → stone 3: it leaps. Four or more steps would leave beginners without the end. |
| "A later stone **may** cause a leap" | **Change: it always does** | A hidden dice roll after three good throws feels like a broken promise. What stays random is *when* it comes, *where* in the lane, and *which way* it leaps. |

## 3. The encounter, second by second

| Time | What the player sees | What they can do |
|---|---|---|
| 0 s | A soft low sound and one line: "Something big is in the water…". A long shadow enters from the side, far out. | Nothing yet. A throw in progress is never interrupted. |
| 5 s | The shadow settles across the lane at about **half of your own usual distance**. | Throw. Any GOOD or better throw passes over it. |
| Stone 1 | It turns towards the splash. The shadow gets darker and bigger. | Throw again. |
| Stone 2 | Its back breaks the surface for a moment. It swims along beside the next stone's wake. | Throw again. |
| Stone 3 | It leaps beside the landing point, big splash, the name appears. New one: a Journal page. | Enjoy it. |
| after the leap | It circles once and dives. Further stones get a small tail splash. | Carry on as normal. |
| 100 s | If it was not woken, it sinks away slowly. "It will be back." | No loss, no red text. |

A throw that falls short (WOBBLY, PLONK) does no harm: the shadow only drifts a little nearer. After two misses in a row it moves to a third of your distance, so nobody is locked out.

## 4. Fairness, chance and rewards

- **Same chance for everybody.** Arm, Spin, stones, pets and the pass change nothing: the place is a share of your own distance. No Robux item may ever call, hold or speed up a visitor.
- **Reward = the meeting itself.** First time with a giant: its Journal page, one title and a fixed 15 Pearls. Later meetings: +1 on its counter and XP like a PERFECT throw. **No Shells**, so nobody waits for it instead of playing, and prices need no rebalancing.
- **Not in scores.** It never changes distance, grade, skips, streak or anything a Daily Challenge or leaderboard counts.
- **No fear of missing out.** It comes back all the time. No countdown to a "last chance", no limited giants.
- **Never on top of something else.** It waits for the tutorial, a Skip Drive, an open reveal card and the first throw on a new island.

## 5. With other players

- The server decides *when*, for everyone at once ("Look! In the water!"). Everybody on the same island sees the same giant at the same step.
- Stones of all players on that island count together: three friends can wake it with one throw each. A single player needs three.
- You get the meeting when at least one of your own stones went over it. Watching alone shows the leap but fills no page, so standing around does not collect giants.
- Somebody who arrives in the middle sees it at its current step.

## 6. By region, repeats, Journal

- **One giant per region: seven in total** (Tropical, Pirate, Exotic, Cold, Volcanic, Ancient, Horizon). It appears on every island of its region. Seven good ones beat thirty similar ones.
- What may differ per region without a new shape: speed, how high it leaps, the sound, the light on the water. The look is yours.
- **Repeats:** the second meeting changes the way it leaps (left, right, over the stone). From the fifth on it greets you: it comes up at the first stone. That is familiarity, not a bonus.
- **Journal:** one new row "Giants met" with seven silhouettes (from your designs) and a counter each. Locker title after all seven.
- **Statistics:** giants met, leaps seen, different giants. They can feed an achievement later. Not a leaderboard: it would reward waiting.

## 7. Yours to design: one sheet per giant

Copy this seven times and fill it in as you like. Nothing is assumed here.

| | Your answer |
|---|---|
| Region | |
| Name | |
| Appearance | |
| Silhouette (what the shadow looks like from above) | |
| Anatomy | |
| Proportions and length | |
| Colours | |
| Materials | |
| Distinctive details | |
| How it moves and leaps | |
| Modelling prompt | |

**Limits from the technical side, so a design works on phones:** at most about 180 studs long (the lane beside the dock is 96 studs free on each side); the shadow must be recognisable from above; one mesh with at most 10,000 triangles and one 1,024 texture, or up to 40 simple parts; tail and body as separate pieces if they should move.

## 8. Technical plan

Everything uses what exists. No new library, no new remote, no new timer on the client.

| Part | Where | What |
|---|---|---|
| The clock | `src/server/Events.luau` | A third state beside weather and Skip Drive: `api.visitor()` and `api.setVisitor()`. Shown to clients as Workspace attributes `VisitorEnds` (server time) and `VisitorId`, like `WeatherEnds`. It asks a hook "may it start now?". |
| The steps | `Events.luau` | One attribute per island in use, `Visitor_<island>` = 0 to 3. Set back when the visit ends. |
| Did the stone pass over it? | `Main.server.luau`, `resolveThrow` | After the catches: `if visitor and grade ~= "PLONK" and result.distance >= share * ThrowRules.greatDistance(arm, spin)`. Raises the step and writes `result.visitor = { id, step, first }`. The client never tells the server anything. |
| Where it is in the water | `src/client/Lane.luau`, `lane.marker` | It already keeps a model at a number of metres while the sea scrolls. Needs one addition: a sideways place (today always the middle). |
| Reacting to the stone | `src/client/Flight.luau` | `Flight.play` already calls back on every skip and on landing. The leap reuses the path of the Mythic leap (`Flight.mythic`). |
| Swimming | new small client file `Visitor.luau`, about 150 lines | Shadow, turning, following, diving. Moves only its own parts, only while it is on screen. |
| Sound and light | `Sfx.luau`, `Coast.luau` | One low sound and one leap sound at the existing volumes; the light change reuses `coast.mythicSky`, weaker. |
| Saving | `Config.DataTemplate` | `Giants = {}`: per giant the first time, times met, leaps. An empty new table needs no migration. |
| Journal | `Panels.luau`, Sea Life tab | One more section. A picture frame like the creatures have. |
| Settings | existing | Reduce motion: no camera move, no light change. Low effects: no spray. |

**Order of work, each step testable alone:** 1 rules and clock with tests → 2 step counting in `resolveThrow` with tests → 3 one giant from your design, moving in the lane → 4 leap, sound, Journal → 5 the other six.

**Risks:** the shadow over a transparent sea can look flat or flicker (try it first, with your first design); `lane.marker` moves every marker at once, so a big model with many parts costs time on old phones (hence the limits above); two islands of one region close in time need their own step counters (planned).

**Tests to write with it:** never starts during a tutorial, a Skip Drive or twice at once; the first visit for a new player comes on time; three stones from three players count; a PLONK never counts; the reward is paid once per giant after leaving and coming back; Shells, distance and streak are identical with and without a visitor; a phone keeps its frame rate; somebody joining halfway sees the right step.

## 9. What I need from you

1. Is "you meet it, you never catch it" right?
2. One giant per region (seven), or fewer to begin with? One finished giant first is the safest start.
3. Your sheet for the first giant (section 7).
4. Your OK to build steps 1 and 2 (rules only, nothing visible), or to wait until the first design is ready.

Related: [[Skip Stone Sea - Prototype v0.11 Audit Progress (2026-12-22)]] · [[Skip Stone Sea - Retention Research (2026-12-23)]]
