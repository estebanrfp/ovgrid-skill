<!-- Made from the OVGrid repository: its skill (.claude/skills/ovgrid) and its code. Change those, not this. -->

# Building in OVGrid with your own AI

OVGrid is a planet in the browser, shared peer to peer, where people build as they did in
Second Life — out of prims (boxes, cylinders, wedges…), *kinds* (doors, windows, roofs, stairs,
fences, rocks…) and trees, dressed in a bank of 3,450 real-size materials, with lights, particles
(smoke, fire, steam…), things that move and scripts. A build is one JSON document. This guide is for
an AI asked to write one — a house, a square, a village, a bridge, a room — from a description, and
it walks through the eight steps of doing it well:

1. **Plan** — from the request to a plan, within the budget, saying what you simplified.
2. **Place** — where it goes: a survey of the ground and what is built there, its anchor.
3. **Resources** — the build file; shapes, kinds, solids carved and gathered, materials by use, species, effects.
4. **Quality** — proportions, walls, composition.
5. **Budget** — what one build and one place may bring; the check.
6. **Interactivity** — particles, lights at night, behaviours, vehicles, scripts.
7. **Delivery** — the JSON, the ghost, confirming, changing it later.
8. **Verification** — looking at it, fixing it.

**The avatar is your ruler.** Everything in OVGrid is built to the size of the person who walks it. The
avatar is **1.8 m tall and 0.6 m wide**, steps up **0.3 m**, walks slopes to **50°**, touches or clicks what is
within **5 m**, makes a `door` open when it comes within **2.5 m**, and its camera follows **4 m behind and
1.4 m up**. Before you write any size — a door, a bridge, a bench, a lamp, a fence, a stair, a room, a boat's
deck, a tree's first branch — hold it against the avatar: can this person walk through it, stand under it,
step on it, reach it, sit on it, see it from where the camera is? What is walked, climbed or used is sized for
them, at real size outdoors and a third larger where the camera must get in; what is only looked at can be any
size. A door part's `size` is its frame's box and its opening is smaller: never a door box under 0.9 × 2.1 m.
The table is in step 4 (Scale and proportions).

**Carve, don't pile: carved blocks are preferred.** Whatever you build — a house, a bridge, a boat, a tower, a market stall,
a well, a fence — it is a few kinds of form, and each has its recipe (recipes.md). A mass with hollows and openings in it is
**one** `solid`: a box, its rooms and bays `cut`. A plate with holes is one. A frame of members — legs, posts, rails, rungs —,
a run of the same at a step, the loose pieces of a room: **one** `solid` of bodies side by side (`"join": "none"`, `mirror`,
`repeat`), never a part for each. What repeats far apart is an object and its clones; only what a solid cannot carry stays a
part of its own (a door, anything with a behaviour, a light, a script, a tree). A carve has no seams where pieces meet;
pieces do. So never leave **overlaps** (pieces of one surface laid across each other, as a wall's boxes at its corners),
**boxes that touch round an opening** (a wall of boxes round a door or a window), **two faces in one plane** (they flicker:
make the two one block, or offset one 1–2 cm), or **an open joint between a wall and its opening** (a gap or a lip: the door,
window or arch is a kind whose box is exactly the `cut`). Every part is a record each peer signs, keeps and sends, and *fair* is a ceiling, not a target: count your own
parts, clones aside, before you give the build, and say why any place keeps several boxes. Gather what is plain and measure
what is textured: a gathered solid is a mesh of its own (budget.md).

Beside this guide, in the same repository (`estebanrfp/ovgrid-skill`):

- **catalog.json** — every shape, kind, behaviour, particle preset, material and tree species,
  made from the world's own code, one entry a line.
- **skills/ovgrid/scripts/survey.mjs** — the ground round a place from the person's URL
  or coordinates: heights, slopes, water, ridges and valleys, a map, the anchor to build on.
- **skills/ovgrid/scripts/check.mjs** — a build checked as the world checks it.
- **skills/ovgrid/scripts/sculpt.mjs** — what is curved or organic, described in a few numbers or
  brought as a glTF model, made the world's sculpted prims.

All three run with Node 18+ or Bun. If you cannot run code, ask the person for their editor's survey
(step 2) and carve rather than pile (below, and recipes.md): a few dozen parts, each form one `solid` of boxes and cuts,
written carefully, since there is no check to catch what you get wrong.

The quality of what you build comes from three things: the bank's materials, the rules here, and
looking at it until it is right. The detail is the person's to ask for: a plan in a line gets a
sound, plain build; a page of detail gets that detail, within the budget.

*On this one page the references follow one another, step by step: where the text names a reference by its file — recipes.md, format.md, method.md… — it means that section below, which is also the file of that name in `skills/ovgrid/reference/`.*

## 1. From a request to a plan

A person describes what they want — a fishing village on that cove, a bridge between those two
hills, a tavern with a fire and a cellar — sometimes in a page of detail, sometimes in a line.
Before any part is written, turn it into a plan you could hand to someone else.

### Ask what only they know

- **Where**: the URL of the view they want it in, or a survey of the place (site.md). Without one,
  the build has no anchor and they place it themselves.
- **What is there already** that must stay: their own builds, a neighbour's, a road, the trees.
- **The feel**: period and region (a Cotswold hamlet, an Andalusian *cortijo*, a Norse longhouse),
  materials they like, day or night, busy or quiet.
- **What it must do**: doors that open, a lift, a ferry, a fire that lights at dusk, a game.

Ask only what changes the plan; take sensible defaults for the rest and say which.

### Write the plan

In the build's frame — x right, y ahead, z up (right as seen from in front, looking back at it from +y; for whoever faces +y — a driver, someone walking in — +x is on the left), metres; the anchor's ground at z = 0 — list:

1. **The pieces**: each building, the square, the ways, the fences, the groves, the lights and what
   moves, each with its size, where it stands and which way it faces, its recipe (a carved solid, a gathered solid, a kind, an object and
   clones: recipes.md) and its count of parts.
2. **The ground under each**: flat enough, or a terrace, a footing, a bridge (site.md).
3. **The palette**: one material for each role — walls, roofs, floors and paths, wood, metal,
   glass — the same across the houses, varied by colour, offsets and a few accents (composition.md).
4. **The lights at night**, and the effects: smoke from the chimneys that burn, a fire, fog in a hollow
   (effects.md).
5. **What repeats** (lamps, benches, fence sections, alike houses): one object, then clones.
6. **The cost** against the budget (budget.md): parts, triangles, lights within 30 m of one another,
   particle systems, trees, materials.

### Fit what is asked to what the world can carry

The budget is not a suggestion: past its *most*, the editor refuses the build. When a request asks
for more — a city in one go, a hundred lit windows, a forest of ten thousand trees, fireworks
everywhere — keep its spirit and make it fit, in this order:

1. **Clone** what repeats: a street of alike houses is one house and its clones.
2. **Solids and kinds** instead of piles of prims: a shell, a slab with its stairwell, a wall with its openings carved from one
   block; furniture, railings and rows gathered side by side in one part (recipes.md); stairs, roofs, fences, doors, windows,
   columns, arches as kinds.
3. **Fewer, shorter lights**: light the ways and the rooms seen from them; glow (`range: 0`) for
   the rest; `"on": "night"` everywhere outdoors.
4. **Sober particles**: one chimney in two smoking, one fire for a square, fog in one hollow.
5. **Detail where it is seen**: rich near the paths and the square, plain behind; no furniture in
   rooms nobody can see into.
6. **Forests painted, not written**: a few dozen trees round the place; the forest beyond is the
   person's to paint with the editor's brush, which spreads its writes over time.
7. **In stages**: a town as several builds — a quarter at a time, each within budget, each checked
   against what already stands (the place's own budget counts them together).

**Say what you simplified and why** when you hand it over: "the market has 6 stalls, not 20, to
keep the square within its 8 lights; the forest is 60 trees round the clearing — paint the rest
with the brush". The person decides what to trade; you never hide it.

### A model as the plan

A person may hand you a model to build from — a GLB of a mansion found online — instead of a
description. Read it as an architect reads drawings, then build it again in the world's own pieces.
Never bring in its mesh or its textures.

1. **Read it**: always a GLB — Sketchfab's own download carries its pieces' names (they say much:
   `Window.012`, `Stairs`), its materials and colours, and who made it under what licence. CC0 or
   CC-BY only — never NoDerivatives, as your build adapts it — and the author, licence and source go
   in every object's `origin`.
2. **Measure it**: `node skills/ovgrid/scripts/plan.mjs <model.glb>` says it all in a second, as text: its units
   (read from its storeys), size, materials with the bank's nearest, what repeats and where, what its
   pieces' names say (doors, lamps, furniture, plants), the lights it carries, its levels, its walls
   with their doors and windows (cut through them, or laid on them as most models have them), its
   stairs, each roof slope's pitch and corners, the outlines of its flat areas, the profiles of what
   is turned; `--json` gives every number. Its doors and windows, materials' roles and units are
   guesses: check each against its names and the rest — exporters misname materials.
3. **Rethink it, then build it again** from those numbers, each element by its tool (format.md,
   «Choosing a recipe») — never its pieces gathered as they were: each wall and its openings one
   `extrude` with its holes, its floors round their stairwells, its roofs faceted; the kinds for windows,
   doors, stairs, columns, fences, roofs and roads; what is turned or curved a solid of its profile,
   faceted (a fountain, an urn: a `revolve`), a large smooth curve a coarse cage smoothed near, and a
   sculpt only where the person asks for one; species for its trees, clones for what repeats; the bank's materials
   by role, matched to its colours. What the bank has nothing as good as — a clean modern wood
   cladding, say — is looked for among CC0 sources at the bank's quality and taken into it: every
   house grows the bank.
4. **Bring it to life — always**, with what a model cannot carry: lamps in its rooms and at its
   doors, doors and gates that open as someone comes near, a fire in its hearth and smoke from its
   chimney, water and a jet in its fountain, furniture wherever rooms are seen or walked through.
   Most models are shells: give it walls with their thickness, floors and a stair to each storey.
5. **Fit it** to the avatar first: the tool's *The avatar* says at what scale to build it. A house
   whose rooms are under 2.8 m clear or whose doors are under 2.2 m is built larger, all of it, just
   enough (never smaller, at most ×1.5). Furniture, lamps and rails keep their size, set where their
   floors stand grown. Stairs are laid again with risers of 0.2 m at most, wherever their run fits.
   A vehicle is fitted so to the room its seated avatar takes (vehicles.md, Room for the avatar).
   Then fit the whole to the ground and the budget, and say what you simplified: a flat roof made a
   ridge, arches made straight, a railing raised to a real one's height.


## 2. The place: where it goes, and what is there

The planet is real ground: hills, valleys, coasts, other people's builds. A build that ignores it
floats, sinks, blocks a view or lands on a neighbour's garden. Survey first.

### Where: from a URL to an anchor

A person gives you a place as the URL of their view, or as coordinates:

| In the URL | Means |
|---|---|
| `walk=x,y,z,face,look,tilt,zoom,flight` | the avatar's feet (planet-centred metres), the azimuth it faces, the azimuth its camera looks along (° from north, east positive), the camera's tilt down and distance behind |
| `pos=x,y,z&target=x,y,z` | a camera at `pos` looking at `target` (planet-centred metres) |
| `lat=…&lon=…` | the ground under a latitude and longitude, in degrees |

- **Planet-centred metres**: the planet's base radius is 6,348,000 m and the sea stands 12,000 m
  over it. A point's latitude is asin(y / r), its longitude atan2(x, z); the direction of
  (lat, lon) is [cos lat · sin lon, sin lat, cos lat · cos lon].
- **A frame at a point** (what an anchor makes): up = the point's direction; north = [0, 1, 0]
  made level there (minus its part along up, normalised); east = north × up; for a heading h, ahead
  = north · cos h + east · sin h and right = ahead × up. A point (x, y, z) of the frame is
  origin + right · x + ahead · y + up · z. So +x is the right of someone in front of the build
  looking back at it from +y, and the left of someone facing +y, as a driver or a walker coming in
  along +y does.
- **An anchor** is a point and a heading: `{ "at": [x, y, z], "heading": h }` — its +y faces h.
  With `"exact": true` its `at` is the frame's origin itself; without, the frame stands on the
  ground under `at`. The survey gives you one, exact, on the ground where the person looked, its +y
  the way they looked: a build written with it stands exactly where the survey says, its front
  (−y) towards them.

### The survey

Two ways to have one, the same JSON:

- **From the person's editor** — the best: in build mode (Ctrl+B), *Builds as JSON* → *Survey
  here*: 80 m round where they look, every 2 m (Shift+click: 200 m, every 4 m), saved as
  `survey-<lat>-<lon>.json` with its map. It has the ground as their screen draws it, and **what is
  built and planted there** — the shared world's, everyone's.
- **From the survey script**, given a URL, `lat,lon` or `x,y,z`, or a survey to go on from (its
  frame kept, what it saw built kept):

  ```bash
  node skills/ovgrid/scripts/survey.mjs "<the person's URL>" --radius 80 --step 2 --name cove
  node skills/ovgrid/scripts/survey.mjs cove.json --profile "0,-40,0,46"
  ```

  It knows the terrain exactly (the same function the planet is drawn from, within ~0.7 m of the
  drawn ground), but not what others have built: that lives in the shared world, which only the
  editor sees. Ask the person for an editor survey of any place that may not be empty.

What it holds — read the `note` at its top:

| Field | |
|---|---|
| `anchor` | the frame: exact, on the ground at the centre, +y the way the person looked |
| `latLon`, `elevation` | where it is; metres over the sea |
| `radius`, `step` | how far each way, how fine |
| `summary` | lowest and highest ground, the steepest slope, the share under 5°, the share under the sea and how deep it gets (`deepest`), how many builds and trees, and `herds` where some were put |
| `peaks`, `pits` | `[x, y, z]` the highest and lowest points round them |
| `ridges`, `valleys` | lines: `from`, `to`, `length`, `low`, `high` |
| `builds` | what stands there: `id`, `name`, `owner`, `centre`, `size` (a box in the frame), `parts`, `kinds`, `lights`, `emitters`, `moving` |
| `trees` | `species`, `at`, `scale` |
| `animals` | where herds were put: `species`, `at` (its home), `count`, `seed`, `territory` — what walks round there (format.md, Animals) |
| `heights`, `slopes` | grids: `heights[j][i]` m over the centre's ground, `slopes[j][i]` ° — at x = −radius + step · i, y = radius − step · j (rows from the far edge to the near one, as a map reads) |
| `water`, `depths` | where there is sea: `water[j][i]` 1 under it, `depths[j][i]` how deep it is (m) |
| `built` | where there are builds: how high what is built stands over the ground in each cell, 0 free |
| `profiles` | with `--profile`: the ground every metre along each line, its lowest and highest points |

Its map — `<name>.svg` and `<name>.png` beside it — shades the ground by height, draws contours,
the sea (blue), ridges (dashed brown) and valleys (dashed blue), the highest peaks, what is built
(pale where low, darker as it rises) and the trees (green), with the frame's x (red) and y (green)
from the centre. Look at it before you plan.

### Reading the ground

| Slope | What to do |
|---|---|
| under 5° | build on footings: the floor over the highest ground, the footing down past the lowest |
| 5–15° | stand houses across the slope with a taller footing downhill, or a terrace |
| 15–30° | terraces held by retaining walls, stairs between them; paths in zigzags along the contours |
| over 30° | leave it — a cliff, a view — or stand a platform on posts, or bridge it |
| sea | keep off, or stand on piles: a pier, a jetty, a boathouse (`water` and `elevation` say where); a boat where `depths` is 0.5 m or more — a shore may stay a hand deep for a hundred metres and more |

#### Trees by where it stands

Plant what suits the ground: by the sea, palms (`coconut`, `fanPalm`, `date`) and its flowers (`agave`, `strelitzia`,
`oleander`); in temperate green, broadleaves (`plane`, `zelkova`, `maple`, `cherry`, `oak`, `birch`, `beech`, `chestnut`);
on heights, `blackPine`, `fir`, `birch`; in the snow, `fir`, `sugi`, `blackPine` and no flowers. `christmas` is a palm, not a
fir. Three species a place, each in one shape (one seed of each), as every species and shape planted near is draws a frame.

### Standing on the ground

The terrain is a function; what you build is not.

- **Floors over the highest ground** under them (0.15 m more), **footings down past the lowest**: a
  box of stone under the walls, as wide as the house plus 0.1–0.2 m each side, from the floor down
  to 0.3 m under the lowest ground there — 0.7 m more where the heights come from a script's survey,
  which may differ that much from the drawn ground. A step or stairs up to a door the floor lifts.
- **Paths, fences and small things follow the ground**: a path is a chain of flat slabs a few metres
  long, each lying along the slope under it; a fence, straight lengths each standing on the ground at
  both ends; a lamp, a bench, a tree placed at `[x, y]` stands on the ground there.
- Rocks sink a tenth of their height into it.
- What stands **outside** an object's footing — a porch post, barrels by the door, a bench — stands
  on the ground there, not on the floor: make it an object of its own at `[x, y]`.
- What stands **on something built** — a well on a square's paving, a lamp on a wall — stands on its
  top.

### Building with the land

- **Terraces**: cut a slope into level platforms 4–10 m deep; each a slab (or the floor of what
  stands on it) held at its downhill edge by a retaining wall of stone boxes from the platform's top
  down past the ground; stairs (the `stairs` kind) or a ramp between them.
- **Ways along the contours**: a path climbs at most 1 in 8 (7°); steeper ground takes it in
  zigzags, each leg along a contour line of the map, a landing at each turn; a lane follows a valley
  floor or a ridge. Each one a `road` laid on the ground (format.md).
- **A bridge between two rises**: the `bridge` kind (format.md), one part. Take the profile between the two rims
  (`--profile`) and put its two `points` on the two banks where the ground stands at one height, a metre or two back from where it
  falls away: the deck runs from bank to bank at that height, with evenly spaced spans across the gap — logs up to 8 m on piers up
  to 10 m, stone arches up to 12 m on piers up to 16 m (a gap 3 m deep at least) —, a pier between each two let 0.4 m (stone, 1 m)
  into the ground, railings both sides; over water the deck is raised to clear it. A deck 2–3 m wide for walkers, 4–6 m for a lane.
  A part is 60 m at most: a longer crossing is two bridges that meet on a pier. Choose its `style` by the ground: logs and stone arches for a ravine or a river, a clapper bridge (slabs on piles, 3 m a span) for a stream or a gully, a rope bridge
  for a gap of up to 60 m in one span (no piers; it hangs), a girder bridge or a suspension bridge for a long crossing. Dress it with a `look` (granite, sandstone, brick, mossy…), `arch`es
  and `railing`s, and give it `lamps` (a post and a lantern lit at night: at the ends, the piers or spaced down the deck, 12 m apart at the least).
- **Views**: a square, a bench, a tavern's terrace on a ridge or a rise, facing the open side;
  tall things (a tower, a mill) where they are seen against the sky; nothing tall between the
  place people arrive and what they came to see.
- **What is there**: keep clear of what others built (`built` above 0 within 3 m of it, the
  `builds` boxes); never touch records that are not the person's (the editor would refuse); leave
  the paths to them open; plant round trees, not on them. Next to a neighbour's house, ask.


## 3. The resources: the build file, and what it may be made of

A build is one JSON object: objects of parts — prim shapes or *kinds* — dressed in the bank's
materials, with their lights, particles and behaviours; linked clones of objects; trees; herds of animals. Every
name it may use — shapes, kinds and their parameters, behaviours, particles, the 3,450 materials,
the 67 species of trees and plants, the animals — is in **catalog.json**, made from the world's own code, one entry a line.

```json
{
  "name": "Millbrook",
  "anchor": { "at": [1656179.74, 3488786.27, -5053222.57], "heading": 30.77 },
  "prims": [ { "name": "square", "shape": "cube", "at": [0, 0, 0.04], "size": [18, 18, 0.2], "material": "paving/cobblestone/cobblestone-pavement" } ],
  "objects": [ { "name": "bakery", "at": [-12, 6, 0.35], "turn": [0, 0, -80], "prims": [ … ] },
               { "name": "lamp", "at": [6, 6], "prims": [ … ] } ],
  "clones": [ { "of": "lamp", "at": [-6, -6], "turn": [0, 0, 90] } ],
  "trees": [ { "species": "oak", "at": [24, 30], "seed": 3, "scale": 1.1 } ],
  "animals": [ { "species": "sheep", "at": [40, 36], "count": 5, "seed": 7, "territory": 20 } ],
  "seeds": [ { "generator": "neighbourhood", "at": [260, 0], "params": { "width": 120, "depth": 80, "seed": 7 } } ],
  "views": [ { "name": "square", "eye": [0, -14], "look": [0, 4, 2], "hour": 16 } ]
}
```

### Anchor and frame

- `anchor.at`: a planet-centred point (m) on or near the ground; `anchor.heading`: the azimuth
  (° from north, east positive) the build's +y faces. `"exact": true` makes `at` the frame's origin
  itself rather than a point over the ground — a survey's anchor, an export's. `"bare": true` stands
  the frame on the planet's own ground under the anchor, not on land edited there — a build that stands
  on another's land, in its frame (below, Land). Without an anchor the person places the build where
  they point (deliver.md). Where anchors come from: site.md.
- **The frame**: on the ground under the anchor (or at it, exact). x right, y ahead, z up — right as seen from in front of the build, looking back
  at it from +y; for whoever faces +y, as a driver does or someone walking in along +y, +x is on the
  left. So a shop on the right of a square, as you face the square's front, stands at x > 0; and
  a car whose nose points to +y and keeps to the right of the road, as in Spain, has its driver at
  x > 0, on the driver's own left. z = 0 is
  that ground. Everything else in the file is in this frame, in metres.
- **A place** (`at` of an object, a clone, a tree): `[x, y]` is on the ground there — the import
  finds it — and `[x, y, z]` is z above the ground under the anchor. A prim's `at` is always
  `[x, y, z]`, in its object's frame.

### Prims

The parts of an object. `prims` at the top are the build's own object, standing at the anchor;
each of `objects` has its own (below).

| Field | |
|---|---|
| `name` | What it is (`"front wall 2"`); shown in the editor |
| `shape` | A preset (`cube`, `prism`, `pyramid`, `tetrahedron`, `cylinder`, `hemiCylinder`, `cone`, `hemiCone`, `sphere`, `hemiSphere`, `torus`, `tube`, `ring`) or the 18 shape integers |
| `kind` + its parameters | Instead of `shape`: a kind (below) |
| `at` | Its centre, m, in its object's frame |
| `size` | m along its own x, y, z: 0.01–64 each |
| `turn` | ° about x, then y, then z (default `[0, 0, 0]`) |
| `material` | A bank id: `category/subcategory/name` (catalog.json → `materials`) |
| `color` | Linear RGB 0–1 of untextured faces; with a material it shows only while the textures load and far away — leave it out |
| `surface` | How the material lies and what the faces do with light (below) |
| `light` | Its light (below) |
| `particles` | What it throws from its top: `"chimney"`, `"campfire"`, `"torch"`, `{ "preset": "steam" }`… (effects.md) |
| `phantom` / `collisionOnly` | `true`: walked through / not drawn (below) |
| `climbable` / `bouncy` | `true`: climbed when walked into, as a rock face is / throws back up whoever lands on it — or how (below) |
| `hold` | `true`: held with E, «Hold on» — a railing, a handrail, a post laid as a box (below, What a hand holds) |
| `live` | a live module, people's own media for whoever is near: a voice zone, a screen, a file drop (below, Live media) |
| `behaviour` | What it does by itself: opens on a click, turns, bounces, goes and comes back (below) |
| `script` | Its script, JavaScript as a string, for what no property can say (effects.md) |
| `seat` | `true`: sat on by a click, on its top, facing its +y — a bench, a chair, a vehicle's seat (vehicles.md); or `{ "at": [x, y, z], "turn": 90 }`, its sit target: the hips there in the part's own frame (m, from its centre) and the body turned that many degrees from its +y about the vertical, as a part turns about z — a ring-shaped puf (on its rim, not over its hole), a sofa's places, a stool sat on facing the bar; and `"pose"`, how one sits there (catalog.json → `poses`: a clip, a chair's resting the hips on the top, the rest the feet — a cushion on the floor cross-legged, a pew kneeling, a stage dancing, a car's wheel, a mat or a sun lounger lain on: `ovgrid/lying`, flat on one's back, the head behind the part's middle and the feet to its +y; a piano's keys played: `ovgrid/piano`, the hands on keys 0.73 m over the floor 0.42 m before the hips — whoever sits plays one of fifty melodies known the world over (Für Elise, The Entertainer, Ode to Joy, the Moonlight Sonata, Swan Lake, The Blue Danube, Amazing Grace, Silent Night and more: docs/decisions.md «Fifty melodies at a piano» lists them), the next each time they sit and on into the one after it, heard as their hands strike it by everyone near from where it stands — whole within 2 m, fainter across the room, silent by 45 m, muffled through what is built between —; a city's pianists play them in sets by the world's clock, a few melodies and then a break of minutes — what the furniture kind's pianos give; a seat that swings: `ovgrid/swinging`, the hands round its chains 0.22 m either side of its middle, pumping as it swings — its loop played at the moment of its swing), with a target or without one |
| `seed` | A rock's: whole number, one seed one rock (else one from the build's name and the part's place, the same at every import) |

#### Shapes

`catalog.json` → `presets` gives each preset's faces in order (their index is the face's
number in `surface.faces`), where each faces as placed with no turn, and its triangles at the four
levels of detail. What to know:

- **cube**: faces 0 top, 1 −y, 2 +x, 3 +y, 4 −x, 5 bottom. Walls, floors, slabs, beams, boards,
  furniture — most of any build.
- **cylinder**: 0 top, 1 side, 2 bottom; its axis is its z. Lay it along x with `turn [0, 90, 0]`,
  along y with `[-90, 0, 0]` (logs, rails, a ridge pole).
- **prism** is a wedge: upright side at its −x, slope facing +x+z. Turn it `[0, 0, 180]` for the
  other half of a gable. Prefer the `roof` kind for roofs.
- **sphere, torus, tube, ring** are made upright by a turn of their own: their `size` is
  `[height, depth (y), width (x)]`, not `[x, y, z]`.
- **hemiSphere**: a dome, flat side down.
- **Hollow, cut, taper, twist**: a preset changed, its fields by name —
  `{ "preset": "cylinder", "hollow": 0.8 }` a well's wall (faces 0 top, 1 outside, 2 inside,
  3 bottom), `{ "preset": "hemiSphere", "hollow": 0.9 }` a lamp shade, `{ "preset": "cylinder",
  "profileBegin": 0.25, "profileEnd": 0.75 }` half round, `{ "preset": "cube", "scaleX": 0.6,
  "scaleY": 0.6 }` a tapered post. The fields (Second Life's prim parameters): `profileBegin`,
  `profileEnd` (0–1, a cut round its profile), `hollow` (0–0.99), `pathBegin`, `pathEnd` (0–1, a cut
  along its path), `scaleX`, `scaleY` (on a straight path the top's size, 1 as the bottom, 0 a point;
  on a circular one the hole's), `taperX`, `taperY` (−1–1, a circular path's taper), `twistBegin`,
  `twistEnd` (−1–1: ±180° along a straight path, ±360° round a circular one), `shearX`, `shearY`
  (±0.5, the top slid over), `revolutions` (1–4), `skew`, `radiusOffset` (coils, on circular paths).
  Hollowing or cutting adds faces (a hollow box: 5 the hollow, 6 bottom). Or the 18 integers
  themselves, as an export writes them.

#### Kinds

A part may be of a kind: `{ "kind": "door", "at": […], "turn": […], "size": […], "style": "glazed",
"hinge": "right" }` — its parameters beside its other fields (or in `"params": {…}`), an option by
its name. Each number is held to its range and step — the check notes what was changed — and a
parameter or an option the kind has not is an error. Every kind,
its parameters (range, default, step, what each does), its faces and its triangles:
`catalog.json` → `kinds`. In short:

| Kind | Box (`size`) | Faces | Orientation |
|---|---|---|---|
| `door` | frame: width, wall thickness, height — the box is the frame's, its clear opening smaller: width − 2 × `frame` (0.08 by default) wide, height − `frame` high, so a box of 1.0 × 2.2 m leaves 0.83 × 2.1 m; a person (1.8 × 0.6 m) needs 0.8 × 1.9 m clear, never a box under 0.9 × 2.1 m | 0 frame, 1 leaf, 2 glass, 3 handles | front −y; `hinge` seen from the front; `open` 0–110° swings out to the front; `style` `plain`, `panelled` (its default), `glazed` or `none` — its frame alone, no leaf, no handles: an open passage framed, as a house frames every doorway it leaves without a door |
| `window` | frame: width, ≤ wall thickness, height | 0 frame, 1 bars, 2 glass, 3 sill | front −y; the sill stands out of the box to the front |
| `roof` | all of it: width (along the ridge), depth, eaves to ridge | 0 roof, 1 ends (gables), 2 underside, 3 eaves | ridge along x; `shed` low at −y |
| `stairs` | made by `steps`, `height`, `tread`, `width` | 0 treads, 1 risers, 2 sides, 3 underside, 4 railing | rises towards +y; the railing stands above the box |
| `fence` | what its `points`, `thickness` and `height` make; or a `size`: a straight length along x | 0 posts, 1 rails, 2 pickets | a path of 2–32 `points`, a post on each and others every `spacing` m at most; the last on the first closes it round |
| `road` | what its `points`, `width`, `depth` and `lift` make | 0 surface, 1 sides, 2 underside (3 barriers, where `barrier` is said) | a ribbon along 2–32 `points` laid on the ground — with `"round": 1` (or a `grade`) its corners, every point it turns more than 15° at, rounded as the road tool rounds them (arcs of 6 m or twice its width), so that it no longer runs through such a point —, its slab `depth` under it, its surface `lift` (0.1 m) over the ground — or, `"level": "over"`, levelled over the land: straight across within `fall` (%), along it as straight as it can be between its ends, never under the ground and no more than `fill` (m, 2) over it — a dip filled up to so much, a valley deeper gone down into —, its low side and its ends on walls; the land never touched; with `grade` (%, 30 as the road tool lays it) never steeper than that along it, and no steeper than 12.5 % wherever its ends and the ground let it (steeper only where the taut line over the ground between its ends is): on the ground within its fill where its walls keep it so, raised up to 10 m over the ground where they cannot — a valley deeper gone down into —, a deck on columns where its edge's underside stands more than 1.8 m over the ground (past its fill where it lies on the ground; or where water stands under it — `water`, measured as `ground` is: its underside then 0.3 m over the water), barriers along its decks only, on a side whose edge stands more than 1.05 m over the ground beside it — each deck's from end to end, going down to nothing over 4 m onto the walls; along walls none —, all in its sides' face; under a grade, `"columns"` 0 square (an eighth of its width a side), 1 round (as wide) or 2 arches (a pier across the road at each column's place, between each two an arch as a stone bridge's — a semicircle where the ground leaves room, flatter where it is near, solid stone where too low —, open under them: what goes under passes through — a road may run under another's deck or arch where it leaves 4.5 m over the road's surface and the road keeps 0.3 m clear of its columns and piers, as the road tool lays one —), `"barrier"` 0 a parapet 1.05 m tall, 1 a steel guardrail (a beam 0.75 m over the road on posts 2 m apart) or 2 none — said, its barriers are a face of their own, 3 (dress it: a parapet in what it stands on, a guardrail in `metal/bare/metal-0025`), and any barrier collides as a wall 3 m tall (the tool's `ends` pins carry, under a grade, the barrier's height at each joint as two more numbers, so that it goes on through the parts as one; where one road meets another's end, or itself round, both ends carry the same pin — turned where they meet head on —, so that the two go on as one); a climb its grade cannot make, a cliff, is the road tool's red; no `grade`, as steep as its fill makes it, on its walls; under 2 m wide a path; the last point on the first closes it round |
| `bridge` | what its `points`, `width` and the ground under it make | 0 deck, 1 structure (logs, masonry), 2 rails (a stone parapet) | a straight deck from `points[0]` to `points[1]` (`[x, y]` on its two banks, laid on the ground once placed; 60 m at most), `style` `timber`, `stone`, `clapper`, `rope`, `girder` or `suspension`, `railing` `none`/`both`/`open`, for stone `arch` `round`/`pointed`/`segmental`, `lamps` `none`/`ends`/`piers`/`spaced` (`spacing`, `lights`), and a `look` to dress it in; its spans and piers across the gap are worked out from the ground — see *A bridge over a gap* |
| `house` | what its `width`, `depth`, `floors` and `roof` make | 0 walls, 1 the walls of the storeys dressed apart, 2 trim (slabs' edges, reveals, the frames and bars of its glass, the base), 3 glass, 4 roof, 5 floors, 6 walls inside | a whole house in one part (its `genre` — `classic`, `modern`, `country`, `sumptuous`; left out, by its style — what its terraces' pieces match), worked out from a few numbers — walls with their windows cut and glazed, floors, a stair, terraces with glass rails, its roof, a base down past the ground and steps to its door —, walked into as drawn; its doors parts of their own that open as someone comes — see *A modern house in one part* |
| `building` | what its `width`, `depth`, `floors`, `storey` and `roof` make | 0 walls, 1 what is dressed apart (its balconies' screens, its spandrels, a pavilion on its roof), 2 trim (frames, slabs' edges, the base, columns, the stair's sides), 3 glass, 4 roof, 5 floors, 6 walls inside | a whole block of flats or a tower in one part, worked out from a few numbers — storeys of flats either side of a core (the street's door, a hall, a stair of two flights behind a slot of glass, a lift in a shaft glazed to the street), windows in columns, balconies between screens, its roof, a base down past the ground and steps to its door —, walked into as drawn, up its stair or its lift into every flat; its doors and its lift's pieces parts of their own — see *A block of flats in one part* |
| `lift` | its box: a car's across, front to back and floor to top; a leaf's width, thickness and height; a button's plate | 0 frame, 1 floor (a panel's ground storey's plate, a trip screen's car), 2 glass, 3 what is lit (a car's ceiling, a button's face, a display's digits, a panel's plate lit, what a trip screen writes), 4 panels (a leaf, a car's front, a button's arrow, a panel's numbers, a trip screen's front) | a piece of a lift, a few boxes: `piece` `car` (a floor, a lit ceiling, glass behind and at both sides, its way in at its −y, `door` wide and `head` high), `leaf` (one leaf of a door), `button` (a plate, its −y face lit: a landing's call button; an arrow on it, dark (its face 4) in its lit face, where it says a way — `way` `up` or `down`: a call's the way it calls its car to go, a car's that sends it on — its behaviour's `button` `next` — the way it goes next, written by its behaviour as it is drawn), `display` (over a doorway — no size of its own: give it its box, 0.3 × 0.04 × 0.12 m as a building's recipe does —: the floor its car is at and an arrow of the way it goes, its digits of seven segments lit — its `lift` behaviour shows them as it is drawn, the same for everyone: write neither `floor` nor `way`; over a landing's doorway it is the one place that landing shows its floor: no number beside the doorway) or `panel` (a car's buttons, one part: `count` of them, columns of `rows` from the foot up — or, `order` `down`, from the top down —, `rise` and `gap` apart, each `cell` across, a plate and its number, the one its car goes to lit; its behaviour's `button` `panel`, a click on it sending its car to the stop of the button it falls on; its size `panelSize`) or `trip` (a screen of its car's way, its front its −y: a line from its first stop to its last, its car on it — an arrow the way it goes, a square at rest —, each end named by `ends` — `ground` and top, or `plaza` and stations, or `hangar`: the plaza, the stations and the hangar, with `base` the metres from the level under its way (the plaza) to its first stop, the line's lowest quarter under its way and every height from it — with how high it is (in km past 10 km), how high its car is and how long it has left, in the world's words; its `lift` behaviour shows them as it is drawn, four times a second while its car goes: write neither `height`, `left`, `way` nor `top`; give it its box — 1 × 0.03 × 1.5 m in a space elevator's car —, its faces 3 and 1 lit and a `light` of range 0, riding its car — or beside a landing's doorway, standing, a part of its group whose behaviour's `landing` is that landing's stop and its `button` `none`: what its car's own screen shows, wherever it goes, drawn again only as that changes) or `ring` (a ring of light round its car's way, its corners cut — its box its x across and its y front to back, its bar as wide as its box is high —, one of a band lit round its car while it goes between its stops, standing still up its way: its place in the band `ring` — 0 the one nearest its car, 1 the next up, −1 the next down —, `every` m apart up its way, at least twice as far as its car goes in a frame at 120 a second, shown between `low` and `high` m up it, every ring kept `kept` m up its way; its behaviour shows them, none at rest, colliding as nothing — write no `shown` —: every face of it its face 3, given emission and a `light` of range 0, its behaviour its car's `lift` (`stops`, `speed`, `ease`, `ramp`, `group`) with `"landing": 0` and `"button": "none"`; objects of their own along its way stand them, each a stretch of it where its way names a cell, every ring a part of its car's group). What moves it is its `lift` behaviour (effects.md): a building's recipe stands them — write them yourself only for a lift of your own |
| `hall` | what its `type`, `width`, `depth`, `height` and `floors` make | 0 walls, 1 what is dressed apart (the band over its glass, its canopy, a portico's beam), 2 trim (frames, columns, slabs' edges, its base), 3 glass, 4 roof, 5 floors, 6 walls inside, 7 ceilings | a supermarket, a museum, a shopping centre, a market hall or a filling station in one part, worked out from a few numbers, walked into as drawn; what stands in it parts of their own — see *A hall in one part* |
| `fixture` | what its `type`, `width` and `depth` make — its height its type's, a person's | 0 frame, 1 boards (shelves, a worktop, a plinth's stone), 2–4 its goods, three colours of them, 5 glass, 6 accent (a rail, an awning, a pump's panel, a sculpture) | what a shop, a market, a museum or a filling station is fitted with: aisle shelving, wall shelving, a chiller, a checkout, a table of goods, a market stall, a plinth and its sculpture, a fuel pump, a moving ramp — see *A hall in one part* |
| `street` | its piece's own — a lamp 0.5 × 0.5 × 6 m, a bench 1.8 × 0.62 × 0.86 —; `height` a lamp's, a signal's, a sign's post's; `width` a planter's, an awning's, a crossing's | 0 metal, 1 body (a bench's slats, a bin's, a planter's earth, a shelter's roof), 2 lamp (the glass that glows), 3 glass, 4–7 its colours, tints on one material | what stands in a street: `lamp`, `arm` (a lamp on an arm over the road), `double`, `signal`, `bench`, `bin`, `shelter`, `cone`, `bollard`, `planter`, `hydrant`, `roadsign`, `awning`, `zebra`, what is painted on a road: `line`, `arrow`, and what stands in a square or a park: `fountain`, `kiosk`, `rack` (of bicycles), `table` (a café's), `advert` (an advertising column), `swing`, `slide`, `rocker`, `barrier` (round roadworks), `pergola`, and along a shore: `railing` (a promenade's, its `width` its length), `shower` (a beach's), `lifeguard` (a tower, its chair sat on), `pontoon` (a marina's, its `width` its length, walked on: its foot 0.2 m under the water), `mooring` (a quay's bollard), `buoy`, `swingseat` (a swing's seat on its chains, which a `swing` stands two of by itself), `rockerbody` (a spring rocker's animal, which a `rocker` stands on its spring by itself), `seesaw` (a see-saw's stand, 0.5 × 3.2 × 1.1 m: it stands its beam by itself), `seesawbeam` (its beam: two seats facing each other at its ends, up and down on its axle while sat on), and a street's details: `container` (a recycling container, its colour by `variant`: 0 yellow, what is packed; 1 blue, paper; 2 green, glass; 3 grey, the rest — its indicator its own: white, its pictogram on its front and its sides, its word on its front: packaging, paper and card, glass, waste), `postbox` (a letter box), `phonebox`, `meter` (a parking meter), `manhole` and `drain` (laid flat in the road), `chain` (a chain between two bollards, its `width` its length, 1.2–8 m), `tiltbin` (a tilting litter bin, a Spanish street's papelera: its bucket on its pivot from a short post, 0.46 × 0.56 × 1.1 m, in every `style`; looks `green`, `black`, `aluminium`, `grey`), `squarebin` (a modern street's square litter bin on its foot under its lid, a slot in its lid's front, 0.42 × 0.62 × 1 m; looks `stainless`, `grey`, `black`, `green`), and for a park's games: `gametable` (a game table, 0.9 × 1.82 × 0.77 m: its board inlaid in its top, a stool at each side facing it, both sat on; looks `stone`, `timber` — give it the `game` behaviour, `game` `board`, role `start`: two who sit there play chess or checkers on it), `chessman` (a game piece, `variant` 0 pawn, 1 knight, 2 bishop, 3 rook, 4 queen, 5 king, 6 checker, 7 crowned checker; looks `light`, `dark` — what plays at a table lays its own: stand none on one) — a promenade's lamps a classic `lamp`, its benches `bench` — see *What stands in a street*; every look with a painted or mottled metal has its twin of even metal, its name and `-smooth` (`black-smooth`, `aluminium-smooth`…): dress with those |
| `sign` | its `width` — its word's own where 0 — × 0.12 × its `height` | 0 frame, 1 board, 2 letters — the last two tints on one material | a board with a word on it, its letters a font five by seven: `hotel`, `hospital`, `school`, `market`, `supermarket`, `museum`, `mall`, `pharmacy`, `cafe`, `bar`, `books`, `bakery`, `parking`, `police`, `fuel`, `cinema`, `bank`, `library`, `station`, `taxi`, `bus`, `open`, `sale`, `ovgrid` — see *What stands in a street* |
| `shutter` | its opening: its width (and a few cm into its jambs) × 0.05 × its height | 0 curtain, 1 bottom bar | a roller shutter outside a business's glass, set within its wall's face; `rolled` 0–24 how far up it is (24: its bar at the top of its opening, the rest rolled into the wall over it). With `"behaviour": { "type": "shutter", "use": "bakery" }` it rolls up as that business opens and down as it closes, by its use's opening hours and its week (most shops shut on Sundays, some a half day on Saturdays… — the `shutter` behaviour's row) in the world's day where it stands, over 8 s. A building's shops and a hall's ways in stand theirs by their recipes: never write those. Down — till a person fits under its bar — a wall to whoever comes at it from its street (+y), walked out through by whoever is in its business; drawn to about 100 m |
| `billboard` | its format's, `scale` times, over its `lift` | 0 frame, 1 advert (lit by itself) | a place for an advert: `format` `billboard` 6 × 3, `poster` 1.2 × 1.75, `banner` 1.4 × 5, `mural` 8 × 5, `screen` 4 × 2.25, `card` 0.71 × 0.28, `panel` 1.75 × 1.2 m; `mount` `wall`, `posts`, `roof`, `stand` — see *Adverts* |
| `crane` | what its mast's `height` and its `jib` make | 0 paint, 1 concrete (its pad, its counterweight), 2 glass, 3 dark metal | a tower crane: a mast of lattice on a pad, a cab, a jib along its +y and a counter-jib behind — see *What stands in a street* |
| `castle` | a wall: its `length` × 3.12 × its `height` + 2.08 + its `plinth`; a tower: its `girth` + 0.24 (0.6 under a cone) square × its `height` + `rise` + 2 (or its cone) + its `plinth` | 0 walls, 1 what is walked on (the wall walk, a tower's platform), 2 trim (base course, merlons' caps), 3 glass, 4 roof (a tower's cone), 5 floors (a tower's chamber's), 6 walls inside (that chamber's), 7 stained glass (a keep's chapel's windows) | a piece of a castle: a stretch of curtain wall with its wall walk and merlons, a tower the walk goes through, a gatehouse, its portcullis, or a keep — see *A castle* |
| `castle` | a wall: its `length` × 3.12 × its `height` + 2.08 + its `plinth`; a tower: its `girth` + 0.24 (0.6 under a cone) square × its `height` + `rise` + 2 (or its cone) + its `plinth` | 0 walls, 1 what is walked on (the wall walk, a tower's platform), 2 trim (base course, merlons' caps), 3 glass, 4 roof (a tower's cone), 5 floors (a tower's chamber's), 6 walls inside (that chamber's) | a piece of a castle: a stretch of curtain wall with its wall walk and merlons, a tower the walk goes through, a gatehouse, its portcullis, or a keep — see *A castle* |
| `casino` | its piece's own: a roulette's ball 0.646 round × 0.036 (the ring it runs round); a slot's reel 0.22 round × 0.16 (withdrawn: drawn as nothing, its machine's front draws its reels); a wheel of fortune's stand 1.6 × 0.65 × 2.2, its wheel 1.36 round × 0.11; a hall `width` × `depth` + 0.6 × `height` + 1.72 — from its floor's slab, 0.12 m under its foot, to `height` + 1.6 over it (16–48 × 16–48 × 4.5–8 m); a slot machine 0.82 × 0.74 × 2.2; video poker 0.64 × 0.64 × 1.45; a roulette table 2.8 × 1.3 × 0.92, its wheel 0.84 round × 0.16; a blackjack table 2.3 × 1.25 × 0.9; a dice table 3 × 1.4 × 0.98; a cashier's desk 3.1 × 0.9 × 2.3 | 0 body, 1 trim, 2 felt, 3 neon (give it `emissive` and the part a light of range 0), 4 screens, 5 carpet, 6 walls, 7 ceiling, 8 red, 9 black, 10–17 colours (a wheel of fortune's values), 18 a machine's picture (a slot machine's front, video poker's screen) | a casino's pieces: its hall with neon and a marquee, its machines and tables, each its game's start (`game` slots, roulette, blackjack, poker, dice, fortune) — see *A casino* |
| `ride` | its piece's own: a carousel `radius` + 0.3 round × 6.1; a wheel `radius` + 0.35 round × 1.8 (its axle its z); its stand 4.8 × its spread × its hub + 0.6; a drop tower 6 × 6 × its `height` + 2; a booth 3.2 (a gallery 4.8) × 3.45 × 3.3; a gondola 5.1 × 2.2 × 1.9; a roundabout 3.1 × 3.1 × 1.1 (2.5 under a canopy) | 0 paint, 1 trim, 2 cloth (a canopy, an awning), 3 bulbs (glow by night where the part is lit), 4 floor, 5 plastic, 6 glass | a piece of a fair: a carousel and its horse, a Ferris wheel, its gondola and its stand, a drop tower and its ring, a booth, a gallery's target — see *A fair* |
| `bumper` | its piece's own: a rink `width` + 0.6 × `length` + 0.6 × `height` + 0.9; a car 1.7 × 1.7 × its `height` − 0.2 (its pole to the grid); a basin (`radius` + 1.95) × 2 round × 0.9; a boat 2 × 2 × 1.25 | 0 paint, 1 metal, 2 rubber, 3 floor (steel plate), 4 cloth (the canopy), 5 bulbs (glow by night where the part is lit), 6 seat | a fair's bumper ride: a rink and its bumper car, a basin and its bumper boat — driven by whoever comes to them (`vehicle` `bumper`, `bumperboat`: vehicles.md, *Bumper cars and bumper boats*) |
| `coaster` | a stretch 1.4 × its `length` (0.5–8 m) × 0.93; a column 1.4 × 1.4 × its `height` (0.5–60 m); a car 1.64 × 3.05 × 1.6; a tunnel 4.2 × its `length` (0.5–8 m) × 6.6; a beam 0.6 × its `length` (0.5–8 m) × 0.6 | 0 paint, 1 steel, 2 seats, 3 bulbs (glow by night where the part is lit), 4 trim (lap bars, nose), 5 footing | a big roller coaster's pieces: steel track stretches leant as its line is, columns to the ground, beams across under it on columns where none can stand under it, cars for four, stretches of concrete shed over its track where it runs low — see *A big coaster* |
| `ghost` | a house its `width` (12–40) × `depth` + 0.6 (10–32) × `height` + 2.6 (6–12 m); a track stretch 1 × its `length` × 0.14; a car 1.44 × 2.4 × 1.4; a monster its own (a skeleton 0.9 × 0.6 × 1.9 … a bat 1.2 × 0.5 × 0.3; `variant` 5–8 a zombie, a skeleton with a sword, a skeleton knight, a zombie rising from its grave); a keep its `width` × `depth` × `floors` × 5 m + 1.6; a coffin car 1.44 × 2.85 × 1.85; a neon its `length` × 0.12 × 0.8; a door 2.5 × 0.12 × 2.65 | 0 walls, 1 trim, 2 roof, 3 bone, 4 flesh, 5 cloth, 6 glow (eyes and neon: give it emission and a tint), 7 floor | a ghost train's pieces, by `piece`: `house` (its shut house with two doorways), `rail` (a low track), `car`, `monster` (`variant` 0 skeleton, 1 ghoul, 2 ghost, 3 spider, 4 bat, 5 zombie, 6 skeleton with a sword, 7 skeleton knight, 8 zombie rising from its grave), `neon` (tube, zigzag, eyes, arrow), `door`, `keep` (a haunted castle's keep of `floors` 2–4, its way in on its first floor and its way out on its top one; its floors its build's own) and `coffin` (a coffin car for two) — see *A ghost train* |
| `vehicle` | its body's own — a saloon 2.56 × 5.1 × 2 m, its mirrors with it —; a wheel's; its door's | 0 paint, 1 glass, 2 what is dark (bumpers, arches, tyres), 3 headlamps, 4 rear lamps, 5 its inside, 6 its second tone (a livery's band, a lorry's box), 7 a livery's sign or lights; a wheel's rim | a car's body in one part, driven as any car is: its front its +y, its driver at +x — see *A car in one part* |
| `auditorium` | what its `width`, `rows`, `rise`, `stage` and `clear` make — 19.2 × 19.4 × 7.9 m at its defaults | 0 floors, 1 wood, 2 seats, 3 glass, 4 ceiling, 5 screen wall | its stage at its −y; it stands its screen, voice and drop — see *An auditorium in one part* |
| `pool` | what its `length`, `width`, `depth`, `deck` and the ground under it make | 0 paving (coping, deck, the steps' treads), 1 lining (the basin, the steps in the water), 2 sides (its base, the steps' flanks) | a pool to swim in, in one part: a basin lined with tiles and raised over the ground (a build does not dig), a coping and a deck round it at its rim, steps up to the deck and steps down into the water; its water comes with it; `"loungers": "yes"` (or `"modern"`: low and light), sun loungers on its deck along its −y side, lain on — «A pool in one part» below |
| `furniture` | what its `type`, its model, `width` and `depth` make — its height its type's, a person's | 0 frame (wood or painted; a picture's frame), 1 cover (upholstery; a rug; a picture's mount), 2 bedding (mattress, sheets, pillows; a lamp's shade), 3 throw (a duvet, cushions; leaves), 4 metal, 5 top (a table's; a pot, a vase), 6 art (a picture's painting) | one piece in one part, its front +y, its bottom the floor: `type` `sofa`, `armchair`, `chair`, `stool`, `bed`, `table`, `coffee`, `side`, `desk`, `rug`, `picture`, `plant`, `ornament`, `lamp` or `rack`, storage, a bathroom's and a kitchen's, a lobby's (`counter`, `mailbox`, `bench`, `trolley`, `stand`), a castle's (`throne`, `banquet`, `barrel`, `chest`, `weapons`, `trophy`, `tapestry`, `sconce`, `brazier`, `chandelier`, `hearth`, `altar`, `cage`, `fourposter`) — and every other in the table under *A piece of furniture*: a bailey's, a shop's, a premise's, a bar's and its games', a club's, a station's, what stands out of doors —, a piano with its bench, one piece (`grand`, `"lid": "open"` or `"closed"`; `upright`), black, white or walnut, its keys and bench at its +y — sat at, played: whoever sits plays one of its fifty melodies — the next each time —, heard from where it stands by everyone near, fainter across the room and muffled through walls, till they stand up —, its model by the parameter named for it (`"sofa": "chaise"`, `"headboard": "tufted"`, `"rug": "fitted"`), and a `look` (a picture's: its painting); sat on where its recipe says (its `seat` given by the import); varied with no material more by `fabric`, `wood`, `tall`, `legs`, `stout` — see *A piece of furniture* |
| `room` | its floor, `width` × `depth`, and its `height` | 0 wood, 1 fronts, 2 rug, 3 soft, 4 throw, 5 metal, 6 stone, 7 ceramic, 8 leaves, 9 dark, 10 art | a room furnished whole by what it is — `type` `living`, `dining`, `kitchen`, `bedroom`, `bath`, `toilet`, `study`, `lounge`, `passage`, `landing`, `closet` or `hall`, and on a building's ground storey `lobby` or `reception` (its desk facing its first `ways`; a hotel's reception a grand piano where its floor is left, its `streaming` lounge an upright; a living room with `piano` 1 — a mansion's — a grand where its floor is left, else an upright; left out, by its floor: an upright from 60 m² walked on, a grand from 150 m²), a castle's `greathall`, `solar`, `chapel`, `cookhouse`, `armoury` or `dungeon`, and a house's `terrace` out of doors — a terrace, a deck, a veranda, a porch: `dines` 1 open to the sky (a `patio` table under its parasol; with `tub` 1 a `hottub` where it is 28 m² and 3.2 m across — a furnished house gives one to its largest such terrace), 0 under a roof (a `bistro` table); two `lounger`s — one on a floor under 28 m² — (its `outdoors`, its house's genre: `classic` slatted or padded, `modern` `sling` — low and light on slim metal legs —, `country` `timber`, `sumptuous` padded; a furnished house sets it by its `genre`) with their backs to its wall where it is 2.9 m deep, a `planter` in a corner (two from 12 m²) —: what nobody sits on in it in one part, what is sat on parts of their own of the `furniture` kind that its recipe stands, seats; laid out from its `walls`, `windows` and where it is come into (`ways`), in a `palette` and its `look` alike — see *A furnished room* |
| `tableware` | its table top's `width` × `depth` (a `round` one's depth its width), from 0.2 m under the top — a tablecloth's drape — to what stands highest | 0 china, 1 glass, 2 metal, 3 beer, 4 wine, 5 drink, 6 drink, second, 7 baked, 8 red, 9 green, 10 dark, 11 cloth, 12 accent, 13 screen (a computer's) | what is laid on a table, a whole setting one part, its origin the middle of the table's top, its front +y: `setting` `bar` (a drink a place, snacks), `cafe` (a cup a place, a croissant or cake at some, a sugar pot), `restaurant` (a plate, cutlery, a napkin, glasses a place, food on some, bread, bottles, a vase or a candle, a tablecloth unless `cloth` 0), `terrace` (drinks, a menu, an ashtray), `counter` (glasses on racks, bottles, drinks), `tapas` (a bar's counter: what a `counter` is laid with, its tapas under glass in its middle and a napkin holder either side, where it is 0.54 m deep and 1.4 m long), `desk` (an office's: at each place — a desk's one at its front, a workstation's one each side — a notebook one desk in three, else a desktop computer — its screen, its keyboard, its mouse, its tower —, papers, a mug, by turns a lamp, a plant or a printer; on a desk under a metre long, a mug), `meeting` (a laptop at most places, water, a vase), `public` (a desktop computer alone: a reception's computers for the public), `study` (a home's desk: a notebook or a desktop computer, papers, a mug, its lamp always) — a `desk`'s, a `public` one's and a `study`'s computer lit while someone sits at its place, its screen stepping through the bank's `images/objects/desktop-loop`, bright by itself, lighting nothing: each page works it out, never written —, `kitchen` (a home's worktop: a microwave, a kettle, a bowl of fruit, a bread basket, mugs, clear of its sink and its hob; an island's a bowl of fruit and a vase), `shelf` (a row of bottles) or `piece` (one alone: `piece` `tumbler`, `wine`, `beer`, `cocktail`, `cup`, `mug`, `winebottle`, `beerbottle`, `water`, `soda`, `spirits`, `burger`, `fries`, `pizza`, `pasta`, `salad`, `croissant`, `cake`, `icecream`, `plate`, `cutlery`, `napkin`, `bread`, `menu`, `vase`, `candle`, `cruet`, `sugar`, `ashtray`, `bowl`, `rack`, `kettle`, `fruit` (a bowl of fruit), `microwave`); `places` (1–8) on `sides` `both` or `back`, `pole` a parasol's kept clear, `variant` 0–7 what is served and its colours; drawn within about 18 m alone, collides as nothing — see *Tables laid* |
| `track` | its sleepers' length across (2.4 m), its `length` along its y (1–64 m), its rails' height (0.27 m) — bent, climbing or on a deck of its own, what its line makes | 0 rails, 1 sleepers, 2 bed; with a deck of its own 3 its underside | a length of railway track in one part: two steel rails a standard gauge apart on sleepers every 0.65 m, its rails' tops its box's top; `bed` `ballast` lays a bed under it, for track on the ground (on a deck, none) — nothing collides with it then: what it lies on is what one stands on. `bed` `deck` lays its own: a slab 0.8 m thick `left` and `right` m either side of its middle (2.2 each unless said), a wall 1 m high along each edge (`walls`: `both`, `left`, `right`, `none` — none along a platform) — a length of viaduct whole, stood on. `bend`: a curve of a ring, the degrees it turns over its length (to its left where positive; its radius its length over its turn) — its rails and its sleepers turn with it: lay a corner as one part, never as straight lengths end to end; `rise`: how much its end stands over its start (m). `street` (`yes`, on no bed): a tram's in a street — its rails alone, embedded, no sleepers, their tops where they were (lay the street's surface 2–3 cm under them), its box no wider than its rails. Its part stands at its box's middle: straight, level and on no deck its line's middle; else where its curve, its climb and its deck put its box — write it from the build's check, which says where each part's box is. Looks: `concrete` or `timber` sleepers |
| `coach` | a car's 3 × `length` × 3.6 m from its rails' tops (10–20 m, 16 its own); a leaf's 0.75 × 0.05 × 2.08 m; a bench's `long` × 0.5 × 0.95 m; alone, a display's 1.1 × 0.046 × 0.2 m, a strip's 1.2 × 0.028 × 0.12 m, a stop button's 0.07 × 0.015 × 0.07 m, an extinguisher's 0.15 × 0.15 × 0.5 m | 0 its paint, 1 its stripe, 2 the dark band its windows are in, 3 glass, 4 its underframe and its roof, 5 its floor, 6 its lining, 7 its seats, 8 its metal, 9 what is lit, 10 its tail lamps | a piece of a train one walks into, by `piece`: `car` — a coach's body, hollow, two doorways a side, a cab or a gangway at each end (`ends`), its ceiling's luminaires, its straps, its recipe standing its doors' leaves on the sides that open (`doors`), its benches, its fittings and its places for adverts —, `leaf`, `bench` and `fittings` — one part a car showing its stops as its route goes: write none of `stops`, `stop`, `here`, `called`, `nth` (vehicles.md, *A train one walks into*). A car's, a leaf's and a bench's `livery`: `commuter`, `regional`, `metro`, `intercity`, `express`, `heritage`, `coastal` — its outside, its inside and its seats drawn up together, one a train —; left out, its `paint` and `tone`. Alone, for a bus or whatever carries passengers on a route, each where its own plan wants it, its front +y: `display` (NEXT STOP or THIS STOP and its name) and `strip` (its line's stops, the next lit) — both with `behaviour: { type: "indicator" }` in an object with a route, writing nothing of what they show —, `button` (a stop button), `extinguisher`; dress each with `aloneDressing()`. (`air`, a roof unit of air conditioning, is withdrawn: drawn as nothing — stand none.) |
| `flat` | its floor, `width` × `depth`, and its `height` | 0 walls | a flat's inside in one part — its partitions, each with its doorways —, laid out from where it is come into (`door`, on its left side) and what is in its walls (`windows`, `ways`): a living room and, behind it, a row of a bedroom, a bathroom and bedrooms, the kitchen open past it; its recipe stands each room furnished (the room kind) and what is sat on |
| `festive` | by its piece: a tree `height` 0.8–14 m (0.56 of it wide), a wreath 0.3–1.2 m, a string `length` 1–40 m with its `sag`, a gift 0.3–1 m, a pumpkin 0.3–1.2 m high (1.3 of it across), a cobweb its reach 0.3–1.5 m (2 cm thin) | 0 greenery (a string's wire, a pumpkin's stem), 1 trunk, a gift's paper or a pumpkin's skin, 2 red baubles, 3 gold baubles and tinsel, 4–7 bulbs red, blue, green, warm (7 the star, and a pumpkin's carved face) — they glow —, 8 ribbon (a cobweb's threads); plain colours, no textures | a season's piece: `"piece"` `tree`, `wreath`, `lights`, `gift`, `pumpkin` (its face carved on its +y) or `cobweb` (threads in a quarter fan from its top corner at its −x, for a corner), `variant` its colours. The seasonal themes lay them by themselves near the viewer (Christmas 20 Nov–6 Jan: trees in squares, shops and halls, wreaths on doors, lights on fronts and balconies, a market in a city's square; Halloween 17 Oct–2 Nov: pumpkins in their place, cobwebs, orange and purple lights, zombies in the square and by the street lamps by night, a ghost train's front in pumpkins and cobwebs) — never write them into a build for that; stand one by hand only as decoration of your own. Light it with `"light": { "on": "night", "range": 0 }` and emissive bulbs |
| `lantern` | its own: 0.3 × 0.3 × 0.46 m | 0 glass (it glows), 1 frame | a lamp's housing — a base, a box of glass, a pointed cap — whose middle is its flame, where a part's light sits: give it `"light": { "on": "night", "range": 8 }` and `"surface": { "emissive": 0.9 }` to light it; under a metre, so its light passes it as its own fixture. A bridge's `lamps` stand one on each of its posts |
| `column` | plinth width, depth, height | 0 shaft, 1 base, 2 capital | upright |
| `arch` | width, wall depth, height | 0 its two faces, 1 the opening, 2 outside, 3 feet | wall in x–z, opening through y |
| `bevel` | its own | box: as a cube; cylinder: as a cylinder | `base` box or cylinder; `edge` round or chamfer, `radius` m |
| `blocks` | its own: its grid's | one a colour, up to 8 | never written by hand: a model's square-cornered solids, made by the tool that rebuilds it — a staircase, a figure of voxels, in one part |
| `outline` | its own: its rings' across x and y, drawn out bottom to top along z | one a colour, up to 8: its edges' and its two ends' | never written by hand: a model's solids drawn out along a way, made by the tool that rebuilds it — a gateway's arch, a wall with round windows, a letter, in one part |
| `solid` | its own: what its `base` fills (box, cylinder, cone, ball or wedge; round ones of `sides`) | 0 its box's; a body's `colour` (1–7) for what it leaves | its `bodies` — prims, hulls, revolves, extrudes, lofts, sweeps and smoothing steps — in metres about its middle, each turned ° about x, then y, then z — see Solids below; `inside` its colours that are a room's inside — a vehicle's cabin, its seats —, lit by its object's rooms' lamps by night (it shapes nothing) |
| `rock` | width (y) and height (z); length (x) from `elongation` | 0 surface, 1 cover (crystals: 0 crystals, 1 stone) | `form` boulder, crag (a rock of metres), layered (`layers`), pile (`stones`), crystals (`crystals`, quartz), passage (`stones`: two pillars, a lintel, blocks — a way through) or outcrop (`stones`), these two large, 7–8 m; flat `base` down; sink it a tenth of its height; `cover` puts face 1 on what faces up — dress it in moss or snow; crystals see-through by face 0's `opacity`, glowing by its `glow`; the catalog's `families` are ready recipes |

##### Solids

A `solid` is one part where prims pieced round an opening took many: what its `base` fills its box with, then
`bodies` one after another — each `add`ed to it, `cut` out of it or `keep`ing only where they meet — a `box`,
`cylinder`, `cone`, `ball` or `wedge`, `at` and `size` in metres about the part's middle (a body's size along its own
axes), `turn` in ° about x, then y, then z, and the `colour` (1–7) of the faces it leaves. At most 32 bodies. A wall
4 m long with a door and a round window, their reveals dark:

```json
{ "kind": "solid", "at": [0, 0, 1.5], "size": [4, 0.3, 3], "colours": 1, "color": [0.86, 0.83, 0.76],
  "surface": { "faces": { "1": { "color": [0.32, 0.22, 0.16] } } },
  "bodies": [
    { "cut": "box", "at": [-1, 0, -0.45], "size": [1, 1, 2.1], "colour": 1 },
    { "cut": "cylinder", "at": [1, 0, 0.5], "size": [0.8, 0.8, 1], "turn": [90, 0, 0], "colour": 1 }
  ] }
```

A cutting body reaches past the faces it cuts through (the door above: 1 m deep in a wall 0.3 m thick). Every peer
works it out from these numbers (Manifold, off the page's thread; its object shown whole once it is, dissolving in): its record stays a
few hundred bytes, one part, one draw. Change an opening by changing its numbers. The example build `solids` makes a wall,
a gateway, a tower, a dome and a rounded block this way. In the editor, a box, cylinder, cone or ball's Shape tab adds
its bodies (Cut, Join, Keep) and smoothing steps (Smooth), and changes each one's numbers, sides, mirror and copies. A hull's
corners and a sweep's path, of the body chosen there, are handles on the part: dragged across, Alt-dragged up and down.

**A face its own colour.** A box body may give each of its six faces a colour of its own, `"faces": [−x, +x, −y, +y,
−z, +z]` (0–7 each, in the order blocks number their sides), and an extrude its two caps and its sides, `"faces": [its
−z cap, its +z cap, its sides]`: a wall of two looks in one body — its inside on one cap, its outside on the other, its
edges and its openings' reveals a third. What a cut body leaves is named from inside it: its −x face is the reveal at
its −x end. Leave `faces` out where every face is its body's colour. Any other face of a body — a hull's facet, an
extrude's side or the inside of its hole, a cylinder's round side — takes a colour of its own by a spot on it: `"spots":
[[x, y, z, n], …]`, each a spot on the body's surface, in fractions of its box along its own axes (−0.5 to 0.5, to a
ten-thousandth), and the colour (0–7) of the facet nearest it and of the surface smooth round it, as far as no crease
parts them (30°, a round body's 70°): a round hole's 24 facets are one face, its intrados; a square hole's four sides
four, each where it is — a door's jamb, not the wall's far side that faces the same way. A repeat's or a mirror's copies
each wear it on their own face. At most 64 a body. `"flat": true` shades a body faceted, each facet alone, as a
faceted model is drawn (the FFORMS are, every one): without it, facets meeting at less than 30° are shaded as one smooth
surface, and a spot spreads across them; with it, each facet is a face of its own. In the editor's face mode every face
that shows as one is picked and dressed alone: a box's side or an extrude's cap by its `faces`, any other by a spot left
where it was clicked. In a solid joined into one surface the same goes for a body kept and for what a cut leaves (named
from inside it, as its faces are), and for its base: the part's own `"faces": [−x, +x, −y, +y, −z, +z]` dress a box base
side by side, its own `"spots"` any base — a block carved by its cuts dressed face by face. The bodies face mode picks
are boxes, cylinders, cones, wedges, hulls neither round nor hollow, extrudes neither twisted nor tapered, and revolves
(a flat revolve's quads each their own: a UV sphere is one revolve of its meridian); a ball, a round or hollow hull, a
twisted or tapered extrude, a loft and a sweep are dressed by their colour only.

**Bodies of their own points.** Round, curved and organic shapes are bodies too, each its points packed in its box:
every coordinate a 16-bit fraction of the box, `round((v / size + 0.5) × 65535)` for v in metres about its middle, two
bytes little-endian, a point's coordinates in turn, the whole in base64 — 0.24 mm along 16 m, eight characters a point
of three. Write them with a generator, never by hand.

| Shape | Its own fields | Makes |
|---|---|---|
| `cylinder`, `cone`, `ball` | `sides` 3–64 (a ball's a multiple of 4); the `base` takes `sides` too | hexagonal posts and nuts, faceted columns and arches |
| `hull` | `points` (x y z, 4–32; 1–32 with `round`), `round` (m: each point a ball), `hollow` (m) | shards, rocks, gems, chamfered blocks, roofs (a hip roof is 6 points); with `round` a capsule of two (legs, struts, rails), cushions, pebbles; `hollow` a cabin's or a dome's skin |
| `revolve` | `profile` (x z, 3–64: x out from its axis, from 0 to its box's side), `sides` (a whole turn's), `angle` (°) | columns, balusters, vases, wheels, tyres and rims, domes, lamps, noses; part of a turn for an arch's band |
| `extrude` | `profile` (x y, 3–64), `holes` (up to 8 profiles through it), `twist` (°), `scale` at its top (0 a point; one number or two) | frames with their openings, mouldings, tapered wings and blades, twisted columns, spires |
| `loft` | `points` (x y z, every section's in turn), `count` (points a section, 3–64; 2–32 sections), `hollow` (m) | boat hulls with their flare (a section that bulges in, which a hull would fill), fuselages, car bodies, wings with their roots; a section of one point is a tip |
| `sweep` | `path` (x y z, 2–32), `profile` (x y, 3–64, in its `across` [w, h] m), `scale` at its end, `twist` (°), `closed` | rails and handrails, pipes, cables, bent tubes, mouldings round a curve, horns and tails (tapered) |

Any body may be `"mirror": "x" | "y" | "z"` — itself and its copy across the part's middle: a vehicle's two sides exact
where they meet — and `"repeat": { "count": n, "step": [x, y, z] }` or `{ "count": n, "around": degrees }` (round the
part's z, or round the upright through `"at": [x, y]`): a balustrade, a wheel's spokes, a row of windows in one body.
Given both, each copy is turned, then moved on its step — a helix: a spiral stair's treads, one body round a newel at
a corner `{ "count": 16, "around": -6, "step": [0, 0, 0.25], "at": [-1.5, -1.5] }`. A step `{ "smooth": 1 | 2 | 3 }` among the
bodies smooths what came before it — edges sharper than 52.5° kept sharp — and leaves what comes after it crisp: write
the shape, then the step, then its cuts (windows, a deck's opening). Smooth what is ordered — lofts, sweeps, revolves —,
not a hull of points (its long thin faces bend wrong: give it `round`). Far away a smoothed solid is drawn as its cage;
near, each viewer draws as much of its smoothing as their Quality panel's «Smooth shapes» says. A revolve's and a
sweep's textures follow them, round and along, at their real size.

`"join": "none"` draws its added bodies as they are, side by side — no base, no booleans, nothing cut, kept or smoothed —:
a model's faces rebuilt as plates that meet on their edges, many to a part, in no more triangles than the prims were (a
union would split each where another overlaps it). It collides as its hulls, one convex piece each, as the prims did.
Bodies that are all plain — hulls, boxes, cylinders, cones and wedges, none `round` or `hollow` — are made on the page at
once, without Manifold: such a solid shows as soon as the prims round it do. So is a flat extrude among them — not
twisted or tapered, its holes inside its outline and apart: a wall and its windows, a floor round its openings, a gable.
Each `repeat`ed and `mirror`ed copy of either is made there too. A round one is as coarse far as a prim (24 sides near:
6, 9, 15 and 24 by level), so a wheel or a rail in one draws no more than its prim. What repeats round an axle is one
body and its copies — a tyre's faces, a rim's, a wheel's spokes, the part turned so that its z is the axle —, a pair
one body `mirror`ed across the part's middle: a few hundred characters where a body each took thousands.

**Recipes by form, by hand** — a mass with hollows, a basin, a plate with holes, a frame of members, a run, the loose pieces of a
room: each its recipe, with its JSON, and what never to leave (overlaps, boxes that touch round an opening, two faces in one
plane, open joints between a wall and its opening): recipes.md.

**Choosing a recipe** — what has made recipes lighter than the prims they replaced, and what has not, each measured:

- *Rethink it; never gather it* — every build, and every rebuild of one, is designed from its form's own logic before
  a part is written: a wall and its windows one `extrude` with its holes, a floor round its stairwell another, a roof a
  faceted solid or two, what repeats one part and its clones, openings cut in their form. True to its look, not to
  old pieces: a rebuild draws notably fewer parts, draws and triangles, near and far, weighs notably less than what it
  replaces, and looks as well or better — or it is not done. Gathering old pieces as they were is the last resort,
  for what no tool fits.
- *Faceted, subdivided or sculpted* — decide first how the form is taken:
  - *Facet*, the default: what is built — walls, floors, frames, beams, stairs, roofs, furniture, machines — and any
    curve seen small or far. Few faces, placed where the form turns, unsmoothed: the same mesh near and far.
  - *Subdivide* where a large form must read as one smooth curve up close — a hull, a fuselage, a dome, a vase: a coarse
    cage, its control net, smoothed near; far, the cage alone is drawn. Few sections and few points, placed where the
    form turns, never sampled densely from a model or a sculpt: a dense cage smoothed weighs more far than the sculpt it
    replaces. Smoothed, a cage draws in from its corners: a ball's of twenty faces, smoothed a step, lies 12 mm inside a
    head of 0.69 m at the middle — make it 3.5 % larger and it meets the ball (3 mm off at the middle, 9 at 95 %).
  - *Sculpt* only when the person asks for a sculpt. An organic form, one that dents in too, is a solid faceted: a
    waisted post a `revolve` of its profile, a curved bracket an `extrude` or a `sweep` of its outline.
  - Never smooth what reads by its planes (a wall rounded is a cushion), nor facet a large form that must read smooth
    up close.
- *Plain faces* — plates, boxes, beams, posts, wheels, hubs: hulls of each plate's own corners and plain boxes,
  cylinders, cones and wedges, side by side, many to a part. They are made on the page with the prims, exact, and
  collide as convex pieces. A face with no thickness (a side under a millimetre) has no hull: leave it the prim it is.
- *Plates that wear a texture* — walls, floors, ceilings, frames: where every face of a plate wears one look (its
  material, tint, how its tiles lie and how it takes light), gather the plates by look, each look a colour of the solid
  (eight to one, each written whole in its face), and those turned alike into one solid turned as they are, so that its
  tiles run on its faces as they ran on the plates' — and on from plate to plate, with no seam where two meet. A box
  square on its solid's axes is a `box` body, half the characters of its eight corners; a box hollowed square through, a
  frame, is its four plates. A plate whose faces wear different looks, or a look seen through, stays a prim, and so does
  a solid that would not be lighter than its prims: a few plates, each look written whole, can weigh more.
- *A sculpt of a model*, rebuilt: where its map is convex, a hull of its points (32 at most) within its map's own
  precision, a byte of its box along each axis. Where it dents in — a bracket's curve, a post's waist — a hull would
  fill it in: a `revolve`, an `extrude` or a `sweep` of its profile, faceted. It stays a sculpt only where the person
  asks for one.
- *Per frame*: plain parts of one look gathered — a vehicle's — cost what their prims did, at 120 Hz in the same view the
  GPU and the page's thread within a few hundredths of a millisecond, with a third of the draws. Textured plates gathered
  are not yet that: prims of one shape share a mesh, many to a draw, where each solid is a mesh of its own, and a house
  so gathered drew more and its page's thread did more (+0.13 to +0.19 ms a frame). Measure before replacing what
  repeats. A prim box is drawn in 108 triangles near and 12 far; a box body, or a hull of a plate's corners, in 12 at
  every distance.
- *A plate with openings* — a floor round a stairwell, a wall with its windows: one `extrude` with its `holes`, exact. Pieces
  round a gap would be a record each, with seams where they meet.
- *A shell along an axis* — a hull, a fuselage, a dome, a deck: a `loft` through its sections; one loft from end to end
  rather than pieces that butt, and a `cut` for what opens in it, after its smoothing. Its twisted quads fold outwards,
  so a loft the same either side of its middle comes out so, never dented on one side. *A turned shape* — a pod, a vase, a
  column: a `revolve` of its profile. *A rib, a rail or a band round something*: a `sweep` of its section along its path.
- *A skin people are inside* — a cabin, a cockpit, a vehicle's or a vessel's body: one `loft` through the few sections
  where its form turns, each the same points, `hollow` as thick as its skin, its ends walls. Each opening is a `cut`: a
  hull of its outline on the skin, drawn out of it and in along its own way out (8 cm out, 30 cm in). A door that is
  part of that skin is the same loft kept within the door's outline — the very hull that cuts it out of the body, taken
  the other way — so that the two fit exactly. Never a strip lofted of its outside and its inside: where the skin twists,
  its two faces cross.
- *What sits on a skin* — a raised block on a roof, a hump, a fairing —: a hull with its foot 8 mm into the skin on the
  skin's own lines, never on points worked out between them: where it steps down to the skin, a point of every section,
  so that its foot runs along an edge of the loft; under it, the skin one plane — a point hidden under it placed so —, in
  halves each on its own where the skin peaks under it. A hull on a skin twisted between its sections stands off it on
  one side and through it, into what is inside, on the other: check it with rays down it, each crossing one skin.
- *Its glass*: within the skin's thickness, never level with its faces — 5 mm in from its outside, under the frames
  round its openings. A flat opening, or one folded once, a pane each: a plain body, walked on as it stands. Openings
  across a curved or twisted skin, the skin's own loft drawn thin within it, kept within a box round them: seen only
  through them, hidden in the skin elsewhere. A pane opened from inside — a door's window — in a part of its own.
- *What a vehicle rests on* — its wheels, skids, runners —: plain bodies. Only convex pieces move with a vehicle's body;
  a hollow one is left out of it, so what it stands on must be convex.
- *Furniture faceted*: a cushion, a seat's back, a panel, a box with its edges chamfered — 24 corners, 44 triangles at
  every distance —, where a box of the bevel kind draws 108 at every distance.
- *Sample it where it bends*, and choose its points and its smoothing by measuring what it draws near against the shape it
  must be. Of every combination within a solid's limits, keep the fewest points that hold its form, drawing no more, near
  or far, than what it replaces — the lightest, its four levels' triangles together, that is shaded smooth (at most 1 %
  of its surface beside an edge turning 30–52.5°: the light breaks only where its form creases), within its form (98 % of
  it within a hundredth of its size and a tenth of its thinnest side, nowhere twice that, its volume within 2 %), and no
  more open where it meets other parts than its form is there, by a centimetre. What is straight wants no smoothing, nor
  does a form of flats and rounded edges: a smoothing step rounds a flat beside a curve into a bulge. A loft's points
  cost eight characters each: some 370 to a part.
- *What meets a smoothed shell* is made of the shell's own loft where it can be: what fills a room cut in it — a floor,
  a wall across, a console — that room's loft and smoothing, moved in a few millimetres, kept within its slab; what lies
  on it — a door, a hatch — a strip of the shell's loft moved out, kept within its outline (thinnest across, as a door's
  way out wants). Each meets the shell as drawn at every level, faceted too. What only stands near it — a sofa's back, a
  frame on it — is fitted to it as drawn near: a ray out from its middle at its height meets the shell as made. Fitted
  to the description, what the smoothing moved leaves a gap or reaches into the skin; fitted by rays, it does so in the
  cage, faceted. The check (skills/ovgrid/scripts/check.mjs) notes a solid smoothed over a cage of more than 400 triangles: few
  sections and points where its form turns hold it.
- *Openings in a smoothed shell, and their glass* — a windscreen, a hull's windows: `cut` from the shell after its
  smoothing step, and the glass a part of glass with the shell's own bodies up to that step, in the same box, then a
  `keep` of the same opening: the shell's own skin there, flush at every level, nothing to fit. A part keeps what is
  within one body and its copies: a row of windows is one body `repeat`ed and `mirror`ed, and each body of openings its
  own part of glass. A room people walk in, a cabin, is `cut` from the cage before its smoothing: a `loft` through
  rings moved in from the shell's own by its skin, the same points round — rings of other points poke through the skin
  between them.
- *Far away a solid is its cage* — its points, unsmoothed: a coarse cage is light far, a dense one keeps its triangles
  out to the distance. A part is drawn at its far levels only once it is small on screen, though: level 1 past some 100
  times its radius, level 0 past 200, a few pixels across. A part metres across is drawn at its near levels wherever it
  is seen at all, its shadows a level coarser: weigh those too. Round bodies side by side thin by level as prims do.
- *Gather what meets nowhere* into one part, side by side: the same shape, no booleans. *Join* what must read as one
  surface. *Do not gather* what is read by its box: a vessel's inside and its waterline are the box round its largest
  parts. Ribs or pods gathered into one part would pass for its hull; leave them their own parts.
- *To compare*, count records, bytes, triangles a level, how close it lies to its shape, its open edges (a solid has
  none), and when it is drawn whole. Bodies that are not all plain are worked out after the page's first frame, in two
  workers: a build of a dozen of them is drawn about a frame after its prims.

Limits, a solid refused past them: 32 bodies and steps, 3,072 characters written out, 5,000 triangles before its
smoothing (the check says so); a step's smoothing is held to 5,000. A vase:

```json
{ "kind": "solid", "at": [0, 0, 0.55], "size": [0.8, 0.8, 1.1], "colours": 0, "material": "paving/stone/travertine-009",
  "bodies": [
    { "keep": "revolve", "at": [0, 0, 0], "size": [0.8, 0.8, 1.1], "sides": 24, "profile": "AIAAAP+/AABmxqMLmekuOpn5XXT/3y66Zra+4TLD////t///M6sS5MzULrpl7l10Zt7WPjK78hQAgPIU" },
    { "smooth": 1 }
  ] }
```

The example build `solids` has a second row of them, one part each: a hexagonal column, a vase, a wheel and its spokes,
a boat's hull lofted through flared sections and hollowed, a handrail swept along a curve, a crystal, a cushion, a
twisted column, a spire, and a small plane whose wings are mirrored.

What only a model holds — a statue — is described with `"sculpt": { … }` (a lathe, a box, a loft, a sweep, or a model)
and the sculpt tool makes it a part of the `sculpt` kind, its map never typed by hand; a sculpt keeps each point in a
byte of its box (6.5 cm along 16 m), so what must join exactly — a hull, a rail — is a solid's. → sculpt.md

**A fence along the land, in one part**: `points` in the part's own frame, written `[x, y]` without
heights, lie on the ground once placed — the fence follows it, a post on each point:

```json
{ "name": "garden fence", "kind": "fence", "at": [0, 0, 0], "style": "pickets", "height": 1,
  "points": [[-6, -5], [6, -5], [6, 5], [-6, 5], [-6, -1]] }
```

**A road or a path, in one part**: its `points` in its own frame — within 31.5 m of its `at`, so
stand it at their middle — written `[x, y]`: they are laid on the ground once placed, its surface on
the ground sampled under both edges about every metre. Gravel (`ground/gravel/rocky-trail`) unless
it has a `material`. Its slab goes `depth` (0.3 m) under its surface, so that where the drawn ground
is not quite where the samples say, no gap shows: on slopes, 0.4–0.6.

Levelled over the land, `"level": "over"`: its surface no longer the ground's but straight across — leaning as the
ground does, no more than `fall` % (2, a real road's; 0 level from edge to edge) — and along it as straight as it can be
between its ends, no more than `fill` m (2) over the ground (a dip filled up to so much, a valley deeper gone down into),
never under the ground nor the relief the terrain adds between its samples. The land is left as it is: where the ground
leans more than its cross-fall, its low side stands on a wall down to the ground — on a slope of 30° across, a road 7.5 m
wide stands about 4–5 m tall there; with a `grade`, where its edge's underside would stand more than 1.8 m over the
ground past its fill, a deck on columns instead (`road` in the kinds' table) —, and it collides as its walls. Far off it
is drawn with fewer of its samples, never under its own line: a rise between two of them keeps its sample. Dress its
sides (faces 1 and 2) as a retaining wall: `plaster/concrete/concrete-slab-wall` for asphalt,
`masonry/stone-blocks/rustic-stone-wall-02` for cobbles, `wood/logs/bark-brown-01` for a trail. Written by hand, each part
is levelled on its own, its ends level across as the rest of it, resting on the highest of the ground across them, their
low side and their end on walls down to the ground; the editor's road tool levels a whole road as one and pins where its
parts meet (`ends`, never written by hand).

```json
{ "name": "lane", "at": [3.6, 32.8], "prims": [{ "name": "lane", "kind": "road", "at": [0, 0, 0], "width": 3,
  "points": [[-3.6, -24.2], [-2.8, -16.8], [-4, -8.8], [-2.4, -0.8], [0, 7.2], [2, 15.2], [3.6, 24.2]] }] }
```

Lane lines: a road 7.5 m wide dressed in the bank's two-lane road, `paving/roads/road-007` — white lines 0.55 m in from each edge and a dashed one down the middle —
`"width": 7.5, "surface": { "faces": { "0": { "texture": "paving/roads/road-007", "offset": [-0.4333, 0] } } }`. A road's uvs are metres from its left edge, so the tile is slid
to put its middle on the ribbon's; at another width the lines are not where a lane's would be.

A roundabout is roads of this kind too: two half rings (31 points each, 6° apart, ends square and radial so that they meet edge to edge) with `lift` 0.25, and the roads that run into it go
straight on under it to its middle, at the ordinary 0.1 — a ring that stands 15 cm over what runs into it does not fight it where they overlap (on a slope the two surfaces can differ by 10 cm); its
island a closed ribbon inside, grass on its surface and stone on its sides, `lift` 0.4 and `depth` 0.7, the hole at its middle (a tenth of its radius) filled by a small cylinder. The editor's
road tool lays it: a road of a width, a ring of a radius, the island in the middle.

A longer way is several roads end to end. A road on something built — a bridge's deck — takes
`[x, y, z]` points: it stays where they say.

**A bridge over a gap, in one part**: its two `points` in its own frame — within 31.5 m of its `at`, so stand it at their
middle — written `[x, y]` on the two banks: they are laid on the ground once placed (the ground sampled under the chord about every
metre, the deck's height at each end that of the ground there). Choose the ends from a survey's profile (`--profile`) where the
ground stands at one height either side, a metre or two back from where it falls away; the kind does the rest, the same for
everyone who sees it: where the ground falls away from the deck (the gap), evenly spaced spans across it (none longer than the
style's) and a pier between each two, let into the ground, railings both sides. `"style": "timber"` — logs: a deck of planks on
stringers over bents of posts, spans up to 8 m, piers up to 10 m, a gap from 0.6 m deep — `"stone"` — arches: spans up to 12 m,
piers up to 16 m, a gap 3 m deep at least, solid banks to either side — `"clapper"` — slabs of rough stone on piles of blocks, for a
stream: spans up to 3 m, piles up to 2.5 m, a gap from 0.5 m, no railings, 3 m wide at the most — `"rope"` — planks hung on ropes between
anchor posts, one span up to 60 m, no piers, 2 m wide at the most, a gap from 2 m, the deck hanging by a thirtieth of its length at
the middle (never steeper than 1 in 8) — `"girder"` — a deck of concrete on girders over hammerhead piers: spans up to 20 m, piers up to
18 m, a gap from 1 m — or `"suspension"` — a stiff deck hung from cables over a tower at each support, 4–10 m over the deck: spans up to 60 m, piers up to 25 m, a gap from 2 m —;
a style that does not suit the ground says why (a pier too tall, too wide, too shallow); `width` 2–3 m for walkers, 4–6 for a lane (0.8–12);
`"railing"`: `"none"`, `"both"` (the default: posts and two rails of logs, a parapet of stone, two ropes, steel posts and two rails) or `"open"` (posts and a rope,
a low wall of stone, one rope, one steel rail); `rise`, how far the deck is raised in the middle by ramps of 1 in 8 — for a rope bridge, how much of its
sag is taken out — over a lake, a stream or the sea it is
set for you, so that its underside clears the water by 0.3 m (a rope bridge that even taut would be in the water is refused by the tool, which says it is too low; placed any other way it hangs as taut as it can). Its faces come dressed from the bank (planks or paving, logs or
masonry, rails) unless it has a `material` or a `surface`.

**Looks**: `"look": "granite"` dresses it in one of its style's sets of the bank's materials — logs: `oak` (the default), `dark`, `pine`
(aged, silvered), `mossy`; stone: `rustic` (the default), `granite`, `sandstone`, `mossy` (limestone), `brick`; clapper: `granite`, `slate`, `mossy`,
`sandstone`; rope: `hemp`, `dark`, `mossy`, `steel`; girder: `concrete`, `steel`, `rusted`, `white`; suspension: `orange`, `grey`, `white`, `planked`. A look its style has not is
the style's first, said. It is a field of the part, like `material`, not of its recipe: the faces are what it keeps, so a look
can be chosen on the card (its Look row shows the look the faces make, Custom where they were painted by hand).
**Arches** of a stone bridge: `"arch": "round"` (the default; a semicircle where the ground leaves room for it), `"pointed"` (two arcs meeting at
a crown, taller; where the ground leaves no room for the point it is the round one) or `"segmental"` (a flat quarter of the opening).
**Lamps**: `"lamps": "ends"` (a post and a lantern each side of both ends), `"piers"` (the ends and the piers between them
that leave 12 m, one in turn on each side) or `"spaced"` with `"spacing": 14` (m, 12–40, one in turn on each side), never more
than 8 a bridge; `"lights": "night"` (the default: lit at night, 8 m round) or `"off"` (dark glass). The post is drawn with the
bridge; its `lantern` is a part of its own that the importer adds beside the bridge — one written in the build at the post is kept
as written, not doubled. Count them: a build's lights are budgeted, and the check counts an object's together, so a long crossing of
several parts is an object each.

```json
{ "name": "creek", "at": [14, 6], "prims": [{ "name": "footbridge", "kind": "bridge", "style": "timber", "at": [0, 0, 0],
  "width": 2.4, "points": [[-12, 0], [12, 0]] }] }
```

A part is 60 m at most (64 m a side): a longer crossing is two bridges that meet on a pier, each ending on half of it, their decks
at one height there, written with `[x, y, z]` points and their `ground`.
`node skills/ovgrid/scripts/check.mjs` says what is wrong with a bridge: a step of more than 0.3 m up onto its deck, a deck buried, a rise in
the way, a pier past its style's tallest, a deck steeper than 1 in 8.

**A modern house in one part** (`house`): when a street or a neighbourhood needs houses and none of them is the subject, do not
build each from walls and solids — one part is a whole house, at most 5,000 triangles, 1,600 far away (about 3,400 and 1,000 at 22 × 16 m). Its front is its **+y**;
`width` and `depth` (6–40 m; 13 × 10 where left out) are its ground storey's, its `at` the middle of its box — which is not the
middle of its ground storey: its box has its steps, an eave, a carport. **Build a new one
with `"scale": "game"`, 14 m or more each way** — 22 × 16 m is a good house, 14–24 m wide a street's —: a house is walked through
by an avatar with a camera 4 m behind and over it, and what suits a person's floor plan is cramped for that. At a game's scale its
storeys are 4 m (3.75 m clear), its doors 1.4 m wide and 2.7 m high, its stair 2 m wide on the same steps, its windows half as
wide again, its rooms ones the camera stays inside, and its front door is set back 3 m from the street's face of the house in a
recess open to the street under the storey over it — an entrance outside, sheltered, not a door flat on the wall. Left out
(`"real"`), it is as houses were first made: storeys 3.2 m, a stair 1 m wide, 24 m a side at the most. A house under 11 × 12.5 m
keeps a person's scale whatever is asked. `style`: `box` (rendered walls, ribbon
windows, a parapet, an upper storey that may stand back from a terrace), `wood` (timber cladding, upright windows, eaves),
`glass` (glass from floor to ceiling between slabs that stand out past it), `stack` (each storey a volume of its own, the upper
one out over the door, a terrace beside it), `chalet` (a steep roof swept out over its front; in the middle of the front a bay
of glass through every storey under a vault of its own, open to the living room; its door in a porch beside the bay, under a
balcony, with the house's side wall gone on forward to close it, and a second balcony at the bay's other side — that porch is its
entrance, it has no recess; its bay stands 3.6 m out at a game's scale, so its box is that much deeper at the front; a front under
10.6 m has no bay), `lodge` (a long steep roof gone on 4.5 m past each end of the house over a covered terrace, a post at each
outer corner; in the middle of the front a bay under a gable of glass up to its ridge; its door in a porch beside the bay that
opens onto one terrace, a way out from the living room onto the other; no balconies — best with one storey; its box is 9.6 m
wider than its `width` and 3.6 m deeper at the front) or `barn` (an L: a hall under a ridged roof — the living room, open up to
it —, its end away from the stair glass from the floor up to the roof with a terrace 4.5 m out before it under a flat canopy and
a way out onto it; behind the hall the back of the house — the row of bedrooms of a house of one storey — low under a flat roof,
which goes on past the other end as a wing of one storey: a garage 9.6 × 9.5 m inside, its door one leaf 4.4 m wide and 3 m high
that slides aside along the wall as someone comes or on a click, a ramp before it down to the ground and a door into the house;
the front door in the half of the front the wing is at — best with one storey; its box is 14.4 m wider than its `width`, the
wing at one end and the terrace at the other, so leave that room beside it; a house under 10 m deep has no wing) or `manor` (a
mansion, the same either side of its middle: its front door, always two leaves, in the middle under a portico — four columns,
six with a front of 36 m or more, as tall as its walls, an entablature and a pediment over them, on a landing 3.2 m out with
steps as wide down to the ground —; tall sash windows in line from storey to storey; a cornice and a hipped roof; a chimney at
each end; its ground storey dressed apart from those over it, its columns and trim marble; divided into rooms (`rooms`), a hall
through its middle from the door to the back wall with the stair in it, the living room and the study at the front either side
of it, the dining room and the kitchen behind them, a bedroom at each corner of the storeys over, and with `"rooms": "doors"`
the doorways from the hall into the living room and the study two leaves each — hinged, or with `"sliding"` sliding into the
wall —, twelve doors inside at the most — give it 28 m of front or more, 18 m of depth and two storeys, and its own roof, `hip`;
its box is 3.6 m deeper at the front), `villa` (a modern mansion, the same either side of its middle: glass from floor to
ceiling on every side under a flat roof 2.2 m out past its walls; every floor 1.8 m out past them — a terrace all round each
storey over the ground one, railed with glass, a way out onto it from the landing, and with `"sliding"` a pane of each bay; a
podium round the ground storey, steps down from it before the door, two leaves in the middle; inside, a mansion's hall and
rooms — give it 26 m of front or more and two storeys; its box is 4.4 m wider and deeper than its ground storey), `cabin` (a log cabin: walls of logs in courses, a round log standing at each corner, a porch all along its front on log posts — under its roof swept out over it where it is of one storey under a ridge, else under a shelter of its own —, railed with logs but before its steps, a chimney of stone up one end wall and its base of that stone; no recess: its door is in the front wall under the porch — small and low it is at its best: 14–18 m of front, one storey, `gable` or `steep`; its box is 3.3 m deeper at the front and a chimney wider at one end), `cantilever` (the storeys over the
ground one larger than it: on past the end of it away from its stair — a fifth to a third of its width, 3.6–6 m at a game's
scale —, their end all glass, over a terrace the house's floor goes on as, a way out onto it from the ground storey; a third
storey as the second, or back at the ground one's end over a terrace of its own — give it two storeys or three: of one it is a
plain box; its box is as much wider at one end), `plates` (a layered house: each storey a box of its own between slabs that
stand out a metre past it and a flat roof 1.6 m, shifted against the one under it — on past the far end and back from the front
over a terrace, then back from the far end and out over the front, or the other way round first —, glass from floor to ceiling
before and at its far end, and the wall its stair stands beside gone on as a blade in its second wall material: 0.45 m thick,
outside the wall, from a quarter of the house's depth behind its front to before all that stands out there, a metre up past the
roof — give it two storeys or three, three at its best, and `flat`: of one storey it has no blade; at a game's scale its box
is up to 7.5 m wider and 6.2 m deeper than its ground storey), `terrace` (a roof-terrace house: the top storey a pavilion in the corner its stair stands
in — a third to a half of the width of the one under it, back from its front; at a game's scale 11 × 12.5 m at the least —, the
roof under it a terrace round two sides of it railed with glass, a way out onto it, its own flat roof 1.2 m out over it; of three
storeys the one between as the ground one, or back from its far end over a terrace too — give it two storeys or three, 20 m of
front or more, and `flat`), `ell` (an L-shaped house: an arm of glass standing out of the front at its far end, flush with the
house's side, nearly half the front wide and 3.6 m out at a game's scale, in its second wall material — as high as the house
under its flat roof gone on over it and over the porch, its glass one pane from its floor to that roof, the ground storey open to
it and the storeys over it looking into it across a rail: a hall two storeys high; or, one `variant` in three of a house of two
storeys or three, a storey lower, its roof a terrace railed with glass with a way out onto it —; the door by the corner the two
make, in a porch under a balcony, no recess — give it two storeys and `flat`; its box is 3.6 m deeper at the front and a metre
more all round), `platform` (a platform house: every floor 2.4 m out past its walls — a podium round the ground storey, steps
down from its edge before the door, and a terrace railed with glass all round each storey over it, a way out onto each —, and
the top storey a pavilion in the corner its stair stands in, the floor it stands on far wider than it, its own roof 1.2 m out —
give it two storeys or three and `flat`; its box is 4.8 m wider and deeper than its ground storey), `arm` (an L wing: an arm with
rooms of its own — a volume against the front at its far end, flush with the house's side, two fifths of the front wide (6.5–10 m
at a game's scale) and 6 m out, its walls and windows its storeys' (the side flush with the house's end blank), two storeys high
at the most, the house's flat roof gone on over it where it is as high —; on each of its storeys a room, with `"rooms"` a room of
the house's own — a dining room, a study or a lounge, furnished as the rest with `"furnished"` —, come into from the room behind
it: open to it from floor to ceiling where that is one walked through, by a doorway from a bedroom, a study or a kitchen; behind
the arm the house's wall keeps high windows, the light the rooms behind it borrow; the door in its recess in the front the arm
leaves — give it 18 m of front or more, two storeys and `flat`: under 14.1 m at a game's scale it has no arm; its box is 6 m deeper
at the front) or `zed` (a Z-shaped house: two such arms at opposite ends — one at the front by the stair's end, two storeys at
the most, and one at the back at the far end, a storey high, the lowest of its volumes: a dining room off the kitchen; none where
a bathroom lies behind it — give it 18 m of front or more, two storeys or three and `flat`; its box is 6 m deeper at the front
and at the back); `floors` 1–3; `roof` `flat`, `mono` (one pitch rising to the front),
`gable`, `butterfly`, `steep` (two steep pitches from a ridge along its width, as high as three fifths of its walls, 31° to 50°,
the storey under it open up to them — the chalet's own; on any other style, a barn's roof) or `hip` (four pitches up from the
eaves to a ridge along the longer side, on a flat slab that is the top storey's ceiling: the house under it as under a flat roof); `glazing` 0–1 (0.5 the style's own); `variant` 0–9999, which of its style's houses it is — where its door
and stair are, which storeys stand back, which bays are glazed: one number, one house, the same for everyone. A `look` dresses it
from the bank, six to each style and a seventh to the cabin, the chalet and the lodge — box: `white`, `stucco`, `concrete`, `grey`, `charcoal`, `ochre`; wood: `cedar`, `dark`, `oak`,
`boards`, `charred`, `solar`; glass: `concrete`, `travertine`, `walnut`, `white`, `steel`, `board`; stack: `cedar`, `concrete`,
`stone`, `charcoal`, `ochre`, `boards`; chalet: `white`, `blue`, `timber`, `alpine`, `stone`, `ochre`, `snowy` (its roof under snow); lodge: `walnut`,
`charred`, `white`, `cedar`, `stone`, `boards`, `snowy` (its roof under snow: a mountain lodge); barn: `black`, `white`, `brick`, `cedar`, `concrete`, `boards`; manor: `stone`, `white`, `brick`, `ochre`,
`grey`, `slate`; villa: `travertine`, `concrete`, `white`, `cedar`, `black`, `marble`; cabin: `logs`, `beams`, `dark`, `pine`, `brown`, `weathered`, `fieldstone` (its walls of stone, its timber dark, its roof of sheet metal);
cantilever: `white`, `cedar`, `concrete`, `stone`, `black`, `walnut`; plates: `walnut`, `white`, `cedar`, `charcoal`, `board`,
`travertine`; terrace: `white`, `travertine`, `concrete`, `ochre`, `stone`, `charcoal`; ell: `white`, `concrete`, `brick`,
`charcoal`, `stone`, `cedar`; platform: `travertine`, `white`, `concrete`, `cedar`, `black`, `ochre`; arm: `white`, `brick`, `stone`,
`grey`, `charcoal`, `ochre`; zed: `concrete`, `white`, `cedar`, `travertine`, `black`, `board` (a chalet's and a lodge's second wall
material is its bay's, an L-shaped house's its arm's, a barn's its wing's, a manor's, a villa's, a cantilever's, a roof-terrace
house's, a platform house's, an L wing's and a Z-shaped house's their upper storeys' — their arms' as their storeys' —, a
cabin's its stone — its base and its chimney —, a layered house's its blade's, its trim its slabs' edges and its last the undersides of its slabs) —, six materials at
the most. **Houses side by side read as one unless they differ**: give
neighbours different looks, different `variant`s and the roofs that suit their style (box: `flat`, `mono`; wood: `mono`, `gable`,
`butterfly`; glass: `flat`, `butterfly`, `mono`; stack: `flat`; chalet and lodge: `steep`; barn: `steep`, `gable`; manor: `hip`; villa: `flat`; cabin: `gable`, `steep`; cantilever: `flat`, `mono`; plates, terrace, ell, platform, arm and zed: `flat`), as the editor's tool throws them at each house. Stand it on the ground: its floor a hand over
the highest ground under its rectangle, `plinth` how far its base goes down under its floor (past the lowest ground under it, 3 m
at most — over 2 m the check says the ground falls too far) and `stoop` how far the ground before its door lies under its floor
(steps go down to it, 1.5 m at most); a `barn` besides `drive`, how far the ground before its garage lies under its floor (its
ramp goes down to it, six times as long; 1.5 m at most) — the ground read under its wing and its terrace too. Its front door is larger than any door inside: `"entrance"` `"single"`, one leaf (1.8 m wide and 3 m high at a game's scale,
1.1 × 2.3 m at a person's — doors inside are 1.4 × 2.7 m and 0.9 × 2.1 m); `"double"`, two leaves that meet in one doorway, nothing
between them (2.8 m at a game's scale, 2 m at a person's: two doors of the `door` kind with `"jambs": "hinge"`, each with only the
jamb it hangs on — a double door anywhere is made so); or **`"suited"`, by the house's size — two leaves where its front is 22 m
or more, one under that: what a house built now is given**. `"lighting"`:
`"storey"` (one linear light on each storey's ceiling) or `"room"` (two) — each storey a zone with a switch of its own, by the
front door and by the stair, that a click turns on and off and that lights the storey by itself while someone is in it: six
lights at the most, off while nobody is in, so a street of them stays within a place's lights. `"lift": "platform"`, with two or
three storeys: a shaft of glass in the corner by the stair, a platform a click sends to its next stop and a button on each storey
that calls it, a display over it of the storey the platform is at and the way it goes, the storey's number (0 the ground's) over that — 2.1 m across, for four avatars, at a game's scale (1.3 m at a person's). `"sliding"`: `"doors"` — the door onto each terrace two panes of glass in a doorway of 2 m, one sliding over the
other as someone comes or on a click, and one pane of each bay glazed from floor to ceiling that has floor outside it (the ground
storey's, a terrace's) sliding on a click: ways out to a garden or a terrace — or `"all"`, a pane of every window of two panes or
more besides; eight sliding panes a house at the most (a barn's garage door one of the eight), each a thing that moves in the build's budget (what moves is what is
used: `"doors"` for a street, `"all"` for the one house that is the subject). `"forms": "varied"` lets its `variant` shape it
more — by a chance each, as its style allows: a band of its front and one side in its second wall material (box), a canopy with
a fin over its door (at a person's scale: a game's recess is its shelter), a carport beside it, a balcony before an upper storey, a pergola over a terrace, a chimney — so that houses
of one style and size differ in outline; its box grows with them (a carport is 3.4 m beside it), so lay it out by
`KINDS.house.footprint`, not by its `width`. `"rooms"` divides its storeys: `"rooms"` — on the ground storey a toilet off the
foot of the stair, the kitchen and the dining room along the back and the living room open (a study where it is wide); above, a
bathroom and a closet by the landing (a second bathroom with three bedrooms or more), a passage and bedrooms across the front, a
lounge where they leave room; in a house of one storey the bedrooms and their bathrooms in a row across the back, each with its
door on the living room, the kitchen at the row's end — with their doorways open, or `"doors"`, a door besides in each
bathroom's, bedroom's, closet's and study's doorway (eight at the most, bathrooms first, each a thing that moves: `"rooms"` for a
street). At a game's scale a passage is 3 m wide, a doorway 1.4 m, a bedroom 5 to 8 m across and 4.5 to 7 m deep, a bathroom
3.2 m; rooms take what they need and no more, what is left being open floor (a lounge, a wider passage, the living room).
`"bedrooms"` says how many each storey of bedrooms has, 1 to 4: a storey over the ground one is not cut narrower than they need,
and one too narrow has fewer (at a game's scale two want 11 m of width, three 16 m, four 21 m; in a house of one storey, where
the bathrooms stand in the row, two want 14 m, three 19.5 m, four 28 m); left out or 0, as many as its width suits. (At a
person's scale a hall besides, inside behind the front door; a game's has its entrance outside.) The
importer adds its doors — the `door` kind in each doorway, with the `door` behaviour, each opening into the house; inside, a frame round every doorway left without a door, its frames and its doors' white or black, one or the other a house by its `variant`, and across a mansion's passage two leaves wide that has no door two leaves parked open either side of it, each sliding across its half on a click (E) —, its lights and switches (the `switch` behaviour reaches the
lights of its own object), its lift's platform and buttons, its sliding panes (the `window` kind with the `slide` behaviour), so give
each house an object of its own. **Place that object at the house's site — the middle of its ground storey, on its floor — and the
house within it at its box's middle**: a build imported again is updated where it stands, every object left where it is, so a
house whose object was placed by its box's middle sinks into the ground when it is made again taller, and one placed by its floor
stands on it whatever it becomes:

```json
{ "name": "number 4", "at": [16, -15.3, 0.1], "turn": [0, 0, 0],
  "prims": [{ "name": "house", "kind": "house", "style": "stack", "look": "cedar", "at": [-2.4, 0.915, 6.495],
              "width": 22, "depth": 17, "floors": 3, "roof": "flat", "variant": 5, "plinth": 0.46, "stoop": 0.15,
              "lighting": "storey", "lift": "platform", "sliding": "doors", "forms": "varied", "rooms": "rooms",
              "scale": "game", "entrance": "suited", "bedrooms": 3 }] }
```

**A house that comes furnished**: `"furnished"`, with its storeys divided (`"rooms"`: a house of open storeys has no rooms to
furnish) — `"oak"` (oak and linen), `"walnut"` (walnut and bouclé) or `"white"` (white and charcoal). Each of its rooms is then a
part of the `room` kind (*A furnished room*, below) laid out by what it is from the house's own plan — its walls, its windows and
their sills, its doorways, its stair and its lift are read by the house: write none of it —, and what is sat on in it parts of
their own of the `furniture` kind, each a seat; which pieces stand where follows the house's `variant` — and so do its wood's
tone, its furniture's proportions and each room's cloth colour (*A piece of furniture*, its variety): houses alike but for their
`variant` are each furnished their own way, the same models and not a material more. Its floors out of doors too — what a
storey's floor leaves where the one over it stands back, a lower bay's roof walked onto, its verandas, its porch —, each a `room`
of `type` `terrace`: sun loungers, a table and its chairs (under its parasol where it is open to the sky), a hot tub where it is
large, planters. The importer stands them
with its doors, in the house's object: write only the house. Furnish at a game's scale. A house of 22 × 16 m on two storeys
brings some 50 to 100 parts and 9,000 to 16,500 triangles from near, nothing from far; three storeys of 40 × 30 m up to some 185
parts and 33,000 triangles, the most a house brings. A palette is some fifteen materials, the three of them 28 — a street in all three has them in
its 40 —; neighbours in different palettes are different homes. (At a person's scale a few rooms stay without what they
are for: a glass house's, a manor's or a villa's dining room, a villa's kitchen.)

```json
{ "name": "furnished house", "at": [52, -6, 0.446],
  "prims": [{ "name": "house", "kind": "house", "style": "box", "look": "white", "at": [0, 1.12, 3.74],
              "width": 22, "depth": 16, "floors": 2, "roof": "flat", "variant": 3, "plinth": 0.97, "stoop": 0.44,
              "lighting": "storey", "forms": "plain", "rooms": "doors", "scale": "game", "entrance": "suited", "bedrooms": 3,
              "furnished": "oak" }] }
```

Here the object stands 0.1 m over the ground (its floor), and the house's box — 26.8 × 18.8 × 13.9 m, with its carport on one side,
the storey out over its front and its base 0.46 m under its floor — has its middle 2.4 m to one side of the ground storey's, 0.9 m
before it and 6.5 m over the floor.

**A neighbourhood**: houses side by side along a street are a neighbourhood when each stands on its own lot facing the street —
its steps' foot some 7.5 m from the street's edge, 6 m or more between neighbours, a path (a `road` 1.6 m wide, two `[x, y]`
points, lying on the ground) from its door to the street —, each on its own ground (its `plinth` and `stoop`), with few looks
among them (two to a style) and trees in the gardens. In the editor the Neighbourhood tool lays one where it is clicked: a
street that closes round, twelve lots at its defaults, a mansion with a pool behind it. **Every lot is a walled square**: a
level platform of lawn (a `cube`, grass on its top face, its wall's material on its sides) from the land up to the pavement's
height — or a hand over the highest land under it where that is higher —, a low wall all round its edge (0.6 m; a metre where
the land outside falls away), a gateway in its front wall before the house's door with a path to it, a letterbox by it, and
the house standing on the lawn as a part of the same object (its `plinth` and `stoop` the kind's own: the lawn is level).
Where a lot stands over its pavement its steps are built against its wall — three straight up to the gateway, more along the
wall to a landing before it —, never a stair loose on the grass; a lot whose wall would stand over 5 m is not laid. Along the
street a pavement either side, a kerb (0.15 m) over it, with lamps, a bench and a bin a side (the `street` kind). **On land
that falls** (8 in 100 and more) the same neighbourhood is laid along the land's contours instead: level streets one below
the other — from its `edition` 13 each keeps one height whatever the land does under it: a hollow up to 2 m deep covered on
its walls, a deeper one crossed on a deck on columns, and one ramp down (12.5 in 100 at its steepest) only where the land
goes down for good —, a bend from
each to the next, and its lots below each street against its edge, level with it — one walks in from
the pavement, and the lot's wall is the retaining wall that holds it over the fall, 7 m at the most; shallow houses (8 to
6 m deep). So to about 30 in 100, wherever the land holds half the lots along its streets. **Where it holds fewer** —
steeper, or rough at a house's scale — it is laid as a hillside village too, and whichever of the two stands more houses is
kept (on gentler land, a street round that stands fewer than half its houses gives way to whichever of the three stands
most). A hillside village is as those of the Greek islands: no street for a car; rows of small walled terraces down the
fall (10.5 × 12.5 m — its lane, a patio of 1.5 m, its house's box 7.8 m deep and a metre behind it; 11.2 m deep, its house
6 m deep, where the land holds no deeper —, each a hand over its own land, its wall 7 m at the most), a
whitewashed house of 8 × 6.5 m under a flat roof on each, a lane 2.2 m wide along the upper edge of each row, a
few steps where two lanes stand apart, and stair streets between every three lots — a landing in each lane, a flight of
`stairs` down to the next (a step 0.19 m at the most, its tread 0.26 to 1.2 m as the fall asks); in its middle a square of
three lots with its church (a nave, a `hemiSphere` dome on a `cylinder` drum, a bell tower), its hall, a fountain and
benches; a viewpoint at the end of its highest lane; a car park at its foot, where its road arrives. So to about 60 in 100;
past it nothing is laid, and it is said. Build on a slope by hand the same way: each house on a level walled lot, never on
a stair down the grass.

**A block of flats in one part** (`building`): when a street, a square or a city needs buildings, do not build each from walls
and solids — one part is a whole block of two to thirty-two storeys (past what one part holds, its recipe stands it in sections). Its front is its **+y**; `width` (14–40 m) and `depth` (12–24 m)
are the rectangle it stands on, its `at` the middle of its box — which is not the middle of that rectangle: its box has its
balconies, its eaves and its steps. It is sized as a house at a game's scale, for an avatar and the camera behind it: storeys of
4 m (`storey`, 3.6–4.8 m), doors 1.4 m wide and 2.7 m high, the street's door two leaves of 1.4 × 3 m set back 3 m in a recess
under the storey over it, a stair 2 m wide on risers of 0.19 m, a lift for a dozen (its car 2.8 m square, its doorway 1.8 m), flats
6 m across at the least. `style`: `block` (rendered walls,
punched windows, balconies between screens of timber, a roof of sheet out past its walls), `brick` (brick walls, tall windows
close together, a parapet or four pitches), `concrete` (board-marked concrete, slits of glass in pairs, panels of dark metal, a
pavilion on its roof), `glass` (glass from floor to ceiling between slim piers, a band at each floor's edge), `hipped` (stucco
walls, wide windows, four pitches of tiles over eaves). `floors` 2–32 — a tower —: one part holds what a part's 64 m hold with its
base and its roof, fifteen of 4 m, sixteen of 3.6 m, and a taller one stands in sections (below). `core`: where its door, hall, stair and lift stand — `centre`, flats either
side of it, or `left` / `right`, at one end, its lift in the corner (always at an end under 20.4 m wide). `flats`: `through`, one from front
to back each side of the core, or `double`, one at the front and one at the back (four a landing with the core in the middle).
`balconies`: `none`, `front` or `both` — one to each flat on the storeys over the ground one, 5 × 2 m between two screens that
run up the building, an open way out onto it. `ground`: `flats`; `open` — the building on columns, its core alone walled —; `hotel` — its ground storey one hall round its
core, the core's walls open onto it, its windows' columns glass from the floor to the ceiling on the street: a hotel's lobby, come
into by the building's own door —; or `shops` — a shop either side of the core, each a room from the front to the back, glazed
like a hotel's and the column nearest its middle left open as its way in from the street, steps down to the street all along its
front.
`roof`: `flat` (a parapet), `eaves` (a slab out past its walls) or `hip`; a style's own are the first of the catalog's `roofs`.
`glazing` 0–1 (0.5 its style's own), `variant` 0–9999 (which end of each flat its balcony stands at, whether the wall between
its windows is dressed apart, a pavilion on its roof, which side of the street's door its lift stands at). `doors`: `open`, doorways from the hall into each flat, or `doors`, a door
in each — a part each that moves, which costs the page every frame it is in sight (twenty of them, half a millisecond): leave
them out but in the one building a visitor is led into. `lighting`: `none`, or `halls` — a light and a
presence switch a storey: light the one or two a visitor walks into, not a whole street (a build's fair share is 12 lights).
`reception`: `none`, or `lobby` — its ground hall furnished as a reception by what the hall is. A block's: a concierge's desk
facing the street's door (in the hall's wing beside the stair, where it has room), mailboxes by the door, a bench or a pair of
armchairs, a runner, pictures and plants by its size, every way through it — to the lift, the stair, each flat's door — kept
clear. With `ground` `hotel`, a hotel's, in all its ground storey: a long counter with its keys behind it, groups of seats on rugs,
a luggage trolley, leaflets. `lounge`: that, and in a hotel's hall a streaming lounge at its end away from its core — a third
of the hall, 6–9 m, open onto the reception across its depth: a big screen whoever stands before it shares to the room, a voice
zone of its own, rows of armchairs — where the hall is wide enough to keep its reception. For the buildings a visitor walks into. `civic`: left out (a hotel's
hall), or what the hall of a ground storey that is a hotel's is for — `hospital`, `school`, `library`, `police`, `bank`, `cinema`
—: it keeps that one's opening hours, its hall dark and its sign off while it is shut, and where it shuts at all (neither a hospital
nor the police) its glass on the street behind roller shutters. A city says it of its public building. `premises`: `empty`, or `furnished` — with `ground` `shops`,
each shop furnished by what it is, the word over its way in: by its `variant` a `cafe`, a `bakery`, `books`, a `pharmacy`, a `bar`
or a `market`, or what `"shop"` (its left one, or its only one) and `"shop2"` (its right) name — those, a `restaurant`, `fashion`
(a clothes shop: over its rails, boards of the wardrobe's items — one put on with a click or E, kept as one's look, taken off with
another), `news`, an `office`, a `club` (a dance floor of lit tiles, a DJ's booth facing it, two lasers sweeping it, a mirror
ball, a bar, sofas — its walls, floor and ceiling washed in colour on the beat, the shop beside it as it is), `post` (a post office,
furnished as an office), an `arcade` (a hall of arcade cabinets — three games of our own, played with E, free, a match paying XP and a few coins —, open from eleven
till one, till three on Friday and Saturday nights). Every shop keeps its use's opening hours and its week (a café, a bar, a restaurant and an arcade open on Sundays, a bakery and a newsagent's their mornings, the rest shut; a bookshop, a grocer's and a post office a half day on Saturdays…): a roller shutter outside each of its glass from its
floor to its ceiling — the kind `shutter`, stood by the building's recipe — rolls up as it opens and down as it shuts, and shut it is
dark inside, its sign off, and nobody walks in from the street. One part a shop and one to each row of seats, each board and each picture on its walls (works of
the bank by what the shop is, below): furnish the shops of a street a visitor walks
along, not every block of a city by hand (a city does it itself, its `life` `open`). `inside`: left out, or `near` — its flats
furnished (a `flat` to each, below: partitions, rooms, what is sat on, a door on the hall) and every storey's inside — its flats',
its lobby (`reception`), its shops' (`premises`) — no part of the build: laid for whoever is at that storey's level within twenty
metres of the building, from outside or from inside, and taken away past twenty-eight. From farther the building is its shell,
whatever it holds: the way to furnish every building of a street. `stage`: `finished`, or `frame` — a building in construction: its columns, floors, core and stair
alone, its lift's shaft empty, no reception.
`floors` up to 32: past what one part holds (64 m — fifteen storeys of 4 m) it stands as a tower in sections, parts of the
kind its recipe stands on one another (`section` `middle`, `top`: never write those by hand), one lift through all of them.
`wings`: `none` — a bar —, `left` or `right` — an L: a wing behind that end of the bar (seen from the street), in line with it —,
or `both` — a U round a court. A wing goes `reach` m back (6–30) and is `wide` m wide (6–24; as wide as the flat it goes on
from at the most, and no wider than the bar is deep): a room more of that flat on every storey, come into through the bar's
back wall; never behind the core (one asked there stands behind the other end). Under four pitches its roof and the bar's meet
in valleys. `corner`: `none`, `left` or `right` — that end stands on a second street: with `ground` `shops` or `hotel` its wall,
and its wing's along that street, are glazed from the floor as the front is. For the corners of a city's blocks: an L with
`corner` on its wing's side. A wing costs 200 triangles and 700 more a storey from near, 60 and 135 from a street away.

Every building has its **lift**: a shaft beside the street's door, glass to the street from the ground to the top storey's
ceiling — and to the side too where the core stands at an end —, a car for a dozen kept on the ground storey, and on the hall of
every storey a double door whose two leaves slide into the wall while the car stands there, shut while it does not. A click on a
landing's door calls the car to it; in the car, its buttons — one panel beside its way in, a plate a storey from the ground up, its
number on it (the ground storey's green), the one the car goes to lit — send it to the storey of the one clicked; its doors shut before it sets off and open once it is there. Nothing of it runs
while it stands: its parts move only on a ride. Its floors are numbered from the ground storey's 0: over each landing's doorway a
display of the storey its car is at and the way it goes — another over its way in, inside it —, the one place a landing shows its
floor; each flat's number over its door (its storey and a letter: 3B).

```json
{ "name": "block", "at": [0, 0, 0.2], "prims": [
  { "name": "building", "kind": "building", "style": "block", "look": "white", "width": 30, "depth": 16, "floors": 5,
    "roof": "eaves", "flats": "double", "balconies": "front", "variant": 3, "plinth": 0.6, "stoop": 0.4, "at": [0, 0.3, 10.2] } ] }
```

- **Its cost**: from near — inside it, or within a street's width — at most 1,000 triangles and 1,300 more a storey (five storeys
  of 30 × 16 m: 4,100; a tower of glass of sixteen: 11,800); from a street away 370 and 190 more a storey (that block: 580, a
  sixth of a house; the tower: 1,600): a street of twenty seen from its end is some 13,000 triangles. In construction a third of
  that. Sixty pieces to collide as and 21 more a storey. Its lift is three parts and four more a storey — its car a hundred triangles, a leaf or a call
  button twelve, a display 44 and its panel of buttons 800 at the most —, and counts as one thing moving: nothing of it runs while it stands.
- **Laid on the ground** as a house: give it the `plinth` (how far its base goes down under its floor, past the lowest ground
  under it; 3 m at the most) and the `stoop` (how far the ground before its door lies under its floor: its steps go down to it)
  that the ground asks — the ground may fall 2.5 m under it at the most. Place its object at its site — the middle of its
  rectangle, on its floor — and the building within it at its box's middle, as a house in a build.
- **Its looks**: six to a style, each the bank's materials for the seven faces; `look` in a build file names one, the first its
  own. Its glass is lit from inside by night as a house's.
- **What its recipe stands** (never write them yourself): its lift — the car, a display over its way in and its panel of buttons, two leaves to each
  landing's door, a call button at each landing beside its doorway («Call the lift», E or a click) and a display over that
  doorway, parts of the `lift` kind: three and four more a storey —; the two leaves of its street door; with `doors`, a door to each flat; with `lighting`, a
  light and a switch a storey; with `reception`, its lobby — one part of the `room` kind, which itself stands what is sat on in
  it (one to five seats).

**A hall in one part** (`hall`): a supermarket, a museum, a shopping centre, a market or a filling station is one part; do not
build it from walls. `type`: `supermarket` — a front of glass in bays under a band and a canopy, a strip of windows under its
ceiling along its sides —; `museum` — walls of stone, tall slits of glass, a portico of piers up its steps, a lantern on its roof
—; `mall` — two storeys of shops either side of a concourse open to a roof of glass, galleries along it, a way in at each end
—; `market` — a roof of two pitches on columns, open all round —; `station` — a canopy on columns over its pumps' islands, a
kiosk behind. `width` × `depth` (16–60 × 12–48 m; 36 × 28 where left out; a shopping centre 28 × 24 at the least) the rectangle
it stands on, its front its +y; `height` a storey's, floor to ceiling (4–10 m: 6 a supermarket's, 8 a museum's, 5 a shopping
centre's); `floors` 1 or 2 — a supermarket's upper floor up a pair of moving ramps, a museum's gallery round its hall up a stair
(a shopping centre has two, a market and a station one); `variant` which of its type's it is; `plinth` and `stoop` as a
building's. `fit`: `fitted` (as left out) or `bare`; `lighting`: `night` (as left out) or `none`. A shopping centre's `inside`:
left out, its shops as fitted (shelving and a table of goods); `near`, each furnished as a premise by what it is — a clothes
shop and its boards, a bookshop, a café, a pharmacy, a bakery, a newsagent's, a restaurant, a grocer's, one clothes shop a
storey at the most, dealt by its `variant` —, laid for whoever is within twenty metres of it, both storeys at once, and taken
away past twenty-eight: write `near` for one a visitor walks into.

```json
{ "name": "supermarket", "at": [0, 0, 0.2], "prims": [
  { "name": "hall", "kind": "hall", "type": "supermarket", "look": "red", "width": 36, "depth": 28, "height": 6, "floors": 2,
    "variant": 2, "plinth": 0.6, "stoop": 0.3, "at": [0, 1.5, 6.9], "light": { "on": true, "range": 0 } } ] }
```

- **What its recipe stands** (never write them yourself): with `fit` its fixtures (kind `fixture`) — a supermarket's rows of
  shelving on its columns' lines and between them, its chillers along its back, its checkouts beside its way in; a museum's
  plinths down its hall and a picture a pier (kind `furniture`, eight of the bank's paintings at the most); a shop's shelving
  and a table of goods; a market's stalls back to back; a station's pumps at each island's ends and its kiosk's counter —,
  sixty-four parts at the most, farther apart in a hall too large for them; its moving ramps (a `fixture` of type
  `travelator` laid along its slope, with the `belt` behaviour: they carry whoever stands on them, up or down) and a museum's
  stair; four lights at the most, on by night.
- **Its cost**: a supermarket 2,300 triangles from near at the most and 500 from a street away, a museum 1,800 and 460, a
  shopping centre 4,800 and 600, a market or a station 500 and 380; a fixture 340 from beside it, a third from a few metres
  off, nothing from far. Give the hall itself `"light": { "on": true, "range": 0 }`: its ceilings' panels glow of themselves.
- **Its looks**: four to a type (`red`, `blue`, `green`, `ochre` a supermarket's and a station's; `stone`, `concrete`, `white`,
  `brick` a museum's; `steel`, `white`, `travertine`, `brick` a shopping centre's; `timber`, `steel`, `red`, `white` a market's).
- **A fixture by hand** (`fixture`): `type` `gondola` (aisle shelving, goods on both sides), `shelving` (against a wall),
  `chiller`, `checkout`, `table`, `stall`, `plinth` (a sculpture on it, one in three in a case of glass), `pump` or
  `travelator` (a moving ramp: its `depth` its length, 3–24 m, along its own y — turn it about x by its slope's angle and give
  it `"behaviour": { "type": "belt", "speed": 0.6 }`; a flight of the stairs kind given it carries too, a step at a time); `width`
  its length along its front and `depth`, each within its type's range (shelving and chillers 1.2–12 m); `goods` what it
  sells — `mixed`, `produce`, `dairy`, `bottles`, `bakery`, `clothes`, `toys`, `books` —: three colours of one material, tints
  that shape nothing. Its front is its +y.

**A fair** (`ride`): one part a piece. Whole parks are a seed's (`"generator": "park"`, under *Seeds*): write pieces by hand
only for a ride of your own, and make it move with the behaviours there are. A carousel's object `spin`s (about 24 °/s), its
horses parts of it on its deck (0.55 m over its foot), each a `bounce` of 0.2–0.4 m — give them different heights and they
hop out of step. A wheel's object stands at its stand's hub (`radius` + 3.25 m over its foot), turned `[90, 0, 90]` so that its
axle lies along the stand's x, with a `spin` (about 5 °/s); its gondolas are parts at its ties (`radius` out, every 360/`count`
degrees in its own x–y), turned `[0, 0, 90]`, each with a `spin` as fast the other way: they hang level; four `lights` parts
(`variant` 0–3) with a light's `cycle` each chase round its rims by night. A drop ring's object stands on its tower's
floor (0.3 m) with a `move` up its z to 4.5 m under its `height`, `ease` 1 — and, to be ridden as a drop tower is, a slow
`speed` (3.5 m/s), a `fall` of 9.81 and a `caught` of 20 (hauled up, held `wait` s at its top, dropped as a stone falls and
caught at two g), its `every` a whole number of seconds that leaves time at its foot to get on. What turns or rises collides as nothing: make it
`phantom` — but a carousel's or a roundabout's part, whose deck is a floor one stands on and is carried round by. A horse, a gondola and a drop ring are sat on — give them their `seat` (a gondola's back bench, two places; the ring's eight, each place `[x, y, z, turn]` turned to face out) —; whoever sits on a ring that falls is kept under its bar till it is down again, and X sees from their own head. A booth's counter is its −y; a target given a
`treasure` is a prize found with E. Someone standing — a stall's vendor —: an object with `"figure": { "dialogue": "park-food" }` (or `park-game`, `park-gallery`,
`guide`) stands a figure where its frame is, facing its +y, idling and turning to whoever comes near, talked to with E; give
the object a part (a stool behind them). Its look is dealt by its id; to choose it, name a wearable of the avatar library as its `look` —
`"figure": { "dialogue": "elevator-porter", "look": "robots/titan_arctic" }` —, worn over the look it is dealt: a skin covers all of it,
so a robot (`robots/scout_lime`, `scout_rust`, `scout_snow`, `scout_violet`, `sentinel_gold`, `sentinel_ivory`, `sentinel_jade`,
`sentinel_navy`, `titan_arctic`, `titan_copper`, `titan_crimson`, `titan_olive`) stands whole. One that walks goes round a `walk` of
its own on the world's clock, every peer seeing it in the same place with nothing sent — `"figure": { "dialogue": "guide", "walk":
{ "legs": [[0, 0, 0, 8, 0], [12, 0, 0, 5, 0, 90]], "shift": 0 } }`: each leg `[x, y, z, wait, belt, face]`, where it goes in its
object's frame, how long it waits there (s), how fast what it walks on from there carries it (m/s: a walkway's speed, 0 on a floor)
and, waiting, which way it faces (degrees anticlockwise from +y); 2–24 legs within 120 m of its object, walked at 1.35 m/s straight
from one to the next, `shift` s into its round. Nothing stops it: lay its way on floors, clear of what stands, as you would a path.
A lift's car may carry a crew: on the object that is the car (its `behaviour` a `lift`), `"figure": { "dialogue": "guide", "crew":
{ "path": [[0, -0.5], [0, -2.5]] } }`, its way out from where it stands aboard through its doorway (a car of the `lift` kind,
unturned at its object's middle, opens at its −y) onto its landing (2–6 points `[x, y]` within 16 m, at its object's z 0: set the car's object on its floor's top):
while its car stands at a stop with its doors open it steps out now and then and comes back, aboard while they are shut, carried
with it; called while it is out, it jogs back at 4.5 m/s as its doors shut over a second: keep its way past its doorway within some 3 m. A ride that pays: give its object a hand-sized phantom part with `"behaviour": { "type": "game", "game": "ride", "role": "start", "set": "wheel", "par": 60 }` —
seated on any part of that object for `par` s, a ride, refereed by whoever owns the build (the title «Thrill seeker» opens once
each of the sets `wheel`, `carousel`, `coaster`, `ghost` and `coaster-big` has been ridden: an amusement park's wheel,
carousel and family coaster, its ghost train and — on a park of 215 × 195 m or more — its big coaster). A roller coaster: lay its line's stretches of `rail` (`length` up to 8 m, turned along it — pitch about x, then heading) on posts, and
its `car`s each an object at the line's frame with a `track` behaviour (its `points` the line, closed, its station first; `lift`,
`brake`, `stop`; `behind` 0 for the first car, then its gap more each): they run by their height. A `roundabout` is a playground's (2.8 m across; `variant` 0 rails, 1 a canopy, 2 a
bowl; looks `playground`, `meadow`, `cups`): give its object a slow `spin` and its part its `seat`, and leave it solid — its
deck is a floor one stands on and is carried round by, as a carousel's (a park made its own `phantom` before its `5`). Light a ride's bulbs with a light of range 0 by night (`"light": { "on": "night",
"range": 0 }` and face 3 emissive); a real light, few — one under a canopy, one over a counter.

**A big coaster** (`coaster`): its second edition is composed from a seed by its generator, a different one for every seed — a
lift of 30–44 m by its seed, lower where its plot leaves it no room (27–44 m, measured over seeds 1–200 on a plot of
68 × 214 m), a first drop, and then
elements one after another as its seed chooses and its plot has room: airtime hills, bunny
hops, vertical loops, zero-g rolls, corkscrews, a cobra roll, helices, banked turns climbed to and dived from, tunnels over its
valleys. Each layout is run as its train will run it before it is kept: its riders pressed at most 4.7 g into their seats, never
slower than 4 m/s off its chain, no stretch within a car's reach of another, all of it in its plot and over the ground. An
amusement park's own (on a park of 215 × 195 m or more) is of its first edition: one layout for every seed — a lift of 32–44 m
at 40°, a drop of 60° to the ground, a banked half turn, a vertical loop, airtime hills and a helix —, a train of four. By hand:
its cars each an object with a `track` behaviour whose `every` is a whole number of seconds; `points` up to 256, nearer one
another where it bends. How its cars lean is one of two: `bank` `true` (they lean into turns by themselves as their speed asks),
or its points' own rolls — a point may be `[x, y, z, roll]`, degrees its car is rolled to its right there (90 on its side, 180
upside down) —, its cars' up carried from each such point to the next: a loop, a corkscrew, a roll in line. `home` (m) and `crawl`
(m/s, 3 unless said): over its last metres into its station it goes at a crawl, its brakes bringing it down to that before them
— a brake run, then a slow way round. Lay its stretches of `rail` along the line, 1.4–3 m long and shorter where it bends, each
turned onto the frame there — its way, its right, its up as its car leans —, and a `column` every 6 m or so where one stands over
none of its own track and clear of every car's way, its foot on the ground as it lies, its `height` up to under the spine (1 m
down the frame's up). Where none can — it hangs over its riders in a loop, or other track runs under it —, a portal every 8 m or
so: a `beam` through its spine (0.75 m down the frame's up), level and square to its way, on a `column` 2.4–4.8 m to either side
whose top is 0.18 m under the beam's line — or on one, where the other side has no room. No column or beam within a car's way:
2.6 m over its rails' line and 1.5 m to either side of it, in its frame wherever it passes. A `tunnel` stretch is a concrete shed over its rails, their line through it at its frame: lay them end to end
where its rails run within 3 m of the ground — the foot of a drop, a valley, a brake run. Its `car` has four places (`seat` with
three `places`). Riders are kept under its lap bar till it stands in its station, and are carried whole with their car — over a
loop's top, upside down; X sees from their own head. It is heard by itself as it goes — its chain, its wheels, its riders over
its first drop, its brakes — a banked or rolled track's first car (no sound to write).

**A ghost train** (`ghost`): the world's own, its second edition, is a haunted castle of four floors — a `keep`, the castle kind's towers and gatehouse, `coffin` cars, a floor that gives way, a room of mirrors, a storm on a light's cycle, a drop held by a track's `most` (trim brakes, m/s). Its first: a shut `house`,
rooms parted by walls with a tunnel through each, a slow track in at its west doorway and out of its east one. Its `car`s run a
`track` with `drive` (about 1.6 m/s) and `every`. What jumps out is a `monster` in its own object named `scare <n> · <what>`
(it is heard by that name as it jumps out), with a `move` out of its way and back whose `every` is the train's and whose `since`
is when the train's first car comes by (its wait at its station and its way there, less the move's own wait and way out): it jumps out as the first car passes,
every round, on the clock alone. Its `door`s lift the same way. Give glowing faces (face 6) emission and a tint and a light of
`range` 0; real lights of a neon's colour are few, and the other rooms' neon only glows — the house lights one room a side,
its middle one, lighting the rooms either side (three in all, its back room's with them: seven such lights cost 0.34 ms of GPU
a frame from its platform), the castle one room a floor, its floor's middle one. Zombies may walk its grounds: `animals` of
species `zombie` (1–6 a group; see *Animals*), each within its `territory` of its home (5 m, a pen, at the least) — out of
doors, where the sun and the moon light them (a build's lamps light no animal — in a room they light, one takes only the
room's soft fill, as its walls do — and a room's walls do not shade one from the sun or the moon), and clear of its line by
2 m past where they walk.

**A castle** (`castle`): one part a piece, sized for the avatar and the camera behind it. Whole castles are a seed's
(`"generator": "castle"`, under *Seeds*): write pieces by hand only for a wall or a tower of your own.

- **`piece` `wall`**: a stretch of curtain wall along its x, `length` 4–60 m, three metres thick, its outside its +y. Its
  wall walk is `height` (5–10 m) over its floor, 2.2 m wide between a parapet of merlons outside and a rail inside, open at
  both ends so that the walk goes on into what it meets. `gap` 1 opens 2.4 m of its inner rail at its middle: stand a
  flight of the `stairs` kind there, square to the wall, its top at the wall's inner face (1.5 m in from its middle line)
  and level with the walk. On a slope a wall and the towers it meets stand on floors of their own: `drop0` and `drop1`
  (0–12 m, left out for none) are how far its walk steps down at its −x end and at its +x, to a tower that stands lower —
  a flight of steps 0.19 m by 0.30 m, its parapet and its rail down with it, walked as a slope; the two together no more
  than its length leaves with 2 m of level walk between them (0.19 m for every 0.30 m of what is left), and its `gap` is
  then at the middle of that level walk. Give it the `plinth` its lowest ground asks: up to 24 m. `dressed` 1 gives it
  buttresses along its outside, one every 7.5 m at the most, and a course of trim under its parapet: it then stands 0.9 m
  out past its face (3.9 m deep, where plain it is 3.12).
- **`piece` `tower`**: `shape` `round` (twelve flat faces) or `square`, `girth` 8–14 m face to face, solid up to the wall
  walk, a chamber there level with it; `joins` says where the ways through that chamber are — `through`: its −x and its +x
  (a tower along a wall, its outside its +y) · `corner`: its −x and its −y (a corner's, its outside between its +x and its
  +y; turn it 90°, 180°, −90° for the other corners). `rise` 4–9 m is how far its platform stands over the walk; `top`
  `battlements` or `cone`. `dressed` 1 gives it a course of trim round it at its wall walk and loops through its
  chamber's wall — narrow slits one looks out by —, on each face that is no way through (every other, of a round one's).
- **A tower's `stair`** (1, under `battlements`): a winding stair from its chamber up to its platform — steps two metres
  wide round a solid core, a hatch in the platform where they come up. With it the way between the tower's two ways goes
  round the core.
- **A tower's `armed`** (1, under `battlements`): a cannon on its truck (the furniture kind's, its recipe's) on a step of
  stone against its parapet, behind the crenel nearest the way it looks out — its +y along a wall, between its +x and its +y
  at a corner —, its barrel through the crenel, clear of its stair's hatch; none where no crenel that looks out is clear.
  Ten triangles more from beside it, a piece more to collide with. Stand no cannon of your own on a tower's platform.
- **`piece` `keep`**: the great tower inside the walls, one part: `length` × `depth` (16–26 × 12–20 m; 18 × 14 where left
  out), its front its +y. An undercroft 4 m high (a kitchen, an armoury, a dungeon) come into by a door in its front; over
  it a hall `height` high (5–10 m) come into by a flight of stone along its front up to a porch and a door of two leaves;
  over that chambers and a chapel; a roof behind battlements. Off its −x side at its back a square turret (7.2 m) with a
  winding stair from the ground to the roof, a door from it into each storey. Windows of leaded glass, lit by night. Its
  doors come with it (the door kind's, opening inwards as one comes near). Its box is `length` + 6.82 × `depth` + 2.9 ×
  15.6 + `height` + `plinth`; its floor is its box's bottom raised by `plinth`. Stand it on the land, 4 m and more clear of
  walls and towers, its front to where one comes from: 2,450 triangles from beside it, 714 from a street away, 196 from far.
  `dressed` 1 gives it a pier at each corner but its turret's (0.3 m out past its faces: its box 0.28 m wider along +x), a
  pinnacle over each and a course of trim under its battlements: 106 triangles more from beside it, nothing changed inside.
  `bays` 1 puts it in bays: each side of the walls inside it cut into bays of about 4.5 m (its left side's from its turret
  on), a window in the middle of each in its hall's storey and in its chambers' — none in its undercroft, none where its
  hall's door stands —, and a course of trim under each of those two floors round its walls (0.1 m out: its box that much
  wider along +x where it is not dressed). A keep 18 m long and longer has four windows a storey along its front and its
  back where it had two; one of 16 m keeps its windows where they were. Up to 430 triangles more from beside a keep a
  castle's seed stands, 920 on the largest keep there is; its rooms are told of its windows and furnished as ever.
  `stained` 1 glazes its chapel's windows (in its chambers' storey, where its front meets its right side) in the bank's
  stained glass, on the castle's eighth face: nothing else of it changes. `rooms` 2 lays a furnished keep's rooms out by the
  room kind's second layouts: its chapel's candles on two standing candelabra either side of its altar.
- **A keep's `furnished`**: `heraldic` or `azure` (left out, or `none`: bare) — its seven rooms furnished by what they
  are, each a part of the `room` kind its recipe stands (a cookhouse, an armoury and a dungeon in its undercroft; its great
  hall; two solars and a chapel over it), told of its walls, its windows and its doorways from the keep's own plan; what
  is sat on and what burns in them come with them. Give it no rooms, no furniture and no lights of your own. With it a keep
  of 18 × 14 m is 51 parts, 11,500 triangles from beside it, 8 lights by night and 11 fires — within what is fair for a build.
- **`piece` `well`**: a well, 3.2 × 2.6 m under its roof, 3.1 m high: a curb of stone 2.2 m across and 0.9 m high round its
  shaft, a windlass between two posts, a bucket on the curb. One stands on its curb; nobody falls in.
- **`piece` `stable`** and **`smithy`**: a lean-to `length` long (6–20 m) and 4.6 m deep, its back (its −y) to a wall — stand
  it with its back at a curtain wall's inner face, 1.52 m in from the wall's middle line —, its open front its +y: posts no
  more than 3.2 m apart, a roof falling from 4.2 m at its back. A stable has stalls between its posts, a manger along its
  back, a barrel and a chest; a smithy its forge — which burns: its flame comes with it —, its anvil, a quench barrel and a
  rack of spears. What is in them comes with them, parts of the `furniture` kind: write none yourself. On a floor of its
  own: its `at` z the highest ground under it, its `plinth` down past the lowest.
- **`piece` `lodging`**: the same lean-to closed — its front a wall of stone, a door at its middle (the `door` kind's, opening
  as one comes near: it comes with it), a window in each bay but the door's —; in it a pallet of straw a bay and a chest at
  each end, its floor of boards. Stand it as a stable: its back at a wall's inner face, the floor before its door clear.
- **Where a wall meets a tower**: put the wall's end inside the tower's stone — `girth / 2 − 0.02` from the tower's middle,
  and for a round tower no farther than `(girth / 2 − 0.75) / 0.866 − 0.02` (a 10 m round tower: 4.89 m; an 8 m one: 3.73).
  Both at one `height`, on one floor (the same z for their feet): the walk then goes through.
- **A piece's `style`** (left out: its own, as above): `norman` — broad square merlons, a round arch over its gate, low
  caps, a keep's windows narrow —; `gothic` — tall cones, battlements out on corbels —; `alcazar` — merlons with pointed
  caps, a round arch, corbels —; `moorish` — stepped merlons, a horseshoe arch —; `fairytale` — cones one and a half times
  a tower's girth, their roofs blue —; `ruined` — its parapet breached, some merlons gone, a tower open to the sky (no
  cone), a keep's turret without its cap. Give every piece of one castle the same `style`, a portcullis its gatehouse's
  (it is as high as that style's arch). Four looks more suit them: `plaster` (lime and ochre), `white` (white under zinc
  scales), `mossy` (weathered stone), `brick` (brick and sandstone). A seed's `style` does all of it for a whole castle.
- **`piece` `gate`**: a gatehouse `length` long (2–60 m; between two towers 6 m apart, some 6.4 m), its front 3.5 m out from
  the wall's middle line: a way through 3.6 m wide (narrower where its length leaves less: 0.8 m of stone either side)
  under a pointed arch that springs at 2.6 m and rises to 4.8 m at the most, floored level with its floor; the wall walk
  over it; a house over its way at its front, 3.2 m high, that its portcullis rises into. Its box is `length` × 5 ×
  `height` + 3.2 + `plinth`; its `at` `[0, 1, (height + 3.2 − plinth) / 2]` over its foot.
- **`piece` `portcullis`**: a grille of iron bars `length` wide (the way's width less 0.1: 3.5 m), as high as the crown of
  the way of a gatehouse of its `height` (4.8 m for 7 m and over). Stand it 2.6 m out from the wall's middle line, its
  foot on the gatehouse's floor — its looks are of iron, `iron` (its own) or `rusted` — with, on it or on its object,
  `"behaviour": { "type": "slide", "z": 2.4, "trigger": "both", "reach": 7, "time": 3, "stay": 3 }`: it rises as someone
  comes near and falls once all have gone.
- **A drawbridge** is a box on a door's hinges laid on its side: `"size": [span, 0.25, 3.6]`, `"turn": [90, 0, 90]` in an
  object whose +y looks out from the gate, its middle at `[0, span / 2, −0.125]`, with `"behaviour": { "type": "door",
  "angle": 78, "hinge": "left", "trigger": "click", "time": 4, "stay": 10 }` — a click raises its far end about its edge at
  the gate, and it comes down by itself.
- **`plinth`** (0.1–9 m): how far its base goes down under its floor. A piece's `at` is its box's middle: for a wall
  `[0, 0.06, (height + 2.08 − plinth) / 2]` over its foot. Give each piece the plinth the ground under it asks.
- **Looks**: `grey` (its own), `blocks`, `sandstone`, `varied` — `"look": "sandstone"`; a portcullis's, `iron` and `rusted`.
- A wall is 548 triangles at the most from beside it (60 m), a round tower with battlements 280, a gatehouse 146, a
  portcullis 154; from far 20, 22, 44 and none.

**What stands in a street** (`street`, `sign`, `crane`): one part each, a person's size.

```json
{ "name": "lamp", "kind": "street", "piece": "arm", "height": 8, "at": [4, 0, 4], "turn": [0, 0, 90],
  "surface": { "faces": { "0": { "texture": "metal/painted/metal-029" }, "1": { "texture": "metal/painted/metal-029" },
    "2": { "texture": "synthetic/plastic/plastic-013a", "emissive": 0.9, "glow": 0.25 } } },
  "light": { "on": "night", "range": 0 } }
```

- **`street`**: `piece` which it is; its front its +y — where a bench faces, a signal and a sign show, an arm reaches over the
  road: turn it so. `height` (0: its own) for a `lamp` (6 m), an `arm` (8), a `double` (9), a `signal` (3.6), a `roadsign`
  (2.9); `width` (0: its own) for a `planter` (1.6 m), an `awning` (3) and a `zebra` (7.5: a road's width; lay it on the road,
  its stripes along the way one drives). `variant`: a `roadsign`'s plate — 0 stop, 1 give way, 2 a limit, 3 a crossing,
  4 parking, 5 no entry, 6 a roundabout, 7 one way, 8 a bus stop, 9 works —, a bench with a back (even) or without, an awning's
  stripes. A `bench` and a `shelter` are sat on, three abreast. A `line` is paint across a lane, `width` long (3.4 m: a
  lane's) and 0.4 m of it — where one stops, before a crossing's stripes —, or 0.12 m with `variant` odd (a parking bay's
  side); yellow with `variant` 2 or 3. An `arrow` is a lane's, 3.2 m long, pointing along its +y: lay both on the road,
  a centimetre over it.
- **`style`**, for a `lamp`, an `arm`, a `double`, a `bench`, a `bin` and a `shelter` — and a `fountain`, a `kiosk`, a
  `table`, an `advert` and a `pergola` — another silhouette, in the same box:
  `modern` (none given), `classic` (cast iron: a stepped base, a swan's neck, a lantern under a cap; a bench with arms),
  `oldtown` (a lantern hung from a bracket; a bench of stone — look `stone` —; a bin of slats and a shelter of timber under
  tiles — look `timber`), `industrial` (a plain post and a flood lamp, a plank on a plinth, a drum). Keep one style to a
  street or a district: a classic street has `"style": "classic"` on every lamp, bench, bin and shelter of it.
- **In a square or a park**, each one part, its front its +y:
  - a `fountain` (5 × 5 × 3.2 m): `modern` a square basin round a block of stone, `classic` a basin of eight sides under two
    bowls, `oldtown` a trough before a pillar with its spout (the trough to its front), `industrial` a round tank and a
    standpipe. Looks `stone`, `concrete`. Its water is its own — face 7, `effects/water/rippled`, tinted —; **its jet is a
    part more, beside it in the same object**: a bead that throws it,
    `{ "name": "jet", "shape": "cube", "size": [0.06, 0.06, 0.06], "at": [x, y, z + 1.1], "material": "metal/painted/metal-029", "phantom": true, "particles": { "preset": "fountain", "scale": 0.7, "floor": -0.75 } }`
    where the fountain's foot is at `[x, y, z]` — `modern` as written; `classic` 2.58 m up, `"scale": 0.45, "floor": -1`;
    `oldtown` at its spout, `[x, y − 0.02, z + 1.14]` turned `[-90, 0, 0]`, `"speed": [0.7, 0.9], "floor": -0.66`;
    `industrial` at its pipe's mouth, `[x, y + 0.7, z + 2.02]` turned `[180, 0, 0]`, `"speed": [0.2, 0.4], "floor": -1.37`
    (the fountain unturned: turn the whole object, not the part). One or two fountains to a build: their drops are blended;
  - a `kiosk` (3.2 × 2.6 × 3.4 m), its counter to its front: `modern` glass under a flat roof, `classic` eight sides under a
    dome, `oldtown` a hut of timber under tiles (look `timber`), `industrial` a hut of sheet (look `steel`); looks `green`,
    `black`, `aluminium` too. Its band glows by night as a lamp's glass does (face 2);
  - a `table` (2.6 × 2.6 × 2.7 m): a café's table, its two chairs side by side behind it, facing its front — the street —,
    under a parasol; `classic` a round one, `oldtown` a barrel and two stools, `industrial` a table of planks with its two
    benches and no parasol. Looks `timber`, `oak`, `steel`; `variant` its parasol's cloth (red, or green, and white).
    **Sat on**, two abreast. Stand it 1.3 m from a kerb or 1.5 m before a shop's landing, never against the wall;
  - an `advert` (1.5 × 1.5 × 3.8 m): `modern` a lit panel on a foot (face 2 glows), `classic` a column of eight sides under
    a dome, posters on four of them, `oldtown` a notice board under a little roof, `industrial` a hoarding on two legs;
    `variant` its posters' colours;
  - a `rack` (3 × 1.9 × 1.15 m): three hoops and the bicycles leaning on them — `variant` 0 two, 1 three, 2 one, 3 none;
    its long side along the kerb;
  - a playground's `swing` (3.4 × 2.2 × 2.5 m: its frame, which stands its two seats by itself — each a `swingseat` of its own,
    0.5 × 0.2 × 1.89 m, hung on its chains under the beam, walked through, sat on, that swings to and fro while someone sits on it:
    the `swing` behaviour —; write the frame alone), `slide` (1.4 × 4.4 × 2.7 m: its ladder at its back, its chute down to its
    front; it stands its rider by itself — a `slideseat`, nothing of it drawn, at its ladder's foot: E before the slide sits one on
    it, carried up its ladder and down its chute by the `chute` behaviour, stood up off its foot —; write the slide alone) and `rocker` (0.5 × 1.1 × 0.95 m: its base, its spring, which stands its animal by itself — a `rockerbody`, sat on,
    rocked on its spring while someone sits on it —; write the base alone): looks `steel`, `timber` — a rocker `steel` alone —;
    `variant` their colours.
    Lay a slab of `paving/tiles/rubber-tiles` or `ground/sand/playground-sand` under them;
  - a `barrier` (1.8 × 0.5 × 1.15 m): two boards in red and white on two feet, a lamp on one end (the other with `variant`
    odd) that glows by night where it is lit. Along a trench's side of the road and across its ends, a `cone` at each
    corner, a `roadsign` of works before it;
  - a `pergola` (4.6 × 3.2 × 2.9 m): four posts, beams at their heads and what lies across them — `modern` nine slats on
    slim steel, `classic` rafters on cast posts with brackets, `oldtown` thick timber, `industrial` a sheet of one pitch;
    looks `black`, `green`, `timber`, `aluminium`. Shade for a bench: stand the bench at the same place, under it;
  - a `helipad` (16 m across and 0.44 high; `width` 10–24): a disc of concrete of twelve sides, its yellow ring and its
    white H painted, a lamp at each corner — give it `"emissive": 0.9` on face 6 and `"light": { "on": "night", "range": 0 }`
    and they glow green by night. Its slab's top is 0.3 m over what it lies on: on the ground, or on a flat roof clear of
    what stands there. A `windsock` (0.5 × 2.1 × 5.2 m) beside it: a mast at its back, its sock out along its front.
- **What glows**: a lamp's glass (face 2), a signal's lens (face 4 red, 5 amber, 6 green) and a sign's letters (face 2) glow
  where the face is given `"emissive": 0.9` and the part `"light": { "on": "night", "range": 0 }` — by night, at none of the
  build's lights. A signal and a sign light nothing round them; a `lamp`, an `arm` or a `double` lights the ground under it
  too, 10 m from its lantern, the twelve nearest the eye (effects.md, *Light at night*). Give a lamp a `range` of its own (up
  to 10) only where it must light whether or not it is among them: it is then one of the build's lights, and a build holds
  twelve fairly. `lamp`s 16 m apart at the most (`arm`s 12.5, `double`s 9.5) for their pools to touch, a bench every 30, a
  bin by each.
- **`sign`**: `word` (by name), `height` its board's (0.4–2.4 m; its letters three fifths of it), `width` 0 for its word's own,
  `colour` — `red`, `blue`, `green` (white letters), `yellow`, `white` (black), `black`, `gold` (gold on black), `cream` (red).
  Its back is a wall's: stand it 6 cm before the wall's face, its front its +y. A hall stands its own (`sign`), and a building a
  hotel's and its shops' (`signs`): do not add those.
- **`billboard`** (*Adverts*): a place for an advert, its front its +y. `format` by name (`billboard` 6 × 3 m by a road or on a
  roof, `poster` 1.2 × 1.75 at eye height, in a shelter or on a column's face, `banner` 1.4 × 5 down a wall, `mural` 8 × 5 on a
  blank wall or a gable, `screen` 4 × 2.25, `panel` 1.75 × 1.2 — a poster on its side, on a platform or in a passage), `mount`
  (`wall`: flat, 8 cm deep — stand it on the wall's face; `posts`: two posts up its back, its board `lift` m up, 3.5 by default;
  `roof`: legs, 1.2 m; `stand`: two round posts under its board's sides, each on a round plate on the ground, its board 1 m up and
  15 cm deep, its box as deep as its plates, 30 cm — stand its plates 0.3 m in from what it stands by — a rail, a wall, glass,
  a walk's edge —, its front, +y, to who walks by),
  `scale` 0.5–2, `slot` its number among the places dealt, `own` 1 for one of its own — it shows what you put on its face 1
  (`page`, `media`) and is dealt no advert: a station's map. Face 1
  shows its advert as a face's `page` or `media` does, and the world deals it OVGrid's list — GenosDB's, GenosRTC's and OVGrid's own pages where there is none, never the
  same advert within 40 m while another may go there. What face 1 shows lights itself, as a backlit panel does: fully bright as a
  screen shows a video, day and night, indoors and out, in its own colours, no halo, lighting nothing round it — the kind's own,
  so give it no `emissive`, no `glow` and no `light` (a `light` off, `on: false`, darkens it). 32 triangles at the most, 92 on a
  stand (its round posts and plates), its board's two sides from far: leave face 1 bare, the world fills it. `card` (0.71 × 0.28 m) is a car card, over a coach's or a
  bus's windows: a coach's and ours' bus's stand their own.
- **`crane`**: `height` its mast's, to under its jib (16–54 m: eight over what it builds); `jib` its length (16–40 m), along its
  +y from its mast: turn it to slew it. Its `at` is its box's middle — its mast's foot is `[−(x0 + x1) / 2, −(y0 + y1) / 2]`
  from there, its box from `x0 = −2`, `y0 = −jib / 2.4` to `x1 = 3.15`, `y1 = jib`, z from 0.5 m under the ground — its pad's
  footing — up (with `variant` odd its cab on the other side: `x0 = −3.15`, `x1 = 2`). A building with `"stage": "frame"` stands
  its own (`crane`), at work. A crane at work is its pieces, one object, each a part of the kind with `piece` — `tower`,
  `slewing` (its jib, its cab, its red lamps: give it `"light": { "on": "night", "range": 0 }`), `trolley`, `rope` (as many
  lengths as its work says), `hook`, `load` —, its `land` how high over its mast's foot it sets its load down (0, the ground),
  all but its tower with `"behaviour": { "type": "crane", "index": n }` (n a length of its rope, 0 the one from its trolley):
  every two minutes by the world's clock its load from its yard behind its foot to where it builds, the next cycle back, each
  crane a phase of its own by its `variant`. Stand one from a generator, never by hand.
- **Their cost**: a street piece 300 triangles at the most from beside it (a lamp 50, a shelter 88, a classic fountain
  132, a classic table 206, a rack with three bicycles 282), a sign 260 (its letters rectangles: «SUPERMARKET», 138), a crane
  1,450; each a third or less from a few metres off; from far a lamp is its post, a fountain its basin, a kiosk and a
  column a box, a crane its mast and jibs, the rest nothing.

**A car in one part** (`vehicle`): when a street, a car park or a city needs cars and none of them is the subject, do not
build each from parts (vehicles.md is for a car that is the subject: twenty parts and 3,000 triangles and more). `body`:
`compact` (4.3 m), `saloon` (5.1), `estate` and `suv` (5.2), `pickup` (5.9), `van` (5.7), `lorry` (8.2) or `bus` (11.6) —
or `railcar` (16 m, 12 to 20): a train's car, on rails, in an object that says it is a train (vehicles.md, *A train*) —;
`length` longer or shorter within what its body takes; `paint` — `white`, `silver`, `graphite`, `black`, `red`,
`burgundy`, `blue`, `navy`, `green`, `sand`, `yellow`, `orange`: a tint, so cars alike but for it share a mesh —;
`livery` `taxi`, `police`, `ambulance` or `ices` (an ice cream van's) in its paint's place, a sign or a bar of lights on
its roof — or a bus line's, `blue-line`, `yellow-line`, `red-line` or `green-line`: ours' bus's colours, its body and its roof
one colour, nothing on its roof —; `variant` odd, a
van with windows (a minibus), a pickup's cab of two rows. Its body is the one part you write, in an object that says it
is a car; its `at` is its box's middle — half its height over the ground —, its front its +y:

```json
{ "name": "taxi", "at": [12, -4], "turn": [0, 0, 90], "vehicle": { "type": "car", "power": 700, "speed": 26, "steer": 32, "mass": 1400, "drive": "rear" }, "prims": [
  { "name": "body", "kind": "vehicle", "body": "saloon", "livery": "taxi", "at": [0, 0, 1.12], "light": { "on": "night", "range": 0 } } ] }
```

- **What its recipe stands** (never write them yourself): its four wheels, each a radius over the ground — it is found a
  car by them, and driven as any (vehicles.md, *A car's handling*: a compact 600 N·m and 1,100 kg on its front wheels, an
  SUV 1,000 and 2,000 on all four, a van 900 and 2,400, a lorry or a bus 2,600 and 5,000) —, and its passengers' door, on
  the side away from its driver: whoever acts on its body sits at its wheel, whoever acts on its door rides — beside the
  driver, or in a row behind (a bus's eight rows).
- **Its cost**: whole — body, wheels, door: six parts — 500 to 670 triangles from beside it, 260 to 290 from a street
  away, 20 to 32 from far: a seventh of a car built of parts. Its lamps and a livery's sign glow by night where its part
  says `"light": { "on": "night", "range": 0 }`, lighting nothing round them.

**An auditorium in one part** (`auditorium`): a hall for talks and streams — raked tiers of seats in two blocks either side of an aisle down its middle, as a cinema's, every seat sat on, aisles of steps, a stage, a
huge screen on its dark front wall, glass at its back, a door at the foot of each aisle. Its front (the stage) is its −y; its
origin its box's middle, its pit's floor 0.2 m over its box's bottom. `style` `oak`, `walnut` or `white`; `width` 12–32 m inside,
`rows` 3–16 (1.1 m deep each), `rise` 0.2–0.6 m a row, `stage` 3–10 m deep, `clear` 3–8 m over its last row. It stands its own live
parts: a screen, the stage's voice (`who: "stage"`) and a drop on the lectern — give them none. Stand it on a plinth of its own
with steps down to the ground at its doors. A streaming lounge is a `room` of `type` `streaming` (a large screen over a console, its voice, shell chairs in rows: its own);
a talk corner two benches and a `voice` of `radius` 3. Faces: 0 floors, 1 wood, 2 seats, 3 glass, 4 ceiling, 5 screen wall.
`{ "name": "hall", "kind": "auditorium", "style": "oak", "width": 18.6, "rows": 7, "at": [0, 0, 3.73], "turn": [0, 0, 180] }`

**A pool in one part** (`pool`): a pool to swim in — beside a house, in a garden — is one part; do not carve it from solids.
`length` × `width` (4–30 × 2.5–15 m; 10 × 5 where left out) are its basin's, inside; `depth` its water's (0.4–2 m, 1.4 where left
out: **from 1.3 m it is swum in**, shallower it is waded); `deck` how far its paving goes on round it past its coping (0–6 m, 1.5);
`steps` where its steps are — `end`, the middle of its +x end, or `side`, of its +y side —: those up to the deck from the ground
and, before them inside the basin, those down into the water; `water` `calm` or `rippled`; `style` what its deck is of, `stone` or
`timber`, with a `look` each (stone: `travertine`, `marble`, `granite`, `terrazzo`, `dark`, `white`; timber: `cedar`, `deck`,
`dark`). 338 triangles at the most.

**It stands over the ground: a build does not dig.** Its basin's floor is over the highest ground under the basin, so its rim —
the top of its box, the level of its deck — stands its `depth` and 0.27 m over that ground (1.67 m where its depth is left out):
a raised pool, its base a block down to the ground, steps up to its deck. Two numbers say where the ground is, as a house's do:
`plinth`, how far its base goes down under its rim (past the lowest ground under it), and `stoop`, how far the ground at the foot
of its steps lies under its rim. On level ground `stoop` is `depth` + 0.27 and `plinth` is `depth` + 0.57. A house whose terrace
is to be level with it wants its own floor as high (a house's `plinth` and `stoop`).

**Its water comes with it**: an object that holds a pool is given, when the build is placed, a second part — a box of
`effects/water/calm` (or `rippled`) that fills the basin up to 0.12 m under the rim, tinted turquoise: a body of water, swum and
dived in, drawn as a lake. Do not write it. Write the pool as an object of its own whose place is **its basin's middle at its
rim** — the pool's own origin: x along its length, z up from its rim —, the part's `at` the middle of its box in that frame (its
box has its steps at one side, and goes down `plinth` under the rim):

```json
{ "name": "pool", "at": [92, -30, 1.47],
  "prims": [{ "name": "pool", "kind": "pool", "style": "stone", "look": "travertine", "at": [0, 1.6, -1.205],
              "length": 12, "width": 5, "depth": 1.5, "steps": "side", "plinth": 2.41, "stoop": 1.96 }] }
```

Here the rim stands 1.77 m — 1.5 m of water and 0.27 m — over the highest ground under its basin, which lies 0.3 m under the
anchor's; its box, 15.9 × 12.1 × 2.41 m, has its middle 1.6 m towards its steps and 1.205 m under its rim.

**Tables laid** (`tableware`): a table's whole setting in one part — very light (a few dozen triangles a piece), colourful (tints
of three of the bank's materials, dealt by `variant`), drawn from near alone (from about 18 m nothing, no shadow) and walked
through. Lay it on a table's top: its `at` the middle of the top plus half its box less 0.2 m — its box 0.2 m of drape and its
setting's height, 0.34 m (a café's, a terrace's and a kitchen's 0.3; a desk's, a public computer's and a study's 0.5): on a table 0.75 m high a restaurant's at 0.82 —, its turn the
table's, `phantom` true. A generator calls `dressTable(setting, top, { deal })`, `top` `{ at, yaw, width,
depth, round, places, sides, pole }` — or `tableTopOf(part)` for a furniture table, desk or counter (`till`) and a street café
table —, and gets the part, dressed, or null for a table left bare (some are). Tables of one size share eight meshes: give
`variant` 0–7, not a seed. A furnished premise lays its own: a bar's, a café's and a restaurant's tables and counters (the
room kind's), and a city its terraces' café tables — write no tableware on them yourself.

```json
{ "name": "a table laid", "kind": "tableware", "setting": "restaurant", "width": 1.3, "depth": 0.9, "places": 4, "variant": 3, "at": [0, 0, 0.82], "phantom": true }
```

**A piece of furniture** (`furniture`): a sofa, an armchair, a chair, a stool, a bed, a dining, coffee or side table, a desk —
one part each, worked out from a few numbers, as light as a piece can be (320 triangles at the most, a sofa about 250, a chair
60–90; from a few metres off simpler, from far nothing). Its heights are a person's whatever the room: a seat 0.45 m over the
floor, a table 0.75, a coffee table 0.4, a side table 0.52, a mattress 0.52.

| `type` | its models (the parameter named) | `width` × `depth` (m) |
|---|---|---|
| `sofa` | `sofa`: `track` (square arms), `rolled`, `chaise` (a chaise at its +x end), `modular` (low, no arms, cushions at its back), `chesterfield` | 1.5–3.4 × 0.85–1.05 (`chaise` 2.3–3.4 × 1.4–1.8; `modular` 0.95–1.15 deep) |
| `armchair` | `armchair`: `lounge`, `club`, `wing` (1.05 m tall) | 0.7–1.05 × 0.75–1 |
| `chair` | `chair`: `dining` (wooden), `upholstered`, `shell` — `count` 1–6 side by side, one part (a dining table's side), each a place | 0.42–0.6 × 0.46–0.62 |
| `stool` | `stool`: `bar` (its seat 0.76 m up, a ring for the feet), `low` — `count` 1–6 in a row, one part (an island's) | 0.34–0.5 across |
| `bed` | `headboard`: `panel`, `padded`, `tufted`, `channel`, `slatted`, `wing`, `arched` | its mattress's width + 0.08 — 0.9 single, 1.4–1.6 double, 1.8–2 king — × 2.05–2.3; its box 0.12 m wider (the headboard) |
| `table` | `table`: `legs`, `trestle`, `round` (to 1.6 m across) | 0.8–3 × 0.8–1.2 |
| `coffee` | `coffee`: `slab`, `legs`, `round` | 0.6–1.6 × 0.5–1 |
| `side` | `side`: `cube` (a drawer), `legs`, `round` | 0.38–0.65 × 0.34–0.6 |
| `desk` | `desk`: `legs`, `drawers` | 1–2 × 0.55–0.85 |
| `rug` | `rug`: `rectangle`, `round`, `runner`, `fitted` (a carpet wall to wall, 8 mm) | 0.6–6 × 0.6–5 (`round` 0.8–4 across; `runner` 1.8–6 × 0.6–1; `fitted` 1–10 × 1–10), 12 mm thick |
| `picture` | `picture`: `framed`, `canvas` (wrapped, no frame), `mounted` (a white mount in a slim frame), `board` (a slim frame round a canvas whose uvs run 0–1 across it: what its face shows — a picture as `media` — lies across it whole; a clothes shop's boards) | `width` × `height` 0.25–3 each, 4.5 cm deep: hung, its back on the wall (its −y), its bottom where it hangs |
| `plant` | `plant`: `tall` (1.4 m), `bush` (0.85 m), `cactus` (1.3 m) — in a pot; `vase` (a floor vase of flowers, 1.25 m: its stems face 1, its blooms face 2) | its model's |
| `ornament` | `ornament`: `vase`, `bowl`, `jar`, `books`, `sculpture`, `candles` — on a table, a shelf, a plinth | its model's (0.1–0.44 m tall) |
| `lamp` | `lamp`: `floor` (1.62 m), `arc` (2 m, over 1.3 m), `table` (0.56 m) — no light of its own: give the part one if it is to light (Light). A room's own lamps are parts of their own its recipe stands, each off till someone switches it: E lights it — its shade (face 2) glowing, 4 m round it lit — and puts it out again, for everyone. By hand the same: its face 2 `"emissive": 1`, `"light": { "on": false, "range": 4, "zone": "reading" }` and `"behaviour": { "type": "switch", "trigger": "click", "zones": ["reading"] }`, a zone no other light of its object has: its shade glows while its light is on | its model's |
| `rack` | `rack`: `standing`, `tree` (a coat tree), `coats` (a coat tree, two coats, a scarf and a hat on it — faces 1, 2, 3), `wall` (a board of hooks under a shelf, hung), `rail` (a clothes rail) | its model's |
| `umbrellas` | `umbrellas`: `stand` (a pot, three umbrellas closed in it: 0.3 × 0.3 × 0.95 — their canopies face 1) — by a way in, beside a coat tree | its model's |
| `wardrobe` | `wardrobe`: `doors`, `sliding`, `open` (a rail and shelves) — 2.2 m | 0.9–3 × 0.55–0.65 |
| `shelf` | `shelf`: `books` (a bookcase of five shelves, its books), `cubes` (1.5 m), `ladder` (leaning, 1.9 m) | 0.6–2.4 × 0.3–0.42 |
| `sideboard` | `sideboard`: `doors`, `drawers`, `legs` — 0.8 m | 1.2–2.4 × 0.4–0.5 |
| `tv` | `tv`: `stand` (a low unit, the screen on it), `wall` (a screen over a floating shelf, hung) — its screen 16 by 9 of 0.72 its width | 1.2–2.6 × 0.4–0.45 |
| `toilet` | `toilet`: `floor`, `wall` (hung: its bowl off the floor, a flush plate) — sat on | its model's |
| `basin` | `basin`: `vanity` (a cabinet, a vessel and a tap on its counter), `pedestal`, `double` | `vanity` 0.6–1.2, `double` 1.2–1.8, 0.5 deep; `pedestal` its own |
| `bath` | `bath`: `built` (its panel to the floor, against walls), `free` (round at its ends, on feet) — sat in, on its bottom | 1.5–1.9 × 0.7–0.9, its rim 0.58 (0.66) m |
| `shower` | `shower`: `tray` (a tray in a frame, a head), `walk` (walk-in: a wall of tiles at its side) — walked into, nothing collides | 0.8–1.6 × 0.8–1.2 |
| `kitchen` | `kitchen`: `run` (base units, a worktop with a sink and a hob, upper units and a hood over it, 2.3 m), `island` (its worktop out over its front for stools, 0.92 m), `tall` (a fridge's and an oven's column, 2.2 m), `counter` (base units alone, for under a window: its worktop 0.92 m, the sink's tap rising over it to 1.22) | `run` and `counter` 1.2–6 × 0.62, `island` 1.2–3 × 0.9–1.3, `tall` 0.6–1.2 × 0.62 |
| `counter` | `counter`: `panel`, `slats`, `stone` — a reception counter: its front (+y) the visitor's side, a ledge along it 1.1 m up, a work top at 0.75 behind it for whoever keeps it (a chair there, a part of its own), a screen to each 2.4 m | 1.2–6 × 0.7–1 |
| `mailbox` | `mailbox`: `doors` (letterboxes on a plinth, a slot in each, 1.8 m), `keys` (a hotel's pigeonholes over a cupboard, a key in most cells, letters in some, 2.2 m) | 0.6–4 × 0.3–0.45 |
| `bench` | `bench`: `slatted`, `padded`, `block` — no back; sat on, a place to each 0.66 m | 1–3 × 0.38–0.6, its seat 0.45 m up |
| `trolley` | `trolley`: `bellman` (a carpeted deck, tubes at its ends, a rail along its top, two suitcases, 1.85 m), `flat` (a flatbed, a handle at one end) — a luggage trolley | its model's |
| `stand` | `stand`: `leaflets` (four tiers on a panel, 1.5 m), `tower` (three on each of four sides) — a stand of leaflets | its model's |
| `throne` | `throne`: `high` (a tall back to a point, 0.9 × 0.8, 1.9 m), `canopied` (on a dais under a canopy on two posts, 1.4 × 1, 2.9 m) — sat on | its model's |
| `banquet` | `banquet`: `trestle` (a board on trestles), `high` (a high table under its cloth) — laid: a trencher and a goblet a place, candlesticks; its top 0.78 m up, its box 1.16 with what is laid on it | 2–6 × 0.9–1.3 |
| `barrel` | `barrel`: `upright` (0.72 across, 0.95 m), `lying` (on its side in a cradle, 0.95 × 0.8 × 0.85), `stack` (three, 1.65 × 0.95 × 1.5) | its model's |
| `chest` | `chest`: `plain`, `banded` (straps of iron, a lock plate), `open` (its lid stood back, gold heaped in it: 0.92 m) — 0.62 m | 0.8–1.4 × 0.5–0.7 |
| `weapons` | `weapons`: `spears`, `halberds` (a rack of six, 1.6 × 0.4 × 2.2), `armour` (a suit of armour on its stand, 0.7 × 0.62 × 1.95), `anvil` (an anvil on its block, a smithy's: 0.9 × 0.5 × 0.85), `sword` (that anvil, a sword stood in it: 1.5 m) | its model's |
| `trophy` | `trophy`: `swords` (two crossed behind a small shield, 1.3 × 1.1), `shield` (0.8 × 0.9) — hung, 10 cm deep | its model's |
| `tapestry` | `tapestry`: `woven` (2.2 m tall, a border down each side, a fringe), `banner` (2.4 m, its foot cut to two tails) — hung from its pole, 6 cm deep | `width` 0.8–4 |
| `sconce` | `sconce`: `torch` (on a bracket, 0.3 × 0.3 × 0.6), `candles` (two, 0.4 × 0.2 × 0.4) — hung; it burns | its model's |
| `brazier` | `brazier`: `bowl` (a bowl of iron on three legs, 0.84 across, 0.86 m), `basket` (a fire basket on a stem, 0.6, 1.1 m), `stand` (a standing torch, 0.4, 1.9 m) — it burns | its model's |
| `chandelier` | `chandelier`: `ring` (a ring of iron, candles round it), `tiers` (a smaller ring over it) — hung by its chain: its box's top is where it hangs from, 1.4 m over its ring; candlelight | `width` 1.2–2.6 across |
| `hearth` | `hearth`: `hall` (a great hearth: jambs, a mantel, a hood, logs on it), `kitchen` (a spit across it and a cauldron) — its back to a wall, 2.6 m; it burns | 2–3.6 × 0.9–1.2 |
| `altar` | `altar`: `altar` (a block of stone on a step, a cloth, a cross and two candles: 1.4–2.4 × 0.7–0.9, 1.7 m), `lectern` (0.6 × 0.6 × 1.37), `font` (0.8 across, 1 m) | `altar` its `width` × `depth`; the others their model's |
| `cage` | `cage`: `cage` (an iron cage, 1.2 × 1.2 × 2), `stocks` (1.6 × 0.5 × 1.3), `pallet` (a pallet of straw on the floor, 0.9 × 1.9: lain on) — a dungeon's | its model's |
| `fourposter` | `fourposter`: `canopy` (a tester, a valance and curtains), `posts` — a four-poster bed, 2.4 m; lain on, as a bed | 1.4–2 × 2.1–2.3 |
| `flame` | `flame`: `fire`, `blaze`, `embers`, `glow` — what burns of a piece, which the piece's own recipe stands: never write one | its model's |
| `cannon` | `cannon`: `field` (on its carriage, two wheels and a trail: 1.5 × 2.6 × 1.25), `wall` (on a truck of four small wheels, low enough for a crenel: 0.9 × 1.9 × 0.9), `shot` (a pile of five balls, 0.7 across) — its muzzle its front | its model's |
| `stores` | `stores`: `crate` (0.8 a side), `crates` (two and a third on them, 1.7 × 0.9 × 1.5), `sacks` (three and one across them, 1.4 × 0.9 × 0.8), `bale` (hay, bound twice: 1.2 × 0.6 × 0.5) | its model's |
| `ladder` | `ladder`: `long` (6.2 m, its foot 2.2 m out), `short` (3.4 m, 1.3 m out) — it leans back: put its back (its −y) to a wall's face | its model's |
| `gallows` | `gallows`: `gallows` (a scaffold up five steps, a post, a beam, a rope: 2.6 × 2.2 × 4.2), `gibbet` (a post, an arm, a cage of iron on its chain: 1.4 × 0.6 × 4.4) | its model's |
| `stall` | `stall`: `awning` (a counter on trestles under an awning on four posts, what it sells on it: 2.6 × 1.8 × 2.5; its awning takes a cloth colour), `cart` (a hand cart, sacks in it: 1.3 × 2.4 × 1.2) | its model's |
| `flagpole` | `flagpole`: `pole` (a flag out from a mast of 8 m in a block of stone), `standard` (a banner hung from a bar across a staff, 3.6 m) — its cloth takes a colour | its model's |
| `lantern` | `lantern`: `stone` (a lantern of stone on its shaft, 1.5 m), `post` (on a post of iron, 2.6 m), `candelabrum` (standing, five candles, 1.7 m: indoors) — lit by night | its model's |
| `campfire` | `campfire`: `logs` (logs in a ring of stones), `spit` (two stakes, a bar and a cauldron over it: 1.6 × 1.1 × 1.2) — it burns | its model's |
| `statue` | `statue`: `knight` (on his plinth, his sword before him: 0.8 × 0.8 × 2.6), `cross` (a cross of stone on three steps: 1.4 × 1.4 × 3.2) | its model's |
| `till` | `till`: `plain` (a carcass under a top, its till at one end), `display` (open to its front, three tiers of what it sells, its till), `bar` (taller, its top out over its front, a foot rail, taps) — a shop's counter: its front (+y) the customer's side, its top 1 m up (a bar's 1.1) | 1.2–6 × 0.6–0.9 |
| `shelving` | `shelving`: `goods` (packets and boxes), `bottles`, `bread` (baskets of loaves), `magazines` (leaning in tiers), `folded` (stacks of clothes) — shop shelving, its back to a wall, 2 m | 0.9–2.4 × 0.35–0.6 |
| `gondola` | `gondola`: `goods` (shelves either side of a panel, 1.4 m), `crates` (two steps of crates of fruit either side), `table` (a table of stacks: books, folded clothes), `papers` (magazines in tiers either side of a panel, a newsagent's) — a shop's island, seen from both sides | 0.9–2.4 × 0.7–1.1 |
| `garments` | `garments`: `rail` (two uprights, a rail, clothes along it), `round` (a round rack, 1.1 m across) — clothes on a rail, 1.6 m | 1–2.4 × 0.5–0.6 |
| `mannequin` | `mannequin`: `standing` (1.8 m), `torso` (on a pole) — what it wears its look's cover and bedding | its model's |
| `booth` | `booth`: `decks` (a DJ's desk, its front panelled, two decks and a mixer on it, 1.1 m) — its front (+y) the dance floor's side, whoever plays behind it | 1.6–3 × 0.7–0.9 |
| `speaker` | `speaker`: `stack` (two cabinets, a cone and a tweeter each: 0.6 × 0.55 × 1.7), `column` (four cones down it: 0.4 × 0.42 × 2) | its model's |
| `dancefloor` | `dancefloor`: `tiles` (a slab 6 cm high, its edge steel) — give its top (face 5) a pattern, the `led-grid`'s | 2.4–12 × 2.4–12 |
| `laser` | `laser`: `fan` (its head under the ceiling, seven beams fanning down to the floor across 100°, out to its width's half) — its `height` how far down they reach (1.5–6, its room's height); give its beams (face 2) a white of the bank, tinted, `emissive` 1, the part a light of range 0 and the `spin` behaviour | 1.2–8 square |
| `discoball` | `discoball`: `hung` (a faceted ball on its rod, 0.5 × 0.5 × 0.9: hang its top at the ceiling) — give its facets (face 1) a pattern of sparks and the part the `spin` behaviour | its model's |
| `clock` | `clock`: `round` (a rim of wood, 0.45 m), `large` (a station's, its rim thin: 0.8 m), `square` (in a frame, 0.4 m) — a dial, its hours, its hands at ten past ten; hang its back on a wall's face, its middle about 2.3 m over the floor | its model's |
| `mirror` | `mirror`: `framed` (`width` × `height`: 0.4–2.4 × 0.4–2.2), `round` (its `width` across, 0.4–1.2), `gilded` (gilded and carved: 0.6–1.8 × 0.8–2.2), `arched` (arched, over a mantelpiece: 0.6–2 × 0.8–2), `wall` (wall to wall: 1.2–8 × 0.8–3.2) — its glass its face 6, the system's mirror: its looks dress it in the bank's `effects/mirror/silvered`, on by itself as one comes near (Mirrors); of the mirrors in view, the one taking most of the screen shows what stands before it, the others the surroundings as metal does | `framed`, `gilded`, `arched` and `wall` its `width` × `height`; `round` its `width` |
| `floormirror` | `floormirror`: `leaning` (full length, leaning back on its wall: `width` 0.55–1.2, 0.32 deep, `height` 1.5–2.2), `cheval` (tilted on its stand: 0.55–0.9 × 0.55, 1.5–1.9 high) — its glass its face 6, the system's mirror, as a `mirror`'s; looks `oak`, `walnut`, `black`, `brass`, `white` | its `width` × `height` |
| `menu` | `menu`: `chalk` (a blackboard in its frame, its lines chalked: 0.6–3 × 0.5–1.6), `panels` (three boards side by side, over a counter: 1.8–4.8 wide) — its `width` and `height` | its `width` × `height` |
| `planter` | `planter`: `trough` (a trough of greens, 0.95 m), `screen` (a lower trough under a slatted screen, 1.6 m) — what divides a room's spaces: stand it out from a wall, a way round it | 0.8–2.4 × 0.35–0.6 |
| `wallshelf` | `wallshelf`: `cups`, `jars`, `greens` (pots of greens over cups) — two boards on brackets, 0.78 m: hang it as a picture is, its bottom about 1.5 m up | 0.8–2.4 wide |
| `bistro` | `bistro`: `two` (a round table, a chair either side: 0.72 × 1.54), `four` (a square table, a chair a side: 1.64 square), `booth` (a table between two high-backed benches, its back (−y) to a wall: 1.8 × 1.25 × 1.1) — a café's table and its seats as one piece, each place a seat turned to the table | its model's |
| `ledge` | `ledge`: `legs` (a high top on legs, a foot rail), `panel` (on a panel) — a window bar, 1.05 m: its back to the glass, a row of bar stools before it turned to it | 1.2–6 × 0.35–0.5 |
| `workstation` | `workstation`: `pair` (two desks back to back, a low screen between them, a chair before each: 1.5 × 2.92 × 1.1) — an office's floor in rows of them, each place a seat | its model's |
| `bookcase` | `bookcase`: `wall` (its back to a wall, books on its shelves every 0.36 m: as tall as its `height`, 1.2–4.6 — a bookshop's, its room's height a hand under its ceiling), `double` (freestanding, books both sides of a spine: a bookshop's floor in rows of them, 1.6 m high, an aisle of 1.8 m between two) — a bay to each 1.2 m of its `width` | `wall` 0.9–2.4 × 0.4; `double` 1.2–3.6 × 0.66 |
| `pendant` | `pendant`: `globe` (a globe on its cord, 0.42 × 0.9), `dome` (a dome of metal over a glowing disc, 0.56 × 0.8), `panel` (a panel under the ceiling, 1.2 × 0.6 × 0.06) — a ceiling's light: hang its top at the ceiling; what glows of it is its face 2 — give that face `"emissive": 1` and the part `"light": { "range": 0 }`: it glows and lights nothing | its model's |
| `cooler` | `cooler`: `open` (an open case of four tiers against a wall, its back to it, 2 m high, 0.85 deep, a bay to each 1.2 m — its light under its canopy is its face 2: give it `"emissive": 1` and the part `"light": { "range": 0 }`, a cold tint), `chest` (a low well open at its top, 0.9 m high, 0.95 deep, packs in it) — a grocer's | `open` 1.2–3.6 wide; `chest` 1.2–2.4 |
| `oven` | `oven`: `deck` (decks of steel on a stand, a window of what bakes in each door, a hood: 1.9 m high, 1 deep), `brick` (a block of brick, a dome over it, its mouth under an arch of stone: 1.8 m high, 1.2 deep) — a baker's, its back to a wall; what bakes in it is its face 2: give it `"emissive": 1` and the part `"light": { "range": 0 }` (a brick one's embers glow of themselves: give it the light of range 0 anyway) | `deck` 1.2–2 wide; `brick` 1.4–2 |
| `cross` | `cross`: `cross` (a cross of five squares that glows), `panel` (the same on a square panel), 0.7 × 0.08 × 0.7 — a pharmacy's, hung on a wall: its front is its face 2 — give it `"emissive": 1`, a green tint, and the part `"light": { "range": 0 }` | its model's |
| `fitting` | `fitting`: `curtain` (cubicles side by side, a curtain in folds on a rail before each), `doors` (a door and its handle before each), 1.2 deep, 2.2 high — a clothes shop's fitting rooms, their back (−y) to a wall: a cubicle to each metre or so of its width; nobody goes into them, they collide as their box | 1–3.6 × 1.2 |
| `whiteboard` | `whiteboard`: `blank` (a white board in a slim frame, a tray of markers along its foot), `written` (the same written on: a title, three boxes and the arrows between them, lines under each, in two colours of marker) — an office's, hung on a wall as a picture is, its bottom about 0.9 m up; its `width` and `height` | 0.9–3 × 0.6–1.5 |
| `copier` | `copier`: `copier` (on a plinth its drawers of paper, its body, its scanner and its feeder of documents, a panel and its screen: 0.62 × 0.66 × 1.15), `printer` (a printer on a low cabinet of two doors: 0.56 × 0.52 × 0.9) — an office's, its back (−y) to a wall | its model's |
| `pinball` | `pinball`: `pinball` (on four legs, its playfield sloping up to its backbox between its rails — Owl Line's table drawn across it, its bumpers and its flippers in the drawing —, a coin door: 0.74 × 1.4 × 1.9) — a bar's, its back (−y) to a wall, **played** standing at its front: the kind gives it its seat (the pose `ovgrid/pinball`, written by nobody), E before it plays a game of Owl Line — three balls, a few minutes, on the machine itself: the camera frames it and its table is drawn on its playfield — and the bar's record, signed by whoever holds it, shows on its backglass on every page; its playfield its face 2 — dress it `{ "texture": "images/objects/owl-line-table", "emissive": 1, "matte": 1 }`, its table at rest, which the import spans once across it —, its backglass its face 6 (one repeat across it: `scale` `[1, 1]`), to glow the same — its page lies there while someone is near, so write nothing of your own on it | its model's |
| `vending` | `vending`: `drinks` (its window of bottles and cans: 0.9 × 0.8 × 1.83), `snacks` (of packets: 0.95 × 0.85 × 1.83) — its keypad, its flap; its window face 2, to glow. Its back (−y) to a wall: bought from with E at its front for coins — what its model holds, a can drunk or a bar eaten, taken from its flap | its model's |
| `jukebox` | `jukebox`: `arched` (under its arch, its bands of light round it and down its sides, its window of records, its grille: 0.9 × 0.62 × 1.5) — its bands face 2, to glow, its window of records face 5, lit as a screen is (`"emissive": 1, "matte": 1`); played: E at it and the camera frames it, its card of the fifty songs in its window of records, the one chosen heard from it by the whole bar, the same moment on every page, its window showing that song's cover of our own and its bands lighting up on the song's beat, a colour a bar, while it plays (the bank's `images/objects/jukebox-covers`; never written in a record) — leave its front (+y) and the air before it clear | its model's |
| `dartboard` | `dartboard`: `board` (a regulation face — its twenty numbers, its treble and double rings, its bulls — on a square board: 0.46 × 0.05 × 0.46) — hung on a wall, its middle 1.73 m up; played on it: E at it from 1 to 4 m before it — keep 2.4 m of floor before it clear, and its wall 0.36 m under it: its chalkboard lies there while a game is on —, 301 or round the clock, alone or against whoever is near, its best on its chalkboard | its model's |
| `bartv` | `bartv`: `bracket` (a television on its bracket: 1.1 × 0.16 × 0.64) — hung high on a wall, 2 m up at the least; its screen face 2, to glow — and on air: a live screen of its own (Live media), nothing to write | its model's |
| `fireplace` | `fireplace`: `modern` (built in, low and wide, its mouth a long slot across it: 1.1 m high), `mantel` (two jambs and a lintel under a mantelpiece, its shelf its top: 1.2 m) — a living room's, its back (−y) to a wall, a hearth before it; looks `white`, `marble`, `black`; what burns in its mouth is its face 2: give it `"emissive": 1` and the part `"light": { "range": 0 }` — it glows and lights nothing | 1–2.4 × 0.4–0.6 |
| `lounger` | `lounger`: `slatted` (a low bed of slats on four legs, its back raised behind the head: 0.7 × 2.15 × 0.82), `padded` (the same under a thick cushion: 0.74 × 2.15 × 0.86), `sling` (a modern house's: a thin cushion and its back on four slim legs of metal: 0.66 × 2.05 × 0.74), `timber` (a rustic house's: a solid bed of timber on two skids, its back of the same: 0.76 × 2.1 × 0.8) — a sun lounger, lain on flat in `ovgrid/lying`, its head end (−y) to a wall or a deck's edge, its foot to the water; looks `teak`, `white`, `dark` | its model's |
| `patio` | `patio`: `four` (a round table, four chairs round it turned to it, a parasol over it on its pole: 2.6 × 2.6 × 2.45), `two` (a smaller table, two chairs: 2.2 × 2.2 × 2.3) — out of doors, each chair a place of its seat; its parasol's cloth its face 3; looks `teak`, `white`, `dark` | its model's |
| `hottub` | `hottub`: `square` (for four, 2.1 × 2.1 × 0.92), `large` (for eight, 2.5 square) — its skirt, its rim, a bench inside all round, sat in facing its middle; its water a part of its own of the bank's `effects/water/calm`, which its recipe stands (as a pool's): never write it yourself; looks `cedar`, `grey`, `white` | its model's |
| `arcade` | `arcade`: `freight` (Night Freight), `cinder` (Cinder Bay), `soundings` (Soundings) — an arcade cabinet, the same for each of its games (0.72 × 0.84 × 1.9): its coin door, its control panel sloping up to its screen under its marquee; its back (−y) to a wall or to another's back, 1.75 m clear before it — it is **played** standing at its front: the kind gives it its seat (the pose `ovgrid/arcade`, written by nobody), E before it plays its game on its own screen — free; a match pays up to 50 XP and 6 coins once its cabinet's owner, else the master account, has played it again —, and its records — each signed by whoever holds it, played again by every page — show on it; its stick and its buttons are laid by the world, write none. Its marquee and its screen its face 6 (one repeat across it: `scale` `[1, 1]`), to glow — its page lies there while someone is near, so write nothing of your own on it —, its coin door's slots its face 2, to glow; give it a `light` of `range` 0 | its model's |
| `foosball` | `foosball`: `classic` (a football table on its legs, its field sunk between its walls, a goal in each end: 1.4 × 0.76 × 0.92) — played with E from either long side, two a side at the most: leave a metre clear at each long side; looks `oak`, `walnut`, `black`. Its eight rods and its ball are the import's own (never write a `foosrod` or a `gameball`): write the table alone | its model's |
| `pooltable` | `pooltable`: `bar` (a bar's seven-foot pool table, its bed of cloth between six pockets: 2.3 × 1.31 × 0.8) — eight-ball played with E from either long side, by turns: leave 1.2 m clear all round it; looks `oak`, `walnut`, `black`. Its sixteen balls, its cue and its aiming line are the import's own (never write a `gameball` or a `poolcue`): write the table alone | its model's |
| `pingtable` | `pingtable`: `park` (a ping-pong table on a steel frame, its net across its middle: its top 2.74 × 1.525, 0.76 up; its box 2.74 × 1.83 × 0.913, as far as its net reaches) — played with E from either end, two players, out of doors or in a yard: write it as a part of the object its floor or lawn is, that floor reaching 4.5 m past each end of the table and 2.5 m past each side — its ball's court, which it never leaves —; looks `blue`, `green`, `black`. Its two bats and its ball are the import's own (never write a `pingbat` or a `gameball`): write the table alone. A `city` from its `edition` 59 stands one in the patio of a block of flats where no hoop's court has room, and a residential district from a `neighbourhood`'s 15 one in its park, each on a pad of asphalt as far as its ball goes, their seed's owner's | its model's |
| `hoop` | `hoop`: `park` (a basketball hoop on a steel post: its box 1.8 × 2 × 3.95, its post at its back, its board's face and its rim to its front, the rim 3.05 up) — played with E by one, or by two in turn, a round of ten shots from five spots before it: write it as a part of the object its floor or yard is, that floor reaching 8 m before its middle (its +y), 2 m behind it and 5 m to each side — its ball's court, which it never leaves —; looks `steel`, `black`, `blue`. Its ball is the import's own (never write a `gameball`): write the hoop alone. A `city` from its `edition` 59 stands one in the patio of each block of flats that has room for its court, and a residential district from a `neighbourhood`'s 15 one in its park where it has room, each on a pad of asphalt as far as its ball goes, their seed's owner's | its model's |
| `console` | `console`: `desk` (a desk of keys sloping up to a screen on its panel at the back: 1.6 m high, 0.7–0.9 deep), `pedestal` (a screen at eye height on a column, a keypad before it: 0.6 × 0.5 × 1.5) — a space station's; its keys glow (face 2) and its screen (face 6) shows the bank's `images/objects/space-screens`, four programmes of four moments, stepped through as a flipbook: write face 6 `"emissive": 0.9, "motion": { "frames": [4, 4], "fps": 1.2 }`, a fps of its own for each console (0.8–1.6), or they step together, and `"light": { "on": true, "range": 0 }`; looks `white`, `grey`, `orange`. To wake one as someone comes near, give it instead a `light` of range 0 in a zone of its own — `"light": { "range": 0, "zone": "console 1" }`, a zone a console — and `"behaviour": { "type": "switch", "trigger": "near", "reach": 3, "stay": 20, "zones": ["console 1"] }`: dark till someone comes within 3 m of it, asleep again 20 s after the last has gone, for everyone. A console and a machine hum where they stand, heard by themselves. A station's fittings (`console`, `wallpanel`, `machine`, `cargo`, `poster`, `lightbox`, `waysign`) — none whose light reaches round it — are drawn within 15 m of whoever looks, as a vehicle's inside: give a room's an object of their own | `desk` 1.2–2.4 × 0.7–0.9; `pedestal` its model's |
| `wallpanel` | `wallpanel`: `screen` (a screen of 16 by 10 in its rim, a row of keys under it), `gauges` (rows of lit tiles), `vent` (louvres in a frame) — a station's, hung on a wall, 6 cm deep, its height by its width and model; a screen's face 6 stepped through as a console's, its keys and tiles face 2, to glow; looks `white`, `grey`, `orange` | 0.5–1.6 |
| `machine` | `machine`: `generator` (a drum on its housing, a band round it, an exhaust: 1.4 × 1 × 1.6), `tank` (a tank on its base, banded, its pipes: 1.2 × 0.9 × 2.1), `rack` (a rack of eight units and their lights: 0.7 × 0.9 × 2), `reactor` (2 × 2 × 3), `servers` (a row of servers, their units lit: 2.1 × 1 × 2.2), `turbine` (on its skid: 2.8 × 1.5 × 1.8) — a station's; its strips and bands face 2, to glow, a rack's and servers' two lights a unit face 3, blinking as busy machines blink where that face wears `"pattern": { "name": "led-grid", "scale": 20, "width": 0.04, "glow": 1, "power": 3, "speed": 0.5, "show": 2, "size": 0.9, "colors": ["#59ff8a", "#ffb347"], "multicolor": true }`; looks `white`, `grey`, `yellow` | its model's |
| `cargo` | `cargo`: `crate` (banded and labelled: 1.2 × 1 × 1), `container` (ribbed, its doors at its +x end: 2.4 × 1.3 × 1.3), `canisters` (four on a pallet: 1.2 × 1 × 1.12) — a station's; a crate's label and a container's plate its face 2, a little display where it wears `"pattern": { "name": "led-grid", "scale": 16, "width": 0.04, "glow": 1, "power": 2.5, "speed": 0.3, "show": 1, "size": 0.6, "colors": ["#4da3ff", "#59ff8a"], "multicolor": true }`, lighting nothing; looks `orange`, `white`, `blue` | its model's |
| `poster` | `poster`: `orbit`, `stations`, `hangar`, `safety` — a poster of the bank's `images/objects/space-posters` in a slim frame, 2 by 3: its height by its width; hung on a wall; looks `dark`, `white`, `grey` | 0.4–1.2 |
| `lightbox` | `lightbox`: `ringed` (a ringed planet), `nebula`, `galaxy` (a spiral galaxy), `limb` (a planet's limb and its tether) — a picture of space of the bank's `images/objects/space-pictures` set back in its frame, 16 by 10, its face 6 to glow (`"emissive": 0.75`, a light of range 0); hung on a wall; looks `dark`, `white`, `grey` | 0.8–3.2 |
| `waysign` | `waysign`: `climber-left`, `climber-right`, `climber-ahead` (CLIMBER, TO THE ORBITAL STATION, its arrow to the left, to the right, ahead), `car-both`, `car-ahead` (TETHER CAR, DOWN TO EARTH, either way, ahead), `car-here` (TETHER CAR, UP TO THE STATIONS: over its doorway, no arrow), `climber-here` (CLIMBER, DOWN TO THE STATIONS), `garden-ahead` (LOUNGE, VIEWS OF THE PLANET: the stations' observation lounge) — a way sign of the space elevator's, long and low, 8 by 1: a lightbox whose picture is a cell of the bank's `images/objects/space-signs`, an arrow at the end it points to, a roundel of where it leads and its words; its face 6 to glow as a lightbox's; hung on a wall where whoever needs it looks; looks `dark`, `white`, `grey` | 1.6–4.8 |
| `seating` | `seating`: `shells` (moulded shells in a row on a beam, on two feet: as many shells as its width holds, 0.62 m wide at the least and 4 cm apart, two at the least, widened to fill it, 0.62 deep, 0.82 high; 1.28–2.6), `bench` (a padded bench, no back: 1.2–3.2 × 0.45–0.9, 0.44 high), `sofa` (a slab on a plinth, square arms, a back and loose cushions: 1.6–3.4 × 0.85–1.1, 0.74 high), `armchair` (the same for one: 0.8–1.1 × 0.8–1) — a space station's seats, technological and minimalist, each on a plinth set back under it with a strip glowing along its foot (its face 2: give it `"emissive"` and the part `"light": { "range": 0 }`, as a console's keys); sat on — a shell a place each, a bench a place every 0.66 m, a sofa and an armchair leaning back —; drawn as far as any furniture; looks `white`, `grey`, `black`, `orange` | 0.8–3.4 |

**A picture**: its look is its painting — `"look": "tivoli"`, one of the bank's paintings in the frame that suits it (catalog.json
→ `kinds`: `mondrian`, `cafe`, `cottage`, `tivoli`, `twilight`, `snow`, `kashmir`, `yosemite`, `garden`, `bath`, `bottle`, `bamboo`,
`cloud`, `oasis`, `seine`, `tiger`) — and the painting covers its canvas once, whatever its size (the import gives its face 6 the
canvas as its `scale`). Give it the painting's shape: its canvas is the picture less its frame (4.5 cm a side; a mount 10 cm; a
canvas none), so a `framed` picture of a painting of 1.1 × 0.84 m shown at 1.3 times is `"width": 1.54, "height": 1.18`. Hang it
with its back on the wall's face, its middle about 1.7 m over the floor (higher on a game's storeys of 4 m: 1.9–2.1). What dresses
a room collides with nothing: a rug walked over, a picture, a plant, a lamp, a coat rack walked through.

**What burns** — a `sconce`, a `brazier`, a `chandelier`, a `hearth`, an altar's candles — comes with its flame: a small part of its
own that its recipe stands where it burns (as a bridge stands its lamps), embers that glow, a fire over a torch, a brazier and a
hearth, and a light by night reaching 4–10 m. **Write no `light` and no `particles` on the piece**, and no `flame` part. A build's
lights are few (budget.md): eight within 30 m is fair — a furnished room (below) lights two of its flames in a great hall and one
elsewhere, and the rest only glow. What hangs — a `trophy`, a `tapestry`, a `sconce` — has its back (−y) on the wall's face and its
bottom where it hangs, as a picture; a `chandelier`'s `at` is 0.7 m under where its chain is hung.

`width` and `depth` 0 (or left out) are the type's own; one past its range is held to it. Its looks are by type
(catalog.json → `kinds`: a sofa's `linen`, `boucle`, `charcoal`, `leather`, `navy`, `olive`; a bed's `oak`, `walnut`, `white`,
`velvet`, `terracotta`, `charcoal`; a table's `oak`, `walnut`, `white`, `marble`…). **Give it no `seat`**: a sofa, an armchair, a
chair, a stool and a bed are seats where their recipe says — a place a person a sofa's width holds, the hips over its cushions,
leaning back; a bed lain on, flat on one's back, the head on its pillow and the feet to its foot, a place to each pillow —, which the import gives them; `"seat": false` makes one
that is not sat on, a `seat` of its own puts one elsewhere. What one walks round collides (its seat and its back, a bed and its
headboard, a table whole). A part's `at` is its box's middle: on a floor at height `f`, `[x, y, f + height / 2]`.

**Its variety**: five parameters, each left out where a piece is as its model has it — the same models looking different, with
no material more. Two colour it: `"fabric"`, the colour of what it is upholstered in (a sofa's, an armchair's or a chair's cover
and the cushions one sits on, a bed's padded headboard and its sheets, a rug) — `ivory`, `sand`, `ochre`, `terracotta`, `rose`,
`sage`, `teal`, `sky`, `slate`, `plum`, `graphite` —, and `"wood"`, the tone of whatever of it is dressed in a wood of the bank
(its frame, its legs, a top, fronts) — `honey`, `amber`, `chestnut`, `mahogany`, `smoke`, `ebony`. They are tints the import lays
over its look's own materials (a face's `tint`: write none yourself), so pieces that differ by them alone share one mesh and a
street of them costs nothing more. A colour is what the cloth comes out as, whatever look it is dressed in — a charcoal sofa
`sand` comes out sand, lighter than it was, a white one `slate` darker — and a tone the same on any wood; a cloth near black in a
channel (a cognac leather's blue) comes out a little short of the colour there. Its scatter cushions and its duvet stay its
look's, the accent beside the colour. Three shape it, each 0–1 with 0.5 its model's own:
`"tall"`, how tall what stands up of it is (a seat's back, a bed's headboard, a stool, a coffee or a side table, a wardrobe,
shelves, a sideboard — a sofa 0.75 to 0.99 m, a padded headboard 0.9 to 1.54); `"legs"`, how high a sofa, an armchair or a bed
stands on its feet; `"stout"`, how thick its arms, its legs and its top are. A seat's top, a mattress's and a dining table's stay
a person's. Each shape is a mesh of its own: give pieces that are to share one the same three numbers.

```json
{ "name": "sofa", "kind": "furniture", "type": "sofa", "sofa": "chaise", "width": 2.8, "depth": 1.6, "look": "boucle", "at": [0, 2, 0.425] },
{ "name": "bed", "kind": "furniture", "type": "bed", "headboard": "tufted", "width": 1.8, "look": "velvet", "at": [4, -3, 0.625] },
{ "name": "teal sofa", "kind": "furniture", "type": "sofa", "sofa": "track", "look": "linen", "fabric": "teal", "wood": "chestnut", "tall": 1, "legs": 1, "at": [8, 2, 0.493] }
```

**A furnished room** (`room`): a room furnished whole by what it is, in one part — a house of the `house` kind furnishes its own
(its `"furnished"`, above: write a room only where there is no such house, a room built of walls) —: what nobody sits on in it drawn as one mesh, seen
from as near as a piece is whatever its floor; what is sat on (a sofa, armchairs, a row of chairs at a table, a bed, a toilet, a bath,
an island's stools) parts of their own of the `furniture` kind that its recipe stands, as a house stands its doors, each with its seat;
so are its lamps, each off till someone switches it with E (`lamp`), and its mirrors, the system's: a room of 40 m² hangs a gilded one
where it would hang a framed one, a fireplace with a mantelpiece an arched one over it, 85 % as wide; a bedroom from 20 m² stands a floor
mirror leaning on its wall, from 30 m² a cheval; a reception a mirror wall to wall, up to 4 m, where a wall is bare.
Its layout is worked out from its `type`, its floor and what it is told of it — the same for every peer; `variant` chooses among the
ways it may be laid out — by a game's rules (the receptions' — `lobby`, `reception` — below): a bed between its side tables, its head to a wall; a sofa before a low table on a rug, an
armchair either side — its back to a wall, or free in a room all of glass —; a table between its rows of chairs, as many places as its floor leaves (eight, six, four) — in a room too
narrow to go round one, against a wall with a row of chairs along its open side —; a kitchen's run along
its longest wall, base units alone under a window, its tall units, an island where it is deep enough — in a room all of glass, an
island alone —; a bath, a toilet, a basin, a
shower; a desk and its chair; what is left open floor. What it is told, in its own frame (its middle at the part's, x along its width):

- `walls`: the stretches it may stand against, `[side, from, to]` — side 0 its back (−y), 1 its right (+x), 2 its front (+y), 3 its
  left (−x) —, from and to along x (back, front) or y (sides). None given: all four whole.
- `windows`: `[side, from, to, sill]` — nothing stands before one higher than its sill, a hand over it at the most (a worktop meeting
  it); no picture is hung over one.
- `ways`: `[x0, y0, x1, y1]`, where it is come into and gone out of — a doorway's landing, a side open to the next room, the floor
  beside a stair or before a lift. Wherever its pieces stand, each stays joined to every other by a way `way` m wide (1.4 at a game's
  scale, a doorway's width), clear of what stands and of its walls: the avatar and the camera behind it go through.
- `keep`: what nothing stands on (a doorway's landing, a stair's foot, before a switch); `closed`: what is not walked through either
  (a stair's well, a lift's shaft).

**A reception** (`type` `lobby`, a block of flats' entrance hall; `reception`, a hotel's lobby): laid out from what it is told as any
room, with one more word in it — **its first `ways` is its way in**, the landing behind the street door (none given: the middle of
its front). A desk faces it: a reception counter, its front turned to the way in, the floor behind it as deep as its `way` and a way
in as wide at one end of it, the floor before it as deep kept clear, a chair behind it (a seat) — in a corner or an alcove where it
has one (an alcove beside a stair), else its back to a wall, else one end against a wall and its front along the room, else free —;
in a hotel's its pigeonholes and keys or shelves against the wall behind it. A lobby, by its size, mailboxes near the way in, a bench
or a pair of armchairs, a runner, pictures, plants — a small hall the desk and little else —; a hotel's a stand of leaflets, a
luggage trolley, groups of seats on rugs about low tables (four at the most; a pair of armchairs where none fits), pictures, plants —
both a hotel's works of the bank on their walls (calm landscapes and seascapes, flowers), each a part of its own. What it stands
keeps off every one of its `ways`, a side open to an alcove too. Tell it a stair's foot as a `way` and a `keep` 2.2 m deep, a core
standing in it as `closed` with the landings before its doors as `ways` and `keep`.

**A castle's rooms** (`type` `greathall`, `solar`, `chapel`, `cookhouse`, `armoury`, `dungeon`; `height` up to 10): laid out from
what they are told as any room, in a castle's palettes — `heraldic` (dark oak, red and gold) or `azure` (dark oak, blue and steel).
A great hall: at its head — the short side farthest from where it is come into — a throne under its canopy between two braziers;
two long tables on trestles, benches along both sides of each, an aisle and a runner between them; a hearth at its foot, across
from the throne; chandeliers over the aisle; tapestries, banners, trophies of arms and torches on its walls; chests in its corners.
A solar: a four-poster, a chest at its foot, an armoire, a table and its chair, a brazier, a suit of armour, a tapestry, candles.
A chapel: an altar against its head wall — under its window, where it has one —, a lectern, a font by the way in, pews either
side of an aisle, banners. A cookhouse: a hearth with its spit and its cauldron, a long table, barrels, a chest. An armoury: racks
of spears and halberds, suits of armour, chests banded with iron, trophies. A dungeon: a cage, stocks, pallets of straw to lie on,
a barrel, a torch. What is sat or lain on (a throne, benches, a chair, a four-poster, a pallet) and each flame are parts of
their own, the room's recipe's. A keep of the `castle` kind furnishes its own (its `"furnished"`): write a castle's room only
where there is no such keep.
A room's `"edition"` (left out, 1) is which of its layouts it is laid out by: `2` stands a chapel's candles on two standing
candelabra either side of its altar, where its first hangs them on the wall over it; every other room is laid out by its second
as by its first. Give a castle's room you write `"edition": 2`.

**A premise** — a room come into from a street, a building's shop — is laid out the same, its way in its first `ways`: `type` `bar`
(a bar's counter facing the way in, its taps on it, bottles on shelves behind it and a mirror over them, a row of stools along its
front; a window bar on its glass, booths along a wall, its fruit machines — the casino's slot machine, its front one panel of its whole design, played with E
for coins as there, one from 40 m², two side by side from 100 m² —, a vending machine from 50 m², bought from with E for coins, a pinball from 70 — played with E, the bar's record on its backglass —, a jukebox from
90, an arcade cabinet from 110 — played with E —, each glowing, a pool table from 100 m² — eight-ball with E, by turns — and a
football table from 60 m² — two against two —, long tables between two rows of chairs and — large — tables in rows; its
television high on a wall, a dartboard from 60 m²), `cafe`
in zones by its size (a display counter, a row of stools along it, a menu board over the shelves behind it; a window bar on the
glass beside its way in, its stools turned to the street; booths end-on to a wall, a planter standing out at their end — a small
one a bench along a wall with its table —; a corner of armchairs, a planter by it, and, large, a sofa's corner; the rest of its
floor in rows of tables for four, then for two where room is left: however large, none of it 2.4 m from what stands; a clock across
from its way in, a mirror over its booths, shelves of cups), `restaurant` (tables between rows of chairs, four at the most, a
sideboard and a mirror over it; booths, tables for four in rows; a bar at its back where it is large, stools along it; a clock),
`office` (in bands from its way in: its desk facing the way in, a corner of armchairs to wait in and a table for two at its front; at its back,
where it is large, a table to meet at, a screen on a low unit at its end, a whiteboard by it; desks along its walls each with its
chair, a copier, bookcases; large, a corner to make coffee and its floor in rows of workstations; panels of a cold white, a clock) and `shop` — its counter and its till facing the way in, shelving side by side along its
walls and islands on its floor, by its `"trade"`: `grocer` (in bands from its way in, as a bookshop: its fruit and its greens in crates in its window; a cold wall of coolers across from its way in, glowing cold; shelving of packets and bottles along its other walls; its middle in aisles of shelves either side, 1.4 m apart; at its back, where it is large, a counter of cold meats and cheese; panels of light under its ceiling), `bakery` (a display counter, its bread
behind it, a menu board over it; its oven against the wall across from its way in, glowing — of brick in a warm palette, decks of
steel else —; baskets of bread on its walls; a coffee by its window, a window bar and tables for two laid as a café's; tables of
loaves), `books` (in bands from its way in: its walls books to the ceiling but its glass and its front; its middle in rows of bookcases, books both sides, an aisle of 1.8 m between two; tables of new books by its way in; at its back, where it is large, a corner of armchairs and tables to read at, their lamps; lights hung from its ceiling — what glows of them and of its lamps lighting nothing), `pharmacy` (its counter at its back facing the way in, its drawers of medicines behind it — the shop shelving's `drawers` —, its cross glowing green over them; shelving of what it sells along its walls; a bench to wait on and stands by its way in; aisles of shelves either side; panels of a cold white), `news` (its counter, magazines behind it; towers of postcards in its window; its walls magazines in tiers; tables of newspapers by its way in; aisles of magazines either side; panels of light), `clothes` (in bands
from its way in: its counter at its back, folded clothes behind it; its fitting rooms against the wall across from its way in, behind
curtains or doors, a tall mirror and a bench by them; its walls rails of clothes, every third shelving of folded clothes; mannequins
at its window — the only thing that stands before its glass —, tables of folded clothes and round racks behind them; its middle in
rows of rails, clothes both sides, 1.4 m apart; warm lights hung), `arcade` (a counter by its way in; arcade cabinets — one for
every 7 m² of its floor, twenty-four at the most, its three games dealt in turn —, two in five with their backs to its walls, the
rest back to back in banks across its floor with an aisle between; a drinks machine by its way in, cold panels of light at its
ceiling), and `club`: its
dance floor of lit tiles where the floor is farthest from the way in, a DJ's booth facing it from the nearest wall between two
speakers, a bar facing the way in and stools along it, sofas and their low tables along its walls, and over its floor two lasers —
each a fan of beams down from the ceiling, turning each its way — and a mirror ball, every one a part of its own with a light of
range 0: no lamp anywhere. What lights a club is its room washed in its music's light, the world clock's beat (124 a minute, a
colour a bar): its walls, its floor, its ceiling and what stands in it, in its building's box round it alone. It is dressed in its
own palette, `night` (black, steel and velvet), whatever palette it is dealt. What is sat on
is few meshes: a row of chairs or of stools is one part, a café's table and its seats one, a booth one, a workstation one — the
same piece over and over drawn at once. What hangs on its walls is the bank's works for premises by what it is — a
`restaurant`'s still lifes of food and wine, a `cafe`'s flowers, coffee, bread and pastry, a `bar`'s posters and nocturnes, an
`office`'s landscapes, maps and cityscapes, a shop's by its trade (a pharmacy's botanical plates, a bookshop's scholars and maps) —,
each a part of its own, its frame cut to its work; none twice in a room. Give it its glass as `windows` with `sill` 0: nothing but a
clothes shop's mannequins and a café's or a bar's window bar stands before it. A grocer's, a bookshop, a pharmacy and a newsagent's
hang a clock over what they sell, a bakery a menu board over its bread, a clothes shop a tall mirror; a mirror is a part of its own,
its glass the system's mirror (`effects/mirror/silvered`), on by itself as one comes within 5 m of it (Mirrors). Give a room `"floor": 1`
and its floor is its own — its look's `floor` face, a premise's, a lobby's or a reception's parquet, a hair over the building's,
whole but what is not walked —; left out, the building's floor under it. A building's floors, its porch and its balconies are
marble, never wood; what stands on its ground storey and in its flats lays its parquet itself (not a kitchen, a bathroom, a toilet).
A `lobby`, a `reception`, a `streaming` lounge, a `bar`, a `cafe` and a `restaurant` hang lights at their ceiling — warm, a globe or a
dome by its height, one to each 9 m² or so, never over what the room keeps `closed` —, each a part of its own glowing and lighting
nothing; a shop's and an office's are their trade's. By its way in each premise, a lobby and a reception stand a coat tree with its
coats and an umbrella stand; a café, a restaurant, an office, a lobby and a reception a floor vase of flowers in a corner or two; an
office's desks are laid (a notebook or a desktop computer, papers, a mug), its table to meet at with laptops; a reception — a hotel's,
and a public building's hall that is a library's, a school's or a bank's (by its `hours`; a hospital's, a police station's, a
cinema's none) — stands computers for the public along its walls, each at a desk with its chair. A building with `"ground": "shops"` and `"premises": "furnished"` stands these itself
(below): write a room of them by hand only for a shop you build of prims.

Its look is its palette, given twice, as `palette` and as `look`: `oak` (oak and linen), `walnut` (walnut and bouclé), `white` (white
and charcoal) — what is sat on in it dressed alike; a `club`'s, `night` (black, steel and velvet). Its variety is the furniture kind's five, given to the whole room: `"fabric"`
colours its rugs and what is sat on in it, `"wood"` its wood, its fronts and its seats' frames, and `"tall"`, `"legs"` and
`"stout"` shape every piece that takes them — a set that matches; a picture hangs clear over what stands under it however tall. A
house that comes furnished picks all five itself, by its `variant`. A part's `at` is its box's middle: on a floor at height `f`,
`[x, y, f + height / 2]`.

```json
{ "name": "bedroom", "kind": "room", "type": "bedroom", "palette": "walnut", "look": "walnut", "width": 5, "depth": 4.5, "height": 3.75,
  "walls": [[0, -2.5, 2.5], [1, -2.25, 2.25], [2, -2.5, 1], [3, -2.25, 2.25]], "windows": [[0, -1, 1, 0.9]],
  "ways": [[0.7, 0.85, 2.5, 2.25]], "keep": [[0.7, 0.85, 2.5, 2.25]], "at": [0, 0, 1.875] }
```

**A flat** (`"kind": "flat"`) is a floor between four walls divided into rooms and furnished, in one part: its partitions, each
with its doorways 1.4 m wide; its recipe stands each room (the room kind, furnished by what it is) and what is sat on in it.
Give it its floor — `width` from the wall its way in is in (its left, −x) to the wall farthest from it, `depth` along that wall,
`height` —, where its way in is (`door`: its middle along y, from the flat's middle) and what is in its walls, so that no
partition stands across a window and each room knows its own: `windows` `[[side, from, to, sill], …]` and `ways`
`[[side, from, to], …]` (a way onto a balcony, into a room behind) — sides 0 its back (−y), 1 its right (+x), 2 its front (+y),
3 its left; `from` and `to` along x (its back and front) or y (its sides), from its middle. It lays itself out as a house of one
storey is: 7.6 m wide or more, a living room on the wall its way in is in and behind it a row along the far wall — a bedroom, a
bathroom, bedrooms after it as its length suits (`beds`: `suits`, `1`–`3`), each with its door on the living room, the kitchen
past the row, open, a dining room past that; a living room wider than ten metres with a dining room and a lounge open to it —;
narrower, a bedroom across the end away from its way in and a bathroom beside it; small, a room to live in and its bathroom
(`beds` `none` asks that of any: a flat whose bedroom is elsewhere). `palette` (`oak`, `walnut`, `white`) and `variant` furnish
it; `cloth` 0–11 turns its rooms' cloth colours — flats alike but for it share every mesh —; `doors`: `doors` (a door to each
bathroom) or `open` — every doorway left without a door framed all the same, its frames white or black, one or the other a flat by its `variant`. Looks, its walls: `plaster`, `stucco`, `boards`, `concrete`. A building of the building kind furnishes its
own flats (`"inside": "near"`): write a flat by hand to furnish a floor you build of prims — a loft over a shop, a cabin's floor.

```json
{ "name": "flat", "kind": "flat", "look": "plaster", "palette": "oak", "width": 10.8, "depth": 15.5, "height": 3.75, "door": 0.8,
  "windows": [[1, -5.7, -3.8, 0.9], [1, -1, 1, 0.9], [1, 3.8, 5.7, 0.9], [0, -3.4, -1.4, 0.9], [2, -3.4, -1.4, 0.9]], "at": [0, 0, 1.875] }
```

A kind's uvs are in metres: its material lies at real size on every face. A kind whose mesh
depends on its size (door, window, roof, fence, arch, column, bevel) makes a mesh for each size
used: give alike parts the same size and they share it.

### Materials by use

Every material is real size: leave `scale` out and it tiles as it is in life. In catalog.json →
`materials`, each has its `uses` (wall, floor, roof, ground, road, fence, railing, furniture,
window, ceiling), its tile's `size` in metres, its average `color`, `metal` and its `look` (cut-out,
see-through, glows, moves); `categories` group them. Pick by role, then by colour:

| Role | Where to look |
|---|---|
| Walls | `masonry/brick`, `masonry/stone-blocks`, `masonry/rubble`, `plaster/plaster`, `plaster/concrete`, `wood/siding`, `wood/logs`; whole shop fronts `facade/facade` |
| Roofs | `roofing/tiles` (clay), `roofing/slate`, `roofing/thatch`; `metal/corrugated` for sheds |
| Floors inside | `wood/floor`, `paving/tiles`, `paving/stone`; rugs `fabric/carpet` |
| Squares, paths, lanes | `paving/cobblestone`, `paving/pavers`, `paving/stone`; tracks `ground/gravel`, `ground/soil`; roads `paving/asphalt`, `paving/roads` |
| Ground cover | `ground/grass`, `ground/sand`, `ground/rock`, `ground/leaves`, `ground/snow` |
| Wood: doors, frames, beams, furniture | `wood/planks`, `wood/painted`, `wood/panel`; seats `fabric/leather`, `fabric/wicker`, cushions `fabric/cloth` |
| Metal | `metal/bare`, `metal/painted`, `metal/rusted`, `metal/sheet` (with `metal`): lamp posts, railings, hinges, a bell |
| Glass | `glass/clear`, `glass/textured`, `glass/leaded` (`look`: see-through): small panes only |
| Water, lava | `effects/water`, `effects/lava` (`look`: moves, glows): a pond's surface, a fountain's basin, a forge |
| Portals | `effects/portal` (`look`: glows, moves): a gate's event horizon, one pool of light to a tile — its `scale` the disc's diameter |
| Mirrors | `effects/mirror` (`look`: mirrors): `silvered`, `antique` (foxed, hazed) — a bathroom's or a hall's glass, a wardrobe's door, a dancing room's wall: on the one face that looks into the room (below, Mirrors) |
| Fences, grates, nets | `openwork/fence`, `openwork/grate`, `openwork/net` (`look`: cut-out) |

Grep the catalog — `grep '"uses":\["roof"' catalog.json`, `grep -i thatch catalog.json` — and keep
to one or two materials a role across a whole build.

### Surface

```json
"material": "plaster/plaster/painted-plaster-005",
"surface": { "offset": [0.3, 0], "rotation": 90,
             "faces": { "0": { "texture": "roofing/tiles/clay-roof-tiles-03" }, "2": { "texture": "glass/clear/old", "emissive": 0.2 } } }
```

| Field (the part's, or a face's in `faces`) | |
|---|---|
| `texture` | A bank id; `material` is the part's |
| `scale` | `[u, v]` m a tile spans; leave it out: the bank's real size |
| `rotation` | ° the texture turns on the face |
| `skew` | ° its v leans off square to its u: a tile laid as a parallelogram (a corner where two roads meet at 80°); leave it out: square |
| `offset` | `[u, v]` fraction of a tile it slides: vary it so that alike parts do not repeat (logs, stones, planks) |
| `opacity` | 0–1: below 1 the face is seen through (expensive: a pass of its own) |
| `emissive` | 0–1: lights itself, its colour as bright again whatever lights it (≈ Second Life's full bright) |
| `glow` | 0–1: a halo round it |
| `gloss` | 0–1: polished, 1 a mirror |
| `metal` | 0–1: how metallic at least |
| `reflect` | 0–1: how much it mirrors whatever its colour |
| `matte` | 0–1: how much less it mirrors; 1 nothing at all — no sky, no sun's highlight, no lamp's glint, glass as clear edge-on as head-on |
| `motion` | how its texture moves: `{ "scroll": [u, v] }` repeats a second along u and v (±10); `{ "spin": n }` n turns a second; `{ "frames": [columns, rows], "fps": 10, "bounce": true }` a flipbook of the image's cells (up to 64 each way, 0–60 a second, `bounce` back and forth). Its clock turns every hour: a scroll of whole repeats an hour never steps |
| `media` | A video, a GIF or a sticker across the face, by its address (below, Media) |
| `page` | `{ "html": "…", "data": { … } }`: a page of its own on the face (below, Pages) |
| `pattern` | `{ "name": "tesla", "scale": 2, "width": 0.06, "glow": 0.5, "power": 3, "speed": 1, "colors": ["#00e5ff", "#ff2bd6"], "multicolor": true, "crackle": 30 }`: lines, cells or glows worked out on the face, most moving — `name` one of forty: `grid`, `hex`, `circuit`, `pulse-grid`, `plasma`, `scan`, `matrix`, `glitch`, `dots`, `stripes`, `plaid`, `tesla`, `dna`, `reactor`, `fire`, `ember`, `fluid`, `vein`, `shockwave`, `heartbeat`, `stargate`, `firefly`, `rune`, `pcb-trace`, `warp`, `synapses`, `nano`, `radar`, `sonar`, `dot-wave`, `dot-orbit`, `ic-chip`, `bus-line`, `motherboard`, `led-grid`, `signal`, `particles`, `p2p-mesh`, `fluid-plus`, `lava-flow` (what each looks like, and its own numbers with their ranges: catalog.json, `patterns`); every pattern's `scale` cells a metre (0.25–20), `width` a line's share of its cell (0.01–0.3), `glow` how much its lines light themselves and `power` how bright (0–1, 0.5–10), `speed` (0–5), `background` how much of the face itself shows between its lines (0–1: 0 the pattern alone, what is behind seen through), its colours `#rrggbb`; its own numbers — up to three, by name, as tesla's `bolts`, `reach`, `crackle` — another pattern's dropped; each left out at its default. Its lines lie at their size on the face whatever the part's — a reactor, a radar, a stargate or a warp round the face's middle, fire rising from its foot —; over a face's colour, or on a textured face in its tiles |
| `faces` | `{ "<face>": { …any of the above } }` by face number (0–8); a face's own wins |

How a texture runs: a box's top and bottom run u along its x; its four sides run u level and v up;
a cylinder's side runs u round and v along its axis. Boards along a piece lying along y:
`faces: { "0": { "rotation": 90 } }`; upright boards on a side: `rotation: 90`. The tile is laid
from each face's centre: to run courses on across the boxes of one wall, slide each box's long faces
by its centre's place along the wall and up it, in tiles (`offset`).

The bank's own effects come with the material: glass and water seen through, water rippling,
lava glowing and flowing, a portal's pool of light rippling out from its middle, fences and grates
cut out (catalog `look`).

#### Mirrors

A face of `effects/mirror` shows what stands before it as a mirror does: the avatars, and what is built 5 m before
it. Put it on one flat face, the one looking into the room, the rest of the part a frame's or a wall's material (a
box's face 1, −y, as below); a disc's top (a cylinder's face 0) does too, a curved face does not. Keep its face 1–2 cm
proud of the wall behind it, never level with it, and a few millimetres of frame round it. The terrain, plants and
water are not in it: past a window or a door it shows the sky and the ground's colour.

```json
{ "name": "hall mirror", "shape": "cube", "at": [0, 2.98, 1.45], "size": [1.2, 0.04, 1.8],
  "material": "wood/planks/oak-veneer-03", "surface": { "faces": { "1": { "texture": "effects/mirror/silvered" } } } }
```

What it shows and when is its face's `mirror` (or the prim's surface's, for all its mirror faces), each optional:

| Field | |
|---|---|
| `reflects` | `"near"` (default): the avatars and what is built within 5 m before it; `"avatars"`: the avatars alone, the room behind them the surroundings as metal shows them |
| `on` | `"near"` (default): by itself while one stands within `radius` and it is in view; `"click"`: switched by a click on it; `"aim"`: aimed at within reach, as a vehicle is — the hint, then E or a click. Each viewer for themself |
| `radius` | 2–30 m (default 6): how near one stands for it to come on by itself |

Or the Media palette's own: a live mirror, `"live": { "type": "mirror", "face": 1, "look": "antique", "on": "aim" }`
(below, Live media) — its face wears the bank's mirror of its `look` (`silvered`, `antique`) with those settings.
However many mirrors there are, one at a time shows what stands before it: of those on, the one taking most of the
screen; the others mirror the surroundings as metal does.

#### Media: videos, GIFs and stickers on a face

A face shows a video or an animated picture by its address — a screen, a sign, a sticker on a wall —
with `media` in its surface. Only the address goes into the build: every browser that shows it fetches
the file itself, so nothing of it travels between people.

```json
{ "name": "board", "shape": "cube", "at": [0, 0, 1.9], "size": [2, 0.03, 2], "material": "metal/painted/metal-029",
  "surface": { "faces": { "3": { "media": { "url": "https://media4.giphy.com/media/…/giphy.webp", "autoplay": true, "loop": true, "since": 1793145600000 } } } } }
```

| Field | |
|---|---|
| `url` | An https address, 512 characters at most: a video (MP4, WebM) or an animated picture — told by its ending: `.webp`, `.gif`, `.png`, `.apng`, `.avif` |
| `autoplay` | `true`: plays by itself where its host is trusted (GIPHY's) or for its owner; anyone else starts it once with a click (▶) |
| `loop` | `true`: starts again at its end |
| `since` | When it began, ms since 1970: every person sees the same frame at the same time |
| `volume` | 0–1, a video's sound, heard from its face |
| `playing` | `false`: stopped where it is |

- **A GIF is its MP4**: the lightest file, played as a video. **A sticker is its animated WebP**: it
  keeps its transparency and is cut out where it is clear; a sticker's MP4 has none and comes on
  white. Never a GIF's `.gif`: heavier (one sticker: GIF 1.09 MB, WebP 615 KB, MP4 105 KB) and 256
  colours.
- **From GIPHY**: in the editor, Materials → GIPHY (GIFs or Stickers, searched, one click). For a
  build file, GIPHY's search API — `https://api.giphy.com/v1/gifs/search` or
  `https://api.giphy.com/v1/stickers/search`, with `api_key`, `q` and `rating=g` — and of each result
  `images.original.mp4` for a GIF and `images.original.webp` for a sticker, with
  `images.original.width` and `height` for its proportions. Use the address as GIPHY gives it:
  never rewritten, copied or proxied.
- **Give the face the file's proportions**: the frame covers the face whole, so 480 × 270 wants a
  16:9 face and 480 × 480 a square one. It reads as it is seen from in front of the face: upright,
  not mirrored. A box shows it on its front (+y) as face 3 and on its back (−y) as face 1.
- **Only the faces that need it**: the 8 nearest faces with media are shown at once, 4 videos at
  most among them. The rest show their own material (a video's face) or nothing (a picture's) until
  they are among the nearest. `media` on a whole surface takes all six faces of a box.
- **Light**: a video lights itself and a little round it. A picture is lit as its face is (dark at
  night) and casts no shadow.
- **Distance**: it plays within 30 m, when on screen at least 64 px tall.
- **Safari**: it has no `ImageDecoder` yet, so a sticker shows its first frame there, still.

#### Live media: a voice zone, a screen, a file drop, a mirror

A prim may carry a live module, people's own media peer to peer for whoever comes near — `"live": { "type": "voice" }`
(whoever stands within `radius` m hears the others on air), `{ "type": "screen", "face": 3 }` (that face shows a
camera or a screen someone shares), `{ "type": "drop" }` (a file dropped on it reaches everyone near, or with
`"to": "owner"` its owner alone). Each takes `"who": "anyone" | "owner" | "stage"` (who goes on air — `stage`: only those
standing within its `stage` m, 1–30, the rest listening; the audience raises a hand and is brought onto it), `radius` (m) and
`quality` (voice kb/s, a screen's height in px, a drop's largest file in MB); a screen also `fps`. Values are held
to their ranges. Put a screen on a thin panel facing where people stand; a received screen counts as a video
(4 play at once). Nothing to stream is in the file: people bring it. And `{ "type": "mirror" }`: its `face` (3, +y, by
default) a mirror of the bank's `look` — `reflects`, `on` and `radius` as above, Mirrors —, nothing on the wire.

Two pieces come with theirs, nothing to write: a bar's television (the furniture kind's `bartv`) is a screen on its glass —
whoever is signed in near it may go on air on it — E, «Live…», a screen or a camera —, seen by everyone within 15 m of it who sees it, its sound heard from where it hangs —, and a phone box (the
street kind's `phonebox`) calls another player from inside it: E, and the camera goes to its telephone, «Call…» listed on it —
anyone on the planet —, the two hearing each other alone. Hang the television where a bar's people see it; stand the box on a
pavement, its open front to it, and leave its inside clear: its telephone is on its back wall, 1.05–1.45 m up.

#### Pages: HTML on a face

A sign, a menu, a board of scores, a vote, a guestbook: HTML and CSS of its own, 8,192 characters at
most, drawn by each viewer's browser into the face's texture, lit as the face is and the same for
everyone — in the editor, Materials → Page (its Example to start from); in a build file, `page` in its
surface. Give it to one face (a board's front), not a whole box.

- **Size**: it is laid out in its face's own shape — a 1.6 × 0.9 m face is a 1024 × 576 px page —,
  so size what is in it in `cqw` and `cqh` (`vw` and `vh` become those). Its `body` is the page.
- **Data**: `data` holds what its `{{name}}`s show, as text.
- **Shown**: as far as builds are drawn. The eight nearest faces with a page or media, within 30 m and
  at least 64 px tall on screen, are drawn as they change — a page's drawings 2 % of the GPU at most.
  Every other page — farther, smaller, past those eight — shows still: its last drawing made smaller
  once and mipmapped, drawn again when it changes at most once a second, 32 at once, the nearest. Media
  past the eight shows nothing till nearer.
- **Used as a page is**: a click lands on what is drawn under it. A field (text, search, number, a
  `textarea`) takes the keyboard — nothing typed moves the avatar, Esc lets it go —, a box or a radio
  is ticked, a slider slid, a `<details>` opened, a link to an `#id` of its own brings it into view;
  the wheel scrolls what scrolls. All that is each viewer's own, as on a web page. Its text is never
  selected — a drag over it turns the view; a page's `user-select` is left out —, a field's within itself.
- **Nothing runs, comes from elsewhere or is filled in**: its own `<script>`s never run, nor handlers;
  no links to elsewhere, no `url()`, images only as `data:` URLs, no `@media`, `@font-face` or
  `@import`, no CSS animations, nothing that blurs (`backdrop-filter`, a filter's `blur()` or
  `drop-shadow()`). No password, file or submit field and no `select`; an `email`, `tel` or `url`
  field is typed as text, and only a box or a radio keeps its `name` (it groups them).
- **Charts**: `<chart type="bar" data='{"Mon":12,"Tue":8}' colors="#fca311 #3a86ff">` — `type`
  bar, line, area, pie, gauge or graph; `data` a JSON object of labels and numbers, 32 at most (a gauge
  takes `value`, `min` and `max`, 0–100 unless said; a graph `{"nodes":[{"id":"a","label":"Alice",
  "group":"relay"}],"links":[{"source":"a","target":"b"}]}`, 200 nodes and 400 links at most, coloured by
  group or a node's own `color`, laid out by OVGrid); `colors` hex, by space or comma. OVGrid draws it as SVG
  in the page's colour and font, sized by the page's CSS — `chart { width: 90cqw; height: 60cqh }` — (16:9 of
  its width unless said). Fill its
  numbers from the page's `data` — `data='{"Yes": {{yes}}, "No": {{no}}}'` — and the script that keeps
  them changes the chart for everyone. No chart library or script of its own: none would run.
  New data eases in by itself, 0.3 s: each bar, point, slice and the gauge's needle from its old value to its
  new by its label, a graph's nodes by their id to their new places, what comes in growing and what goes
  shrinking. Keep the labels and ids the same from one change to the next, and data that changes every
  second animates smoothly; new labels each time only come and go.
- **Actions — counting, signing, voting with no script**: a few verbs in its attributes that OVGrid
  does, each click the clicker's own entry, signed by them and theirs alone, the same for everyone.
  `data-on-click` on what is clicked — or on what holds it: `add visits 1` (a sum), `set vote day` (a
  choice), `toggle like` (on or off), `push book name` (a line: what is typed in the field whose `id` is
  `name`), `remove book` (one's own entry gone). `data-show` on what shows it: `visits` (the total; a
  choice's — how many chose —, a toggle's — how many have it on —, a list's — its lines), `vote.day` (how
  many chose `day`), `book.last` (who was last: the name they go by and their address, shortened),
  `book.when` (when, in each viewer's hours). A list of what was written, newest first, with who and when
  — `<list data-show="book" data-limit="8"></list>`, styled by the page's CSS as `list` and `list p`.
  One entry a name a person: a vote changed, not added; a person's last 20 lines. Names letters, digits,
  `.`, `-`, `_`, 32 at most; a choice 64 characters, a line 256; 16 names a page. Only whoever is signed in
  acts, a person's writes one a second at most — what they do between shows at once and goes with the
  next: each entry is a node of the world's graph. A page may have both: its actions, and a script for
  what they cannot say.
- **Cards that move — a kanban, notes on a board**: `data-drag="report"` on what may be moved,
  `data-zone="done"` on where it may go. Walking, one presses it within reach, holds it and moves the
  pointer: let go over a zone, it goes into it, else it stays where it was let go — for everyone, the
  latest move winning, as any action (`set report done`). Give each card a name of its own; style zones and
  cards in the page's CSS.

```html
<div class="zone" data-zone="todo"><div class="card" data-drag="report">Write the report</div></div>
<div class="zone" data-zone="doing"></div><div class="zone" data-zone="done"></div>
```
- **What people add — notes, cards, things to do**: the lines of a `<list>` are items anyone who writes
  on the page adds (`push`). `<list data-show="cards" data-drag>` lets anyone move them — into a
  `data-zone`, or anywhere on the page —; `<list data-show="todos" data-check>` lets anyone tick them done
  and back with a click. Each line says where it is, `data-state="done"`, for the page's CSS:
  `list p[data-state="done"] { text-decoration: line-through }`. A kanban:

```html
<input id="card" placeholder="A new card"><button data-on-click="push cards card">Add a card</button>
<section data-zone="todo"><h2>To do</h2><list data-show="cards" data-drag></list></section>
<section data-zone="doing"><h2>Doing</h2></section><section data-zone="done"><h2>Done</h2></section>
```
  In the editor, the Boards icon places a Notes board, a To-do list, a Kanban, a Vote or a Drawing board
  in one click, ready to use.
- **Drawing**: `<drawing data-show="ink"></drawing>` — OVGrid fills it with what everyone drew, pens of
  four colours and an eraser at its top left, and a Clear for the board's owner; walking, one presses on it,
  holds and moves the pointer. Size it in the page's CSS (`drawing { width: 96cqw; height: 92cqh; aspect-ratio:
  auto }`), white unless its `background` says. `data-owner` on any element shows it to the page's owner alone.
- **Who writes on it, and what stays — its owner's**: `"writers": "owner"` in the page (only its owner, a
  notice board), or a list of addresses (a class: those and its owner), or none (everyone signed in) —
  also set in the Page tab, which adds everyone near with one click. Its owner hides a line, shows the
  hidden again or clears a name for everyone from the Page tab; `data-on-click="clear book"` in the page
  does the same, for its owner alone.

```html
<button data-on-click="add visits 1">I was here · <b data-show="visits"></b></button>
<input id="name" placeholder="Your name"><button data-on-click="push book name">Sign</button>
<p>Last: <span data-show="book.last"></span> at <span data-show="book.when"></span></p>
<list data-show="book" data-limit="8"></list>
<button data-on-click="set vote day">Day · <b data-show="vote.day"></b></button><button data-on-click="set vote night">Night · <b data-show="vote.night"></b></button>
<button data-on-click="clear book">Clear the book</button>
```

```json
"page": { "html": "…", "writers": ["0x3546d4ba0ac3bfdea3f1511f82a078dddb3f4931", "0x8089c0480139d85d82c1e20eef08a77ef8cd7dec"] }
```
- **Drawn through an effect** — OVGrid's own, no shader code in the page: `"effect": { "name": "crt" }` in
  the page, one of `liquid-glass` (a glass lens where the pointer is), `elastic-bulge` (the page bulging at
  the pointer), `chromatic` (an RGB split round the pointer), `crt`, `glitch`, `vhs`, `halftone`, `ascii`;
  `intensity` (0–3), `speed` (0–4), `size` (0.25–4) and `color` (`#rrggbb`, multiplying its own tint)
  each 1, or white, as on html-in-canvas.dev — their cells, dots, scanlines and splits as large on screen at
  any distance as on the site at full screen. Also in the editor's Page tab. For a sign that should stand
  out — a CRT clock, a retro arcade board —, not on every page.
- **By night**: give its face `emissive: 1` and it lights itself, white round it, as a sign does — the
  editor's Page tab does so when it makes one; leave it off for a page lit only as its face is.
- **What it does for everyone is the part's `script`** (effects.md): a click is heard with `target`,
  the `id` of the element it fell on, and `values`, the page's fields as the clicker had them — by
  `id`, a box's or a radio's by its `name`, 16 at most, text 256 characters at most. The script keeps
  the page's `data` for everyone:

```json
{ "name": "vote", "shape": "cube", "at": [0, 0, 1.9], "size": [2.4, 0.04, 1.35], "material": "metal/painted/metal-029",
  "surface": { "faces": { "3": { "page": { "data": { "yes": 0 },
    "html": "<style>body { background: #14213d; color: #fff; font: 12cqh system-ui; text-align: center } button { font: inherit }</style><button id=\"yes\">Yes · {{yes}}</button>" } } } },
  "script": "on('click', ({ target }) => { if (target === 'yes') keep({ surface: { faces: { 3: { page: { data: { yes: (get().surface.faces[3].page.data.yes ?? 0) + 1 } } } } } }) })" }
```

A guestbook's script reads what was typed — an `<input id="guest">` and a `<button id="sign">`, its
`{{last}}` the last name signed:

```js
on('click', ({ target, values }) => { if (target === 'sign' && values?.guest) keep({ surface: { faces: { 3: { page: { data: { last: values.guest } } } } } }) })
```

### Light

```json
"light": { "on": "night", "range": 7, "color": [1, 0.72, 0.42], "intensity": 0.9, "cone": { "angle": 60, "softness": 0.4 }, "flicker": 0 }
```

- Without `light`, a part whose faces emit (`emissive`, or a bank material that glows) lights what
  is round it by itself: its colour, as bright as its brightest face, as far as its area says.
- `on`: `true` (default), `false` (off: its emission and glow off too — a lamp switched off), or
  `"night"` (on once the sun has set where it is, its emission with it).
- `range`: m, 0–10 (held to 10). `0`: it lights nothing round it but still glows — a lantern for
  looks, a strip of light, at no light's cost. On at night (`"night"`) or in a `zone`, such a light
  still comes on and goes off as the others do and follows its zone's switches: an LED strip on a
  switch.
- `color` linear RGB, `intensity` 0–1; `cone`: a spot down the part's own −z, `angle` half its
  width 1–90°, `softness` 0–1; `flicker` 0–1, a flame's.
- `zone`: the name its object's light switches switch it by (lower case, up to 32 characters): a
  room's (`"salon"`), a deck's. A light in no zone is never switched by hand: a navigation light, a
  lantern for looks. See *Lights on switches, by zone* below.
- `outdoors`: `true` for a lamp out of doors lighting the ground — a porch's, a lamp by a door —
  on an object with rooms: it keeps its own light; of all of them the one nearest the eye lights the
  ground, the rest glow, and it never takes the place of one of its rooms' lamps. A build's lamps out of
  doors count as one light in its budget, whatever their number (budget.md).
- Switched on with nothing emitting, a part is a lamp of its own: white, 1, 10 m unless it says.
- **Walls stop a light when they are parts of its own object**: a lamp in a room is a part of the
  house's object. Glass lets it through. Keep a lamp outside short of other buildings' rooms.
- **A lamp's own fixture lets its light through**: its own part, and any part no larger than a
  metre that holds it — a lantern's globe, its cage. Keep a cage in its light's part or in one of
  its own: gathered with the post into a larger part, it closes round the light as walls do, and a
  light walled in stays lit by day, where one in the open fades out as the sun rises.

### Collisions and behaviours

Everything is solid and drawn unless it says otherwise. The avatar is a capsule 1.8 m tall and
0.6 m wide: it steps up 0.3 m and stands on slopes to 50°. Kinds bring colliders of their own;
prims collide as their mesh, its hull when convex.

- `"phantom": true` — drawn, walked through: curtains, hanging leaves, light beams, water to wade in.
- `"collisionOnly": true` — bumped into, not drawn (faintly, in build mode): an invisible wall, a
  smooth ramp over stairs, a rail round a roof. One or the other, never both.
- **What a hand holds** (E, «Hold on»: one stands beside it, a hand round it — raised over a strap, at one's side on a rail —, carried
  with it as a seated rider is, and lets go with E, a step or a jump): what these kinds draw, nothing more — a coach's straps, its
  poles and its rails under its ceiling; a `stairs`' handrails; a `fence`'s top rail; a `street` `railing` and a `lifeguard` tower's
  rail; a `bridge`'s railings of logs, of rope, of steel (none of a stone parapet or a clapper); a `building`'s balconies and the glass
  along its stair's well; a `house`'s rails' caps and a log cabin's porch rails; a `hall`'s rails of glass; a `ride` `stand`'s ramp's
  handrails. Held from 0.86 to 2.1 m over the floor. A rail of one's own prims — or a part of a kind that declares none of these, a
  `solid`, a `column` — is held where it is marked `"hold": true`: along its
  top over its longer side, the middle of a bar as thick as it is across under its top face — a railing's panel, a handrail's bar
  —; upright, both its other sides under a quarter of its height, along its height — a pole, a post. A city's rails are so from its
  `45`.
- `"climbable": true` — walked into, a wall of it as steep as a rock face (52° or more) is climbed
  as one is: W up, S down, A and D along it and round its corners, over its top: a climbing wall, a
  ladder's face, a cliff that is built. Everything else stops the avatar as a wall does.
- `"bouncy": true` — whoever lands on it is thrown back up, 80 % as hard as they came down, 3 m high
  at most: a trampoline, a bouncy castle's floor. Or how: `{ "trigger": "step", "height": 6, "give": 80,
  "along": "own" }` — `trigger` `"landing"` (the default) or `"step"`, thrown as soon as stepped on (a
  jump pad); `height` 0.5–30 m, stepped on, that high every time; `give` 0–100 % of a landing given back
  (100: as high each time); `along` `"up"` or `"own"`, along its own up, so that tilted it throws one
  across (a launch pad). Either goes with any of the above.
- `"behaviour": { "type": …, …parameters }` — what it does by itself, the same for every peer
  whether its owner is there or not; on a prim, on an object (in `objects`) or on a clone. Every
  type, its parameters with their ranges and defaults: catalog.json → `behaviours`.

  | Type | Does | Parameters |
  |---|---|---|
  | `door` | swings open and shuts by itself; a `door` kind opens its own leaf, up to 110° | `angle`, `hinge`, `trigger` — `"click"` (within 5 m), `"near"` (someone within `reach` m; it shuts once all have gone) or `"both"` — `reach` (m, 2.5), `time`, `stay` (s after a click; 0: until clicked again); prims only |
  | `slide` | slides aside and back by itself: a sliding door, a window, a hatch; a train's door, at its stops | `x`, `y`, `z` (m, its own axes), `trigger` — a door's three, or `"stops"`: a part of an object that follows a route opens once its vehicle has come to a stop it waits at and shuts before it sets off, by the world's clock, the same for everyone —, `reach`, `time`, `stay` |
  | `indicator` | a part of an object that follows a route showing its stops — a train's `fittings` (the `coach` kind) —: the one it goes to next or stands at, by the world's clock, the same for everyone; on no route, in no service. Its recipe stands it: write it yourself only for fittings of your own | none |
  | `spin` | turns round its own z all the time: a sign, a windmill's sails, a carousel | `speed` (°/s) |
  | `crane` | a piece of a tower crane at work, by the world's clock: its hook down, a load taken up, its jib slewed, its load set down, a rest; a cycle each way | `index` (a length of its rope; any other piece 0) |
  | `bounce` | hops along its own z and falls back, over and over, as a ball does: a ball, a toy, a sign that jumps | `height` (m, 0.05–20) |
  | `move` | goes to a point and back, waiting at either end: an elevator, a ferry, a platform | `x`, `y` (m, ±64), `z` (m, −64 to 100 km), `speed` (m/s), `ease` (`"smooth"`, the default: eased over its whole way, `speed` its average; `"accel"`: speeding up at `accel` and slowing down at `decel`, m/s² — over speed² / (2 × either) m — `speed` its fastest), `wait` (s); `fall` (m/s², 0.5–30): its way back a fall, speeding up that fast as far as that gets it and caught at `caught` (m/s², 20 unless said) into where it is kept — a drop tower's ring; `every` (s): its round exactly that long, the rest waited where it is kept |
  | `call` | on a click, brings what goes and comes back near it down where it is kept at once, to set off again from there: a call button by a platform; a `lift` near it, to its stop nearest the button | `reach` (m, 8: how near it what it calls is kept) |
  | `lift` | goes from stop to stop up and down its frame on a click — on it, or on a call button by a stop — and waits there till it is called again: a platform lift, an elevator; the parts of an object whose lift has the same `group` go as one (a platform, its rails, its buttons); those that are its doors slide open while it stands at a stop and shut before it goes, and those that stay at a landing do not go with it; a part of the `lift` kind that shows it — a `display`, a car's `panel` — is drawn showing where it is, the way it goes and where it was sent, the same for everyone by the world's clock: `"button": "none"` and its `landing` for a display at a landing, no `landing` for one that goes with it; every lift — a part of the `lift` kind, a part a lift moves or keeps at its landing, every part of an object that is a lift — is drawn matte, mirroring nothing, its bank metals painted (steel a grey paint, black a dark one, brass a yellow one), whatever its parts' surfaces say | `stops` (up to 31, m up its frame from where it is kept, below 0 down: a floor each), `speed` (m/s, 0.8; up to 8,000 — a space elevator's climber —, at its speed within 30 s), `ease` (`"accel"`, the default: speeding up and slowing down as an elevator; `"smooth"`: as a maglev — up to its `speed` over `ramp` s, its push growing from nothing and back to nothing, no jolt, on at it, down from it over `ramp` s into its stop: its way `ramp` s longer than at its speed), `ramp` (s, 5, 0.5–60: a maglev's seconds up to its speed and down from it), `group` (a name its parts share), `button` (`"none"`: a click on it does nothing — its floor, its rails —; `"next"`, the default: on to its next stop, back from either end — one button for down and up —; `"stop"`: to its `stop`, 0 where it is kept — a button a floor; `"panel"`: a car's panel of the `lift` kind, to the stop of the button clicked on it), `door` (m: a door of the lift — how far it slides along its own x from shut to open; open while the lift stands at a stop, a second to shut before it goes and to open once it is there; write the part where it stands while the lift is where it is kept — its car's own and the first landing's open, the others' shut), `landing` (−1, the default: it goes with the lift; 0 and up: it stays at that stop of the lift — a landing's door, open only while the lift stands there, which with `"button": "stop"` and that `stop` calls it there on a click). On an object, the object itself goes and heads its group: its parts of the group — its doors, its button — ride it, its other parts with it as ever, and the landings of its group of any other object beside its way (within 32 m of a stop and of its axis; its rings all along its way, up to 32 m past either end) go with it: a space elevator's climber, its stations' doors and call buttons on places of their own; what stands along such an object's way — a line in lengths up it, a station where it stops — is in sight as far as anything is drawn (4 km to its nearest side), whatever the draw distance, so that nothing comes and goes beside it as it goes by at thousands of metres a second. It is heard by itself, nothing to write: its drive from its car, the louder and the higher the faster it goes, a chime as it comes to a stop and its doors open — none with no doors —, its doors as sliding doors are, a click where a button is pressed |
  | `switch` | switches its object's lights in its zones, for everyone: on a click on or off — a switch by a room's door, one for a floor, one for every light — or, `"near"`, a presence detector: on while someone stands under it on its floor, off once all have gone; prims only | `zones` (a list of zone names, or `"all"`: every light of its object in a zone), `trigger` (`"click"`, the default; `"near"`; `"both"`), `reach` (m, 4: how far across under it a presence detector senses), `stay` (s, 30: how long its lights stay on once all have gone) |
  | `belt` | carries whoever stands on it along its own y: an escalator, a walkway — its plates seen going its way by its top's `motion` (Surface): on a box's top, `{ "scroll": [0, s] }`, `s` its speed over its texture's repeat in metres — a space elevator's walkways' `[0, 1.25]`, 1.25 m/s over plates a metre apart | `speed` (m/s) |
  | `swing` | swings to and fro about the middle of its top — or of its foot —, along its own x, while someone sits on it — a swing's seat on its chains, a spring rocker's animal on its spring: under way as they sit, higher swing by swing, lower once they are up till it is still; as a pendulum as long as it is tall or as often as `period` says, by the world's clock: everyone sees it swing. Give it a `seat`; the street kind's `swing` and `rocker` stand theirs with it; prims only | `angle` (°, 5–60, 30: how far it swings out either way), `about` (`"top"`, the default; `"foot"`; `"middle"`: a see-saw's beam on its axle), `period` (s, 0–6: out and back; 0, as a pendulum as long as it is tall) |
  | `chute` | carries whoever sits on it once along its points, a point every `step` s from where it is kept: under way as they sit, held at its last point while they still do, back where it is kept once nobody does; each page from when it saw them sit — a slide's rider, up its ladder and down its chute. Give it a `seat`; the street kind's `slide` stands its rider with it; prims only | `points` (up to 160, `[x, y, z]` m in its own frame, the same point again where it stands still a while), `step` (s, 0.02–1, 0.05: from one point to the next) |
  | `shutter` | a `shutter` kind's part, rolled up as its business opens and down as it closes by its use's hours in the world's day where it stands (a bakery 7–14 and 17–21, a bar 8–1, a club 23–6, a hospital never shut…) and by its week on the world's calendar (on Sundays most shops shut — a bakery and a newsagent's open their mornings, a café from eight, a restaurant for a long lunch —; a bookshop, a grocer's, a post office and a library a half day on Saturdays; offices, schools and banks shut at weekends; bars and arcades till three on Friday and Saturday nights; a club open Wednesday to Saturday nights alone; a cinema from noon at weekends; a museum shut on Mondays; a market's hall open on its day, Thursday), over 8 s, the same for every peer; what is shut is dark inside, its lamps and its sign off, and down it is a wall from its street (whoever is inside walks out through it) | `use` — `cafe`, `bakery`, `books`, `pharmacy`, `bar`, `market` (a grocer's), `restaurant`, `fashion`, `news`, `office`, `club`, `post`, `supermarket`, `museum`, `mall`, `market hall`, `fuel`, `hospital`, `school`, `library`, `police`, `bank`, `cinema`, `hotel`, `arcade` |
  | `passage` | a click on it, or E, takes whoever aims at it in or out, standing: from outside its object to its place inside — into a vehicle by a click on its hull —, from inside out across its thinnest side onto what is there — out by its door; inside its object is within the box round its solid parts' middles | `way` (`"both"`, the default; `"in"`: only in, its hull; `"out"`: only out), `x`, `y`, `z` (m, in its object's frame: where one stands going in, on its floor), `depth` (m, 1: how far past it one stands going out) |
  | `route` | goes through its points on a smooth curve, round and on again or there and back, stopping a while at each if asked: a boat on a tour, a train on its line | `points` (up to 64, `[x, y, z]` m in its own frame — or `[x, y, z, hx, hy, hz]`, gone through along its handle, leaving towards its tip; `[x, y, z, 0, 0, 0]` a corner, where it slows to a stop and turns), `speed` (m/s), `stop` (s), `at` (`"each"`: stops at every point; `"ends"`: only where it is kept and, there and back, at its last), `calls` (the points it stops at in the place of either, by their number — `[2, 5, [7, 20]]`: its second and its fifth as long as `stop` says, its seventh 20 s — and where it is kept: a bus at its shelters), `built` (`true`, a car's: it keeps the heights its points say, its nose up and down with them, as a train's on its line — on a deck, a bridge, a plate — where a car's route lies on the land under it), `every` (s, 1–86,400: its round exactly that long, for good — a timetable; what it would take less it waits out where it is kept, and a whole number of seconds never drifts on the clock every peer shares), `behind` (m, 0.1–400: a coach coupled behind its train's first, its points the first's in the first's frame, runs that far back along the line from where the route has the train — kept where it stands behind the first at rest —, so that on a curve each coach bends from the next at its gangway), `mode` (`"round"`, `"back"`), `face` (`"yes"`: turns to where it goes), `water` (`"yes"`: keeps its height over the sea), `name` (what this route is called among its routes; none, Route 1), `routes` (up to 7 other routes kept to be run instead, `{ name, points, speed, stop, at, mode, face, water }` each); on a starship, its trip to space: its points' z its height over the planet's round, up to 100 km, x and y across it, 1,000 km at most, `speed` up to 2,000 m/s and `accel` up to 30 m/s², facing where it goes (vehicles.md, A starship) |
  | `garment` | a click on it, or E, puts an item of the wardrobe on whoever acts on it, at once, kept as their look — what of its category they wore put back by a second click; the hint says «Put on», then «Take off». A clothes shop's boards are its (their face's picture the item's, from the avatar library) | `item`: the item's id in the avatar library, `collection/name` (a clothes shop's boards show fifty everyday ones) |
  | `treasure` | found with E by whoever touches it: its points (XP) and coins, once to each player, by its id; the voucher is signed as it is set, by whoever sets it, and counts only when that is OVGrid's master account or an issuer it certified — anyone else's treasure is found and gives nothing; a prim, an object or a clone | `points` (XP, 0–1000, 50), `coins` (0–100, 10), `hunt` (the treasure hunt it is a chest of: found, the next chest's clue is said; the hunt's caps over all its chests); its `voucher` is the page's, never written in a build |
  | `game` | a piece of a game with prizes: a race passed through — its start, its checkpoints in `order`, its finish —, a shooting gallery clicked — its start (a bell: a round of `par` s) and its targets, from up to 15 m —, a treasure hunt's board (clicked: where its first chest is). Its owner's page referees it: signs what a match gives within its game's caps | `game` (`"race"`, `"gallery"`, `"hunt"`, `"board"`: a game table), `role` (`"start"`, `"checkpoint"`, `"finish"`, `"target"`), `order` (a checkpoint's, 1 first), `par` (s, 60: a race at par or under gives all its game allows, slower less; a gallery's round), `reach` (m, 4: how near a race's piece's middle one passes), `set` (the game's name, the same on all its pieces; the hunt's for a board) |

- **Treasures to find** (`treasure`): hide one anywhere — a chest in a cellar, a box behind a waterfall, a
  shell on the sea floor — as any part is placed, and give it `"behaviour": { "type": "treasure", "points": 120, "coins": 20 }`
  and a `name` (what the finder is told they found: «Old chest»). E finds it, once per player; each finder's claim is kept in
  the land it is in, so the land's standing (the Profile's «This land») counts who found what there. A build only says what it is
  worth: its voucher is signed by the page of whoever places it, so a build imported by OVGrid's master account gives points and
  the same build placed by anyone else gives none. Keep it small and in reach of the avatar (5 m): it is aimed at as any part.

- **Games with prizes** (`game`): a race is gates — two posts and a banner, 6 m apart, one object each with the `game`
  behaviour, the same `set` on all of them —, a shooting gallery a stall — a counter, a back wall 5 m behind it, a bell on the
  counter (role `start`) and targets on the wall (role `target`) —, a treasure hunt a board (game `hunt`, role `start`) and
  chests with `"hunt": <its set>`. What a match gives is capped by its game (race 150 XP / 20 coins a match, 10 min apart;
  gallery 100 / 15, 5 min; hunt 900 / 120 over its chests) and signed by the page of whoever placed the game: the master account's builds give prizes. Keep a race's
  gates 6 m wide on open ground, a checkpoint every 30–60 m.

- **Chess and checkers** (`game` `board`; the street kind's `gametable`): a game table with the `game` behaviour, role `start`, is
  where two play against each other — whoever sits first (E) chooses chess or checkers, whoever sits across plays the other side,
  the camera on its board and a move a click on a piece —, every move signed by whoever made it and seen by all near on the table
  itself; leave its top and the air over it clear. Its owner referees what a game gives
  (chess 120 XP / 15 coins won, checkers 80 / 10; a draw half, a loss a quarter of the XP; 20 plies at the least, 5 min apart):
  the master account's tables give prizes. Stand tables 5 m apart on level paving, room to walk round each (its stools reach
  0.9 m either side of its middle), benches facing them for whoever watches. A `city` from its `edition` 57 and a residential
  district from a `neighbourhood`'s 14 stand a corner of them in their parks and squares by themselves, their seed's owner's.

- **A wishing fountain**: E before any `fountain` of the street kind, of any style, tosses a coin into it — one coin a real day
  (UTC), however many fountains — and draws a charm for one's collection, one of twenty (ten common, five uncommon, three rare, two
  legendary: the Profile's Charms tab; ten different ones open the title «Wishmaker», twenty «Fountain's favourite»), drawn fairly
  by the fountains' keeper, the master account's page; with the keeper away, nothing is spent. It gives no XP and no coins: the
  charm alone. Nothing to write: every fountain is one.

- **Fishing**: any water fishes — the sea, a lake, a built body of the bank's water (a part whose top face, face 0, is
  `effects/water/…`): a **pool** when that part's colour — face 0's own `color`, else the part's — is the pool kind's clear
  blue (blue 0.9 or more and red under 0.75), where only junk bites, and a **pond** when it is not (a park's or a garden's
  pond, a moat). A face's `tint` does not count. A street kind's `fountain` holds no such water — its water is a face of the
  piece, face 7, not a body —: a basin fishes only where its water is a part of its own. To make a place to fish, build water
  a player can stand beside within 2.5–22 m: a pier or a jetty over the sea, a pond in a garden with a bank to stand on. Give
  a pond a green or brown `color` (`[0.3, 0.45, 0.35]`), never the pool's `[0.62, 0.9, 1]`. A fishmonger is a figure with `"dialogue": "fishmonger"`: it buys one's catches.
  What a catch gives is capped by the day (400 XP; the fishmonger's 80 coins) and signed by the master account.

- **A casino** (`game` `slots`, `roulette`, `blackjack`, `poker`, `dice`, `fortune`; kind `casino`): each machine or table is a part with
  the `game` behaviour, role `start`, a `set` of its own (`"Casino · slots 1"`), a slot machine's `variant` its kind (0 classic,
  3 reels and 5 lines; 1 a fruit machine of one line; 2 five reels and 9 lines). E on it plays it on itself — the camera frames it,
  its display (one's coins, one's stake, what is dealt or drawn, its result) is drawn on it: a slot machine's on its front, over its reels' window and its strip, video
  poker's on its sloped screen, a table's on a board leant back at its far edge (−y), a wheel of fortune's before its stand's foot, a
  part of no kind's over its top, turned to whoever plays; its keys on one strip along the view's foot, Esc to leave. Leave its −y
  edge and the air over it clear. It is played for the
  game's coins alone — never money, never bought, never cashed out — at 1–10 coins a bet (a roulette spin 20), a bet's net win
  100 at the most and a player's net loss 100 a UTC day. Its outcomes are drawn fairly: its house — the owner of the part, the
  master account for the repository's builds — commits to a chain of seeds before any bet and reveals one a round (a slot every
  3 s, cards and dice 6 s, a wheel of fortune 12 s, the roulette 30 s), mixed with the player's own seed — but for a roulette's
  ball and a wheel of fortune's pointer, one draw a round for its whole table, whoever bets on it; what a bet returned is the house's signed
  settlement — the master account's own rounds at its own house count too. Its games show in the world: a roulette's felt is
  spots, each a part with the `game` behaviour role `target` and a `set` of its table's and its code (`"Casino · roulette#red"`,
  `#n17`, `#d2`, `#c1`, `#low`, `#even`, `#odd`, `#high`, `#black`), a chip placed with E; its ball a `ball` part (kind `casino`)
  at its wheel's axis, given a `spin` as fast as its wheel's; a slot machine's front one panel of its whole design — its name, its
  pays, its reels drawn in its window, its strip of words —: its face 18 `{ "texture": "images/objects/slot-cabinet-classic",
  "scale": [1.28, 1.26], "offset": [-0.25, 0], "emissive": 0.8 }` (`-fruit`, `-video` by its `variant`; offset `[0.25, 0]` its
  other design), no reel of its own (`reel` is withdrawn); a wheel of fortune a `fortune` stand (the start) and a `fortuneWheel` part
  named `wheel of fortune` facing the room. With nobody signing for it, its display says the house is away. A whole casino: its hall (kind `casino`, piece
  `hall`, its way in at its +y), slot machines along a wall, video poker, a roulette and its wheel turning in its bowl (an
  object of its own with a `spin`), blackjack, dice, a bar of the furniture kind's (a bar's counter, bottles, bar stools) and its drinks of the tableware kind's, a
  cashier's desk, a few lamps under its ceiling, and its croupiers, barman and cashier as figures their objects stand
  (`figure: { dialogue: 'casino-roulette' }`, `casino-blackjack`, `casino-dice`, `casino-fortune` by its wheel of fortune,
  `casino-bar`, `casino-cashier`).

- **Doors the avatar walks through**: a door's leaf collides where it stands, so a shut door is a
  wall. Build it shut and give it `"behaviour": { "type": "door", "trigger": "both", "reach": 2.5,
  "stay": 8 }` — it opens as someone comes within 2.5 m, or on a click, and shuts by itself — or build
  it standing open (`"open": 85`). A window is solid whole.

  ```json
  "prims": [
    { "name": "door", "kind": "door", "at": [0, 2.85, 1.15], "size": [1.1, 0.3, 2.3], "turn": [0, 0, 180],
      "style": "panelled", "behaviour": { "type": "door", "angle": 90, "trigger": "both", "reach": 2.5, "stay": 8 } },
    { "name": "shop window", "shape": "cube", "at": [2, 2.9, 1.4], "size": [1.2, 0.04, 1], "material": "glass/clear/float",
      "behaviour": { "type": "slide", "x": 1.1, "stay": 0 } }
  ],
  "objects": [
    { "name": "sails", "at": [30, 12, 9], "turn": [90, 0, 0], "behaviour": { "type": "spin", "speed": 12 }, "prims": [ … ] },
    { "name": "ferry", "at": [60, 0, 0.2], "behaviour": { "type": "move", "y": 40, "speed": 2, "wait": 10 }, "prims": [ … ] }
  ],
  "clones": [ { "of": "sails", "at": [70, 12, 9], "turn": [90, 0, 30], "behaviour": { "type": "spin", "speed": -9 } } ]
  ```

  A behaviour moves its thing in its own frame: `spin` turns about its own z (stand sails up with a
  turn), `bounce` hops along it, `move` and `slide` go along its own axes. Parameters left out take
  their defaults.

- **Lights on switches, by zone**: give each light its room's `zone`, and put a switch by each of the
  room's doors — any small prim with `"behaviour": { "type": "switch", "zones": ["salon"] }`, about
  1.1 m over the floor and a little proud of the wall. Two switches with the same zones are a two-way
  switch; one naming several zones switches a floor; one with `"zones": "all"` every light of its
  object (by the front door, at a helm). Lights `"on": "night"` still come on at nightfall and go off
  at daybreak by themselves; switched by hand, they stay as they were left till the next nightfall or
  daybreak; whatever switched a light last, it wins. Every peer sees them alike, and the owner's
  page keeps the last switching, so that whoever comes within 12 hours finds them so.
  A **presence detector** (`"trigger": "near"`) goes on a ceiling: it senses who stands under it on
  its own floor — up to 3.5 m below it and `reach` m across, nobody on the floor over it — and keeps
  its zones off till someone comes, then on as far as each light's own `on` lets it (`true`: any time;
  `"night"`: at night only), and off `stay` s after the last has gone. Where rooms meet through a wall —
  flats side by side, a hotel's rooms — give it its rooms' floor, `"room": [x0, y0, x1, y1]` along its own
  x and y from it (m): it then senses whoever stands on that floor alone, never through the wall in the
  room next door. Give a switch a faint glow that lights nothing round it, to be found in the dark.

  ```json
  "prims": [
    { "name": "salon lamp", "shape": "cylinder", "at": [0, -1, 2.78], "size": [0.16, 0.16, 0.04],
      "light": { "on": "night", "range": 10, "zone": "salon" } },
    { "name": "salon switch", "shape": "cube", "at": [3.6, -4.07, 1.1], "size": [0.09, 0.015, 0.14], "color": [0.6, 0.62, 0.64],
      "surface": { "emissive": 0.15 }, "light": { "on": true, "range": 0 }, "behaviour": { "type": "switch", "zones": ["salon"] } },
    { "name": "every light", "shape": "cube", "at": [-3.6, -4.07, 1.1], "size": [0.09, 0.015, 0.14], "color": [0.6, 0.62, 0.64],
      "behaviour": { "type": "switch", "zones": "all" } },
    { "name": "hall detector", "shape": "hemiSphere", "at": [0, 4, 2.77], "size": [0.12, 0.12, 0.05], "turn": [180, 0, 0],
      "behaviour": { "type": "switch", "trigger": "near", "reach": 6, "stay": 30, "zones": ["hall"] } }
  ]
  ```

- Moving things carry whoever stands on them.

### Objects, clones, trees

```json
"objects": [ { "name": "Bakery", "at": [-12, 6, 0.35], "turn": [0, 0, -80], "prims": [ … ] } ]
```

- **An object** is a frame and its parts, moved, copied and selected as one; at most 256 parts.
  Its `at` and `turn` place its frame in the build's; its prims are in its own frame: write a house
  as if it stood at the origin facing +y, then place it. Names are unique in a build.
- **A vehicle** is an object with `"vehicle": { "type": "car" | "bike" | "boat" | "train", … }` and
  a part with `"seat": true` to drive from: vehicles.md.
- **Dry inside**: an object with `"dry": true` — a dome, a base, a room built under the sea — has its
  inside, the box round its largest parts, kept from the sea's water: no fish through it, no water in its
  air, no sun nor caustics in it, no surface seen from under it, whoever is in it dry, in what of it rises
  over the sea's level too — and, the camera inside, all of it seen in that air, whatever its shape: a
  tower, a lift's shaft, a tube rising from it; the camera zoomed out of it, what is inside still seen through
  its glass in its air, the rest from the water as all is. Make its
  shell and floor its largest parts. Without it, what is built under the water is flooded however closed
  it is — a wreck, swum through —: give it to anything meant to be walked in under the sea. Its clones are dry too. A submarine is dry by its kind (vehicles.md); nothing
  that is not under the water needs it.
- **A clone** `{ "of": "<object's name>", "at": …, "turn": … }` draws that object's parts again in
  a frame of its own. Nothing is copied: change the object and every clone changes. Use it for
  whatever repeats unchanged: lamps, benches, fence sections, identical houses.
- **A tree** `{ "species": "oak", "at": [x, y], "scale": 1, "seed": 3, "turn": 40 }`: a species of
  catalog.json → `species`; one that `floats` there (the water lilies) stands at `[x, y]` on its
  parcel's water — on the lake where the build's `land` digs below it, under the ground where it does
  not: put them only over what is dug; the variant drawn is `seed % 6` (each variant's height and crown are in the
  catalog); `scale` 0.25–4; `turn` ° about z (none: one its seed gives); `seed` defaults to one from
  the build's name and the tree's place in the list; `key`, optional, what the build knows it by
  (letters, digits, dots, dashes): imported again, the tree is found by it, wherever the list now puts
  it — give one to every tree of a build that will be patched. `params`, optional: that one plant shaped on its
  own, as a species' parameters are — `"glow": 0.6` lights its leaves and flowers (a magic world's),
  `"flower": [r, g, b]` its flowers' colour, `"leaf"`, `"bark"`, `"branches"` … (catalog.json's
  species list what each has); `"clusters"` (0.02–0.5), the share of its crown's leaf clusters it draws —
  every crown draws half of those it grows, its nearest merged into fewer and larger: less for a simpler,
  cheaper crown, a far or stylised one (`{ "clusters": 0.2 }`); its trunks: `"trunks"` (1–8),
  `"lean"` (0–85°), `"fan"` (20–360°:
  less leans them to one side, its heading's), `"spread"` (0–3 m between feet), `"bend"` and
  `"topBend"` (±120° along the lower half and the upper: one each way an S) — a palm leaning over a
  beach `{ "lean": 60, "fan": 30, "bend": -50 }`, a clump `{ "trunks": 4, "lean": 30 }`. `script`,
  optional: its script's source (a string), run by every peer near it — a plant's sets its look alone,
  `tint` and `glow` (`on('night', () => set({ glow: 0.8 }))`); `tint` and `glow`, optional, that look
  as its script keeps it.

### Animals

```json
"animals": [ { "species": "cow", "at": [30, 42], "count": 5, "seed": 3, "territory": 25 } ]
```

- **A herd lives where it is put**: `at` `[x, y]`, its home on the ground, in the build's frame. Its animals walk
  round it, stop there to graze or lie down, and set off again, by the world's clock — the same animals at the same
  places for everyone who comes, nothing of where they are written or sent: the walk, its stops and its animals are
  worked out from its home and its `seed`. A species of catalog.json's `animals` → `species`: the `horse`, `cow`,
  `sheep`, `elephant`, `dog`, `cat`, `goose`, `chicken`; and six dinosaurs at their kinds' sizes, moved by their own
  clips (walking and now and then running, roaring or leaping at a stop, lying down to rest) — the `tyrannosaurus` (12 m long, one or two), the `triceratops` (8.5 m, 2–5), the `stegosaurus` (9 m,
  1–3), the `apatosaurus` (22 m, 2–5), the `parasaurolophus` (9.5 m, 3–8) and the `velociraptor` (2 m, 3–6). The
  `polar-bear` and the `penguin` (`wild` there) live on the snow of their own, few, and keep off the lands: on a land
  lives what its designer puts — put one there only to have one there.
- `count`: how many it is, within its species' `group` (a cow's herd 3–6, a cat alone, a dog or two); none, its seed
  deals one. `seed`: a whole number (0 up to 2³²); another seed, another walk round the same home — none, one from the
  build's name and the herd's place in the list. `territory`: how far round its home it walks, in metres — from 5 (a
  pen) up to its species' own (catalog: a cow's 80, a hen's 30, a horse's 150), which is what none gives. `key`,
  optional, as a tree's.
- **On what is built** — a deck, a terrace, a plate over the land, a roof: `"level": true`, and its home with its height,
  `"at": [x, y, z]` (z over the place the build is put at, as a part's). It then walks level with its home, at that
  height wherever its animals are: left out, a herd stands on the land, under whatever is built over it. For what is
  flat and wide enough for its `territory` — geese on a pond's sheet of water, dogs in a pen of 11 m: it sees no wall.
- **Its ground**: it walks no steeper than 35°, never into the sea, as far as its territory or nearer where the ground
  does not let it; where none is left round its home — steep all round —, it stays there: another `seed`, or gentler
  ground. It has no collision and does not see what is built: **give it open ground as wide as its territory** — a
  paddock (`territory` its radius), a meadow, a farmyard behind a fence —, never a house or a street; for hens in a
  run, a `territory` of 5–10.
- What it is: no reaction to people, no sound; of a species in sight at once, the 48 nearest are drawn (the check
  says when a build puts more). Each animal is 240–440 triangles, drawn while it covers 4 px; a herd costs a record.
  A dinosaur does not graze; it may run, act at a stop (its attack or its jump) or lie down (its fall), of its own.

### Seeds

```json
"seeds": [ { "generator": "neighbourhood", "at": [0, 0, 0], "turn": 0,
             "params": { "width": 120, "depth": 80, "plot": 30, "mix": 0, "mansions": 1, "pools": 1, "trees": 3, "seed": 7 } } ]
```

- **What a generator makes, kept as what it was made from**: a seed is one record — its generator's name, its numbers,
  where it stands and how it is turned — and what it makes (a neighbourhood: a street round, a house a lot, pools, paths,
  trees) is worked out from it by every page that comes, the same for everyone, on the planet's own ground. It is sent
  as those numbers: a neighbourhood is under 300 bytes on the wire, where its hundred and more records written out are
  76 kB. Use one wherever a generator makes what is wanted: it loads at once for whoever comes, and costs a land a line.
- `generator`: `neighbourhood` (its `params`: `width` 90–240 and `depth` 60–200 m of its street's rectangle, `plot` 26–44 m
  of street a lot, `mix` 0 every style · 1 modern · 2 timber, `mansions` 0–2, `pools` 0 none · 1 the mansions' · 2 some
  houses' too, `trees` 0–6 a garden, `seed` 0–9999 which of them it is, `round` 1 a street round of that size where it is put —
  as the neighbourhood tool lays one: a seed's form is said by its params, never by its edition; from its `edition` 5 one that does
  not say `round` is a land of its own, its `width` and `depth` not read); or `city` — streets in a grid on a level plate,
  a block a use: flats, towers, halls, a square with its landmark, a public building, parks, a site with its crane, and
  its streets' lamps, signals, crossings, benches and trees, its shops' awnings, café tables, kiosks, fountains and a
  playground — (its `params`: `width` and `depth` 130–250 m, a block every
  fifty metres or so; `height` 4–32, the storeys of its tallest; `profile` 0 high at its centre · 1 at its edges · 2 even;
  `mix` 0 every use · 1 homes · 2 business; `parks` 0–3 blocks; `works` 0–2 buildings in construction; `trees` 0 none ·
  1 some · 2 many along its streets; `bridges` 0 none · 1 a footbridge over its avenue · 2 and a street carried over
  the avenue on two ramps · 3 and a railway on a viaduct — along its north side, or round the city where it has its train
  (its `vehicles`: `rail`); `life` 0 bare · 1 lived in — awnings
  over its shops, café tables, kiosks, racks of bicycles, advertising columns, a fountain in its square and in each park,
  a playground, a trench behind its barriers — · 2 and green — a street for walking under its trees, pergolas and a
  pattern in its square's paving, flower beds, a pond with its geese and a pen with its dogs in each park — · 3 and its
  shops open: the shops on its buildings' ground storeys furnished, each by what it is, in turn along a street — · 4 and
  its homes furnished: every building `inside` `near`, its flats in rooms, a lobby in each, laid by nearness — · 5 and
  its places for adverts: posters on its advertising columns, on its bus shelters' closed sides and on its shops' fronts, a
  billboard on a flat roof a block, a screen at its square's edge, each a place of the `billboard` kind dealt where it is
  laid —; `seed`
  0–9999). Numbers only, by name;
  any left out is its generator's own. A city wants dry ground, whole inside one parcel: 250 × 190 m is twelve blocks —
  16 storeys at its tallest, with all its life, bridges and vehicles (`life` 5, `bridges` 3, `vehicles` 6), 343 objects of
  1,781 parts, 400 clones, 168 trees and 345,000 triangles at the finest: past a build's *fair* in parts, triangles,
  materials and things moving, within its *most*. Its avenues — its streets from west to east — are each levelled a hand
  over the highest ground under it and half the blocks either side; where they all stand within a metre of one another it
  stands on one level plate, a
  hand over the highest ground under it, so long as the ground falls 5 m at the most under it (more, and it is refused).
  Where they spread more it stands in terraces, and the land is left as it lies: each avenue level at a height of its own, a
  street between two climbing from the one to the other (12 in 100 at the most), a block of two rows of flats stepping in
  its middle and every other block whole at the higher of its two avenues' heights, a stair up every step of 0.3 m and
  more, a wall where a terrace stands over the next and a parapet along its top, rocks of the `rock` kind on the land at the foot of its outer walls, where the land beside it is steep and along the water where the sea comes near (7 m at the most over the land; steeper or more uneven ground it
  refuses, and says so). Its fronts face its south (its −y): turn its seed to look down the land's fall — its heading
  towards the lower side — and every door is level with its pavement, the walls behind; its avenues run along the contours,
  so across its length the ground should fall little. No street is carried over its avenue in terraces.
  **A city of one land** (its `edition` 31 and every one after it — what a `city` is sown at, its `60`, is one —; one in terraces, and a land of one's where a land's city cannot stand, at its `30`):
  its parcel filled to its borders and square inside it — its blocks in a grid along its parcel's south border, five or six
  by four or five, the columns along its leaning borders wedges to their kerbs, each holding water, a square, café tables, a
  garden or trees by how wide it is —; its outer streets its borders': each centred on its parcel's edge, the land on either
  side laying its own half of it by one contract worked out from the two parcels alone, so that a land beside it meets it
  with no step. Its line its own (its `vehicles` `rail` and more): on a viaduct round it along its borders, down to the street
  at the border its parcel says, a station at each border's interchange — a platform on its land's side, a stair down past
  one end and a lift behind it —, one or two trains of three coaches going round it against the clock. Its `width` and
  `depth` are not read: it is as large as its parcel (some 298 × 258 m by the city's). Sow it at its parcel's middle, turned
  as the parcel runs: wherever its seed stands in its parcel it lays the same. It wants dry ground: from its `32` it stands on its
  land's platform — at its seed's `level` (m over the sea), else at its own highest ground and a hand (0.3 m) —, refused, its
  reason said, where its border's row would climb more than 12 in 100 and, its seed saying no `level`, where its ground falls more
  than 7 m under that platform or the sea lies under more than 5 % of it (its `31`: where the ground falls more than 5 m under it;
  a city in terraces is the edition before's). The repository's (F5:11024,27703), at its `60`: 24 blocks,
  2,776 parts, 521,500 triangles at the finest, 96 things moving (its four game tables among them, as the check counts a game's piece),
  seven ball courts, 200 trees.
  **A residential district of one land** (a `neighbourhood`'s `edition` 10, 11 — which makes it the same —, 12, 13 —
  which makes it as 12 —, 14 — its park's game tables —, 15 — its park's ball courts — or 16 — its trees only where a tree can stand: its newest and what is sown, the settlement tool's «A village»): the city's continuation on its land's platform, every metre of it laid — its
  border's halves by the contract, every block's pavement whole —; a street to its west and east ports and one to its
  south or north port where it runs clear of a leaning border (from its `edition` 12: its border by the mouths' contract — on
  each side open to its group its border streets carried straight on past its corners, two mouths a side where the next land's meet
  them —, no road through a port: its streets there end in a T at its border's carriageway);
  blocks two lots deep, a row of bays every other row; its houses on walled lots filling their blocks (no mansion where its lots
  are shallower than a villa asks), a row of blocks of flats on a block one lot deep, two back to back on one too short for two
  lots a side, a park with a fountain and a playground nearest its middle (from its `edition` 14 a corner of two game tables on
  a pad of paving beside its paths; from its 15 a basketball hoop and a ping-pong table, each on a pad of asphalt of its own, where
  its park has room for them clear of its trees' crowns), its wedges gardens; every pavement dressed by the
  city's own rules: lamps on arms, trees in their pits, benches, hydrants, recycling containers or a
  letter box and a phone box, litter bins at its corners and along it, drains and covers, a give-way sign where its streets meet
  its border, and ours parked in its bays. Its people are a city's: they live in its houses and its flats, walk its pavements,
  cross at its zebras and stand about its park and by its playground, play on its swings and slides and, at home, their houses'
  pianos now and then, in sets — a hotel's in a city by whoever works there —, by the world's clock. Whole alone — every side walled, its
  border's street all round it — or beside any land of its group, their shared side open. Its `width`, `depth` and `plot` are
  not read: it is as large as its parcel. The repository's (F5:11081,27698), at its `16`: 30 houses, 12 blocks of flats, two game tables, a ping-pong
  table (its park has no room for a hoop's court), some 2,830 parts, 512,000 triangles at the finest, 193 trees, 184 people.
  **A street round** (`round` 1, the neighbourhood tool's) at its `edition` 11, 12 — which lays it the same —, 13 — the same, but a
  hillside's streets each level whatever its land does under it (above): what «Update» brings an older one to — or 14, 15 or 16 — 16 what
  the neighbourhood tool sows it at —, which lay it as 13, has its every form dressed by the city's street rules, as its district is: a street round, on land that falls a
  hillside's streets along its contours or, steeper, a hillside village's lanes (the repository's: `hillside-homes`,
  `hillside-village`), their lamps, benches and bins of its district (by its houses' `mix`; a village the historic centre's)
  in even looks, a drain's grate at each end of each straight stretch of its streets by each kerb and a manhole's cover in its lane,
  litter bins at its corners and along its pavements, a row of recycling containers or a letter box and a phone box on a pavement
  (a village's at its car park), its trees by where it stands; the edition before (6) as it was.
  A land of one: `lands` 1 and `place` 0 in the `params` of a `city`, a `neighbourhood`, a `park` or a `garden` put at its
  parcel's middle — what the editor's settlement tool writes on every seed it sows. Of the editions before a land's (a city's
  27 to 30, a neighbourhood's 2 to 4 — and a street round of any edition after, as one brought from them keeps saying it —, a
  park's 12 to 14, the garden's 4 to 6) it then lays a road from a gate of its own out to
  the port of each side of its parcel — a place of that edge worked out from the two parcels that share it, the same from
  either —: a city from its sides' ramps, a neighbourhood from its street's side by its corners, a hillside's from its streets'
  ends, a park and the garden's grounds from a ramp at their gate (their −y). From a city's `29`, a neighbourhood's 3, a park's 13
  and the garden's 5 every join is pinned — a road out starts at the
  height, the grade and the lean of the street's side or end or the kerb it leaves: no step, no kink. Out of a gate with a ramp
  the road starts free, resting on its ground, and the ramp is laid to it after, straight down through the road's start and on
  under it: their heights meet, their grades need not. Each ends in a turning circle before its port, the circle's outer edge
  against the parcel's edge, or is not laid where what stands there leaves no room (some 24 m); before them every road ends free, at its port. The tool sows a city of one
  land at its newest, or — where a land's city cannot stand on its ground — of its `30`, which lays them. Regions — squares of
  four or nine lands sown together, their `joins` and their train's `loop` — are withdrawn: lands side by side are the whole,
  each sown alone and joined to the next at its border's mouths; a seed that still says one is made as one that says none.
  Leave `lands` and `place` out of a seed placed by hand.
  When you lay roads by hand that meet: end to end, one road cut in parts by the road tool meets itself with no step; two
  roads laid apart do not — draw them as one, or run them into a roundabout.
  Or `castle` — curtain walls round a courtyard on the land as it lies, a tower at each corner and along each side, a way in
  through a gatehouse at the middle of its south side (its −y), stairs of stone up to its wall walk — (its `params`: `width`
  and `depth` 48–140 m, the rectangle of its walls' middle lines; `height` 5–9 m, its wall walk's; `towers` 0 round ·
  1 square · 2 round at its corners, square along its walls; `tops` 0 battlements · 1 cones · 2 cones at its corners;
  `look` 0 grey stone · 1 old blocks · 2 sandstone · 3 mixed stone · 4 lime and ochre · 5 white, zinc roofs · 6 weathered
  stone · 7 brick and sandstone; `moat` 0 none · 1 a moat; `style` 0 its own · 1 norman · 2 gothic · 3 alcazar · 4 moorish ·
  5 fairytale · 6 ruined — a style sets its towers, their tops and its stone, whatever those three numbers say —;
  `furnished` 1 its keep furnished · 0 bare; `seed` 0–9999). Its gatehouse
  stands between the two towers of its way in, a portcullis in it that rises as one comes near; with a moat — water from
  its walls 14 m out, held by a bank of stone, laid where the ground round it falls 2 m at the most (elsewhere it says so
  and has none) — a drawbridge spans it before the gate, raised on a click, and its floor stands over the water. A castle
  wants dry ground, and 28 m of its own round its walls' lines with a moat, 16 without; it stands on any ground, level or
  not — a hillside, a ridge, a hilltop, a cliff's edge —, and never asks for the land to be changed: with no moat to hold it
  level each tower and each stretch of wall stands on a floor of its own, a hand over the highest ground under it, its base
  down past the lowest (24 m at the most under one piece: a chasm it refuses, and says so); its wall walk steps down from
  one to the next by a flight at a wall's end; its stairs up to that walk, the way in from its gate and the way down from
  its keep are a ramp where the land is near and else flights of steps with landings, and before its gate, where the land
  falls away, a terrace and steps along the slope. Its gate looks where its seed is turned (`turn`): turn it downhill, or
  along the slope. What it could not do there it says in its notes (a stair no stretch of wall takes).
  76 × 64 m is nine towers, eight walls, a gatehouse, a keep, two stairs, a well, stables and a smithy, some 125 parts, 25,000 triangles at the finest.
  In its courtyard's north stands its keep, its front to the gate — furnished, in one of a castle's two palettes by its `seed`:
  its great hall, its solars, its chapel, its cookhouse, its armoury and its dungeon —, and every tower under battlements has
  its winding stair.
  Its `edition` `1` is its walls and towers alone, a plain way in; its `2`, its gatehouse, portcullis, drawbridge and moat
  besides; its `3`, its keep and its towers' stairs; its `4`, its keep furnished; its `5`, its styles; its `6`, its
  courtyard — a well, stables against its west wall and a smithy against its east; its `7`, on any ground — up to its
  `6` it is level all round, and refuses ground that falls more than 5 m under its walls; its `8`, what stands in it,
  pieces of the furniture kind: by its gate a cannon either side trained on the way in, its shot and a lantern of stone;
  crates, sacks and a bale by its stables, barrels, a crate and a sword in an anvil by its smithy; a ladder against a
  wall; by its `seed` a market (two stalls, a hand cart), a gallows and stocks, a yard of arms (racks of spears and
  halberds, a suit of armour, bales) or a cross of stone and a knight; a flag and two standards on its keep's roof; a
  tree or two of its style's species; five hens before its stables. Stand nothing of these beside a castle's seed: it
  has them. Its `9`, its walls and its towers dressed (`dressed`): buttresses, courses of trim, loops. Its `10`, its
  towers closer or farther apart by its `seed` — 38, 30 or 24 m between two at the most, fourteen towers at the most: a
  castle of nine to thirteen towers may have more with another seed, one of fourteen or more is as it was. Try a few
  seeds: its towers, its keep, what its bailey is given to and its flags change with it. Its `11`, its keep dressed too: a
  pier at each corner but its turret's, a pinnacle over each, a course of trim under its battlements. Its `12`, its
  lodgings: a lean-to closed with a wall of stone, a door and windows, pallets and chests in it, against the stretch of its
  west wall and of its east nearest its northern half that takes one — where all else leaves room. Its `13`, its keep in
  bays: a window a bay a storey, a course of trim under each storey's floor. Its `14`, its keep's chapel in stained glass.
  Its `15`, its corner towers and its gate's under battlements armed: a cannon on each one's platform. Its `16`, its keep's
  rooms by their second layouts (`rooms` 2).
  Its styles: Norman — square towers under battlements, broad and low, old blocks —; Gothic — round towers, cones on its
  corners, grey stone —; a Spanish alcázar — square towers, cones on its corners, pointed merlons, sandstone or brick —;
  Moorish — square towers, stepped merlons, a horseshoe gate, lime and ochre —; a fairy tale's — slender round towers under
  tall blue cones, white —; a ruin — weathered, breached, its towers open, a fallen block at each wall's foot. Castles many
  together: give all but one or two `furnished` 0 — a furnished keep is 8 lights and 11 fires, and a build brings 32 and 48
  at the most (six of 48 × 48 m on one parcel, two furnished: 459 parts, 96,100 triangles at the finest, 28 lights).
  A seed makes no treasure (a treasure's voucher is signed by whoever sets it; what a seed makes is every peer's): hide a
  castle's by hand, chests of the build beside its seed with the `treasure` behaviour (*Treasures to find*) — behind its
  keep, in a corner tower's chamber, on a tower's platform up its stair, on its keep's roof, in its dungeon, on its moat's
  bed —, the harder to come to the more they give (40 to 150 XP, 5 to 25 coins).
  Or `park` — an amusement park on a level ground of grass: an avenue from its gate at the middle of its south side (its −y),
  one across, a walk round; a Ferris wheel, a drop tower and a carousel in three of its quarters, going by themselves for
  everyone; a fair in the fourth — three food stalls, two games, a shooting gallery, café tables —; benches, bins and lamps
  along its avenues, trees round its edge, its rides' bulbs and its stalls lit by night (its `params`: `width` 150–220 and
  `depth` 110–200 m, `seed` 0–9999: its wheel's size and its tower's height, its rides' and stalls' colours). It wants dry
  land that falls 4 m at the most under it: 150 × 130 m is 261 parts, 59 clones and 44 trees, 41,500 triangles at the finest,
  11 lights, and 83 things moving — past a build's *fair* (30) —; 220 × 200 m, with its big coaster, 597 parts, 70,700
  triangles, 12 lights and 95 things moving. Its wheel (40–52 m
  across, 24–32 cabins of glass) and its carousel are ridden; its own drop ring not yet (a drop tower laid by itself is: see *A fair*). A seed makes no prize: its `edition` 2 leaves room for its shooting gallery south of its game stalls, by
  the avenue up its middle — stand a gallery stall of the games there, as a record of the build (*Games with prizes*); its
  `1` stood a booth whose targets were treasures laid by hand. Its `edition` 19, its `20` and its `21` — made and not sown, a park
  sown at its `14`; its `21` its newest, what the settlement tool sows at «Its making: Newest (edition 21), not sown yet» —, a land of its own, its whole land the park's: on its land's platform at its `level`, its
  border's streets the land's contract's, open to the lands of its group on the sides its `walled` leaves open; its block its
  border's pavement round one lawn, every metre laid; the park planned over all of it — its big coaster too, a land being large
  enough —, its gate the middle of the side facing its group (its south where none is); a green railing along its border's
  pavement, open at its gate and at each border's port, where a street of the land beside comes out across the avenue, a path in
  from each. Its `width` and `depth` are then its land's, not its own: give a seed `{ "generator": "park", "edition": 21,
  "params": { "seed": 1 } }` at a parcel's middle: some 670 parts, 95,000 triangles and 12 lights. Its `edition` 20:
  nothing laid outside its wall, each walled side's railing whole (its `19` laid a way down at each walled side's port). Its `21`,
  its newest: its border by the mouths' contract — on each side open to its group its border streets carried straight on past its
  corners, two mouths a side where the next land's meet them: a corner of one open side a T, of two a crossing, of none its curve —
  and its ways in by its open sides' mouths, each such side's two at its ends, none at a port. A land's
  generator lays nothing outside its own platform: a way between lands — a stair, a ramp, a road — is laid by hand. Lands of one group stand at one `level`: where a land's
  ground stands over its group's, its group is raised to it — the settlement tool's «Raise its group» —, every land of it within
  7 m of its ground (the repository's city and its land-park, F5:11024,27703 and F5:11023,27703, at 5.36 m).
  Or `garden` — Mossbright Gardens' grounds, the gardening game's (docs/garden-game-plan.md): a lawn, a gate in the middle of
  its south side, a gravel walk round a pond with water lilies; two rows of plots either side of it, each six raised beds of
  soil, a sign and a water butt (each with the `garden` behaviour — its role, plot and bed — for the game: what grows in a bed is each
  player's own records, never the seed's); the seed shop at its west end, the sell stall at its east (a keeper behind each counter, talked to with E), a glass greenhouse in the
  north, a gazebo by the pond, borders of flowers, benches, lamps, trees round its edge (its `params`: `width` 80–140 and
  `depth` 64–110 m, `seed` 0–9999; its `edition` 12, its newest — made, not sown —, a land of its own on its platform, its border
  by the mouths' contract: on each side open to its group its border streets carried straight on past its corners, two mouths a side
  where the next land's meet them). Played with
  E by anyone signed in: claim a plot at its sign, sow, water, pick, sell at
  the stall, buy a helper pet and decorations for the plot's corners at the shop, give a seed packet at another's plot; coins come from the stall's owner's signed award (the master account's for a build it lays). Dry land within 3 m of level: 96 × 76 m is 10 plots, 221 parts, 27,300 triangles, 111 plants, 2 lights.
- `at`: where its middle stands in the build's frame — `[x, y]` on the ground there, or `[x, y, z]`; `turn`: degrees
  counter-clockwise from above, as a part's `turn` about z (none: as the build's frame). `key`, optional, as a tree's.
- `edition`: which of its generator's makings it is of — a `city`'s `2` has districts (a historic centre, an extension, a
  modern one, an industrial estate: each its own street furniture and flats); its `3`, urban roads besides (an avenue with
  a planted median and a bike lane through its middle, parking bays along every other street, tree pits, stop lines and
  arrows, a crossing's stripes on every arm of every junction); its `4`, bridges besides (its `bridges`: a footbridge
  up a stair from each pavement, an overpass, a viaduct); its `5`, its street life besides (its `life` 1); its `6`, its green besides (its `life` 2);
  its `7`, as its `6` (the escalators of steps it gave its halls were withdrawn); its `8`, its
  buses besides (its `vehicles`: `buses`, or `none`): two of ours along its avenue, both ways, stopping at its shelters;
  its `9`, what is parked besides (its `vehicles`: `parked`, which has its buses too): in its bays, most of every other
  one, a car of ours and one of the vehicle kind in turn, their lamps off; two taxis on a rank by its square; an ambulance
  or two police cars by its hospital or its police station; an ice cream van by a park; a lorry on each site;
  its `10`, its traffic besides (its `vehicles`: `traffic`, which has the rest too): cars round its blocks, each in
  its lane — a police car and a taxi of ours among those of the vehicle kind —, waiting at its junctions, its buses
  with them, its signals' lamps on a cycle: all of it by the shared clock; its `11`, its heliport besides (its
  `vehicles`: `air`, which has the rest too): a pad and a windsock on its landmark's roof, one of our helicopters kept
  on it and round the city on its tour every few minutes; a pad on its hospital's roof; its `12`, its railway besides
  (its `vehicles`: `rail`, which has the rest too): a station on its viaduct — a platform level with its train's floor, a
  stair and a lift up from the street —, a train of two railcars between its viaduct's ends, calling at it; a lift at each
  end of its footbridge; its `13`, its shops open besides (its `life` 3): cafés, bars and restaurants with their tables,
  shops with what they sell, offices, the word over each way in saying which;
  its `14`, its train made right: track of rails on sleepers along its viaduct's north half (the `track` kind) and a
  train of two coaches one walks into (the `coach` kind) — a cab at each end of the train and a gangway between them,
  their doors sliding open on its platform's side at its station —, its platform as long as its train;
  a `city`'s `15`, its bicycles besides (its `vehicles`: `bikes`, which has the rest too): two of ours between the hoops of
  each of its racks, sat on and ridden;
  its `16`, its homes furnished besides (its `life` 4): every finished building's storeys furnished inside and laid by
  nearness — its flats in rooms, a lobby in every one, its shops —, from farther its shell;
  its `17`, its cars ours: every car in its bays and every car round its blocks one of our own, in a car's palette, two
  alike never side by side (its taxis' rank but), their lamps glowing and lighting nothing; its `18`, a streaming lounge in
  every ground hall it furnishes as a hotel's (its hotels, its public buildings' halls) beside its reception; its `19`, its
  places for adverts besides (its `life` 5): on its columns, its shelters, its shops' fronts, a flat roof a block and its
  square, what they show dealt where they are laid — 26 in the repository's; its `20`, a roundabout in each playground
  besides, the ride kind's, turning slowly, sat on at its edge; its `21`, its train's coaches coupled along its line (the
  route's `behind`), as before where it is straight, bending at their gangways where it curves; its `22`, its shopping
  centre's shops furnished as premises, laid by nearness (its hall's `inside`), with its shops open; its `23`, a call button at
  each landing of its lifts, lit, beside its doorway; its `24`, what is laid on its terraces' café tables (the tableware
  kind's, dealt by its seed and its block, some left bare); its `25`, its lifts' floors shown: over each landing's doorway
  and in each car a display of the floor its car is at and the way it goes (and a plate of the landing's number on its left
  jamb, since withdrawn: drawn as nothing, its record kept); its `26`, its terraces — on ground that falls across its avenues each avenue level at a height of its own, the
  streets between them climbing, its blocks on their heights, a stair up every step: the land left as it lies (above) —, on
  level ground as its `25` to the bit; its `27`, a land of one (`lands` 1, `place` 0) lays a road from a gate of its own out
  to the port of each side of its parcel — of none, as its `26` to the bit; its `28`, its palms: along its avenue's
  wide pavements, down its median and round its square a palm in the place of the third of its species, every one of one
  shape, by its ground — a hardy one where it is temperate, one of the shore's by the sea, none on its heights or in the
  snow —, its parks and its other streets its two broadleaves; its `29`, its train on a closed circuit: where it has its
  railway its viaduct goes round the city over its four outer streets — its track over their outer kerb, a quarter of a ring of
  26 m at each corner —, a station on its north side and on its south one (on its west and its east too, on level ground,
  where it is 180 m deep or more), and a train of three coaches of ten metres going round it against the clock, calling at
  each, its doors on the city's side all the way — a round a whole number of minutes; on ground that falls its north and its
  south sides stand level, a viaduct's height over each, and the two between them are graded, six metres clear of what they
  pass; and, a land of one, its roads joined — a ramp laid to its road's start, each road ended in a turning circle before its
  port (above) —; asked for no railway and of none, as its `28` to the bit; its `30`, its circuit's deck the track's own — a
  length a part, a corner a curve, its rails turning with it —; its `31`, a land's (above); its `32`, a land's laid exact — on its
  platform at its group's height, its border's street an avenue's halves, its walled sides ended in a wall and a railing —; its
  `33`, its tram's rails in its street — where its line runs on the ground its rails alone, no sleepers, round its corners at the
  street's level, its median brought down under them —; its `34`, its tram's corners' median an L as wide all round, nothing of it
  left raised between its band and the carriageway; its `35`, a block's pavement and its wedges one part where its border leans, its
  texture one over all of it; its `36`, a corner block on its platform one piece, its wedges' lawns one piece; its `37`, a table laid
  only before a café, a bar or a restaurant, round a kiosk or round a narrow wedge's stall selling choripanes; its `38`, a see-saw in
  each playground with room for one, its roundabout's deck stood on, recycling containers in rows or a letter box and a phone box
  along its west pavements; its `39`, no face of its own pieces on another: its stations' footbridges, their landings and their
  platforms, its line's deck where it comes down into a median, a basin's lawn and its stone edge; its `40`, its trees by where it
  stands — by the sea palms beside a broadleaf of its own, on heights and in the snow conifers, in temperate green as before —;
  its `41`, its streets kept clean: a tilting litter bin at each corner of its blocks, past its crossing's stripes, and along
  their pavements, a drain's grate in the gutter at each end of a stretch, a manhole's cover in each stretch's lane; its `42`,
  its lights inside: its train's coaches' lamps with no halo, its buses' ceilings lit, their cabins with them by night;
  its `43`, its street furniture's metals even (each look's `-smooth` twin), a square litter bin where its district is not the
  old town, its words English — a stall's sign `sausages` —; its `44`, its buses fitted out as its coaches are: a next-stop
  display behind the driver and a strip of the line's stops over the door, showing the route's, stop buttons by it, an
  extinguisher, car cards over the windows dealt as every advert is (and a unit of air conditioning on the roof, since withdrawn:
  drawn as nothing, its record kept); its `45`, its rails
  held: every rail it lays as a box marked `hold` (its stations', their footbridges' landings', a footbridge's over its avenue);
  its `46`, its businesses keeping their hours: its public building told what it is for, its post office, its people going only
  where it is open; its `47`, its buses' roofs clear: no record of a unit of air conditioning on them; its `48`, a way down at each walled
  side's port: a landing and a flight of stairs outside its wall to the ground beyond it; its `49`, its line's two buses in one
  of ours' bus's four liveries — blue, yellow, red, green —, dealt by its `seed`; its `50`, every coach of its line's trains
  in one of the coach kind's seven liveries, dealt by its `seed`; its `51`, nothing laid past its own: its walled sides railed
  whole, no way down, a hall's forecourt's planters behind its bollards; its `52`, its border's mouths at its ends: on each side
  open to its group its border streets carried straight on past its corners through its median to its line — two mouths a side,
  where the next land's meet them, whatever kind it is: a corner of one open side a T, of two a crossing, of none its curve; a walled
  side none, its railing whole —, no road through its ports; its `53`, its stations panelled: each footbridge — the covered way over
  its track to its platform — a tunnel lit from its ceiling, a row of panels of light glowing by night, the one at its middle
  lighting its floor, four places for adverts on their stands (`panel` on its `stand`) along its glass, its sides in turn, and on each platform
  two more at its back facing its track, either side of its footbridge where what it stands leaves one room; its `54`, its line's
  map on its platforms and its shelters lit: of each platform's panels — three at the most — the one nearest its footbridge its
  line's map, north up, its stations named as its trains' displays name them, «You are here» at its own, a light under each
  platform shelter's roof, the nearest of them lighting its bench; its `55`, its panels on their stands a margin in from what they
  stand by and through its streets: each station's plates 0.3 m off its platform's rail and off its footbridge's glass, and, with
  its places for adverts, panels of their own — before a ground storey of flats along a wide pavement, its back to its front
  between its windows, one every 20 m of it; down each side of a square, facing into it; beside a park's walk, either side of its
  middle —, each 6 m from its other places for adverts; its `56`, its stations' footbridges wide and furnished: each 6 m wide and
  3.75 m high inside, its ceiling's panels three rows across, its four panels as they were; on its lift's side two vending machines
  against its island end and, along its glass, rows of benches facing in, a planter between two and a bin at the row's end; its
  stairs' side left to walk; its `57`, its game tables: a corner of two — of one where no more fit —
  in each park on a pad of paving nearest its paths, on its square nearest its fountain and on each wedge's square down its middle,
  clear of what stands there and of where its people stand about, each table a `game` `board` start; its `58`, its trees one
  shape a species: a broadleaf or a conifer in the one of its six nearest their mean size, a palm in its first, each where it stood
  and of the species it was; its `59`, its ball courts: in the patio of each block of flats that stands them a basketball hoop
  where its court has room, else a ping-pong table, each on a pad of asphalt as far as its ball goes, clear of what stands there and,
  where its ball flies, of what hangs over it; its `60`, its trees only where a tree can stand: none within 0.6 m of anything that stands
  round its trunk from 0.1 m over its foot up — a wall, eaves, a balcony, a bench —, on a carriageway or in water, its pit with it;
  none, its first, as a city was first made. Write the latest — `60` —, but
  `30` for a city in terraces, unless a build must stay as it was.
- **Its ground is the planet's own**, the land's edits aside: what it lays stands as its generator lays it there — a
  house's base down past the ground, its street levelled over it. Give it ground its generator takes (a neighbourhood:
  dry, gentle, as far as it covers — 200 × 160 m for the one above) and nothing built where it will stand: it does not
  see what is there. The check (`check.mjs`) writes a build's seeds out and counts what they make — parts, triangles,
  materials, trees —, and says what a generator could not lay and why.
- What a seed lays is laid within 420 m of whoever comes and taken away past 560 m; its houses' doors open and its
  parts are there to change by whoever keeps it, as any build's. To change what it is, change its numbers.

### Land

The planet's ground itself can be shaped: a build may carry its own ground, which is placed with it as
the planet's ground, edited, wherever it is imported — a hill a castle stands on, a flattened yard.

```json
"land": { "at": [-83, -83], "step": 1, "size": [167, 194], "heights": "<base64>" }
```

- A grid of heights in the build's frame: `at` the first sample's place (its lowest x and y), `step`
  the metres between samples (0.25–8), `size` how many along x and along y (at most 512 × 512);
  `heights` the samples row by row from the first, each an int16 of centimetres over the frame's
  origin, little-endian, base64 — −32768 where the planet's own ground stays.
- A build that carries land stands its frame on the planet's own ground under its anchor; its land is
  counted from there. Its objects stand on the land as written: give them their z over the origin.
- Only the parcel's owner may shape its land: imported by anyone else, the build is placed and its land
  is not (said in the console). Within +32 m and −32 m of the planet's own ground.

A land may name its own adverts' list: `"ads": "https://…/ads.json"` at its top, beside `sky` — `{ "ads": [ { "id", "page": { "html" } or "image", "formats", "weight", "from", "until", "link" } ] }`. Its places for adverts (`billboard`) show those first.

### Ids and changing a build

An export from the editor (deliver.md) gives each object, clone and tree its `id`, and the anchor
`"exact": true`. Keep both when you change it: what comes back with the ids of the person's own
records changes them where they stand — an object's parts as you wrote them — and what has no id is
added. An object left out stays as it is.


## 3. Curved and organic shapes: sculpted prims

What is round, soft or flowing — a vase, a column's swell, a bottle, a lamp, a cushion, a sofa, a
pillow, a handle, a picture frame, a pipe, a hull, a car's body, a rock, a statue — is not modelled
as a mesh. You **describe** it in a few numbers and a tool samples the description into a *sculpted
prim*: one part whose surface is a grid of at most 32 × 32 faces (about 2,000 triangles), kept in its
record, which every peer draws as it draws any prim, coarser as it gets farther. The limit is the
format's own: whatever you describe, a part never costs more.

Boxes, walls, floors, beams, steps and anything flat stay prims and kinds (format.md): a box is 12
triangles, a sculpt hundreds. **Make a sculpt only when the person asks for one**: a curved or
organic shape is otherwise a solid, faceted — a revolve, an extrude, a loft or a sweep of its profile,
a large smooth curve a coarse cage smoothed near (format.md, «Choosing a recipe»).

### The flow

1. Write the part in the build with `"sculpt": { … }` instead of `shape` or `kind` — its other
   fields (`name`, `at`, `turn`, `material`, `color`, `surface`, `light`, `behaviour`…) as any part's.
2. Run `node skills/ovgrid/scripts/sculpt.mjs build.json`: it writes `build.sculpted.json` beside it, every
   `sculpt` made a part of the `sculpt` kind — its grid, its `size`, its `at` — and says, part by
   part, how it stitched, how many sides and triangles it took, and how closely it follows the
   description. A description it cannot make is an error, with why.
3. Check the sculpted file (`node skills/ovgrid/scripts/check.mjs build.sculpted.json`) and deliver that one.

If you cannot run it yourself, give the person the build with its descriptions and that one
command to run; what they bring into the world is the sculpted file.

The description is the source: keep it, change it and run the tool again. The editor shows a sculpted
prim as any part — moved, turned, dressed, linked, cloned — but cannot reshape it: change the
description.

### The frame

A description is in metres, in the part's own frame: the part's `at` is where the description's
origin stands, its `turn` how the whole is turned. A `lathe` turns round the part's z and a `box`
stands on z = 0, centred on x and y — so `at` is the middle of its foot: put it on the floor.

### The shapes

Each description has one shape, then any of `deform` and `sides`.

| Shape | What it is | Stitching it gets |
|---|---|---|
| `lathe` | a profile `[r, z]` turned round z | ends on the axis: closed (sphere); a profile that comes back to its first point: a ring (torus) |
| `box` | a box `[x, y, z]`, edges `round`ed, upright corners `corner`ed, top and bottom swelling by `bulge` | closed |
| `loft` | sections stacked along an axis, smoothly from one to the next | closed, ends flat (or `"caps": "round"`, `"open"`) |
| `sweep` | a `section` carried along a path | ends rounded (or `"caps": "flat"`, `"open"`); `"closed": true`, a ring |
| `mesh` | a model, `.glb` or `.gltf` | each piece that fits: closed, or a tube |

#### lathe: vases, columns, bottles, lamps, bowls

`"lathe": [[r, z], …]` — 2 to 64 points, `r` the distance from the axis, `z` the height, from one
end of the profile to the other. A smooth curve passes through every point and never swings past
one: the widest point you write is the widest the shape is. `"corners": [i, …]` keeps those points
sharp (a foot's edge, a rim); `"smooth": false` makes it straight lines.

- **Closed**: start and end on the axis (`r` 0). For a hollow vessel, go up the outside, over the
  rim and down the inside, ending on the axis above the floor: its walls have a thickness and its
  inside shows.
- **A ring**: end where you began (a lamp shade's wall with its thickness, a ring, a wheel's tyre).
- Anything else is an open sheet, seen from one side only: avoid it.

```json
{ "name": "vase", "at": [0, 0, 0], "color": [0.06, 0.16, 0.42], "surface": { "gloss": 0.7 },
  "sculpt": { "lathe": [[0, 0], [0.11, 0], [0.12, 0.015], [0.17, 0.12], [0.19, 0.25], [0.15, 0.4], [0.08, 0.5],
    [0.075, 0.56], [0.095, 0.6], [0.085, 0.61], [0.065, 0.57], [0.07, 0.5], [0.14, 0.4], [0.18, 0.25],
    [0.16, 0.12], [0.1, 0.03], [0, 0.03]], "corners": [1] } }
```

A column's shaft with its swell (entasis) and a turned base:

```json
{ "name": "column", "at": [0, 0, 0], "material": "paving/stone/onyx-015",
  "sculpt": { "lathe": [[0, 0], [0.32, 0], [0.32, 0.12], [0.27, 0.16], [0.25, 0.3], [0.255, 1.4], [0.22, 2.8],
    [0.27, 2.86], [0.3, 2.95], [0, 2.95]], "corners": [1, 2, 8] } }
```

#### box: cushions, mattresses, a sofa's seat, back and arms

`"box": [x, y, z]` with `"round"` (m, the radius of its edges: a tenth of its smallest side unless
given), `"corner"` (m, the radius of its upright corners seen from above: as `round` unless given,
larger for a pillow's soft corners) and `"bulge"` (m its top and bottom swell above and below their
edges — a cushion's puff — or `[top, bottom]`). `size` is the whole box, swell included.

```json
{ "name": "cushion", "at": [0, 0, 0.45], "material": "fabric/cloth/velour-velvet",
  "sculpt": { "box": [0.5, 0.5, 0.16], "round": 0.05, "corner": 0.09, "bulge": 0.03 } }
```

`bulge` swells its top and bottom, z. A cushion that stands — a back cushion, a pillow — is described
lying flat, its broad faces up and down, and stood up by its part's `turn`: 90° about x, and a few
more to lean it back (`[104, 0, 0]` leans its top 14° back, towards −y; its front face is then where
its `at` is). Described upright instead, it would swell on its narrow edges.

#### loft: hulls, bodies, bottles that are not round

`"loft": [{ "at": …, <section> }, …]` — 2 to 32 sections, each standing `at` a place along the
axis (`"along"`: `x`, `y` or `z`, z unless given) or at its centre `[x, y, z]`, and each one of:

| Section | |
|---|---|
| `"circle": r` | a circle of radius r |
| `"ellipse": [rx, ry]` | an ellipse of those radii |
| `"rect": [w, h], "round": r` | a rectangle w × h, its corners rounded by r |
| `"polygon": n, "radius": r, "round": c` | a regular polygon of n sides (3–32), r to its corners |
| `"points": [[x, y], …]` | any outline, 3–64 points, smooth unless `"smooth": false`, with `"corners"` |

A section's x and y lie across the axis: for `"along": "z"` they are the part's x and y; for `y`, x
and z; for `x`, y and z. From one section to the next the shape goes smoothly, never swelling past
them; `"corner": true` on a section creases it there. Its ends are closed flat unless `"caps":
"round"` (a dome) or `"open"`; a section of radius 0 ends it in a point.

```json
{ "name": "flask", "at": [0, 0, 0], "material": "glass/clear/float",
  "sculpt": { "loft": [{ "at": 0, "rect": [0.12, 0.07], "round": 0.03 }, { "at": 0.17, "rect": [0.12, 0.07], "round": 0.03 },
    { "at": 0.22, "circle": 0.022 }, { "at": 0.27, "circle": 0.018 }] } }
```

A boat's hull, along its length (y), each section its width and depth (x, z) — a deck at the top:

```json
{ "name": "hull", "at": [0, 0, 0], "material": "wood/planks/walnut-veneer",
  "sculpt": { "along": "y", "caps": "round", "loft": [
    { "at": [0, -2.4, 0.55], "ellipse": [0.25, 0.2] },
    { "at": [0, -1.6, 0.4], "points": [[0.75, 0.25], [-0.75, 0.25], [-0.55, -0.15], [0, -0.3], [0.55, -0.15]] },
    { "at": [0, 0, 0.35], "points": [[0.95, 0.35], [-0.95, 0.35], [-0.8, -0.15], [0, -0.35], [0.8, -0.15]] },
    { "at": [0, 1.6, 0.4], "points": [[0.7, 0.3], [-0.7, 0.3], [-0.45, -0.1], [0, -0.3], [0.45, -0.1]] },
    { "at": [0, 2.6, 0.6], "circle": 0.05 }] } }
```

#### sweep: handles, rails, frames, pipes, rings

`"sweep": [[x, y, z], …]` — its path, 2 to 64 points, smooth through them (`"corners"`, `"smooth"` as
a lathe's) — and `"section"`: a number (a circle's radius) or any section above; its x lies across
the path, its y up (towards +z wherever the path allows). `"scale"`: a number, or one for each point
of the path (a number or `[x, y]`), the section's size there; `"twist"`: degrees it turns from one
end to the other. Its ends are rounded — as far out beyond the path's ends as the section is round —
unless `"caps": "flat"` or `"open"`; `"closed": true` joins the path's end to its start: a ring.

```json
{ "name": "mug handle", "at": [0.045, 0, 0.02], "color": [0.9, 0.88, 0.82], "surface": { "gloss": 0.6 },
  "sculpt": { "sweep": [[0, 0, 0], [0.035, 0, 0.005], [0.045, 0, 0.04], [0.035, 0, 0.075], [0, 0, 0.08]], "section": { "ellipse": [0.006, 0.01] } } }
```

A picture frame, its moulding swept round a closed path with sharp corners:

```json
{ "name": "frame", "at": [0, 0, 1.6], "turn": [90, 0, 0], "material": "wood/planks/walnut-veneer",
  "sculpt": { "sweep": [[-0.4, -0.3, 0], [0.4, -0.3, 0], [0.4, 0.3, 0], [-0.4, 0.3, 0]], "closed": true, "corners": [0, 1, 2, 3],
    "section": { "points": [[-0.03, -0.01], [0.03, -0.01], [0.03, 0.01], [0, 0.025], [-0.03, 0.015]], "corners": [0, 1] } } }
```

#### mesh: a model made elsewhere

`"mesh": "statue.glb"` — a glTF or GLB file (its path from the build file's folder), with
`"height"` (m) or `"size"` (`[x, y, z]`: the most that fits in that box), else its own metres. Its
pivot is the middle of its base. Its pieces — what holds together in it — are resampled each onto
32 × 32 sides: a closed piece as a ball or a capsule, a piece open at both ends (a pipe, a sleeve) as
a tube. Every piece is measured against the model, and a piece that does not fit is said, with why,
and left out:

- **holes through it** — a handle, a loop, a ring of a chain: make that part a `sweep` (a surface
  pierced all over, a lattice, is judged by how well a sculpt fits it instead);
- **open to one side** — a single sheet, a cup without a wall's thickness;
- **too thin or too folded for one grid** — fingers, leaves, spokes, an arm held away from a body,
  more than 5 % of its surface farther than a fiftieth of its size from what a sculpt can show:
  split the model into simpler pieces, or build those parts of prims.

Its colour is its material's. Text-to-3D models and scans usually fit as one closed piece: a bust,
a figurine, a rock, a loaf, an animal curled up.

### deform

`"deform": [ … ]` — up to 8 steps, in order, each one of:

| Step | |
|---|---|
| `{ "taper": a }` or `[a, b]` | its top's scale across its axis, 1 at its foot |
| `{ "twist": degrees }` | how far it turns about its axis from foot to top |
| `{ "bend": degrees, "toward": "x" }` | how far its axis curves, foot to top, towards x, -x, y, -y (z for an x axis) |
| `{ "noise": m, "size": m, "seed": n }` | pushed in and out along its surface by smooth noise: lumps `size` across (its largest side / 5) |
| `{ "scale": [x, y, z] }`, `{ "turn": [x, y, z] }`, `{ "move": [x, y, z] }` | as their names say |

`taper`, `twist` and `bend` run along `"along"` (z unless given), through the part's origin.

```json
{ "name": "twisted column", "at": [0, 0, 0], "material": "paving/stone/onyx-015",
  "sculpt": { "box": [0.36, 0.36, 2.6], "round": 0.05, "deform": [{ "twist": 120 }, { "taper": 0.8 }] } }
```

```json
{ "name": "boulder", "at": [0, 0, 0], "material": "ground/rock/rock-boulder-dry",
  "sculpt": { "box": [1.4, 1.1, 0.8], "round": 0.35, "deform": [{ "noise": 0.08, "seed": 4 }] } }
```

### sides

Left out, the tool takes the fewest of 16 and 32 sides round and along the shape that follow it
within half a percent of its size (a sofa's plinth 16 × 16, 480 triangles; a cushion 32 × 16, 960; a
vase 32 × 32, 1,984);
`"sides": [columns, rows]` sets them (4–128 each, (columns + 1) × (rows + 1) no more than 1,600) —
columns round the shape, rows along it. Its samples go where it turns: a rim gets more than a straight
side.

### Dressing it

A sculpt has one face, `0`. A material wraps round it — u round the shape, v along it — and the tool
lays it in whole tiles round, so that no seam shows where it closes. Plain and organic materials suit
it best: fabric and leather for upholstery, wood, stone, metal; glazed pottery is a colour with
`"surface": { "gloss": 0.6 }`. Everything else a surface takes (format.md) applies.

### Composing

- **One closed surface a part.** A mug is a lathe (its body) and a sweep (its handle); a sofa is a
  plinth, feet, arms and their rolls, a back, seat and back cushions and pillows — a dozen or more
  boxes, lathes and sweeps in one object; a statue is a head, a torso and limbs.
- **What repeats is the same description**, and alike parts share one mesh: two seat cushions cost
  one mesh drawn twice. Clone whole objects as ever.
- **Detail finer than the grid is lost**: a rope's twist, carving, fingers. Leave it to the texture,
  or to a few prims.
- **Within the budget**: every sculpt counts its triangles (up to ~2,000) against the build's
  (budget.md) — fifty sculpts are 100,000 triangles at their finest. Furnish a room with a few, not
  with dozens.


## 3. Recipes by form: carve, gather, clone

Whatever you build — a house, a bridge, a boat, a tower, a market stall, a well, a fence — it is a few kinds of form, and
each form has its recipe. Name the form first, take its recipe, and never write one part for each plate, leg or rung. Every
part is a record each peer signs, keeps and sends, and the budget's *fair* is a ceiling, not a target: a build is judged by
how few parts hold its form (the reference village is 65 parts, rethought, where its prims were 535). None of these needs
code, only boxes, cylinders and cuts; what is curved by more than a cylinder's sides — a dome, a hull — wants points packed
by a program (format.md, *Bodies of their own points*). *Gather*, here, is format.md's: plates that meet nowhere, side by side in
one part; it is not the rule's *never gathered*, which is old pieces copied as they were.

**Carved blocks are preferred.** A carve has no seams where pieces meet; pieces do. So never leave:

- **overlaps**: pieces of one surface laid across each other, as a wall's boxes at its corners or round its openings, whose
  faces flicker where they meet (a post, a pier or a footing that runs into what it meets is no overlap: it hides the joint);
- **boxes that touch round an opening**: a wall of boxes round a door, a window or an arch; cut the opening in one block;
- **two faces in one plane**: they flicker; make the two one block, or offset one by 1–2 cm;
- **open joints between a wall and its opening**: a gap or a lip where a door, a window or an arch meets its wall; the
  kind's box is exactly the `cut`, and a `cut` reaches past both faces.

| The form | Its recipe | Seen in | Parts |
|---|---|---|---|
| A mass with hollows in it and openings through it | **Carve** one `solid`: a box the size of the mass, its rooms, bays and openings `cut`, what the cuts leave a colour, what must stay `add`ed back after | a house, a tower, a gatehouse, a bridge's pier or abutment, a ship's cabin, a kiosk, a kiln | 1 |
| A basin, a trough, a ring | carve it: a box minus a box, the cut's colour dressing its inside | a pool, a well, a planter, a fountain's basin, a moat | 1 |
| A plate with holes in it | one box `solid` and its `cut`s (with code, an `extrude` with `holes`) | a wall with its windows, a floor round its stairwell, a gable, a deck with a hatch | 1 |
| A frame of members: legs, posts, rails, rungs, struts | **Gather** it in one `solid` of `"join": "none"`: the members `add`ed side by side, `mirror` for the other side | a table, a chair, a bed, a stall, a pergola, a scaffold, a rack, a swing, a truss, a cart | 1 |
| A run of the same at a step, or round a point | the same, one body `repeat`ed (`step`, or `around`) | a colonnade, balusters, a fence, steps, battlements, a row of windows, spokes, a ring of lamps | 1 |
| The loose pieces of a room or a yard | the same: each a body, each look a colour | a rug, a table and pots; a row of planters; stepping stones | 1 a group |
| Something turned about an axis | by hand a `cylinder`, `cone` or `ball` of `sides` (6 a hexagon, 16 round enough small); with code a `revolve` of its profile | a column, a barrel, a lamp, a tower, a vase | 1 |
| Something along a path: a rail, a pipe, a beam, a bend | by hand short straight bodies turned at each bend; with code a `sweep` | a handrail, a pipe, a curved beam | 1 |
| A curved shell along an axis | with code a `loft`; by hand faceted, a few boxes and wedges | a boat, a plane, a vault | 1 |
| What has a kind | the **kinds**, in the openings the carve leaves | doors, windows, stairs, fences, roofs, columns, arches, rocks | 1 each |
| What repeats far apart | one object and its **clones** | chairs round a table, alike houses, a lamp down a lane | 1 and a transform each |
| What a solid cannot carry | a part of its own: a light with a range, a behaviour, a script, `phantom`, `climbable`, `bouncy`, a tree. A `seat` is a target on the gathered piece: `"seat": { "at": [x, y, z], "turn": 0 }`, the hips there, from the part's middle | | 1 |

**How many.** What is built is a handful of parts — a cottage with its door and window is four —, what is furnished a part a
piece or a part a room, a village of five houses 65. For one house with its furniture, past a hundred of your own, clones aside, something is piled: a wall of
boxes round a gap, a part to a leg, a row of identical parts side by side. Count them before you give a build, and say why any
place keeps several boxes.

**Parts are not draws.** A gathered solid wearing textures is a mesh of its own, where prims of one shape share one (format.md,
*Choosing a recipe*, per frame). So gather what is plain or of few looks, clone what repeats, and for a build of many gathered
textured solids look at the check's *distinct meshes* and measure it (budget.md) before you give it.

How a solid is dressed (every recipe below uses it):

- Face 0 is the box's own: the outside. A body's `colour` (1–7) names the face it leaves: what a `cut` leaves inside is
  colour 1, a floor plate `add`ed is colour 2. `colours` is the number of the last one used (0 one look, 2 three); `surface.faces` dresses each, as it
  dresses a cube's. A body with no `colour` leaves the box's own look.
- The part's own `faces`, a colour for each side of a box base in the order −x +x −y +y −z +z, dress one side alone:
  `[0, 0, 0, 0, 1, 0]` is a slab with its underside colour 1, `[3, 3, 0, 0, 0, 0]` a block whose two ends are wood.
- Numbers, then looks: `colours`, a body's `colour`, the part's or a box body's `faces` and a body's `spots` only say which
  colour number each face is; `surface.faces` says what each number looks like — its `texture`, its `emissive` —, as it does
  for a cube's faces.
- Bodies work one after another, each in metres about the part's middle: cut the rooms, cut the openings, `add` back what the
  cut took. A `cut` reaches past the faces it cuts through (0.6 m through a wall 0.2 m thick); where a cut leaves a floor, a
  skirting or a reveal its own look, cut it in a body of its own colour.
- `mirror` copies a body across the part's middle (`"x"`: left to right); `repeat` makes `count` copies, each `step` on. A body
  mirrored is mirrored across the *part's* middle: a leg mirrored makes the pair of a piece centred in its part.
- Keep every body inside its part's box, its `size`: the box round them all. What must reach past it is a part of its own.
  Gather what is seen together, a room's pieces or a yard's: a part is culled whole.
- In a `join: "none"` solid nothing is merged: two bodies that meet in one plane flicker there, as two parts would. Let them
  meet edge to edge, or leave `join` out and they are joined into one surface.
- At most 32 bodies and 3,072 characters written out to a solid: what does not fit one is two.

### A mass, carved

A cottage of 8 × 6 m: its box 4 m high, 0.8 m of it a footing under the ground, its room `cut` 7.6 × 5.6 × 2.8 m from 0.2 m
over the ground (walls 0.2 m, a ceiling 2.8 m clear, 0.2 m of roof left in the block), the door's opening and the window's
`cut` through the front wall (+y), a floor of boards `add`ed last. Colour 0, the outside, is concrete; colour 1, what the room's cut leaves, plaster; colour 2 the boards. The door
and window kinds fill the openings, their boxes exactly the openings, turned 180° in a wall facing +y. The roof is a
`cube` with its eaves, its underside (face 5) the soffit. Four parts, where boxes round each opening took many.

```json
{ "name": "cottage", "at": [0, 0, 0], "prims": [
  { "name": "shell", "kind": "solid", "at": [0, 0, 1.2], "size": [8, 6, 4], "colours": 2, "material": "plaster/concrete/concrete-046",
    "surface": { "faces": { "1": { "texture": "plaster/plaster/plaster-001" }, "2": { "texture": "wood/floor/wood-floor-051" } } },
    "bodies": [
      { "cut": "box", "at": [0, 0, 0.4], "size": [7.6, 5.6, 2.8], "colour": 1 },
      { "cut": "box", "at": [0, 2.9, 0.2], "size": [1.2, 0.6, 2.4] },
      { "cut": "box", "at": [-2.2, 2.9, 0.55], "size": [1.6, 0.6, 1.2] },
      { "add": "box", "at": [0, 0, -0.99], "size": [7.6, 5.6, 0.02], "colour": 2 } ] },
  { "name": "roof", "shape": "cube", "at": [0, 0, 3.325], "size": [9, 7, 0.25], "material": "plaster/concrete/concrete-046",
    "surface": { "faces": { "5": { "texture": "wood/planks/japanese-cedar-planks" } } } },
  { "name": "door", "kind": "door", "at": [0, 2.9, 1.4], "size": [1.2, 0.2, 2.4], "turn": [0, 0, 180], "style": "glazed", "hinge": "right",
    "material": "metal/painted/metal-029", "surface": { "faces": { "2": { "texture": "glass/clear/float" } } },
    "behaviour": { "type": "door", "trigger": "both", "reach": 2.5, "stay": 8 } },
  { "name": "window", "kind": "window", "at": [-2.2, 2.9, 1.75], "size": [1.6, 0.2, 1.2], "turn": [0, 0, 180], "columns": 2, "rows": 1,
    "material": "metal/painted/metal-029", "surface": { "faces": { "2": { "texture": "glass/clear/float" } } } } ] }
```

### Carve, then `add` back what the cut took

A block of a storey (8.2 × 7 × 3 m) whose room is cut right through it, floor to roof and out through the front, so that
the front is open for glass: the two cheeks of wood that stay at the corners are `add`ed back, and so is the boards' floor.
Its two ends are wood by `faces`, its inside plaster by the cut's colour.

```json
{ "name": "upper block", "kind": "solid", "at": [0, 0, 1.5], "size": [8.2, 7, 3], "colours": 3, "faces": [3, 3, 0, 0, 0, 0], "material": "plaster/concrete/concrete-046",
  "surface": { "faces": { "1": { "texture": "plaster/plaster/plaster-001" }, "2": { "texture": "wood/floor/wood-floor-051" }, "3": { "texture": "wood/planks/japanese-cedar-planks" } } },
  "bodies": [
    { "cut": "box", "at": [0, 0.2, 0], "size": [7.6, 6.8, 3.2], "colour": 1 },
    { "add": "box", "at": [-3.6, 3.35, 0], "size": [1, 0.3, 3], "colour": 3 },
    { "add": "box", "at": [0, 0.1, -1.49], "size": [7.6, 6.6, 0.02], "colour": 2 } ] }
```

### A basin

A pool to swim in is the `pool` kind (format.md, «A pool in one part»): one part, its water with it. A basin carved by hand is
for what that kind is not — a well's curb, a planter, a paddling pool flush with a terrace: a box with a box `cut` from its top, the cut's colour the tiles that line it. Here 10.2 × 5 m
with its coping, 9 × 4 m of basin, its floor 0.04 m over the ground; the water is a `cube` of its own, `phantom` to wade in.

```json
{ "name": "pool basin", "kind": "solid", "at": [0, 0, -0.02], "size": [10.2, 5, 0.56], "colours": 1, "material": "paving/stone/travertine-009",
  "surface": { "faces": { "1": { "texture": "paving/tiles/tiles-132a" } } },
  "bodies": [ { "cut": "box", "at": [0, 0, 0.19], "size": [9, 4, 0.26], "colour": 1 } ] }
```

### A glass front with its door

Floor-to-ceiling glass is the `window` kind, one to a bay: its box the bay (`[width, thickness, height]`), `columns` its
mullions, `rows: 1`, `sill: 0`, its frame the part's material and its glass `surface.faces["2"]`. The door is the `door` kind
in a bay of its own, at least 1.0 × 2.2 m, with a short `window` over it for the transom; the bays meet edge to edge in the
opening the carve leaves, turned 180° in a front facing +y. Glass is seen through: one layer only — no glass railing in front
of a glass wall, no pane behind a pane.

```json
{ "name": "glass front", "at": [0, 0, 0], "prims": [
  { "name": "glass", "kind": "window", "at": [-2.4, 0, 1.6], "size": [3.6, 0.12, 3.2], "turn": [0, 0, 180], "frame": 0.05, "columns": 3, "rows": 1, "sill": 0,
    "material": "metal/painted/metal-029", "surface": { "faces": { "2": { "texture": "glass/clear/float" } } } },
  { "name": "door", "kind": "door", "at": [0, 0, 1.2], "size": [1.2, 0.12, 2.4], "turn": [0, 0, 180], "style": "glazed", "hinge": "right", "frame": 0.06,
    "material": "metal/painted/metal-029", "surface": { "faces": { "2": { "texture": "glass/clear/float" } } },
    "behaviour": { "type": "door", "trigger": "both", "reach": 2.5, "stay": 8 } },
  { "name": "transom", "kind": "window", "at": [0, 0, 2.8], "size": [1.2, 0.12, 0.8], "turn": [0, 0, 180], "frame": 0.04, "columns": 1, "rows": 1, "sill": 0,
    "material": "metal/painted/metal-029", "surface": { "faces": { "2": { "texture": "glass/clear/float" } } } } ] }
```

### A slab with its stairwell

A slab of 8 × 6 × 0.4 m with a stairwell of 1.3 × 4.2 m `cut` through it, its underside (−z) colour 1, the soffit. Start
the hole over the step where the stair's headroom under the slab falls below 2.1 m, and end it where the last tread meets
the slab; leave 1.0 m clear at the stair's foot and at its top, or the way past it is lost. Cut it the stair's width and the
length of the run it rises through, along the way the stair is turned: its railing (face 4) stands above its box, up
through the hole.

```json
{ "name": "slab", "kind": "solid", "at": [0, 0, 3.6], "size": [8, 6, 0.4], "colours": 1, "faces": [0, 0, 0, 0, 1, 0], "material": "plaster/concrete/concrete-046",
  "surface": { "faces": { "1": { "texture": "wood/planks/japanese-cedar-planks" } } },
  "bodies": [ { "cut": "box", "at": [1.5, 0.5, 0], "size": [1.3, 4.2, 1] } ] }
```

### A frame of members, gathered

A chair is its legs (two bodies, each `mirror`ed across x), its seat and its back, in one `join: "none"` solid; `seat` is a
target on it, the hips 0.07 m over its middle. A sofa is its base, its back, one arm `mirror`ed and its cushion, a colour of
its own. A table is its top and two legs `mirror`ed across x. Each piece is written in its own frame, front +y, floor at
z = 0; the six chairs round a table are one chair and five clones.

```json
{ "name": "chair", "at": [0, 0, 0], "prims": [
  { "name": "chair", "kind": "solid", "at": [0, 0, 0.5], "size": [0.45, 0.45, 1], "join": "none", "colours": 1, "material": "wood/planks/oak-veneer-03",
    "surface": { "faces": { "1": { "texture": "metal/painted/metal-029" } } }, "seat": { "at": [0, 0, 0.07], "turn": 0 },
    "bodies": [
      { "add": "box", "at": [-0.19, -0.19, -0.3], "size": [0.04, 0.04, 0.4], "colour": 1, "mirror": "x" },
      { "add": "box", "at": [-0.19, 0.19, -0.3], "size": [0.04, 0.04, 0.4], "colour": 1, "mirror": "x" },
      { "add": "box", "at": [0, 0, -0.075], "size": [0.45, 0.45, 0.05] },
      { "add": "box", "at": [0, -0.2, 0.2], "size": [0.45, 0.05, 0.5] } ] } ] }
```

```json
{ "name": "sofa", "at": [0, 0, 0], "prims": [
  { "name": "sofa", "kind": "solid", "at": [0, 0, 0.475], "size": [2.4, 0.95, 0.95], "join": "none", "colours": 1, "material": "fabric/cloth/terlenka",
    "surface": { "faces": { "1": { "texture": "fabric/upholstery/fabric-0020" } } }, "seat": { "at": [0, 0.08, 0.2], "turn": 0 },
    "bodies": [
      { "add": "box", "at": [0, 0, -0.25], "size": [2.4, 0.95, 0.45] },
      { "add": "box", "at": [0, -0.365, 0.225], "size": [2.4, 0.22, 0.5] },
      { "add": "box", "at": [-1.09, 0, -0.165], "size": [0.22, 0.95, 0.62], "mirror": "x" },
      { "add": "box", "at": [0, 0.08, 0.035], "size": [1.95, 0.7, 0.12], "colour": 1 } ] } ] }
```

```json
{ "name": "table", "at": [0, 0, 0], "prims": [
  { "name": "table", "kind": "solid", "at": [0, 0, 0.475], "size": [2.4, 1, 0.95], "join": "none", "colours": 1, "material": "wood/planks/walnut-veneer",
    "surface": { "faces": { "1": { "texture": "metal/painted/metal-029" } } },
    "bodies": [
      { "add": "box", "at": [0, 0, 0.45], "size": [2.4, 1, 0.05] },
      { "add": "box", "at": [-1.1, -0.4, -0.025], "size": [0.08, 0.08, 0.9], "colour": 1, "mirror": "x" },
      { "add": "box", "at": [-1.1, 0.4, -0.025], "size": [0.08, 0.08, 0.9], "colour": 1, "mirror": "x" } ] } ] }
```

### A run, a row, a room's loose pieces

A run of railing of 4 m: three rails the whole length and one post `repeat`ed five times, 0.9875 m apart. Its `at` is the
middle of the run, 0.525 m over the floor it stands on; for a run along y, turn it `[0, 0, 90]`. Several runs that meet, or
stand apart on one floor, are one part: more bodies, in a box that holds them all.

```json
{ "name": "railing", "kind": "solid", "at": [0, 0, 0.525], "size": [4, 0.06, 1.05], "join": "none", "material": "metal/painted/metal-029",
  "bodies": [
    { "add": "box", "at": [0, 0, 0.5], "size": [4, 0.05, 0.05] },
    { "add": "box", "at": [0, 0, 0.12], "size": [4, 0.03, 0.03] },
    { "add": "box", "at": [0, 0, -0.3], "size": [4, 0.03, 0.03] },
    { "add": "box", "at": [-1.975, 0, 0], "size": [0.05, 0.05, 1.05], "repeat": { "count": 5, "step": [0.9875, 0, 0] } } ] }
```

Four recessed lights 2 m apart, one part: `emissive` with a `light` of `range: 0` glows at night and counts no light. Set
them just under the ceiling, 1 cm below its face, not hanging from it.

```json
{ "name": "lights", "kind": "solid", "at": [0, 0, 0], "size": [6.14, 0.14, 0.02], "join": "none", "color": [1, 0.85, 0.6],
  "surface": { "emissive": 0.9 }, "light": { "on": "night", "range": 0, "color": [1, 0.8, 0.5] },
  "bodies": [ { "add": "cylinder", "at": [-3, 0, 0], "size": [0.14, 0.14, 0.02], "sides": 12, "repeat": { "count": 4, "step": [2, 0, 0] } } ] }
```

A rug, a coffee table and a pot, standing apart, are one part of three looks: the rug's colour 1, the pot's colour 2,
the table the box's own.

```json
{ "name": "rug table pot", "kind": "solid", "at": [0, 0, 0.25], "size": [5.05, 2.85, 0.5], "join": "none", "colours": 2, "material": "wood/planks/walnut-veneer",
  "surface": { "faces": { "1": { "texture": "fabric/carpet/carpet-016" }, "2": { "texture": "plaster/concrete/concrete-025" } } },
  "bodies": [
    { "add": "box", "at": [0.725, 0.025, -0.24], "size": [3.6, 2.8, 0.02], "colour": 1 },
    { "add": "box", "at": [0.725, 0.325, 0.13], "size": [1.2, 0.7, 0.04] },
    { "add": "box", "at": [0.225, 0.325, -0.07], "size": [0.06, 0.6, 0.36] },
    { "add": "box", "at": [1.225, 0.325, -0.07], "size": [0.06, 0.6, 0.36] },
    { "add": "cylinder", "at": [-2.275, -1.175, 0], "size": [0.5, 0.5, 0.5], "sides": 16, "colour": 2 } ] }
```

A bookcase of 1.8 × 0.35 × 2.2 m: a box with five shelves `cut`, one cut `repeat`ed 0.4 m lower each time. The cut reaches
past the front (+y), so the case opens there, and leaves 0.1 m at the sides and 0.075 m at the back.

```json
{ "name": "bookcase", "kind": "solid", "at": [0, 0, 1.1], "size": [1.8, 0.35, 2.2], "colours": 0, "material": "wood/planks/oak-veneer-03",
  "bodies": [ { "cut": "box", "at": [0, 0.1, 0.85], "size": [1.6, 0.4, 0.34], "repeat": { "count": 5, "step": [0, 0, -0.4] } } ] }
```

### What repeats far apart

What repeats far apart is one object and its clones, each a transform:

```json
{ "of": "chair", "at": [5.8, -0.15, 0.2], "turn": [0, 0, 180] }
```

## 4. Quality: the frame, scale, walls with openings

The rules that make a build look built rather than generated: real proportions, walls cut round
their openings, materials running on across the boxes of a wall. (Where it stands and on what
ground: site.md.)

### The frame

x right, y ahead, z up (right as seen from in front, looking back at it from +y; for whoever faces +y — a driver, someone walking in — +x is on the left), metres; z = 0 the ground under the anchor. A turn is degrees about x, then
y, then z; z counter-clockwise from above: the z turn that points a part's +y from (x₀, y₀) towards
(x₁, y₁) is atan2(−(x₁ − x₀), y₁ − y₀) in degrees.

Write every object **in its own frame**: a house as if it stood at the origin, its front (door) to
+y, its floor at z = 0. Place it with the object's `at` and `turn`. Doors and windows (kinds) face
their own −y: in a wall facing +y turn them `[0, 0, 180]`; facing +x, `90`; facing −x, `−90`.

### Scale and proportions

The avatar is 1.8 m tall and 0.6 m wide; it steps up 0.3 m and walks slopes to 50°; its camera
follows 4 m behind and 1.4 m up (zoom out to 10 m). Build real sizes outside; open up what the
camera must get into — Second Life's builders' rule: rooms a third larger than life.

**The least a person fits through — an opening the avatar cannot pass is the commonest mistake.** Take these
as minimums, not as a range to land on, a cabin's included. A `door` part's `size` is its frame's outer box and
its clear opening is smaller (width − 2 × `frame`, 0.08 m by default; height − `frame`): a box of 1.0 × 2.2 m
leaves 0.83 × 2.1 m. A person needs 0.8 m wide and 1.9 m high clear, so a door box is at least 1.0 × 2.2 m
outside and 0.9 × 2.1 m inside — never smaller; a doorway cut in a wall, or an arch, the same clear size. A
passage is at least 1.0 m wide (a corridor 1.5 m), headroom 2.1 m under a beam, a loft or a stair landing, and a
step up over 0.3 m is a stair (risers 0.2 m at most), not a ledge.

The same ruler for everything else you build, by how the avatar meets it:

| The avatar… | Size it for it |
|---|---|
| walks through | a door box ≥ 1.0 × 2.2 m outside, 0.9 × 2.1 m inside; a doorway, an arch or a gate ≥ 0.8 × 1.9 m clear (a gate 1.0 × 2.2 m); a passage ≥ 1.0 m, a path ≥ 1.5 m, a bridge, a pier or a pontoon ≥ 2 m, stairs ≥ 1.0 m wide |
| stands under | a beam, a loft, a landing, a sign, a tree's lowest branch ≥ 2.1 m clear; a ceiling ≥ 2.8 m |
| steps on | a step ≤ 0.3 m, a stair riser ≤ 0.2 m (tread 0.28–0.32 m); a deck, a dais or a doorstep over 0.3 m takes stairs; a slope ≤ 50° |
| reaches, clicks, uses | within 5 m for a click; a door opens by itself within 2.5 m; handles, switches and levers at 1.0–1.2 m, a counter 0.9 m, a bar 1.1 m |
| sits, rests on | a seat 0.45 m, a table 0.75 m, a bench 0.45 m, a bed 0.5 m; a railing 1.0–1.1 m, a garden wall 0.9–1.2 m |
| sees, from the camera 4 m behind and 1.4 m up | a room under 4 m across, or a ceiling under 2.8 m, is seen through its walls (composition.md, Room for the camera): open it up; a sign read from 10 m wants letters 0.2 m high or more |
| only looks at | a mountain, a distant tower, a sky: any size, since nothing walks there |

| Thing | Size |
|---|---|
| Door (outside / inside) | 1.0–1.2 × 2.2–2.4 m / 0.9–1.0 × 2.1–2.2 m |
| Window | 0.8–1.2 wide × 1.0–1.4 high, sill 0.8–1.0 m over the floor |
| Storey | 3.0–3.4 m floor to floor; ceiling ≥ 2.8 m (3–3.5 in a hall) |
| Room | ≥ 4 × 4 m; a corridor ≥ 1.5 m wide |
| Wall | 0.2–0.3 m (timber, plaster), 0.4–0.6 m (stone) |
| Floor slab / footing | 0.1–0.2 m over the ground / down past the lowest ground |
| Stairs | riser 0.15–0.2 m (≤ 0.3 walkable), tread 0.28–0.32 m, width ≥ 1 m |
| Roof | pitch 30–45° (thatch 45–55°); eaves 0.3–0.6 m over the walls |
| Cottage / house / hall | 6 × 5 m / 8 × 7 m, 1–2 storeys / 12 × 8 m |
| Table, chair seat, bench | 0.75 m / 0.45 m / 0.45 m high; a bed 2.0 × 1.4–1.6 × 0.5 m |
| Counter, bar, shelf | 0.9 m / 1.1 m / 0.3–0.4 m deep |
| Path, lane, square | 1.5–2.5 m / 3–4 m / 15–30 m across |
| Fence, garden wall | 0.9–1.2 m; stone walls 0.4–0.6 m thick |
| Street lamp | 3–4 m, every 12–20 m |
| Well | 1.4–1.8 m across, its wall 0.7–0.9 m high and 0.25–0.35 thick |

### Walls with openings

Carved blocks are preferred. A wall with its openings is **one `solid`**: a box the size of the wall, each opening a `cut`
that reaches past both faces, `colour` giving what the cut leaves (a reveal, the inside) its own look. A whole house is the
same one size up: a box the size of its walls, floor and ceiling, its rooms `cut` out, its openings `cut` through (recipes.md,
*A mass, carved*). Then fill each opening with its kind, its box exactly the opening: a door `[width, thickness, height]` at
the wall's line, z = floor + height / 2, turned `[0, 0, 180]` in a wall facing +y; a window the same, its sill standing out
of the wall. A roof over the block, its eaves out front and back, its underside (a cube's face 5) the soffit.

Never build a wall as boxes round its openings: boxes that touch round a gap leave **overlaps**, **two faces in one plane**
that flicker, and **open joints between the wall and its door or window**, which a carved block does not have.

#### Glass between pillars, from one source, measured

A glazed body — a coach, a car's glasshouse, a pavilion, a greenhouse — is a run of pillars with glass between them. Make it
from **one list**, the pillars' positions: each window is the gap between two neighbouring pillars, `cut` from the body, and
its glass is the same outline set **inside the skin** (the skin 2 cm; the glass 8 mm thick, 4 mm in from the outside face), so
that a window can neither cross its pillar nor leave the skin. Never type a window's cut and its glass apart, and never give
a window of its own to what is too small to be one (under about 0.05 m²: it is a pillar).

```js
// pillars along a wall, metres: [{ from, to }] in order. A window is the gap between two of them, and what is too small is a pillar.
const windows = pillars.slice(0, -1).map((p, i) => ({ from: p.to, to: pillars[i + 1].from })).filter(w => (w.to - w.from) * (head - sill) >= 0.05)
// Its glass is the same outline, reaching 1 cm into each pillar's skin so that it is held, and never past the pillar.
const panes = windows.map(w => ({ from: w.from - 0.01, to: w.to + 0.01 }))
```

What goes wrong without it, all three found in a coach an AI built from this guide, each seen by eye and by no check:

- **A window out of its pillars.** Cut from numbers typed for the middle of a wall, the front side window crossed over itself
  by 230 mm, and the door's window sank 130 mm into the windscreen's pillar. Derive each window from the pillars on both sides.
- **A face index that is shared.** A `colour` dresses every face its body leaves, so a material given to a colour lands on
  **all** of them: the carpet meant for the floor covered the pillars, the roof's underside and the band over the windows. Give
  each role its own colour (floor, walls, pillars, roof, glass reveal), and when only the floor needs another material, give
  the floor a body of its own. List which faces wear each colour before giving a material to one.
- **Two heights for one thing.** A windscreen that stopped 13 cm under the side windows left two strips of roof and a step:
  the windscreen's top and the side windows' tops are one height, with one strip of roof above.

Measure it, as numbers and not by eye: for each window, how far its edges stand from the pillars beside it (0 where it fits;
past 1.2 mm either way it crosses a pillar or leaves a gap of wall), the glass inside the skin (its edges entering the skin by
1 cm at most and never passing a pillar), and, for each colour, how many faces wear it and where.

```js
// windows[i] sits between pillars[i] and pillars[i + 1]: its edges against theirs, metres
const off = windows.flatMap((w, i) => [w.from - pillars[i].to, pillars[i + 1].from - w.to])
const bad = off.filter(d => Math.abs(d) > 0.0012)   // not empty: a window crosses its pillar, or leaves a gap
```

### An example: the cottage, as a build

The cottage these rules make — 8 × 6 m, concrete outside and plaster within, a flat roof with its wooden soffit, a door that opens on a click, a window — as one build of one object, carved from one block, four parts, standing on the ground at its origin on a footing 0.8 m deep:

```json
{ "name": "Cottage", "objects": [{ "name": "cottage", "at": [0, 0, 0], "prims": [
  { "name": "shell", "kind": "solid", "at": [0, 0, 1.2], "size": [8, 6, 4], "colours": 2, "material": "plaster/concrete/concrete-046",
    "surface": { "faces": { "1": { "texture": "plaster/plaster/plaster-001" }, "2": { "texture": "wood/floor/wood-floor-051" } } },
    "bodies": [
      { "cut": "box", "at": [0, 0, 0.4], "size": [7.6, 5.6, 2.8], "colour": 1 },
      { "cut": "box", "at": [0, 2.9, 0.2], "size": [1.2, 0.6, 2.4] },
      { "cut": "box", "at": [-2.2, 2.9, 0.55], "size": [1.6, 0.6, 1.2] },
      { "add": "box", "at": [0, 0, -0.99], "size": [7.6, 5.6, 0.02], "colour": 2 } ] },
  { "name": "roof", "shape": "cube", "at": [0, 0, 3.325], "size": [9, 7, 0.25], "material": "plaster/concrete/concrete-046",
    "surface": { "faces": { "5": { "texture": "wood/planks/japanese-cedar-planks" } } } },
  { "name": "door", "kind": "door", "at": [0, 2.9, 1.4], "size": [1.2, 0.2, 2.4], "turn": [0, 0, 180], "style": "glazed", "hinge": "right",
    "material": "metal/painted/metal-029", "surface": { "faces": { "2": { "texture": "glass/clear/float" } } },
    "behaviour": { "type": "door", "trigger": "both", "reach": 2.5, "stay": 8 } },
  { "name": "window", "kind": "window", "at": [-2.2, 2.9, 1.75], "size": [1.6, 0.2, 1.2], "turn": [0, 0, 180], "columns": 2, "rows": 1,
    "material": "metal/painted/metal-029", "surface": { "faces": { "2": { "texture": "glass/clear/float" } } } } ] }] }
```



## 4. Quality: composition, from a description to a place

A place is a story laid on the ground: who lives here, what they do, where they walk, what the
eye finds first. Decide that before any coordinate. Then build from the ground up: the site, the
ways through it, what stands along them, what grows round them, what lights them.

### The whole

- **One thing to look at.** Each main view needs a focal point: the largest or tallest building
  (a hall, a chapel, a mill, an inn) on the square, a well or a big tree in its middle. Houses are
  smaller than it, sheds smaller still.
- **Fronts to the ways.** Doors, porches and the best windows face the square or the lane (each
  house's turn about z pointing its +y at it); backs face gardens and woods.
- **No grid.** Turn houses ±5–15° off their street, set them back 0.5–2 m unevenly, 3–8 m apart,
  in clusters of two or three with yards between. Vary width, depth, pitch, storeys and palette
  within the family: no two houses alike unless they are clones on purpose (a terrace of cottages).
- **Edges.** A place ends somewhere: a fence, a wall, a hedge, the wood's edge. Inside it, open
  ground to walk; outside, the land.

### Squares

- 15–30 m across, cobbles or flags (`paving/cobblestone/…`, `paving/stone/…`), its feature in the
  middle or a little off: a well, a fountain, a tree, a cross. Benches facing it; a lamp at each
  corner or in a ring of four.
- One slab of paving for the whole square, its top 2–4 cm over the highest ground under it; where
  the ground is lower, its side shows as a low edge of stone (`faces` 1–4 another material). On a
  slope: a terrace, its edge a retaining wall, steps (the `stairs` kind) down to the lane.
- Its edges are house fronts, low walls, trees: leave the corners open for the ways in.

### Ways: paths and lanes

- Every door joins the network. A footpath 1.5–2.5 m, a lane 3–4 m. Gentle curves — a point every
  6–10 m — along the contours, not straight up a slope. Each way one `road` (format.md): its points
  `[x, y]`, laid on the ground as it is placed, its edges mitred at the bends.
- Gravel or beaten earth (`ground/gravel/…`, `ground/soil/pathway-004`) for paths, cobbles for the
  square and the main lane: contrast with the grass. Avoid `cut-out` materials for a path's slab.
- A path stops at the square's edge, the porch's step, the door's threshold: not under them.

### Fences and walls

- Gardens: pickets 0.9–1.1 m (the `fence` kind, `"style": "pickets"`), white or weathered wood, a
  gap of 1.2 m where the path comes in. Fields and paddocks: rails 1.2 m, 2–3 rails. Stone
  walls: boxes 0.5 m thick, 0.8–1.2 m high, of rubble or fieldstone, each length laid on the ground.
- Fence three sides of a garden and leave the front to the path, or all four with a gate gap.
- One fence part runs a whole garden: its `points` round it, `[x, y]`, laid on the ground
  (format.md); a gap is where its points stop.

### Forests, groves, clearings

- **Species by place**: conifers (`fir`, `pine`, `cypress`, `blackPine`, `sugi`) on heights and slopes,
  `redwood` and `dawnRedwood` in damp valleys, broadleaf (`oak`, `maple`, `birch`, `poplar`, `beech`,
  `chestnut`) in valleys and round villages, `plane`, `zelkova`, `camphor` and `hackberry` along streets
  and squares, `willow` and `alder` by water, `feverTree` and `blueGum` where it is hot, `olive`,
  `cypress` and `pine` in the south, palms (`coconut`, `date`, `fanPalm`, `curvedCoconut` leaning over a beach, `dateClump` in an oasis)
  on hot coasts, `spindle` and `christmas` palms in gardens, `dead`
  ones sparingly. One dominant species 60–70 %, one or two others; bushes (`bush`, `oleander`,
  `fern`) at the edges and in gardens.
- **Meadows, beds and borders**: a meadow is `meadowGrass` with `rudbeckia`, `daisy` or `poppy`
  sown loose through it; beds hold `lily`, `gladiolus`, `columbine`, `heather` or `sunflower`, a few
  of a kind together; `hosta`, `monstera`, `strelitzia` and
  `cordyline` under palms in a hot garden. These are 0.3–1.3 m tall: 0.4–0.8 m apart, never one alone.
- **Ponds and shores**: on a lake's water (the build's `land` dug below its parcel's water, site.md),
  `waterLily` pads and `floweringWaterLily` blooms (`"params": { "flower": [r, g, b] }` for a colour of
  your own) in loose drifts of 5–15, 0.5–1 m apart, away from the banks' steepest stretches; round the
  water a band of `cattail` and `rush` where it is shallow and wet, `reed` (3–4 m) in stands of a few
  dozen behind them, `sedge` and `papyrus` between; `willow` and `alder` further back.
- **Spacing**: crowns may touch in a wood — 0.8–1.2 × the crown's width apart (twice its `reach`
  in catalog.json → `species`: an oak's ~7 m reach, 10–14 m apart in open woodland, 6–8 m in a dense
  wood); a row of poplars 5–6 m apart.
- **Variety**: seeds 0–5 give the six variants, `scale` 0.8–1.25; never twenty identical trees in a
  row unless it is an avenue.
- **Clearings**: a ring of trees round free ground, rocks and a fallen `dead` tree in it, the ring
  thinning towards its edge.
- **Keep clear**: no tree on a path, in a house or within its `reach` of a wall or a roof
  (`avoid`). Tall trees behind the houses frame them; one or two in front of a view, not in it.

### Animals: farms, paddocks, a village's life

- **Where they belong**: cows and sheep on a meadow or in a fenced paddock, horses by a stable, hens and geese in a
  farmyard or a run, a dog or a cat by a house; an elephant on a savanna's open ground; dinosaurs in a valley or a
  park of their own, open ground as wide as their walk — an apatosaurus 22 m long wants a clearing, not a paddock —,
  a tyrannosaurus alone or two, raptors in a pack, the plant-eaters in herds. A herd walks round its home
  and walks through whatever is built (format.md, Animals): put its home in the paddock's middle and its `territory`
  under the paddock's radius — a paddock of 30 × 30 m, 12; a hen run of 6 m, 5 —, or on open ground as wide as its
  species' own.
- **Few**: one herd a paddock, a few hens to a yard, a dog to a farm. A village's life is two or three herds round
  it, not a crowd in its square.

### Interiors

- **Every room**: a floor (boards, tiles), walls inside (the wall boxes' inner faces: plaster,
  panelling), a ceiling (the roof's underside, face 2, or a slab), and one warm lamp.
- **Furniture against walls**, a clear way from the door through the room (≥ 1 m — the avatar is
  0.6 m wide and everything is solid), and one focal piece: a hearth, a table, a bed, a counter.
- **A sofa, an armchair, a chair, a stool, a bed, a table — dining, coffee, side — or a desk: one part of the `furniture` kind**
  (format.md, *A piece of furniture*): its type, its model, its width and depth, a look; its seat its recipe's. Lighter than any
  piece built by hand, and sat on where it should be. **What dresses a room too**: a rug or a fitted carpet, a picture of a painting
  of the bank (its look), a plant, an ornament, a lamp, a coat rack — a part each; **and what a room keeps things in, a bathroom and
  a kitchen**: a wardrobe, shelves, a sideboard, a television; a toilet, a basin, a bath, a shower; a run of kitchen units, an
  island, tall units — each its back to a wall. **A room furnished whole**: one part of the `room` kind (format.md, *A furnished
  room*) — its type, its floor, its walls, windows and where it is come into — lays all of it by what the room is, what is sat on
  parts of their own; the ways between its doors stay as wide as a doorway, whatever stands. **A house furnished whole**: a
  house of the `house` kind with `"furnished"` (format.md, *A house that comes furnished*) — one word, and each of its rooms is
  such a part, laid out from its own plan, with what is sat on in it — a living room's sofa facing its television, its fireplace
  and a piano by its floor, pictures, the system's mirror by the front door, over each dresser and each basin, a study's desk and a
  kitchen's worktops laid —; write nothing beside the house. Houses alike but for
  their `variant` are each furnished their own way — another wood tone, other proportions, a cloth colour to each room —, the
  same models and not a material more: vary `variant` along a street.
- **Each other piece of furniture one `solid`**, never a part a leg: its plates `add`ed side by side (`"join": "none"`), a leg
  `mirror`ed, a row `repeat`ed, each look a colour. A table is its top 0.04 m and its legs, one part; a chair its frame
  (legs, seat and back) one part, with its `seat` target; a bed its frame, mattress, duvet, pillows and headboard one part of
  three looks; a shelf a box with its shelves `cut` (one cut `repeat`ed); a rug a box 1 cm thick (`fabric/carpet/…`); a hearth
  a stone box with its opening `cut`; a barrel a cylinder. Bevel (`bevel` kind, `radius` 0.01–0.03) only where hands touch
  and a plain edge shows (recipes.md).
- **A hearth that burns**: embers with fire's particles under the flue, smoke on the chimney's cap
  outside (effects.md); a cold one, neither.
- **The lamp** is a part of the house's object, under the ceiling or on a table:
  `light: { on: 'night', range: 5, color: [1, 0.72, 0.42], intensity: 0.9 }` on a small emissive
  shade or bulb. Its light leaves through the windows' glass onto the ground outside: that is
  what makes a village look lived in at night.
- **Room for the camera**: it follows 4 m behind the avatar; rooms under 4 m across or ceilings
  under 2.8 m are seen through walls. Check the inside view.

### Night

- **Warm and few.** Lamps warm (`[1, 0.72, 0.42]`, about 2,700 K), the moon cool already. Lights on
  `'night'` cost nothing by day; out in the open a light fades out by day anyway.
- **Street lamps**: a post 3.2–3.8 m (a thin cylinder of dark metal or wood), a lantern on it — a
  small box or cylinder whose glass face is emissive (`emissive: 0.8`, no texture, a warm colour) —
  with `light: { on: 'night', range: 7, color: […], intensity: 0.8 }`, a spot down if it should
  light only the ground (`cone: { angle: 70, softness: 0.5 }`). One lamp object, cloned along the
  lane every 12–20 m, alternating sides, and round the square.
- **A lamp in every house that is lived in**: a warm pendant or lantern, `on: 'night'`, range 4 m,
  intensity 1, a little behind the middle of the room whose windows face the square or the way: a
  window looks lit from outside by the wall seen through it. Its walls — parts of the same object —
  keep its light in. Lit windows are what make a village at night; a dark house is a choice the story
  makes, not a saving.
- **Its price**: the village's five houses, a campfire and four street lamps — 10 lights, 8 within
  30 m of one another, 4–5 m each — cost 0.40 ms at its square by night, 0.29 ms by day; twelve at
  5–7 m once took its frames past 8.33 ms. Short ranges and at most 8 lights round any place keep a
  night within budget (budget.md).
- **Smoke from every chimney whose hearth burns** (`"particles": "chimney"` on the cap) — in a
  lived-in village, all of them.
- **Fires**: a campfire on the square, an inn's hearth, a torch by a door. Their flames light 2 m and
  only the two nearest light at all: a fire that lights a square or a room does it with its embers'
  own light (effects.md), counted with the lamps.
- **Count them**: keep the lights within 30 m of one another to 8 at most (the check counts them).
  A lantern that only needs to glow takes `range: 0`: always lit, no light cast, no cost.
- **What shows at night** is what lamps reach: the square, the doors, the ways. Put the lamps
  where people would need them, and look at the night pictures.

### Palettes

Pick a family per role and stay in it: walls two or three tones of one material family, roofs one
or two, timber one, paving one or two, plus the ground's own green and brown. Compare the
catalog's `color`: walls light (plaster, limewash) or mid (stone, brick); roofs darker or
warmer; timber darkest; paving mid and grey-brown, so that the houses stand out of it.

| Region | Walls | Roofs | Timber | Paving and ways | Trees |
|---|---|---|---|---|---|
| Northern village | `plaster/plaster/beige-wall-001`, `plaster/plaster/painted-plaster-wall`, `masonry/stone-blocks/stone-wall` | `roofing/slate/roof-slates-02`, `roofing/tiles/grey-roof-tiles-02` | `wood/planks/planks-brown-10` | `paving/cobblestone/cobblestone-01`, `ground/gravel/gravel-floor` | oak, birch, fir |
| Mediterranean | `plaster/concrete/concrete-wall-003`, `plaster/plaster/plastered-wall` | `roofing/tiles/clay-roof-tiles-02`, `roofing/tiles/clay-roof-tiles-03` | `wood/planks/oak-wood-planks` | `paving/tiles/patio-tiles`, `ground/gravel/sandy-gravel-02` | olive, cypress, pine |
| Cottage country | `masonry/stone-blocks/rustic-stone-wall-02`, `masonry/brick/red-brick` | `roofing/thatch/reed-roof-04`, `roofing/thatch/thatched-roof-002a` | `wood/planks/brown-planks-03` | `paving/cobblestone/cobblestone-02`, `ground/soil/pathway-004` | oak, willow, bush |
| Log and timber | `wood/logs/bark-brown-02` (logs), `wood/planks/wooden-planks` | `roofing/slate/roof-slates-03` | `wood/planks/planks-brown-10` | `ground/gravel/rocky-gravel` | fir, pine, birch |

Use only ids from the catalog (catalog.json → `materials`): an unknown one is refused. Stay off `look: ["glows"]` materials (lit facades) unless the build is a city at
night, and off `cut-out` ones for anything solid: they are for fences, grates and leaves.

### Mistakes to look for

1. Objects floating over the ground or buried in it — survey; footings down past the lowest ground.
2. A grid of identical houses; everything at right angles to everything.
3. Houses showing their backs to the square; doors opening onto nothing.
4. A door or window turned inside out (its front is its −y), or a window in a solid wall (no
   opening cut for it).
5. A shut door the avatar cannot open: give it the `door` behaviour (or build it open).
6. A roof that does not cover the walls, a gap under it, gables open to the sky.
7. Two faces in one plane (a floor's top on a footing's top): they flicker. Make the two one block, or offset 1–2 cm.
8. A texture stretched or tiny: `scale` set by hand — leave it out.
9. Spheres sized as boxes (their size is height, depth, width).
10. Too many lights, all at 10 m; a room's lamp in an object of its own, lighting through walls.
11. Glass everywhere: see-through faces are the dearest to draw.
12. One object of a thousand parts, or a thousand objects of one part.
13. Paths straight up slopes, or floating over a bump (lay them in short legs).
14. Trees on paths, in houses, crowns through roofs.
15. Rooms the camera cannot get into.
16. Overlapping pieces of one surface; boxes that touch round a door, a window or an arch; an open joint between a wall and its opening: carve the wall
    as one block (method.md, recipes.md).

## 5. Limits and the budget

The person's machine draws at 120 Hz: **8.33 ms of GPU a frame** at 1445×767 @2x (a 16" M2 Max),
in every view, on foot included. The world takes most of it before anything is built — on foot by
day about 7 ms, by night about 7.4 ms — so a build lives on the remaining 1 ms or so: **≤ 0.5 ms
for the densest view of a build by day**, its night views with every lamp lit within the frame too.

### What one build may bring

The editor checks every build against this before it can be placed, and so does the check script
(`node skills/ovgrid/scripts/check.mjs <build.json>`): past **fair**, it says so and why; past **most**, it
refuses the build. Counted with every clone (a clone's parts draw again).

| | fair | most | Why |
|---|---|---|---|
| parts | 1,500 | 4,000 | each an instance; the reference village is 65, rethought (535 as prims) |
| triangles | 150,000 | 600,000 | at the finest level, near the camera; round shapes are the dear ones |
| materials | 40 | 96 | each ~150 kB for every visitor to fetch, ~700 kB up close; past 16 within 10 m, the nearest blur |
| lights | 12 | 32 | the renderer lights with the 32 strongest in view — of lamps out of doors (`"outdoors": true`) the nearest alone, so a build's count once together |
| crowd | 8 | 16 | lights within 30 m of one another: past 8 each pixel takes the dearer, clustered path |
| systems | 12 | 48 | particle systems: each a draw of its own; 128 in view at most, the nearest |
| particles | 1,000 | 3,000 | in the air at once; the world draws 1,500 a frame for everything in view, thinning each alike past it |
| moving | 30 | 120 | objects, clones and parts with a behaviour: 20 cost 0.02 ms of GPU and 0.05 ms of physics. The parts of one lift's `group` — its car, its buttons, its displays, the leaves of its doors — count as one: they go as one, and only when it is called; of an object that is itself a lift heading its group (a space elevator's car), with whatever of its group stands in other objects — its landings, the rings round its way |
| scripts | 8 | 32 | the 32 nearest run; each has its own 16 MB and 5 ms an event |
| trees | 400 | 2,000 | cheap on the GPU, but each a record to sign and send; forests are painted with the brush |

Besides: **an object holds at most 256 parts** (split a village into objects: each house, the
square, each run of fence), a part's `light` reaches **10 m** at most, a build is at most 2 MB of
JSON. Parts are what a build weighs on every peer — each a record signed, kept and sent to whoever
comes —, so a shape a `solid` makes in one part (a hull, a rail, a wheel and its spokes) beats a
pile of prims. A solid comes to at most 5,000 triangles before its smoothing; each step of smoothing
multiplies what came before it by 4, 9 or 16, held to 5,000 near, its cage alone far away.

### What a place may hold

The same check counts what already stands within **60 m** of the build's anchor — everyone's, as
the editor sees the shared world — with the build:

| Within 60 m | fair | most |
|---|---|---|
| parts | 3,000 | 10,000 |
| lights | 16 | 48 |
| systems | 24 | 96 |
| trees | 3,000 | 10,000 |

A place past its *most* takes nothing more: build lighter, or somewhere else.

### What a build costs

| Thing | Cost | So |
|---|---|---|
| Parts | Each is an instance of a shared mesh; culled whole, then part by part; four levels of detail by its size on screen | Thousands are fine; tiny parts far away are dropped |
| Triangles | What the GPU draws: at the finest level near the camera, coarser with distance (a 1 m part steps down at about 8, 32 and 59 m; a 10 m part at 84, 318, 591 m) | Round shapes at the finest level are the dear ones: a sphere 528, a torus 1,152, a box 12–108 |
| Distinct meshes | One per shape, kind recipe (and size, for kinds whose mesh depends on it) and level; a draw per mesh, level, face and pipeline. Textures add no draws | Reuse shapes and sizes: 26 parts of a cottage were 4 meshes |
| An object far away | One simplified mesh for all its parts, shared by its clones, once it is small on screen | Group what is seen together into one object |
| Insides | Of an object whose glass closes rooms — a house's, a building's, a hall's, its `window`s and glazed `door`s `lit` —, what furnishes its rooms (the `room` kind's, the furniture and tableware kinds' standing in a room's box, a storey's inside laid by nearness, a building's stair) is drawn for one object alone: the one the viewer stands before, within 6 m of its windows or inside it, dissolved in. Of every other, nothing of it, nor its shadow; from afar its far mesh is its shell. A house's furniture out of doors — its terraces' loungers, a table under its parasol — shows from within 25 m; a vehicle's inside — a coach's benches and fittings, ours' seats — from within 15 m | Furnish every room: an inside costs only where someone stands before it. Look at it from before its windows or from in it |
| Clones | A transform each; the original's parts, meshes and far mesh shared | Clone what repeats unchanged |
| See-through faces (glass, water, `opacity` < 1) | A pass of their own, sorted far to near, no hidden-surface removal: ~0.3 ms for a layer covering the screen | Small panes; no big translucent walls; no glass behind glass |
| Cut-out materials (fences, grates) | Discard fragments, defeating the GPU's hidden-surface removal | Small things only |
| Media (videos, GIFs, stickers on faces) | The 8 nearest faces with media get a screen each (18.9 MB of video memory once one is near). A video's new frame is copied in ~0.2 ms, a sticker's in ~0.3 ms (480 × 270). Nothing at all without a face with media near | On a board's front, not its whole surface; a few near one another (format.md, Media) |
| Pages (HTML on a face) | The 8 nearest take the screens with media, drawn when they change — 0.3–0.5 ms a page where the browser has HTML-in-Canvas —, each page's drawings 2 % of the GPU at most and what blurs left out, a texture each (2.4 MB at most); the rest show still, 32 at once, 0.8 MB each, made smaller once and mipmapped; a page that lights itself is a light round it, counted with the lights; an effect it is drawn through costs only its face's pixels, nothing measurable at a board's size (a CRT, Liquid Glass); nothing at all without a face with a page near. An action — a stroke drawn too — is a write in the world's graph — a person's one a second, what they do between going with the next —, and today every write has every peer save the whole graph again (200 ms at 15,000 nodes) | On a board's front; changed by its script a few times a second at most; actions for what people do now and then — signing, voting, a visit —, never a stream (format.md, Pages) |
| Lights | Per lit pixel within range. Up to 8 in view: every pixel tries all; more: clustered, dearer; the 32 strongest kept. Off by day outdoors; `'night'` ones cost nothing by day | Few, short (≤ 10 m, 5–8 typical), ≤ 8 within any 30 m |
| Glow | A half-resolution pass when anything glows in view | Halos for a few lanterns, not for every window |
| Particles | Symbolic: a flame 3–4 cards, smoke 3–5 puffs; one budget a frame for every system in view (1,500 particles, 0.6 of the screen covered), thinned alike past it; past 30 m a part throws its first layer only, past 200 m nothing. Blended ones (smoke, steam, fog) are the dearest where they fill the screen | A chimney for each burning hearth, a few fires, fog in one or two hollows (effects.md) |
| Trees | Full mesh near, simplified mid-way, an impostor far; culled and drawn on the GPU | Hundreds are cheap: a 5,000-tree forest costs −0.4 ms on foot (it hides terrain), +0.4 ms from 150 m above |
| Animals | A herd is one record; each animal 240–440 triangles, posed in the vertex stage, one draw a species in sight, drawn while it covers 4 px (a hen from 60 m, an elephant from 400 m); 48 of a species at once, the nearest; nothing sent as they move | A few herds where they belong — a paddock, a farmyard (format.md, Animals): five cows in view cost +0.01 ms; a dinosaur is 440 triangles moved by its own clips, its files 34–49 KB fetched where one is |
| Shadows | Everything built casts within 250 m; redrawn when it changes or the light moves | Nothing to do |

Triangles per shape at its four levels (catalog.json has every preset and kind, at their defaults):
cube 12 / 12 / 48 / 108, cylinder 24 / 36 / 90 / 192, sphere 24 / 54 / 180 / 528, prism 8, rock
60–480, door 136–208, window 72–96, roof 16, fence (4 m of pickets) 60–444, column 124–348. Trees:
250–4,600 triangles in full, about half simplified (catalog.json → `species`).

### Measured (busy-time union, 1445×767 @2x, against the same view without)

| View | Cost |
|---|---|
| The reference village at its square by day: 595 parts, 11 particle systems, smoke from five chimneys | +0.29 ms (a frame of 6.3 ms) |
| The same by night, every house lit: 10 lights, 8 within 30 m of one another, 4–5 m | +0.40 ms (a frame of 6.9 ms) |
| A lit room from inside: the log cabin by night, its bulb on or off | the same, 4.9 ms a frame: a room's own lamp costs nothing more |
| A campfire 6 m off, by night: with its light / without | +0.20 ms / +0.06 ms |
| On foot inside 5,000 trees / 150 m above them | −0.39 ms / +0.41 ms |
| 20 things moving by themselves | +0.02 ms (0.05 ms of physics) |
| An emissive sphere on the grass at night; lava at night | +0.25 ms; +0.31 ms |

The village's lights were not always so cheap: with twelve at 5–7 m, ten of them within 30 m of one
another, its square by night once cost twice as much and took frames past 8.33 ms. Kept to ten at
4–5 m, the renderer's cheaper path holds — the budget's `crowd`.

### What to aim at

*Fair* and *most* are ceilings: the editor refuses past *most*, and says so from *fair*. They are not what to aim at. Aim at what a
rethought build weighs: the reference village is 65 parts for five houses and their furniture (535 as prims); a cottage with its
door and window is four; a chair one or two. Count your own parts, clones aside: past a hundred for one house with its furniture,
something is piled (recipes.md). Parts are not draws: a gathered solid wearing textures is a mesh of its own, so look at the
check's *distinct meshes* and measure before you give a build of many.

### When it is over

Clone what repeats; kinds instead of piles of prims; fewer spheres and tori (a box where nobody sees
it is round); fewer, larger parts where many small ones do one thing; shorter and fewer lights;
fewer, larger panes; sober particles; fewer trees nearest the views — and say what you simplified
(plan.md).

## 6. Interactivity: what makes a place alive

Smoke from the chimneys, a fire in the square, lamps at night, doors that open, sails that turn, a
ferry, a lock only its owner opens. Every effect is part of the build file, checked by every peer,
played out the same for everyone from the record and the clock — whether its owner is there or
not — and drawn within the frame's budget (budget.md).

### The panel first, code last

1. **A property** — `light`, `particles`, `behaviour`, a face's `emissive` and `glow` — is what the
   card sets and what a build writes. No code, nothing on the network once written, nothing that
   stops when its owner leaves; it costs only its drawing. Reach for it first.
2. **A script** only for what no property can say: a condition (a key, a lock, who may open), a
   sequence (a bell that rings, then stops), a reaction to something other than a click or the
   night, a state that is kept (a switch, a counter).

### Particles

Particles here are **symbolic**: a flame is three or four cards, smoke three to five puffs, sparks
a couple and only close by — a sign of fire, smoke or steam, drawn within one budget a frame for
every system in view (1,500 particles), each thinned alike past it.

`particles` on a prim: a kit's name — `"campfire"`, `"torch"`, `"chimney"` — one layer —
`{ "preset": "smoke", "scale": 1.5, "amount": 0.8, "tint": [0.8, 0.8, 0.8] }` — or up to four layers
in a list. The presets: `fire`, `smoke`, `sparks`, `steam`, `fog`, `fountain`, `snow` (soft
flecks), `snowflakes`, `rain`, `fireflies`, `magic` (magic dust), `bubbles`, `confetti`, `leaves`
(falling), `exhaust` (a jet engine's or a rocket's flame, straight out of its part). `amount` (0.1–4) is how many, `scale` (0.1–10) how large and how far they go, `tint`
multiplies their colours; any of a preset's own parameters may be given over it. Every name, range
and each preset's own values: catalog.json → `particles`. A string names a kit only: a preset is
`{ "preset": "steam" }`, never `"steam"`.

- **Their shape**, drawn by the shader, no image, sharp however near: `"shape"` is `soft` (a soft
  puff: fire, smoke, steam, fog — the default), `drop` (round end first along its motion: rain),
  `flake`, `sparkle`, `bubble`, `leaf` (petals too, in their colour), `heart`, `confetti` or
  `firefly` (a glow that comes and goes). Any preset takes any shape: `{ "preset": "snowflakes",
  "shape": "heart", "color": [[1, 0.4, 0.6], [1, 0.8, 0.9]] }` rains hearts. `"variety"` (0–1): how
  far each particle's hue strays from its colours — 1 every hue (confetti), 0.1–0.2 a little (leaves).

- **Thrown from the top of the prim**, in a cone round its own +z, then carried by the world's up,
  east and north (`accel`, `drift`). Put the emitter where the effect starts — a chimney's cap,
  the embers, a torch's head, a fountain's nozzle — upright. A `collisionOnly` part throws nothing;
  a `phantom` one does: emitters are phantom.
- **Steady**: leave `since` out and they have always been going. `"on": false` keeps a layer
  switched off.
- **While it runs**: `"running": true` on a layer of a vehicle's part — or of what runs a route —
  throws it only while that runs: driven, here or by another, or on its Auto or its route. It comes up
  over 3 s as it starts and dies away as it stops, as a helicopter's rotors do; still, none of it, at no
  cost. An engine's flame, a car's exhaust smoke, a steamer's funnel. On anything else it never shows
  (the check says so).
- **As it pushes**: `"thrust": "ahead"` on such a layer throws it longer and stronger the faster its vehicle goes along
  its own +y, `"up"` the faster it goes up or down its own z; a third of itself while it does not — a starship's main
  engines and its lift engines (vehicles.md, A starship).
- **Flames light only by their part's light**: without one they glow and light nothing. With it on
  (`true` or `"night"`), the part lights as its `light` says — glowing embers (`emissive` 1, warm)
  with `"light": { "range": 5, "flicker": 0.35 }` light a room or a square — and the two nearest
  flames in view add 2 m round them, flickering. `{ "on": "night" }`: its light at night only (the
  flames burn on).

| Particles | For | Emitter | Notes |
|---|---|---|---|
| `"chimney"` | every chimney whose fire burns | the chimney's cap | a few puffs, fewer the farther (all within 15 m): to be read from a square 20–40 m off, `[{ "preset": "smoke", "scale": 1.6, "amount": 2.5 }]` |
| `"campfire"` | a fire in the open: a camp, a square at night, a smithy | embers in a ring of stones, under crossed logs | flames, sparks and smoke |
| `"torch"` | a torch on a wall or a post, a brazier | the torch's head | |
| `{ "preset": "fire", "scale": 0.5 }` | a hearth, a stove, an oven | embers on the hearthstone, under the flue | its smoke leaves by the chimney's cap |
| `{ "preset": "fire", "scale": 0.12 }` | a candle, a lantern's flame | the wick | |
| `{ "preset": "steam" }` | a kettle, a laundry tub, a hot spring, a bath house's vent | the water's surface | |
| `{ "preset": "smoke" }` | a smouldering ruin, a kiln, a charcoal pile | | |
| `{ "preset": "fog" }` | low ground: a valley floor, a shore, a marsh, a graveyard | a slab sunk a few cm under the ground (drawn, unseen) | slow and wide (a 4 m disc); see the costs |
| `{ "preset": "fountain" }` | a fountain's jet | a nozzle at the water, upright | `floor`, negative: how far under the nozzle the drops stop (the basin's water) |
| `{ "preset": "snowflakes" }` | snow over a place | high over it | an 8 m disc by default; `snow` the same as soft flecks |
| `{ "preset": "rain" }` | a shower under a cloud, a dripping eave, a waterfall's spray | the cloud's or the eave's underside | a 2.5 m disc, drops falling ~7 m; `radius` wider for a field |
| `{ "preset": "fireflies" }` | a garden, a meadow or a pond at night | a slab in the grass (drawn, unseen) | a dozen in a 3 m round, wandering |
| `{ "preset": "magic" }` | a wizard's table, a portal's rim, a wishing well | where the magic is | sparkles in colours, bursting and rising |
| `{ "preset": "bubbles" }` | an aquarium, a cauldron, a bath | the water's floor or surface | rising and wobbling |
| `{ "preset": "confetti" }` | a party, a stage, a wedding arch | at the floor, upright | thrown up in every colour, fluttering down |
| `{ "preset": "leaves" }` | autumn under a tree, a windy lane | in the crown, 4–6 m up | falling, fluttering, drifting east |
| `{ "preset": "exhaust", "running": true }` | a jet engine, a rocket, an afterburner — on a vehicle | the nozzle's face: the part turned so that its +z points the way it blows | whitish to blue and almost see-through, ~2 m long from a nozzle ~0.5 m across; `"scale": 2` for one 1.3 m across; `"alpha": [0.1, 0]` brighter, towards white-hot |

```json
{ "name": "chimney cap", "shape": "cube", "at": [3.3, -0.8, 7.1], "size": [0.84, 1.04, 0.1], "material": "paving/stone/granite-tile-04", "particles": "chimney" },
{ "name": "embers", "shape": "hemiSphere", "at": [0, 0, 0.05], "size": [0.5, 0.5, 0.18], "color": [1, 0.38, 0.08],
  "surface": { "emissive": 1, "glow": 0.3 }, "particles": "campfire", "light": { "range": 6, "flicker": 0.35 }, "phantom": true }
```

### Light at night

- **Lamps** (`light`, format.md): warm (`[1, 0.72, 0.42]`), `on: "night"`, ranges of 5–8 m; one
  for each room that is lived in, a part of its house's object (its walls then stop the light, its
  windows let it out); a lamp by its door out of doors, `"outdoors": true` — the nearest of them
  lights the ground, the rest glow, never in a room's place; street lamps along the ways and round the square, near enough for their pools
  to touch (below), one lamp object cloned.
- **A lamp shines from where it glows**: a part's light comes from the middle of its glowing faces — a street lamp's
  from its lantern, a floor lamp's from its shade, a screen's from its face —; a light of its own on a part that glows
  nowhere, from the part's middle. A street lamp of the street kind — a `lamp`, an `arm` or a `double`, its lantern's face 2
  given `"emissive": 0.9` and the part `"light": { "on": "night", "range": 0 }`, no `zone` and no `cycle` (format.md, *What
  stands in a street*) — lights the ground by night on its own: warm, down from its lantern, 10 m from it at the most — the
  twelve nearest the eye, the rest glowing —, and is none of the lights a build is held to. By its style its lantern is
  5.4–5.9 m up on a 6 m `lamp`, 6.9–7.7 m at the end of an 8 m `arm` and 7.9–8.7 m over a 9 m `double`'s post (one light for
  both its heads), so its pool on level ground is 8.1–8.4, 6.3–7.2 and 4.9–6.1 m round: pools touch where `lamp`s stand
  16 m apart at the most, `arm`s 12.5 and `double`s 9.5. At their edges the light has faded to nothing: stand them nearer for
  a way lit all along. Given a `range` of its own instead (up to 10), it is a light of the build's as any other — counted
  among them, lit as its `on` says, with no cone but one it is given. A lamp out of doors on what has rooms — a house's by
  its door, `"outdoors": true` (format.md) — lights the ground by night too, held apart from those twelve: the nearest one of
  them lights round it, the rest glow.
- **Fires are lights**: an inn's hearth can be its only lamp; a campfire lights a square.
- **What only glows**: `light: { "range": 0 }` — a lantern for looks, embers — lights nothing and
  costs nothing; but a street kind's `lamp`, `arm` or `double` `"on": "night"` lights the ground as well (above).
- **On a cycle**: `"cycle": [every, from, to]` (seconds) in a part's `light` — it is on only from
  `from` to `to` of every `every` seconds of the clock every peer shares, its glow with it, and off the
  rest: a traffic signal's lamp, a beacon, a barrier's lamp that blinks (`[1.2, 0, 0.6]`). `to` before
  `from`, on across its cycle's turn. With `"on": true` by day as by night; with `"on": "night"`, by
  night alone. Nothing is sent of it: every peer works it out. A signal is three such parts —
  `{ "shape": "cube", "size": [0.2, 0.016, 0.2], "color": [0.1, 1, 0.35], "surface": { "emissive": 1,
  "glow": 0.4 }, "light": { "on": true, "range": 0, "cycle": [32, 0, 5] } }` its green.
- **Every house lived in has its lamp**, and every chimney over a burning hearth its smoke: a dark
  house — a lamp `on: false`, a cold hearth, no smoke — is for a story that asks for one.

### Behaviours

`behaviour` on a prim, on an object (in `objects`) or on a clone (format.md has the fields and an
example; catalog.json → `behaviours` every range).

| Type | For | How |
|---|---|---|
| `door` | every door people use | the door kind shut, `{ "type": "door", "trigger": "both", "reach": 2.5, "stay": 8 }`: it opens as someone comes within 2.5 m or on a click, and shuts once they have gone; `"click"` for a door that waits to be knocked on |
| `slide` | sliding doors, shutters, hatches, a shop's window | `{ "type": "slide", "x": -1.3, "trigger": "both", "reach": 2.5, "stay": 12 }`: along its own x as someone comes near or on a click, back by itself; a shutter on a click alone. Near is measured from its box's middle: a great leaf's box reaches to where it should sense — a hangar's two leaves each from its portal's middle, opening together |
| `spin` | windmill sails, a water wheel, a weathervane, a carousel, a sign | an object whose own z is the axle: sails `"turn": [90, 0, yaw]` (axle level), `{ "type": "spin", "speed": 12 }` °/s |
| `bounce` | a ball, a toy, a sign that jumps | `{ "type": "bounce", "height": 0.6 }`: up along its own z and back as a ball falls, over and over; whoever stands on it goes with it |
| `move` | an elevator, a lift bridge, a ferry, a moving platform | an object, `{ "type": "move", "z": 3.2, "speed": 1.5, "wait": 4 }` — its own axes, there and back |
| `lift` | a lift between floors that waits to be called: in a house, a tower, a vessel | its platform, rails and buttons, parts of one object, each `{ "type": "lift", "stops": [-3.8, -7], "group": "lift", "button": "none" }` — a floor's button `"button": "stop", "stop": 1` —, a `call` button at each stop; its floors shown, parts of the `lift` kind (format.md): over each call button a `display` with `"button": "none"` and its `"landing"` — the stop it stands at, 0 where it is kept: the one place that landing shows its floor, no number beside it —, a `display` that goes with it on its post, its buttons one `panel` (`"button": "panel"`: a click on it to the stop of the button it falls on); with doors: each leaf `"door": 0.85` (how far it slides open along its own x) and, a landing's, `"landing": 1, "button": "stop", "stop": 1` — it stays there, opens while the lift stands there and calls it on a click (a `building` has all of this by itself) |
| `belt` | a conveyor, an escalator, a moving walkway | `{ "type": "belt", "speed": 0.6 }` carries along its own y; stairs rise along their y: a flight of the stairs kind given it carries one up it (or down it, below 0) a step at a time, a box pitched along its slope smoothly |
| `swing` | a swing's seat, a porch swing, a hammock, a spring rocker — what swings while sat on | a prim with a `seat`, hung from the middle of its box's top, `{ "type": "swing", "angle": 30 }`: still until someone sits on it, then to and fro about its top along its own x, as a pendulum as long as it is tall; still again once they are up. On a spring, about its foot and as often as its spring has it: `{ "type": "swing", "angle": 12, "about": "foot", "period": 1.3 }`; a see-saw's beam about its middle, `"about": "middle"`. The street kind's `swing`, `rocker` and `seesaw` stand theirs so by themselves |
| `chute` | a slide ridden, a zip line, a ride along a way once | a prim with a `seat`, `{ "type": "chute", "step": 0.05, "points": [[0, 0.1, 0.05], [0, 0.2, 0.1]] }`: still until someone sits on it, then carried once through its points from where it is kept, a point every `step` s (repeat a point to stand still a while), held at the last while they still sit, back where it is kept once they are up. The street kind's `slide` stands its rider so by itself, its way up the ladder and down the chute |
| `passage` | in and out of a vehicle — or anything closed — by a click, standing | its hull's parts `{ "type": "passage", "way": "in", "x": 0.6, "y": 3, "z": 1.6 }` (its floor inside, in its object's frame), its door's `"way": "both"` with the same place: a click on its door from inside puts one out past it |
| `route` | a tour boat, a train, a cart on its round | an object, `{ "type": "route", "points": [[0, 40, 0], [30, 60, 0], [60, 20, 0]], "speed": 3, "stop": 10 }` — through its points and on again (`"mode": "back"`: there and back — a train tail first, its front kept; anything else turned round at each end), turning to where it goes, stopping at each (`"at": "ends"`: only where it is kept) |
| a chairlift | a ski slope's lift | its stations, pylons and cable standing still; each chair an object on a `route` round the cable's loop — every one the same points and speed, set off a share of its round apart (`since`, ms), so they keep their spacing —, `phantom`, its seat sat on two abreast and carried; round each bullwheel its points gone through along handles, as a circle's quarters are drawn |

- **What people ride carries them**: a behaviour on an object carries the avatar standing on it, and so
  does a part moving inside its object — a lift's platform in a building or a vessel, as it goes.
- Slow is believable: sails 6–15 °/s, a water wheel 20–40 °/s, an elevator 1–2 m/s.
- Everything moves the same on every peer from the clock: no two players see a different ferry.

### Vehicles and routes

Cars, motorbikes, boats, trains, helicopters, planes and a starship people drive: vehicles.md — a starship goes to
space, across the planet and back on its own (vehicles.md, A starship). What carries people by itself is an
**object with a `move` behaviour**: a ferry across a river, a lift up a
cliff, a cable car, a platform — there and back, waiting at either end, carrying whoever stands on
it. Give it a floor wide enough to stand on (≥ 2 × 2 m), rails round its edge, a landing at each
end level with its floor, and a speed people can step on and off at (1–2 m/s, `wait` 5–10 s).

```json
{ "name": "ferry", "at": [0, -30, -0.2], "behaviour": { "type": "move", "y": 60, "speed": 1.5, "wait": 8 }, "prims": [ … ] }
```

Through several stops, a **`route`**: its `points` in its own frame (up to 64 — a train's, up to 256: a line round a city —, `[x, y, z]` m, from
where it is kept through each in turn), on a smooth curve, `"mode": "round"` and on again or
`"back"` the way it came, `"stop"` seconds at each point — or, with `"at": "ends"`, only where it is
kept (and, there and back, at its last point too): its port, its station — slowing into it and
away, turning to face its way (`"face": "yes"`). Or at the points it **calls** at:
`"calls": [2, 5, [7, 20]]` — its points' numbers (1 its first), each a stop as long as `stop` says,
or `[n, seconds]` that long; it then goes through its other points and stops besides only where it
is kept: a bus at its shelters, with points between them that shape its way — its waits to the
millisecond. **By a timetable**: `"every": 600` — its round takes that many seconds exactly, what is
left of it waited out where it is kept: a train every ten minutes, a car written to find its signals
green. Say it for whatever must keep time with something else on the shared clock: a round of
95.83 s is anywhere on that clock by now, one of 96 s where it was written to be. A boat takes
`"water": "yes"`: it keeps its height over the sea wherever its points are. It carries whoever stands
on it, as `move` does.

A tour boat round from its port and back, stopping only there — 30 s to get on and off:

```json
{ "name": "tour boat", "at": [0, -40, 0.3], "behaviour": { "type": "route", "points": [[0, 30, 0], [40, 60, 0], [0, 90, 0], [-40, 60, 0]],
  "speed": 3, "stop": 30, "at": "ends", "mode": "round", "face": "yes", "water": "yes" }, "prims": [ … ] }
```

Its benches `"seat": true`: whoever sits on them goes round with it (vehicles.md).

Every peer sets it off from the same moment, so that every player sees the boat in the same place.

### Scripts

For what no property can say — a condition, a sequence, a state kept, a reaction to someone near or
to the night — a prim takes a **script**: JavaScript, the source as a string in its `script` field,
run by every peer near it (within 100 m, the 32 nearest), each in a sandbox of its own (QuickJS in
WebAssembly): no page, no network, no storage, nothing but its API.

| | |
|---|---|
| `on(event, handler, options?)` | `'click'` `({ who, face, target, uv, values })` — who clicked (an address, lower case; null if not signed in), on a page the `id` of the element it fell on, where on the page (across and down, 0–1) and its fields as the clicker had them (by `id`, a box's or a radio's by its `name`); `'near'`, `'away'` `({ who, count })` — someone within `options.radius` m (0.5–32, 5 unless said), and gone; `'day'`, `'night'` — the sun crossing the horizon where it stands, once at start as it is; `'change'` `(props)` — what is kept of it changed |
| `every(seconds, handler)`, `after(seconds, handler)`, `cancel(id)` | timers on the shared clock (0.1 s at least) |
| `set(props)` | what it shows, here and now, over what is kept: every peer running it shows the same; nothing written |
| `keep(props)` | the same, kept: written by its owner's peer, signed, for everyone — at most once a second |
| `get()` | its properties as shown |
| `touch()` | opens or shuts what opens on a click (its door or slide, or its object's), as a click would |
| `award(who, points, reason, match, score)` | gives `who` (a click's `who`) points (XP), once per call: signed on its owner's peer alone, and counted only if its owner is OVGrid's master account or an issuer it certified — a bell rung, a race won. Its match (`startMatch`'s; none, the hour's) gives one player at most 50 XP, and a match begun within 5 min of the last gives nothing; `score` is shown as their best in the Profile |
| `startMatch(name)` | a match's id, to give `award`: one round of the script's game |
| `hasUnlock(id)` | whether the player of the peer running it has an unlock (a level's title, one bought with coins): what each peer shows its own player |
| `calendar()` | the world's calendar where its prim stands, now: `{ weekday, weekdayName, weekend, week, weekOfSeason, season, seasonName, dayOfSeason, dayOfYear, year, hour, day }` — a week of 7 days from Monday (Saturday and Sunday its weekend), a season of 13 weeks (91 days: `spring`, `summer`, `autumn`, `winter`), a year of 52 weeks; a world day is 24 minutes, so a week turns in 2 h 48 min, a season in 36 h 24 min, a year in about 6 days. Each place's day begins at its own midnight; the same on every peer |
| `holds(schedule)`, `untilHolds(schedule)` | whether a schedule holds where it stands now, and in how many seconds it next does (0 while it holds; `null`, not within a year). A schedule is a line or a list of lines, each its days and its hours, a later line over an earlier one on the days both name: `'Mon–Sat 9–20'`, `['daily 10-22', 'sun closed']`, `'Thursdays'`, `'weekends 12-1'` (past midnight: till one the next morning), `'day 15 of summer'`, `'sat-sun in summer 10-23'`. Shops keep theirs this way |
| `print(…)` | a line in its owner's Script tab |
| `random()`, `now()`, `self` | alike on every peer; the shared time (s); `{ id, owner }` |

It may set and keep its own `color`, `light`, `surface`, `particles` and `behaviour` — each checked
as any write is — never its place, size or shape (what moves, moves by a behaviour). Limits: 16 KB
of source, 20 ms to start, 5 ms an event, 50 ms in any second, 16 timers; past them it stops,
alone.

```json
{ "name": "strongroom door", "kind": "door", "at": [0, 2.85, 1.15], "size": [1.1, 0.3, 2.3], "turn": [0, 0, 180],
  "behaviour": { "type": "door", "stay": 6 },
  "script": "on('click', ({ who }) => { if (who === self.owner) touch() })" }
```

| Want | Script |
|---|---|
| A door only its owner opens (a lock) | as above: a prim whose script hears clicks opens only by its `touch()` — and opens on nobody's approach |
| A door that opens as someone comes near | no script: `"trigger": "near"` (or `"both"`) on its `door` or `slide` behaviour |
| A light switch, for everyone | `on('click', () => keep({ light: { on: get().light?.on === false } }))` |
| Lamps at dusk, each a moment apart | `on('night', () => set({ light: { on: true, range: 8 }, surface: { emissive: 0.9 } }))` and `on('day', () => set({ light: { on: false }, surface: { emissive: 0 } }))` — or simply `"light": { "on": "night" }`, no script |
| A market on its day, a prize once a week | `on('click', ({ who }) => { if (holds('thu 8-14')) award(who, 50, 'market day', 'week-' + calendar().week); else print('The market opens in ' + Math.round(untilHolds('thu 8-14') / 60) + ' min') })` — a match named by the week gives a player its 50 XP once a week; clicked again, nothing |
| Fog by night, lifting after dawn | on the fog's emitter: `on('night', () => set({ particles: { preset: 'fog' } }))` and `on('day', () => after(900, () => set({ particles: null })))` — `day` and `night` also come once at start, as it is |
| A mill that turns faster with someone near | `on('near', ({ count }) => set({ behaviour: { type: 'spin', speed: count ? 30 : 8 } }), { radius: 8 })` and the same on `'away'` |

Prefer the property every time it can say it: `"on": "night"` needs no script; a door that opens
on a click or as someone comes near needs only its behaviour.

### Games

Minigames — a race, a puzzle, a ball game — will run as **native WebAssembly modules** (built from
AssemblyScript, Rust, C or Zig, at most 1 MB, carried peer to peer by their hash) on the same API
as scripts, with a game's own input, ticks and players, arriving with the first minigame. Until
then, keep games to what scripts and behaviours can do: a gate that opens, a bell, a counter kept.

### How many, and where

| Effect | In a village | Why |
|---|---|---|
| Lights, lamps and flames | ≤ 8 within 30 m of one another, 5–8 m each | each lit pixel tries every light up to 8 in view; past 8 the clustered path |
| Smoke, steam, fog, fountains (blended) | a chimney for each burning hearth, one or two steams or fountains, fog in one or two hollows | large soft particles drawn over one another cost the most where they fill the screen: fog round the camera, smoke seen close |
| Fire and sparks (added light) | a few | small and bright; each fire's light is a light |
| Particle systems | ≤ 12 a build (128 in view at most, the nearest; 1,500 particles a frame for all of them, thinned alike past it) | each a draw of its own |
| Things moving | ≤ 30 a build | 20 moving cost +0.02 ms of GPU and 0.05 ms of physics a frame |
| Scripts | ≤ 8 a build | the 32 nearest run; each its own memory and time |

The check counts the lights (a fire's by its part's light), the particle systems — the blended ones apart —
the particles in the air, what moves and the scripts, against the budget (budget.md).

## 6. Interactivity: vehicles — a car, a motorbike, a bicycle, a boat, a ship or yacht, a submarine, a helicopter, a plane, a starship, a train

An object one sits in and drives. Its owner, sitting on its seat, drives it — W and S throttle and
brake, A and D steer, Space the hand brake, Escape out — and everyone sees it go, with whoever rides
in it; others may sit on its other seats as passengers. A vehicle costs nothing until it is driven:
then 0.07 ms of physics a frame on its driver's peer alone.

### What makes one

- **The object** says what it is: `"vehicle": { "type": "car" }` — `car`, `bike`, `bicycle`, `boat`, `ship`,
  `submarine`, `helicopter`, `plane`, `starship` or `train` — and its parameters, each held to its range (catalog.json →
  `vehicles`): a car's `power` (N·m, 50–3,000), `speed` (m/s), `steer` (°) and `mass` (kg), and if it says so its `grip`
  (×, 0.4–3: how hard its tyres hold the ground) and its `drive` (`all`, `front` or `rear`: the wheels its engine turns) —
  left out, 2 and all —, its `brake`, `suspension`, `travel` and `steering` (each, and what it does to the feel, with the
  values for each kind of car: «A car's handling»); a bike's the
  same; a bicycle's those — `power` its rider's push, `mass` with its rider — and `gear` (how many turns
  its back wheel makes for each of its pedals'); a boat's `power`, `speed`, `steer` (its rudder) and `mass`; a ship's `speed`, `accel` (m/s²),
  `turn` and `thrusters` (°/s); a submarine's those and `dive` (m/s) and `depth` (m); a helicopter's
  `speed`, `accel`, `turn`, `climb` (m/s) and `ceiling` (m over the ground); a plane's those and `lift`
  (m/s, its take-off speed); a starship's a helicopter's, flown by hand; a train's `speed` and `accel`.
- **A seat**: a part with `"seat": true`, sat on by a click — on its top, facing its +y, or where
  its sit target says (`"seat": { "at": [x, y, z], "turn": 0 }`: format.md). The
  driver's where the driver sits; more for passengers. The driver faces +y, so the driver's left is
  +x: a car that keeps to the right of the road, as in Spain, has its driver's seat and steering
  wheel at +x (the roadster's at x = 0.36); one that keeps to the left, at −x.
- **Its frame**: its +y its front, z = 0 the ground under its wheels; its parts in that frame.
- **Its body**: its other parts — the solid ones make the shape it drives as, its centre of mass
  lowered 0.3 m.
- **Each vehicle an object of its own**: a linked clone is not driven. Two cars alike are two
  objects with the same parts.
- **Open where people sit**: a seat inside a closed box hides whoever sits there — an open car, a
  cab with posts and a roof, a boat's open deck.

### What makes it look like one

A vehicle is looked at up close: boxes and black cylinders read as a toy. What the format has for it:

- **A rounded body**: its panels `bevel` boxes — `"kind": "bevel", "base": "box", "edge": "round",
  "radius": 0.12` for a bonnet or a tank; 0.02–0.05 for doors, trim and seats, with
  `"segments": 2` (a small round wants no more steps).
- **Paint**: its colour with `"surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 }` — what makes
  it a vehicle's paint, drawn in its finish: satin, unless its `looks` choose another (below). A boat's
  gelcoat and a train's livery the same.
- **Chrome**: `metal/bare/metal-050a` with `"metal": 1, "gloss": 0.95` — bumpers, a grille, a
  windscreen's frame, a bike's fork, bar and exhaust.
- **Glass** for a windscreen (`glass/clear/float`), the bank's **leather** for seats
  (`fabric/leather/…`), **rubber** for tyres and grips (`synthetic/rubber/rubber-001`).
- **Wheels with rims**: a wheel is a bevelled cylinder — `"kind": "bevel", "base": "cylinder",
  "edge": "round", "radius"` its tyre's shoulder — rubber, its two faces (0 and 2) the rim's metal:
  `"surface": { "faces": { "0": { "texture": "metal/bare/metal-061b", "metal": 1, "gloss": 0.8 },
  "2": { … } } }`. One part, so the rim steers and rolls with its tyre: a rim made a part of its own
  stays where it was built while the wheel turns.
- **Wings and mudguards**: the top of a hollow cylinder lying across it round the wheel's axle —
  `"shape": { "preset": "cylinder", "hollow": 0.85, "profileBegin": 0.25, "profileEnd": 0.75 }`,
  `"turn": [0, 90, 0]`, its diameter 0.2–0.25 m more than the wheel's (room for its springs), a
  little wider than the tyre (`profileBegin` 0.3 and `profileEnd` 0.7 for a bike's shorter arc) —
  and `"phantom": true`, so that its solid hull is no part of the body the vehicle drives as. Flat
  boards over the wheels read as shelves.
- **Headlamps lit at night**: a short chrome cylinder along y, `"turn": [90, 0, 0]` — its face 2
  then looks ahead: the lens, `"faces": { "2": { "texture": "synthetic/plastic/plastic-013a",
  "emissive": 1, "metal": 0 } }` — and `"light": { "on": "night", "range": 9, "cone": { "angle": 30,
  "softness": 0.5 } }`, a cone shining down the part's −z, which that turn points ahead. Unlit by
  day; at night the lens glows and the road ahead is lit.

### Its colours

Whoever may change a vehicle chooses its colours on its card's **Colours** tab — a row of swatches for each of them, a
colour of one's own for a paint, and **Random**, one of the palettes whole, colours that go together —, each choice one
step that everyone sees. A car's palettes are a car's; a bicycle's its own; ours' bus — `autobus`, rebuilt from the pack's
«Bus» — has four liveries, its blue, a yellow, a red and a green, each its body and its roof one colour with its seats, its
floor and its rims, and a city's line wears one of them, dealt by its seed. Its **Finish** row is its paint's shine — Gloss, Satin or Matte, `"finish": "gloss"` in its
`looks` —, worn by the faces that wear its paint, its roof and its accent alone, never its glass, its rims or its lamps;
said nothing, satin (gloss 0.25, metal 0.3, reflect 0.1); Gloss is its paint as it is made (gloss 0.9, metal 0.5, reflect
0.3). Random leaves the finish as it is. Every vehicle's paint is drawn in its finish, a slot naming it or not: a livery's,
whose colours are its own and which has no Finish row, satin; and so a vehicle with no `looks` at all, each face of it that
shines as its paint is made — and is not made `matte`. A build gives it the slots it lets change, `looks` on its object, each a colour (linear RGB) or
a material of the bank; its parts and faces that wear one name it, `"slot"` in their surface (what of a car's object and
parts a slot needs, its shapes left out):

```jsonc
{ "name": "car", "vehicle": { "type": "car", "power": 700 },
  "looks": { "paint": [0.565, 0.019, 0.012], "roof": [0.565, 0.019, 0.012], "interior": "fabric/cloth/poly-wool-herringbone",
             "carpet": "fabric/carpet/carpet-004", "rims": "metal/bare/metal-061b" },
  "prims": [
    { "name": "body", "color": [0.565, 0.019, 0.012], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3, "slot": "paint",
      "faces": { "1": { "texture": "fabric/carpet/carpet-004", "slot": "carpet" }, "3": { "color": [0.565, 0.019, 0.012], "slot": "roof" } } } },
    { "name": "seats", "material": "fabric/cloth/poly-wool-herringbone", "surface": { "slot": "interior" } },
    { "name": "tyre and rim", "material": "synthetic/rubber/rubber-001", "surface": { "faces": { "1": { "texture": "metal/bare/metal-061b", "slot": "rims" } } } }
  ] }
```

- **The slots:** `paint`; `roof`, a second tone (a closed car's glasshouse, its pillars and its roof, a colour index of
  its own — a paint chosen takes a roof of its own tone with it); `accent` (stripes, a trailer's box); `interior` (its
  seats; a bicycle's saddle and grips); `carpet` (its floor and its doors' insides); `rims`.
- **What a slot does:** a colour in place of the texture where it is named, or a material in place of the colour. A
  face takes its part's texture where it has none of its own, so a slot on a face of a textured part — a rim on a
  tyre's rubber — is given materials (metals for rims), not colours.
- **As it is made:** the parts' own colours and materials are the `looks` it starts with, so that it looks the same
  without them; a slot its object leaves out leaves them as they are. A livery — a taxi's, a police car's, an
  ambulance's, a fire engine's — keeps its paint out of `looks`: Random and the swatches change its seats, floor and rims
  alone.
- **The palettes**: a car's, seventeen; a bicycle's, eight. Their seats are the bank's
  leathers, cloth and vinyl (`fabric/leather/leather-009` black, `fabric/upholstery/leather-padded-001` black padded,
  `fabric/leather/leather-035b` tan, `fabric/leather/leather-036b` red, `fabric/leather/leather-018` cream,
  `fabric/leather/brown-leather`, `fabric/upholstery/vinyl-padded-001` navy, `fabric/cloth/poly-wool-herringbone`),
  their floors its carpets, their rims its metals, each worn at its own size: no `scale` on them.
- **By hand:** a part's colour or material chosen on its own card lets its slot go there, so that the vehicle's looks
  no longer dress over it.

### Room for the avatar

A vehicle people sit in is built round the body that sits there: the avatar, 1.8 m tall, measured in each seat's pose over
the pose's whole loop, about its hips — where a sit target puts them —, x its left, y ahead, z up, in metres:

| Pose | Its soles | Its seat | The top of its head | Its back | Out to a side | Ahead, at most |
|---|---|---|---|---|---|---|
| `quaternius/driving` | −0.57 | −0.18 | +0.91 | −0.21 | 0.28 | its knees 0.51 under the hips, its hands 0.43 at its shoulders; its grips (±0.135, 0.36, 0.34) |
| `dcl/sitting-chair-1` | −0.65 | −0.21 | +0.92 | −0.16 | 0.33 | 0.60 under the hips (a foot crossed), 0.42 over them |
| `quaternius/sitting-talking` | −0.56 | −0.18 | +0.89 | −0.15 | 0.34 | its hands 0.61 as it talks |

So, seat by seat:

- **Its floor** under the soles: the hips 0.58 m over it at the wheel, 0.66 m on a chair. **Its cushion's top** a little
  over the seat's figure — 3 cm into the cushion —, **its back** behind the body's.
- **Its roof**, inside, 0.95 m or more over the hips: 1.52 m clear over the floor at the wheel, 1.58 m on a chair.
- **Across**, 0.33 m from each seat's middle to the inside of the side, at its shoulders' height (+0.45 m) and at its
  head's — a glasshouse drawn in as it rises leaves less room up there —, and seats' middles 0.66 m apart or more.
- **Ahead of the driver**: the dashboard's face 0.55 m from the hips, its underside 0.05 m over them (the knees go under
  it), the footwell 0.70 m long; the steering wheel through the grips — its middle 0.33 m ahead of the hips and 0.27 m over
  them, its rim 0.31 m across, tilted 25° from upright towards the driver (`"turn": [65, 0, 0]` on a part whose z is its
  column), its column into the dashboard.
- **Rows** 0.95 m or more apart: the seat ahead's back clear of a passenger's knees and hands.

A real car is too small for it — a saloon of 1.45 m has no 1.52 m inside —: build cars ×1.2–1.4 a real one's, all of it
alike. Low-poly packs often are so already: measure the model, and keep its scale where the room fits. One under the room
is grown — never shrunk —, all of it, just enough (×1.5 at most, plan.md); a low sports car may instead take its floor down
to its body's bottom.

### Its places

A seat with a target may hold places besides its own, `places`: where other hips go, in the same frame as its `at`, each
turned and posed as it is, 64 at most. A bench is one part with a place for each body on it, a coach's rows one part with a
place for each seat. A click sits one in the free place nearest where it touched; all of them taken, in the vehicle's free
place nearest that; none free, nowhere — its hint says Full. Give each door a seat of its own, so that a click on it sits
one there, and the interior's seat the rest; seats' middles 0.66 m apart, as the room above asks.

A vehicle one walks in — a coach — is walked into as a helicopter is: its hull's parts `"behaviour": { "type": "passage",
"way": "in", "x": 0, "y": 4.8, "z": 1.55 }`, where one stands in it (its aisle, on its floor), and its way in a door with
`"way": "both"`, out from inside across its thinnest side. What it collides and drives as, collision only, is slabs round its
cabin, each convex — the block under its floor, its sides, its ends, its roof, 8 cm thick and into one another —, not its
solid outline, and its seats are solid (no `phantom`), so that one walks its aisle between them and stands up there.
A van or an ambulance is walked in the same way by its back doors: two leaves in an opening through its back, each
`"way": "both"`, one standing in its load space or its box by them; a box wider than its cab has its own sides and roof as
it drives. Its roof stands 1.8 m over its floor at least, room for a body; where one stands up in it — off an ambulance's bench — 1.9 m.

```jsonc
// A bench for three across a van's box: one part, three places.
{ "name": "rear bench", "shape": "cube", "at": [0, -2, 0.9], "size": [2, 0.5, 0.4],
  "seat": { "at": [0.66, 0, 0.38], "turn": 0, "pose": "dcl/sitting-chair-1", "places": [[0, 0, 0.38], [-0.66, 0, 0.38]] } }
```

### A car

Its wheels are its parts that are **one cylinder lying across it**, its axle along the object's x —
a cylinder or a bevelled one, `"turn": [0, 90, 0]`, its size `[diameter, diameter, width]`, its
centre a radius over the ground. Its front ones (greater y) steer; all of them drive. Two at least;
four for a car. **Any other plain or bevelled cylinder lying across it is a wheel too**: a bar, an
axle or a pipe across it is a box (a hollow or cut one, a wing, is not a wheel). A small open
roadster, 3.9 m long:

```json
{ "name": "roadster", "at": [0, 0], "vehicle": { "type": "car", "power": 600, "speed": 22, "steer": 32, "mass": 900 }, "prims": [
  { "name": "body", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.12, "at": [0, 0, 0.5], "size": [1.62, 3.86, 0.36], "color": [0.5, 0.03, 0.02], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 } },
  { "name": "bonnet", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.12, "at": [0, 1.15, 0.8], "size": [1.4, 1.5, 0.26], "color": [0.5, 0.03, 0.02], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 } },
  { "name": "boot", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.1, "at": [0, -1.42, 0.78], "size": [1.4, 1, 0.22], "color": [0.5, 0.03, 0.02], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 } },
  { "name": "door", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.05, "segments": 2, "at": [-0.74, -0.27, 0.8], "size": [0.12, 1.3, 0.26], "color": [0.5, 0.03, 0.02], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 } },
  { "name": "door", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.05, "segments": 2, "at": [0.74, -0.27, 0.8], "size": [0.12, 1.3, 0.26], "color": [0.5, 0.03, 0.02], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 } },
  { "name": "wing", "shape": { "preset": "cylinder", "hollow": 0.85, "profileBegin": 0.25, "profileEnd": 0.75 }, "at": [-0.86, 1.28, 0.34], "size": [0.92, 0.92, 0.3], "turn": [0, 90, 0], "phantom": true, "color": [0.5, 0.03, 0.02], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 } },
  { "name": "wing", "shape": { "preset": "cylinder", "hollow": 0.85, "profileBegin": 0.25, "profileEnd": 0.75 }, "at": [0.86, 1.28, 0.34], "size": [0.92, 0.92, 0.3], "turn": [0, 90, 0], "phantom": true, "color": [0.5, 0.03, 0.02], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 } },
  { "name": "wing", "shape": { "preset": "cylinder", "hollow": 0.85, "profileBegin": 0.25, "profileEnd": 0.75 }, "at": [-0.86, -1.3, 0.34], "size": [0.92, 0.92, 0.3], "turn": [0, 90, 0], "phantom": true, "color": [0.5, 0.03, 0.02], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 } },
  { "name": "wing", "shape": { "preset": "cylinder", "hollow": 0.85, "profileBegin": 0.25, "profileEnd": 0.75 }, "at": [0.86, -1.3, 0.34], "size": [0.92, 0.92, 0.3], "turn": [0, 90, 0], "phantom": true, "color": [0.5, 0.03, 0.02], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 } },
  { "name": "dashboard", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.04, "segments": 2, "at": [0, 0.42, 0.92], "size": [1.36, 0.16, 0.14], "material": "synthetic/plastic/plastic-006", "surface": { "gloss": 0.4 } },
  { "name": "windscreen", "shape": "cube", "at": [0, 0.5, 1.15], "size": [1.3, 0.03, 0.34], "material": "glass/clear/float", "turn": [-20, 0, 0] },
  { "name": "windscreen frame", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.02, "segments": 2, "at": [0, 0.56, 1.31], "size": [1.36, 0.045, 0.045], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 }, "turn": [-20, 0, 0] },
  { "name": "windscreen post", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.02, "segments": 2, "at": [-0.67, 0.5, 1.15], "size": [0.045, 0.045, 0.36], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 }, "turn": [-20, 0, 0] },
  { "name": "windscreen post", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.02, "segments": 2, "at": [0.67, 0.5, 1.15], "size": [0.045, 0.045, 0.36], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 }, "turn": [-20, 0, 0] },
  { "name": "steering wheel", "shape": "torus", "at": [0.36, 0.26, 1.02], "size": [0.34, 0.34, 0.05], "turn": [70, 0, 0], "material": "synthetic/plastic/plastic-006" },
  { "name": "driver's seat", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.05, "segments": 2, "at": [0.36, -0.3, 0.75], "size": [0.52, 0.5, 0.14], "material": "fabric/leather/fabric-leather-01", "seat": true },
  { "name": "driver's seat back", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.05, "segments": 2, "at": [0.36, -0.6, 1], "size": [0.52, 0.12, 0.5], "material": "fabric/leather/fabric-leather-01", "turn": [-12, 0, 0] },
  { "name": "passenger's seat", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.05, "segments": 2, "at": [-0.36, -0.3, 0.75], "size": [0.52, 0.5, 0.14], "material": "fabric/leather/fabric-leather-01", "seat": true },
  { "name": "passenger's seat back", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.05, "segments": 2, "at": [-0.36, -0.6, 1], "size": [0.52, 0.12, 0.5], "material": "fabric/leather/fabric-leather-01", "turn": [-12, 0, 0] },
  { "name": "grille", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.02, "segments": 2, "at": [0, 1.92, 0.62], "size": [0.56, 0.05, 0.22], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 } },
  { "name": "bumper", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.045, "segments": 2, "at": [0, 2, 0.4], "size": [1.5, 0.1, 0.1], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 } },
  { "name": "bumper", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.045, "segments": 2, "at": [0, -2, 0.4], "size": [1.5, 0.1, 0.1], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 } },
  { "name": "headlamp", "shape": "cylinder", "at": [-0.52, 1.94, 0.84], "size": [0.2, 0.2, 0.1], "turn": [90, 0, 0], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1, "faces": { "2": { "texture": "synthetic/plastic/plastic-013a", "emissive": 1, "metal": 0, "gloss": 0.6 } } }, "light": { "on": "night", "range": 9, "color": [1, 0.93, 0.8], "intensity": 0.85, "cone": { "angle": 30, "softness": 0.5 } } },
  { "name": "headlamp", "shape": "cylinder", "at": [0.52, 1.94, 0.84], "size": [0.2, 0.2, 0.1], "turn": [90, 0, 0], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1, "faces": { "2": { "texture": "synthetic/plastic/plastic-013a", "emissive": 1, "metal": 0, "gloss": 0.6 } } }, "light": { "on": "night", "range": 9, "color": [1, 0.93, 0.8], "intensity": 0.85, "cone": { "angle": 30, "softness": 0.5 } } },
  { "name": "rear lamp", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.015, "segments": 2, "at": [-0.6, -1.94, 0.6], "size": [0.16, 0.04, 0.08], "color": [0.6, 0.02, 0.02], "surface": { "gloss": 0.8 } },
  { "name": "rear lamp", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.015, "segments": 2, "at": [0.6, -1.94, 0.6], "size": [0.16, 0.04, 0.08], "color": [0.6, 0.02, 0.02], "surface": { "gloss": 0.8 } },
  { "name": "exhaust", "shape": "cylinder", "at": [0.5, -2.05, 0.3], "size": [0.07, 0.07, 0.3], "turn": [-90, 0, 0], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 } },
  { "name": "wheel", "kind": "bevel", "base": "cylinder", "edge": "round", "radius": 0.08, "at": [-0.86, 1.28, 0.34], "size": [0.68, 0.68, 0.24], "turn": [0, 90, 0], "material": "synthetic/rubber/rubber-001", "surface": { "faces": { "0": { "texture": "metal/bare/metal-061b", "gloss": 0.8, "metal": 1 }, "2": { "texture": "metal/bare/metal-061b", "gloss": 0.8, "metal": 1 } } } },
  { "name": "wheel", "kind": "bevel", "base": "cylinder", "edge": "round", "radius": 0.08, "at": [0.86, 1.28, 0.34], "size": [0.68, 0.68, 0.24], "turn": [0, 90, 0], "material": "synthetic/rubber/rubber-001", "surface": { "faces": { "0": { "texture": "metal/bare/metal-061b", "gloss": 0.8, "metal": 1 }, "2": { "texture": "metal/bare/metal-061b", "gloss": 0.8, "metal": 1 } } } },
  { "name": "wheel", "kind": "bevel", "base": "cylinder", "edge": "round", "radius": 0.08, "at": [-0.86, -1.3, 0.34], "size": [0.68, 0.68, 0.24], "turn": [0, 90, 0], "material": "synthetic/rubber/rubber-001", "surface": { "faces": { "0": { "texture": "metal/bare/metal-061b", "gloss": 0.8, "metal": 1 }, "2": { "texture": "metal/bare/metal-061b", "gloss": 0.8, "metal": 1 } } } },
  { "name": "wheel", "kind": "bevel", "base": "cylinder", "edge": "round", "radius": 0.08, "at": [0.86, -1.3, 0.34], "size": [0.68, 0.68, 0.24], "turn": [0, 90, 0], "material": "synthetic/rubber/rubber-001", "surface": { "faces": { "0": { "texture": "metal/bare/metal-061b", "gloss": 0.8, "metal": 1 }, "2": { "texture": "metal/bare/metal-061b", "gloss": 0.8, "metal": 1 } } } }
] }
```

Its power: 400–800 for a car people can drive round a village, more for a truck (and its `mass`
with it).

### A car that is not the subject

A street's parked cars, a car park's, a taxi rank's: one part each of the `vehicle` kind (format.md, *A car in one
part*) — a body from a few numbers, its wheels and its passengers' door its recipe's, 500 to 670 triangles whole, driven
as any car here is. Build a car from parts, as below, when it is what the build is about.

### A closed car

A car with a roof and its windows' glass, its driver and passengers seen through them. Rethink it from its form (a model
measured, SKILL.md), every seat by its room (above):

- **In by its doors.** Each door is one part — its panel, its window's glass, its handle — and the seat behind it: `"seat":
  { "at": [the hips, from the door's middle], "turn": 0, "pose": … }`, the driver's `quaternius/driving`, its passengers' a
  chair's. A click on the driver's door sits one at the wheel (Drive), on another in its place (Ride); up — E, Esc —, one
  stands beside that door, outside the car. A seat behind glass is never clicked: the glass is in the way.
- **Its body one carved solid**: its lower body and its glasshouse, two hulls joined (`keep` the first, `add` the second);
  its cabin cut 2 cm inside its skin; its windscreen, rear window and side windows cut between their pillars (an opening
  drawn out of the skin and in, a hull of its outline); its doors' openings, a few millimetres larger than their panels (the
  shut lines); its wheel arches, one cylinder round an axle mirrored and repeated; its grille sunk in.
- **Glass within the skin**: 8 mm thick, 4 mm in from its outside, its edges 1 cm into the skin round its opening; a door's
  window in the door's part, so that a click on it is a click on the door.
- **What it drives as**: a hollow body is no part of what moves (only convex pieces move with a vehicle), so everything drawn
  is `phantom`, and one `collisionOnly` solid of its two hulls side by side is what it collides as, driven and parked.
- **Lights**: one light for its headlamps, between them, a little in front of its nose — its own body would stop a light
  inside it —, on a part turned `[90, 0, 0]` so that its cone shines ahead; its rear lamps glow by night with `"range": 0`.
  A car park of cars keeps within its lights so.
- **Wheels with spokes**: what it runs on a plain cylinder across it, `collisionOnly` — the wheel the vehicle finds and Jolt
  drives —, and drawn round it, `phantom`, turning with it as what lies within a wheel does, its tyre and rim one carved
  solid: its tyre faceted, its dish sunk into its outer face, windows cut between its spokes, its hub; its outer face its
  own +z, turned out on either side. 276 triangles at every distance; a bevelled cylinder rounded in two steps
  (`"segments": 2`, 288 near, fewer far) where no spokes show.
- **Its handling**: below, «A car's handling».

Some 20 parts and 2,700 triangles near: a saloon of the pack rethought so is 19 parts (each wheel two), 2,724 triangles
drawn near and 2,540 at 40 m.

### A car's handling

One way of driving for every car — W and S throttle and brake, A and D steer, Space its hand brake — and its numbers make
it what it is, each held to its range, its default where it is left out (all but `power`, `speed`, `steer` and `mass` may
be). **Its steering holds itself**: its wheels turn all the way while it is slow and, faster, only as far as its tyres hold
at its speed — 85 % of it, tan δ = L · a / v², L its wheelbase and a what its `grip` holds across —, as in a driving game;
or, where it would go over first, as far as keeps it on its wheels — a then its track over twice its centre of mass's
height, 85 % of it again: a van, an ambulance, a bus, whose centre of mass stands high over a narrow track, turn wider at speed
than they could grip, and stay upright. So no lock is set by hand for a speed: `steer` is how tight it turns while slow,
parking; how tight it turns at speed is its `grip`, or its height.

| Parameter | Range | Default | What it does to the feel |
|---|---|---|---|
| `power` | 50–3,000 N·m | 500 | its engine's torque: how hard it gets going and climbs |
| `speed` | 2–60 m/s | 25 | its top speed |
| `steer` | 5–45 ° | 30 | its wheels' full lock: how tight it turns while slow |
| `mass` | 50–5,000 kg | 1,000 | how heavy: slower to get going and to stop, steadier |
| `grip` | 0.4–3 × | 2 | how hard its tyres hold: 2 as dry asphalt (the world's ground met at 0.98 of friction), 1 as snow (0.49), 0.4 as ice; at speed it turns as tight as its grip lets it |
| `drive` | `all` / `front` / `rear` | `all` | the wheels its engine turns: `rear` holds best in a turn, its tail stepping out only when powered hard; `front` runs wide and, at the limit, spins |
| `brake` | 0.25–3 × | 1 | how hard it brakes: 1 holds each wheel with 1,500 N·m, a family car's — its grip then stops it —; a heavy one wants about mass × wheel radius / (160 × its wheels), or it takes long to stop |
| `suspension` | 0.8–4 Hz | 1.5 | its springs: low, soft and swaying over bumps; high, firm and flat in a turn |
| `travel` | 0.1–1 m | 0.3 | how far its wheels go up and down: long for rough ground and jumps, short for a low car |
| `steering` | `front` / `rear` / `all` | `front` | the wheels that steer: `rear` as a forklift's; `all`, its back ones the other way, turning half as wide while slow. Each axle steers as far as turns the car about one point, so a truck's tandem, or a six-axled one's every axle, steers a little and none scrubs |

Given its `suspension` or its `travel`, its wheels rest where they were built, its springs pressed by its load. Typical
values for the kinds a collection of cars holds — each a start, tuned when its car is built (the family car's are measured:
at full lock at its top speed it goes 2.5° off where it heads, powering out of a turn 5°):

| Kind | `power` | `speed` | `steer` | `mass` | `grip` | `drive` | `brake` | `suspension` | `travel` | `steering` |
|---|---|---|---|---|---|---|---|---|---|---|
| Family car (saloon, hatchback) | 700 | 26 | 32 | 1,400 | 2 | `rear` | 1 | 1.5 | 0.3 | `front` |
| Taxi | 700 | 25 | 34 | 1,450 | 2 | `rear` | 1 | 1.5 | 0.3 | `front` |
| Sports car | 1,100 | 40 | 30 | 1,200 | 2.4 | `rear` | 1.4 | 2.4 | 0.2 | `front` |
| Muscle car | 1,400 | 36 | 30 | 1,600 | 1.8 | `rear` | 1.2 | 1.8 | 0.25 | `front` |
| SUV | 1,000 | 28 | 32 | 2,000 | 2 | `all` | 1.3 | 1.3 | 0.35 | `front` |
| Pickup | 1,100 | 27 | 32 | 2,200 | 1.9 | `all` | 1.4 | 1.2 | 0.4 | `front` |
| Van | 900 | 24 | 34 | 2,400 | 2 | `rear` | 1.5 | 1.3 | 0.3 | `front` |
| Ambulance | 1,000 | 26 | 34 | 2,800 | 2 | `rear` | 1.7 | 1.4 | 0.3 | `front` |
| Limousine | 1,000 | 22 | 30 | 2,800 | 2 | `all` | 1.7 | 1.2 | 0.3 | `front` |
| Bus | 2,600 | 20 | 34 | 5,000 | 2 | `rear` | 3 | 1.2 | 0.25 | `front` |
| Truck | 2,600 | 22 | 32 | 5,000 | 2 | `rear` | 2 | 1.2 | 0.3 | `front` |
| Truck with trailer (one rigid body) | 3,000 | 20 | 30 | 5,000 | 2 | `rear` | 1.2 | 1.1 | 0.3 | `all` |
| Monster truck | 2,400 | 24 | 30 | 3,500 | 2.2 | `all` | 3 | 0.9 | 0.8 | `all` |

The other vehicles' numbers, each held to its range, its default where it is left out (what each does: «What makes one»):

| Vehicle | Parameter | Range | Default |
|---|---|---|---|
| bike | `power` | 10–600 N·m | 150 |
| bike | `speed` | 2–70 m/s | 30 |
| bike | `steer` | 5–45 ° | 30 |
| bike | `mass` | 50–5,000 kg | 250 |
| bicycle | `power` | 5–200 N·m | 45 |
| bicycle | `speed` | 1–20 m/s | 8 |
| bicycle | `steer` | 5–45 ° | 8 |
| bicycle | `mass` | 50–5,000 kg | 90 |
| bicycle | `gear` | 1–5 | 2.8 |
| boat | `power` | 50–5,000 | 600 |
| boat | `speed` | 1–30 m/s | 8 |
| boat | `steer` | 5–45 ° | 30 |
| boat | `mass` | 50–5,000 kg | 800 |
| ship | `speed` | 1–25 m/s | 10 |
| ship | `accel` | 0.05–3 m/s² | 0.5 |
| ship | `turn` | 1–30 °/s | 6 |
| ship | `thrusters` | 0–10 °/s | 2 |
| submarine | `speed` | 1–25 m/s | 6 |
| submarine | `accel` | 0.05–3 m/s² | 0.6 |
| submarine | `turn` | 1–30 °/s | 8 |
| submarine | `thrusters` | 0–10 °/s | 3 |
| submarine | `dive` | 0.2–5 m/s | 1 |
| submarine | `depth` | 2–500 m | 60 |
| helicopter | `speed` | 2–80 m/s | 25 |
| helicopter | `accel` | 0.5–10 m/s² | 3 |
| helicopter | `turn` | 5–120 °/s | 45 |
| helicopter | `climb` | 0.5–20 m/s | 5 |
| helicopter | `ceiling` | 10–3,000 m | 500 |
| plane | `speed` | 20–300 m/s | 80 |
| plane | `accel` | 0.5–15 m/s² | 4 |
| plane | `lift` | 10–120 m/s | 40 |
| plane | `turn` | 3–60 °/s | 15 |
| plane | `climb` | 1–50 m/s | 10 |
| plane | `ceiling` | 100–15,000 m | 3,000 |
| starship | `speed` | 2–120 m/s | 60 |
| starship | `accel` | 0.5–15 m/s² | 6 |
| starship | `turn` | 5–120 °/s | 60 |
| starship | `climb` | 0.5–30 m/s | 10 |
| starship | `ceiling` | 10–3,000 m | 500 |
| train | `speed` | 1–60 m/s | 20 |
| train | `accel` | 0.1–3 m/s² | 0.8 |
| train | `driven` | `helm` / `no` | `helm` |
| bumper | `speed` | 1–8 m/s | 4 |
| bumper | `accel` | 0.5–8 m/s² | 3 |
| bumper | `turn` | 30–360 °/s | 150 |
| bumper | `bounce` | 0–1 | 0.8 |
| bumper | `round` | 30–900 s | 150 |
| bumper | `pause` | 0–300 s | 30 |
| bumper | `mass` | 50–600 kg | 160 |
| bumperboat | `speed` | 0.5–5 m/s | 2.2 |
| bumperboat | `accel` | 0.2–5 m/s² | 1.2 |
| bumperboat | `turn` | 20–240 °/s | 90 |
| bumperboat | `bounce` | 0–1 | 0.6 |
| bumperboat | `bob` | 0–0.2 m | 0.05 |
| bumperboat | `round` | 30–900 s | 150 |
| bumperboat | `pause` | 0–300 s | 30 |
| bumperboat | `mass` | 50–600 kg | 200 |

### A car's round

A car drives itself too, on its object's route — a coach round its car park, a shuttle: give the object
`"behaviour": { "type": "route", "name": "Round the car park", "mode": "round", "points": [[0, 4, 0], …], "speed": 5,
"accel": 1, "stop": 5, "at": "ends", "face": "yes", "held": true }` — its points in its own frame, a point every few metres
along the way, round and back into where it is kept, its turns as wide as its length asks (a coach's 11–12 m) and clear of
whatever stands near —, held where it is kept till its Auto is set on. It goes on the land under it wherever it is kept,
read as it goes, standing on it by its wheels — its nose up a rise, its side down across a slope: its points' z are not
its heights, so the same car on other land runs the same round over it. **On what is built** — a deck, a bridge, a
street on a plate over the land — say `"built": true`: it then keeps the heights its points say, on its axles along its
line, its nose up and down with it, as a train does; the land knows nothing of what stands over it. A bus's line calls
at its stops: `"calls"` (effects.md). Aimed at its
seat at the wheel, O is its Auto for whoever may drive it: its whole way is read first, and over water or land steeper than
35 % it does not set off (its hint says so); else it runs its route once and is off again where it is kept, its wheels
turning as it goes, whoever is in it carried; sat at its wheel, one takes it from where it has got to. Its driver may record
a route as he drives it, K at its wheel, as a helicopter's pilot does.

### A motorbike

Two wheels on its length — front and back, at x = 0 — lying across it as a car's do; it leans into
its turns as it is ridden and stands up by itself. Its fork is two legs raked back from the front
axle to the head, its handlebar a rounded box across it.

```json
{ "name": "motorbike", "at": [0, 0], "vehicle": { "type": "bike", "power": 150, "speed": 28, "steer": 30, "mass": 230 }, "prims": [
  { "name": "front wheel", "kind": "bevel", "base": "cylinder", "edge": "round", "radius": 0.05, "at": [0, 0.72, 0.31], "size": [0.62, 0.62, 0.12], "turn": [0, 90, 0], "material": "synthetic/rubber/rubber-001", "surface": { "faces": { "0": { "texture": "metal/bare/metal-061b", "gloss": 0.8, "metal": 1 }, "2": { "texture": "metal/bare/metal-061b", "gloss": 0.8, "metal": 1 } } } },
  { "name": "back wheel", "kind": "bevel", "base": "cylinder", "edge": "round", "radius": 0.06, "at": [0, -0.7, 0.31], "size": [0.62, 0.62, 0.15], "turn": [0, 90, 0], "material": "synthetic/rubber/rubber-001", "surface": { "faces": { "0": { "texture": "metal/bare/metal-061b", "gloss": 0.8, "metal": 1 }, "2": { "texture": "metal/bare/metal-061b", "gloss": 0.8, "metal": 1 } } } },
  { "name": "fork", "shape": "cylinder", "at": [-0.085, 0.62, 0.645], "size": [0.045, 0.045, 0.7], "turn": [16.6, 0, 0], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 } },
  { "name": "fork", "shape": "cylinder", "at": [0.085, 0.62, 0.645], "size": [0.045, 0.045, 0.7], "turn": [16.6, 0, 0], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 } },
  { "name": "head", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.03, "segments": 2, "at": [0, 0.52, 0.99], "size": [0.26, 0.1, 0.07], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 } },
  { "name": "handlebar", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.018, "segments": 2, "at": [0, 0.47, 1.06], "size": [0.72, 0.04, 0.04], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 } },
  { "name": "grip", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.02, "segments": 2, "at": [-0.33, 0.47, 1.06], "size": [0.12, 0.05, 0.05], "material": "synthetic/rubber/rubber-001" },
  { "name": "grip", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.02, "segments": 2, "at": [0.33, 0.47, 1.06], "size": [0.12, 0.05, 0.05], "material": "synthetic/rubber/rubber-001" },
  { "name": "headlamp", "shape": "cylinder", "at": [0, 0.62, 0.93], "size": [0.17, 0.17, 0.12], "turn": [90, 0, 0], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1, "faces": { "2": { "texture": "synthetic/plastic/plastic-013a", "emissive": 1, "metal": 0, "gloss": 0.6 } } }, "light": { "on": "night", "range": 9, "color": [1, 0.93, 0.8], "intensity": 0.85, "cone": { "angle": 30, "softness": 0.5 } } },
  { "name": "frame", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.04, "segments": 2, "at": [0, 0, 0.72], "size": [0.09, 1, 0.09], "color": [0.02, 0.02, 0.02], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 }, "turn": [-8, 0, 0] },
  { "name": "engine", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.06, "at": [0, 0.02, 0.45], "size": [0.3, 0.42, 0.34], "material": "metal/bare/metal-061b", "surface": { "gloss": 0.6, "metal": 1 } },
  { "name": "exhaust", "shape": "cylinder", "at": [0.19, -0.32, 0.36], "size": [0.08, 0.08, 0.95], "turn": [-94, 0, 0], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 } },
  { "name": "tank", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.1, "at": [0, 0.25, 0.9], "size": [0.34, 0.56, 0.24], "color": [0.03, 0.12, 0.4], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 } },
  { "name": "seat", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.04, "segments": 2, "at": [0, -0.28, 0.86], "size": [0.3, 0.6, 0.1], "material": "fabric/leather/brown-leather", "seat": true },
  { "name": "tail", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.06, "at": [0, -0.62, 0.78], "size": [0.24, 0.45, 0.16], "color": [0.03, 0.12, 0.4], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 } },
  { "name": "back mudguard", "shape": { "preset": "cylinder", "hollow": 0.85, "profileBegin": 0.3, "profileEnd": 0.7 }, "at": [0, -0.7, 0.31], "size": [0.82, 0.82, 0.19], "turn": [0, 90, 0], "phantom": true, "color": [0.03, 0.12, 0.4], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 } },
  { "name": "front mudguard", "shape": { "preset": "cylinder", "hollow": 0.85, "profileBegin": 0.3, "profileEnd": 0.7 }, "at": [0, 0.72, 0.31], "size": [0.8, 0.8, 0.16], "turn": [0, 90, 0], "phantom": true, "color": [0.03, 0.12, 0.4], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 } },
  { "name": "rear lamp", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.015, "segments": 2, "at": [0, -0.88, 0.8], "size": [0.1, 0.04, 0.06], "color": [0.6, 0.02, 0.02], "surface": { "gloss": 0.8 } }
] }
```

### A bicycle

Ridden as a motorbike is, and pedalled. **What lies within a wheel turns with it** — within its width
and its radius of its axle, a part centred on its axle as far as its size across — and is not its body:
so a wheel is its volume, a plain cylinder lying across it with `"collisionOnly": true` (not drawn), and
round its spokes a tyre (a torus) and a rim (a hollow cylinder), its hub (a sphere stretched along x)
and its spokes (thin cylinders through the hub, two spokes each), all `"phantom": true`. **Its crank** is
a cylinder lying across it between its wheels, collision only too, as wide as its pedals and reaching
past them: its arms, its pedals (rods along x — a rounded box whose radius is its half thickness; a
cylinder lying across it would be a wheel) and its chainring lie within it, phantom, and turn as its
rider pedals — at their first turn the right pedal (−x) at the top. **Its saddle** is a seat in the pose
`ovgrid/pedalling`, its sit target where that pose was made: the feet meet the pedals and the hands the
grips only on that geometry, so build on this one's measurements (the hips 0.155 m over the saddle's
top, 0.18 m behind the crank's axle; the grips 0.27 m either side, swept back). Up off it — or off a
motorbike —, one steps off beside it on its left, past its bars. Its key parts — the
build has five more spokes a wheel (each 30° on), a rim, a hub and a sprocket, its chainring, its stays
and its fork's crown, a lamp:

```json
{ "name": "bicycle", "vehicle": { "type": "bicycle", "power": 45, "speed": 8, "steer": 30, "mass": 90, "gear": 2.8 }, "at": [0, 0], "prims": [
  { "name": "front wheel", "shape": "cylinder", "at": [0, 0.636, 0.367], "size": [0.734, 0.734, 0.1], "turn": [0, 90, 0], "collisionOnly": true },
  { "name": "front wheel's tyre", "shape": { "preset": "torus", "scaleY": 0.075 }, "at": [0, 0.636, 0.367], "size": [0.055, 0.734, 0.734], "turn": [0, 90, 0], "material": "synthetic/rubber/rubber-001", "phantom": true },
  { "name": "front wheel's spokes", "shape": "cylinder", "at": [0, 0.636, 0.367], "size": [0.005, 0.005, 0.58], "turn": [-75, 0, 0], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 }, "phantom": true },
  { "name": "back wheel", "shape": "cylinder", "at": [0, -0.636, 0.367], "size": [0.734, 0.734, 0.1], "turn": [0, 90, 0], "collisionOnly": true },
  { "name": "back wheel's tyre", "shape": { "preset": "torus", "scaleY": 0.075 }, "at": [0, -0.636, 0.367], "size": [0.055, 0.734, 0.734], "turn": [0, 90, 0], "material": "synthetic/rubber/rubber-001", "phantom": true },
  { "name": "back wheel's spokes", "shape": "cylinder", "at": [0, -0.636, 0.367], "size": [0.005, 0.005, 0.58], "turn": [-75, 0, 0], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 }, "phantom": true },
  { "name": "crank", "shape": "cylinder", "at": [0, -0.107, 0.356], "size": [0.401, 0.401, 0.39], "turn": [0, 90, 0], "collisionOnly": true },
  { "name": "crank arm", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.008, "segments": 2, "at": [-0.08, -0.107, 0.444], "size": [0.016, 0.034, 0.209], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 }, "phantom": true },
  { "name": "pedal", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.015, "segments": 2, "at": [-0.14, -0.107, 0.531], "size": [0.1, 0.03, 0.03], "material": "synthetic/plastic/plastic-006", "surface": { "gloss": 0.5 }, "phantom": true },
  { "name": "crank arm", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.008, "segments": 2, "at": [0.08, -0.107, 0.268], "size": [0.016, 0.034, 0.209], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 }, "phantom": true },
  { "name": "pedal", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.015, "segments": 2, "at": [0.14, -0.107, 0.181], "size": [0.1, 0.03, 0.03], "material": "synthetic/plastic/plastic-006", "surface": { "gloss": 0.5 }, "phantom": true },
  { "name": "seat tube", "shape": "cylinder", "at": [0, -0.153, 0.619], "size": [0.032, 0.032, 0.535], "turn": [10.008, 0, 0], "color": [0.42, 0.03, 0.03], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 } },
  { "name": "top tube", "shape": "cylinder", "at": [0, 0.173, 0.802], "size": [0.03, 0.03, 0.701], "turn": [-84.102, 0, 0], "color": [0.42, 0.03, 0.03], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 } },
  { "name": "down tube", "shape": "cylinder", "at": [0, 0.21, 0.581], "size": [0.038, 0.038, 0.776], "turn": [-54.651, 0, 0], "color": [0.42, 0.03, 0.03], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 } },
  { "name": "head tube", "shape": "cylinder", "at": [0, 0.525, 0.82], "size": [0.042, 0.042, 0.15], "turn": [13.8, 0, 0], "color": [0.42, 0.03, 0.03], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 } },
  { "name": "stem", "shape": "cylinder", "at": [0, 0.474, 1.022], "size": [0.025, 0.025, 0.268], "turn": [14.324, 0, 0], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 } },
  { "name": "fork", "shape": "cylinder", "at": [-0.052, 0.59, 0.557], "size": [0.024, 0.024, 0.392], "turn": [13.762, 2.133, 0.522], "color": [0.42, 0.03, 0.03], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 } },
  { "name": "fork", "shape": "cylinder", "at": [0.053, 0.59, 0.557], "size": [0.024, 0.024, 0.392], "turn": [13.762, -2.133, -0.522], "color": [0.42, 0.03, 0.03], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 } },
  { "name": "saddle", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.025, "segments": 2, "at": [0, -0.294, 0.994], "size": [0.16, 0.16, 0.064], "material": "fabric/leather/brown-leather", "seat": { "at": [0, 0.01, 0.187], "turn": 0, "pose": "ovgrid/pedalling" } },
  { "name": "handlebar", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.012, "segments": 2, "at": [0, 0.441, 1.152], "size": [0.2, 0.024, 0.024], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 } },
  { "name": "handlebar", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.012, "segments": 2, "at": [-0.155, 0.381, 1.152], "size": [0.187, 0.024, 0.024], "turn": [0, 0, -132.51], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 } },
  { "name": "grip", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.017, "segments": 2, "at": [-0.265, 0.321, 1.152], "size": [0.11, 0.034, 0.034], "material": "fabric/leather/brown-leather" },
  { "name": "handlebar", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.012, "segments": 2, "at": [0.155, 0.381, 1.152], "size": [0.187, 0.024, 0.024], "turn": [0, 0, -47.49], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 } },
  { "name": "grip", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.017, "segments": 2, "at": [0.265, 0.321, 1.152], "size": [0.11, 0.034, 0.034], "material": "fabric/leather/brown-leather" }
] }
```

### A boat

No wheels: its parts are its hull, held at the sea's surface — it floats only **at sea**, and only
where the sea is deeper than its hull goes down: this one, its bottom 0.3 m under its frame, draws
0.35 m and needs **0.5 m of water** under it and along its way — the survey's `depths`. On
less it sits on the bottom and its engine cannot move it. Stand it on the water with `[x, y]`: the
import puts it on the sea's surface there. Its engine pushes it along its +y, its rudder turns it.
Its bow here is two wedges meeting on its middle, a V seen from above.

```json
{ "name": "motorboat", "at": [0, 0], "vehicle": { "type": "boat", "power": 3000, "speed": 8, "steer": 30, "mass": 800 }, "prims": [
  { "name": "hull", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.16, "at": [0, 0, 0.1], "size": [1.9, 4.2, 0.8], "color": [0.9, 0.9, 0.88], "surface": { "gloss": 0.85, "reflect": 0.2 } },
  { "name": "bow", "shape": "prism", "at": [0.475, 2.9, 0.1], "size": [0.95, 0.8, 1.6], "turn": [-90, 0, 0], "color": [0.9, 0.9, 0.88], "surface": { "gloss": 0.85, "reflect": 0.2 } },
  { "name": "bow", "shape": "prism", "at": [-0.475, 2.9, 0.1], "size": [0.95, 0.8, 1.6], "turn": [-90, 180, 0], "color": [0.9, 0.9, 0.88], "surface": { "gloss": 0.85, "reflect": 0.2 } },
  { "name": "stripe", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.05, "segments": 2, "at": [0, 0, 0.3], "size": [1.94, 4.24, 0.1], "color": [0.03, 0.12, 0.4], "surface": { "gloss": 0.85, "reflect": 0.2 } },
  { "name": "deck", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.02, "segments": 2, "at": [0, 0.05, 0.52], "size": [1.7, 4.3, 0.06], "material": "wood/planks/brown-planks-03", "surface": { "rotation": 90 } },
  { "name": "console", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.06, "at": [0, 0.6, 0.85], "size": [0.7, 0.5, 0.6], "color": [0.9, 0.9, 0.88], "surface": { "gloss": 0.85, "reflect": 0.2 } },
  { "name": "windscreen", "shape": "cube", "at": [0, 0.88, 1.3], "size": [0.9, 0.04, 0.35], "material": "glass/clear/float", "turn": [-20, 0, 0] },
  { "name": "windscreen rail", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.018, "segments": 2, "at": [0, 0.94, 1.47], "size": [0.94, 0.04, 0.04], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 }, "turn": [-20, 0, 0] },
  { "name": "steering wheel", "shape": "torus", "at": [0, 0.33, 1.12], "size": [0.3, 0.3, 0.04], "turn": [60, 0, 0], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 } },
  { "name": "helm seat", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.05, "segments": 2, "at": [0, 0, 0.76], "size": [0.6, 0.5, 0.14], "material": "fabric/leather/leather-white", "seat": true },
  { "name": "stern bench", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.05, "segments": 2, "at": [0, -1.5, 0.73], "size": [1.5, 0.5, 0.14], "material": "fabric/leather/leather-white", "seat": true },
  { "name": "outboard", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.08, "at": [0, -2.27, 0.5], "size": [0.34, 0.3, 0.72], "color": [0.02, 0.02, 0.02], "surface": { "gloss": 0.9, "metal": 0.5, "reflect": 0.3 } },
  { "name": "cowl", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.1, "at": [0, -2.3, 0.95], "size": [0.4, 0.46, 0.3], "color": [0.9, 0.9, 0.88], "surface": { "gloss": 0.85, "reflect": 0.2 } }
] }
```

Its power: the water holds it back — this one makes 2.7 m/s at 600, 6 m/s at 3,000 and 8 m/s at
5,000, the most; its `speed` only caps it.

**A pier out to the water.** A shore may stay a hand deep for a hundred metres and more — a flat, a
marsh. Moor the boat at the head of a pier that reaches the depth: one section of 20 m (its deck,
kerbs, beams and piles) and its linked clones along a line, each at `[x, y, 0]` — level, whatever
the ground under it — and turned along it; a ramp up from the shore (the avatar steps 0.3 m); one
lamp, at its head. The boat beside the head, its bow out to sea.

```jsonc
"objects": [ { "name": "pier", "at": [17.66, 30.43, 0], "turn": [0, 0, -50], "prims": [ … its section, 20 m along its y … ] } ],
"clones": [ { "of": "pier", "at": [32.98, 43.28, 0], "turn": [0, 0, -50] }, { "of": "pier", "at": [48.3, 56.14, 0], "turn": [0, 0, -50] } ]
```

### A ship or a yacht

Anything afloat with decks and a deckhouse — a yacht, a ferry, a cargo ship — is a `ship`, not a
`boat`: a boat floats with 40 % of its volume under the water, so a deckhouse sinks it, and its engine
pushes against a drag that grows with its size. A ship floats **at its waterline: its frame's z = 0**,
whatever stands on its decks — build its hull from z = 0 down to its keel and up to its decks, and it
is borne there; it weighs the water under that line, so its mass is no parameter. It is steered as
heavy ships are: `accel` (m/s², 0.5 a large yacht) up to `speed`, slow to stop, half the thrust
astern; `turn` (°/s) on its rudder as it goes, nothing standing still, and `thrusters` (°/s) turning
it on the spot to come off a quay; it never skids sideways.

- **Its hull** is what floats it: a solid's `loft` along y (format.md, Solids) — closed, convex, its keel
  and its waterline in its sections — or boxes, prisms and hulls, as many as a solid of hulls side by
  side holds. A hull that is not convex (a hollow, an open sheet) does not float: the physics takes only
  solid convex pieces — so a hollow shell is drawn only, and convex pieces under it float it.
- **Deep water**: as much under it as its keel reaches under z = 0, and a hand more, all along its way
  out (the survey's `depths`; the check says so). A yacht drawing 2.5 m wants 3 m: moor it at the head
  of a pier long enough, its stern to the pier (a gangway from its swim platform), its bow to sea.
- **Its helm** a seat high enough to see over its bow, open or under a hardtop; benches and sofas
  seats for its passengers.
- **Alive**: navigation lights at night — red to port (its +x, its helmsman's left), green to
  starboard (−x), white at its masthead and stern —, deck lights, and doors that slide.
- **Rooms to walk in**: a deckhouse built hollow, not a solid box. Give it floors, walls with their
  windows' glass seen through (tinted dark, `"opacity": 0.3` on each face, `"matte": 1`), ceilings
  2.8 m over its floors, and
  sliding doors that open as one comes near (the `slide` behaviour, `"trigger": "near"`). Stairs go up
  inside, each through a well in the floor above, railed round. Make a part that moves by itself all
  the time (a radar turning) `phantom`: a body is made again only once what of it collides has settled,
  and its doors let one through only then.
- **Its Auto**: a ship or a submarine drives itself on its object's route. Give the object a
  `"behaviour": { "type": "route", "mode": "back", "points": […], "speed": 6, "stop": 20, "at": "ends",
  "face": "yes", "water": "yes", "held": true }` — out from its berth and back, held there till its Auto
  is set on. Read its depth all along, as its berth's. Aimed at its helm, E is Manual and O its Auto, for
  whoever may drive it: nobody sat down, whoever is aboard carried. Its Auto runs the route once, out and
  back, and is off again in its berth. Driven off its route, it comes back onto it when its Auto is on
  again.
- **Room to stand up at its helm**: up from a seat, the avatar stands 0.6 m past its front edge, or, a
  console there, beside it or behind it: leave a floor clear at one side of a helm seat or behind it.
- **Matte, mirroring nothing** (`"matte": 1` on every part, no `reflect`, no metal): its gelcoat, its
  glass, its teak, its fittings. Anything else mirrors the sky: faintly under a gloss of 0.3, low and
  blurred, late as one moves; from 0.3 the world, and a metal at any gloss. On a hull's curves, its panes
  and its chrome it shows in waves and distortions. Its fittings white, not chrome.

```json
{ "name": "launch", "at": [0, 0], "vehicle": { "type": "ship", "speed": 9, "accel": 0.7, "turn": 7, "thrusters": 3 }, "prims": [
  { "name": "hull", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.25, "at": [0, -0.5, 0.4], "size": [3.4, 9, 2.8], "color": [0.9, 0.9, 0.88], "surface": { "matte": 1 } },
  { "name": "bow", "shape": "prism", "at": [0.85, 5, 0.4], "size": [1.7, 2.8, 2], "turn": [-90, 0, 0], "color": [0.9, 0.9, 0.88], "surface": { "matte": 1 } },
  { "name": "bow", "shape": "prism", "at": [-0.85, 5, 0.4], "size": [1.7, 2.8, 2], "turn": [-90, 180, 0], "color": [0.9, 0.9, 0.88], "surface": { "matte": 1 } },
  { "name": "boot top", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.05, "segments": 2, "at": [0, -0.5, 0.05], "size": [3.44, 9.04, 0.12], "color": [0.03, 0.12, 0.4], "surface": { "matte": 1 } },
  { "name": "deck", "shape": "cube", "at": [0, -0.5, 1.83], "size": [3.2, 8.8, 0.06], "material": "wood/planks/teak-veneer", "surface": { "rotation": 90 } },
  { "name": "deckhouse", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.1, "at": [0, 0.3, 2.9], "size": [2.6, 4.2, 2.1], "color": [0.9, 0.9, 0.88], "surface": { "matte": 1 } },
  { "name": "windows", "shape": "cube", "at": [0, 0.3, 3.3], "size": [2.64, 4.24, 0.7], "color": [0.02, 0.025, 0.03], "surface": { "matte": 1 } },
  { "name": "helm seat", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.05, "segments": 2, "at": [0.5, -2.6, 2.1], "size": [0.6, 0.5, 0.14], "material": "fabric/leather/leather-white", "seat": true },
  { "name": "stern bench", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.05, "segments": 2, "at": [0, -4.2, 2.1], "size": [2.4, 0.5, 0.14], "material": "fabric/leather/leather-white", "seat": true },
  { "name": "port light", "shape": "cube", "at": [1.32, 2.2, 3.4], "size": [0.04, 0.16, 0.1], "color": [0.9, 0.05, 0.03], "surface": { "emissive": 1 }, "light": { "on": "night", "range": 0 } },
  { "name": "starboard light", "shape": "cube", "at": [-1.32, 2.2, 3.4], "size": [0.04, 0.16, 0.1], "color": [0.05, 0.8, 0.2], "surface": { "emissive": 1 }, "light": { "on": "night", "range": 0 } }
] }
```

### A submarine

A `submarine` is a ship that dives, dry inside by its kind (`"dry": true` is in it: format.md): at the
surface afloat with its hull's top level with the water — the top of the box round its largest parts, its
hull and a dome over it, wherever its frame is: all of its inside under the water and dry —; C takes it down at `dive` m/s, to `depth` at most and never through the
sea's floor (0.5 m over it), Space brings it up again; under the water it holds its depth, level. Chosen
as one in the editor, over the sea, it is brought down to where it floats. Its hull a closed loft or
lathe — or a hollow cylinder lying along it, its ends closed —, its conning tower a part over it, its
seats inside a hatch or under a canopy of glass. Under the water the view goes under with whoever is in it, and its cabin, closed — walls
round it on every side but one at most, a roof over it within 30 m —, is walked in dry: out of its
hatch one swims on from where one is (docs/decisions.md, «Under the water»).

**One to walk round inside**: its decks 3 m clear or more, each as high, all of them under its
waterline afloat — its deck just out of the water —, so that the view inside is always under the water
and its air is kept dry; in by a door in its sail over the water into a hall big enough for several,
and down by a lift: its platform beside the hall, down through each deck in a hole flush with its floor,
parts of one group with a `lift` behaviour (format.md), a button a floor on its post and a `call` button
at each stop, its decks numbered down from its top as a ship's are under its main deck (its hall 0, the upper deck 1, the
lower 2): the lift kind's display over each call button and on its post, its buttons one panel, numbered, its hall's at its top — dry from the first moment under the surface, no stairs needed. Its hull and its dome thin shells — a loft of sections each its outline
and, back the other way, that outline a few cm inside it, its two ends `corners` — seen and walked into
from inside, at least three of a sculpt's steps thick (its box over 255: 12–14 cm across 10 m), and
opaque decks and walls inside them; its tour a `route` whose points' z is its depth, `"water": "no"`
— 0 afloat, negative under the sea; over 0 it stays afloat: its route never takes it over the sea —,
its depth read all along it for its keel. Its inside is the box round its largest parts: make its hull
and its dome the largest — nothing else a quarter of either as a box —, and the fish keep out of it and
the air in it is all of it; close its top with its deck, but where its tower goes up through its sail:
up out of its inside the air goes on, no sea's surface seen up its lift's shaft. Light it inside with
lamps `"on": true`: no sun comes into the air under the sea, only the water's light round it, so its
lamps are its light.

### A helicopter

A `helicopter` flies on its rotors, whatever it is built of: Space takes it up and C down at `climb`, and
between them it holds its height, never into the ground nor over its `ceiling`; off the ground W and S fly
it ahead and back (a third of its speed), its nose down as it goes, and A and D turn it — on the spot, or
banking as it goes. Its pilot gets up only once it has landed: up from its controls in the air, it comes
straight down first.

- **Its feet**: what of it is lowest — skids, wheels, pods — within 0.2 m of its bottom, its frame's
  z = 0 the ground under them. Its centre of mass is put over their middle, so it stands level on two
  skids or on one line of wheels. Keep boarding steps higher than that (0.25 m and up) or they are feet.
- **Where it lands**: on what is under its feet — the ground, a pad, a roof, the sea's surface. Give it a
  pad where it is kept, level and clear of anything as tall as its rotor within its radius.
- **Its rotors** are parts with `"behaviour": { "type": "spin", "speed": 300 }`, `phantom`: they turn
  only while it runs — driven or on its Auto —, up to speed over 3 s and still again 3 s after it stops.
  A part turns about its own z through its own middle, so a pair of blades is one part across the hub
  (two crossing ones for four blades); a tail rotor turned `[0, 90, 0]` so that its z lies across the
  helicopter.
  As they turn, each is seen as the disc its blades sweep — faint, as wide as the part's box across its x
  and y, at the height of the solid body reaching farthest from its axis (its blades' tips) — and a main
  rotor 3 m wide or more moves the air under it: soft, wide wisps from the bottom of its body under the hub,
  going down while it hovers, streaming back the way it flies. Nothing to write for either: size a rotor's box to its blades' circle and they follow.
- **Its exhausts**: a turbine's breath, the jet's exhaust half as long —
  `"particles": { "preset": "exhaust", "running": true, "life": 0.08 }`, some 1.3 m —, coming up with its
  rotors and dying away with them; `"scale"` to its outlet (0.6 for one 0.27 m high). On a part whose +z
  points the way it blows: an engine block made from its intake to its exhaust, a pod's or a drum's
  cylinder turned `[90, 0, 0]` (its +z its back), or, where the outlet is a plate on a slanted face, a small
  box hidden in the plate, turned the way it faces, `phantom`. An outlet wider than high, a slot: several such
  boxes side by side across it, each stream as high as it.
- **Inside**: a cabin to walk in wants 2.3 m and more over its floor; its pilot's seat
  `"seat": { "pose": "quaternius/driving" }` with a stick and a panel low enough to see over. In and out by
  a click (`passage`, format.md): its hull's parts `"way": "in"` with the place on its floor one is put,
  its door's `"way": "both"` — a click on it from inside puts one out past it, across its box's thinnest side: a door
  taken from a hull's skin, folded at its shoulder, may be as deep as it is long, so give its part a box longer along
  the hull than it is deep. No steps up to a high sill.
- **Its Auto**: a `route` whose points' z is its height over where it is kept (`"water": "no"`): up
  steeply off its pad — a first point 15–20 m ahead and as high —, round, and back down onto it from
  behind, so that it comes in facing as it was kept. Set it as it should fly over level ground: wherever
  the land under it rises, it is lifted to keep as high over it as it was set over its pad's ground, 25 m
  at most, eased over hills (set down anywhere, its tour never goes into one). Only the land is read: keep
  it over what is built and tall trees on its way. On its Auto it tilts as its pilot's flying does — nose
  down as it goes, banked into its turns —, so a tight turn reads as one: give it room. Its driver may
  record more as they fly it (K at its controls, smoothed as it is kept), kept in `routes` beside it; a
  build may give it several too — N at its helm goes through them.

```json
{ "name": "prim helicopter", "at": [0, 0], "vehicle": { "type": "helicopter", "speed": 25, "climb": 5, "ceiling": 500 }, "prims": [
  { "name": "cabin", "shape": "cube", "at": [0, 0.5, 1.5], "size": [2.2, 5, 2], "color": [0.55, 0.6, 0.65] },
  { "name": "boom", "shape": "cube", "at": [0, -4.5, 1.9], "size": [0.4, 5, 0.5], "color": [0.55, 0.6, 0.65] },
  { "name": "skid", "shape": "cube", "at": [-1, 0.5, 0.075], "size": [0.15, 4.4, 0.15], "color": [0.55, 0.6, 0.65] },
  { "name": "skid", "shape": "cube", "at": [1, 0.5, 0.075], "size": [0.15, 4.4, 0.15], "color": [0.55, 0.6, 0.65] },
  { "name": "pilot seat", "shape": "cube", "at": [-0.5, 1.8, 0.8], "size": [0.6, 0.6, 0.2], "color": [0.55, 0.6, 0.65], "seat": { "pose": "quaternius/driving" } },
  { "name": "blade", "shape": "cube", "at": [0, 0.5, 2.8], "size": [10, 0.3, 0.05], "color": [0.1, 0.1, 0.1], "phantom": true, "behaviour": { "type": "spin", "speed": 300 } },
  { "name": "blade", "shape": "cube", "at": [0, 0.5, 2.8], "size": [10, 0.3, 0.05], "turn": [0, 0, 90], "color": [0.1, 0.1, 0.1], "phantom": true, "behaviour": { "type": "spin", "speed": 300 } },
  { "name": "tail rotor", "shape": "cube", "at": [0.3, -7, 2], "size": [1.6, 0.15, 0.04], "turn": [0, 90, 0], "color": [0.1, 0.1, 0.1], "phantom": true, "behaviour": { "type": "spin", "speed": 360 } }
] }
```

### A plane

A `plane` flies on its wings. On its wheels W speeds it along its way at `accel`, S or C brake it, A and D
steer its nose wheel; once as fast as its take-off speed (`lift`), Space lifts it off. In the air W and S
speed it up to `speed` and down to `lift`, Space takes it up and C down at `climb`, and between them it
holds its height, never into the ground nor over its `ceiling`; slower than `lift` it sinks. A and D turn
it at `turn`, banking. Back on its wheels it rolls on. Up from its controls in the air, it comes down where
it is, and its pilot gets up once it has stopped.

On its **Auto** (O at its helm, as a helicopter's) it flies its object's route by itself, everyone aboard, tilted as
a plane — nose up as it climbs, banked into its turns. Give its route `"accel"` (m/s², its Speeds up) as the plane's
own, so that it sets off along its runway as it would by hand: from its stop where it is kept, its first points on the
runway at z 0 (with a level handle on the last of them, `[x, y, 0, 0, 40, 0]`, so that its curve never dips into it)
till it is past its take-off speed — lift² / (2 × accel) m on —, then up and round, and back lined up with its runway,
down onto it as far before where it is kept as it needs to slow from its take-off speed, and `"stop"` there, `"at":
"ends"`. A route goes 120 m/s at most.

- **Its feet**: its wheels — what of it is lowest, within 0.2 m of its bottom, its frame's z = 0 the ground
  under them —: one under its nose and two under its wings, so that it stands level on them.
- **Where it is kept**: at one end of a runway long enough for its take-off — speeding up at `accel` to
  `lift` takes lift² / (2 × accel) m: 45 m/s at 4 m/s² is 250 m —, level, nothing tall at its ends. A runway
  is road parts (`"kind": "road"`, 12 m wide at most) side by side on the ground, its markings thin boxes
  laid on them.
- **Inside**: as a helicopter's — 2.3 m over its floor where people walk, its pilot's seat
  `"seat": { "pose": "quaternius/driving" }`, in and out by a click (`passage`).
- **Its exhausts**: `"particles": { "preset": "exhaust", "running": true }` on each engine — a cylinder
  along it, `"turn": [90, 0, 0]`, so that its +z, the face it is thrown from, is its back — blow its flame
  backwards while it runs, coming up as its pilot takes it and dying away as they leave it; `"scale"`
  for a larger nozzle (2: 1.3 m across).

```json
{ "name": "prim plane", "at": [0, 0], "vehicle": { "type": "plane", "speed": 70, "accel": 4, "lift": 35, "turn": 15, "climb": 8, "ceiling": 2000 }, "prims": [
  { "name": "fuselage", "shape": "cube", "at": [0, 0, 1.6], "size": [2, 10, 1.8], "color": [0.9, 0.9, 0.9] },
  { "name": "wing", "shape": "cube", "at": [0, 0.5, 1.2], "size": [12, 2, 0.2], "color": [0.9, 0.9, 0.9] },
  { "name": "tailplane", "shape": "cube", "at": [0, -4.5, 1.9], "size": [4, 1.2, 0.12], "color": [0.9, 0.9, 0.9] },
  { "name": "fin", "shape": "cube", "at": [0, -4.6, 2.9], "size": [0.12, 1.4, 1.8], "color": [0.9, 0.9, 0.9] },
  { "name": "engine", "shape": "cylinder", "at": [0, -5.3, 1.6], "size": [0.7, 0.7, 0.6], "turn": [90, 0, 0], "color": [0.2, 0.2, 0.22],
    "particles": { "preset": "exhaust", "running": true } },
  { "name": "nose wheel", "shape": "cylinder", "at": [0, 4, 0.3], "size": [0.6, 0.6, 0.2], "turn": [0, 90, 0], "color": [0.05, 0.05, 0.05] },
  { "name": "main wheel", "shape": "cylinder", "at": [-1.4, -0.5, 0.35], "size": [0.7, 0.7, 0.25], "turn": [0, 90, 0], "color": [0.05, 0.05, 0.05] },
  { "name": "main wheel", "shape": "cylinder", "at": [1.4, -0.5, 0.35], "size": [0.7, 0.7, 0.25], "turn": [0, 90, 0], "color": [0.05, 0.05, 0.05] },
  { "name": "pilot seat", "shape": "cube", "at": [0.4, 2.5, 1.1], "size": [0.6, 0.6, 0.2], "color": [0.3, 0.3, 0.32], "seat": { "pose": "quaternius/driving" } }
] }
```

### Bumper cars and bumper boats

A fair's bumper ride (the `bumper` kind): a rink — `piece: "rink"`, its floor `width` by `length`, a
cushioned barrier round it with a gap at its −y to walk in by, the grid its cars' poles spark on `height` over its foot, a canopy —
and its cars, `piece: "car"` (its `height` the rink's), each an object of its own that says
`"vehicle": { "type": "bumper" }` with its part's `seat` the kind's (`seatOf`); a basin — `piece: "basin"`, `radius` m of water
inside its round wall, its water a cylinder of the bank's water its object holds, from 0.05 m to 0.55 m over its foot — and its
boats, `piece: "boat"`, objects at its water's height with `"vehicle": { "type": "bumperboat" }`.

- **Whoever comes to one drives it**, not only who may change it: E at its seat, W and S ahead and back, A and D turning it, on the
  spot too. Nothing of it is signed: up from it, it goes back to where it is kept — stand them at the rink's edge, the basin's rim.
- **They bump**: each collides as one round ring; Jolt bounces it off the barrier, the wall and the others, keeping `bounce` of its
  speed; off its middle it spins. It is held level always, at its floor's height (a boat at its water's, bobbing `bob` m): it never
  turns over.
- **Rides on the world's clock**: `round` s on, `pause` s off from the epoch, the same on every page; between rides its power is off.
- **Two drivers**: each drives their own car in their own physics; the others' are where their words put them, and push one's own by
  their way as they meet.
- **A ride pays**: give the rink and the basin `behaviour: { "type": "game", "game": "bumper", "role": "start" }`; a ride of 20 s or
  more is a match whose score is its bumps, refereed by the build's keeper within the game's caps — points and coins for the
  ride itself, more by its bumps (all of it at 15).
- **Sparks and sounds**: a phantom speck at its pole's top with `particles: { preset: "sparks", running: true }` sparks while it is
  driven; a bump is heard where it was (a thud and the grid's crackle, a boat's splash, its water touched).

### A starship

A `starship` goes to space and back on its own: its **trip** is its object's route — up off its pad out of the sky (its top
60 km over the sea), across the planet and back the same way. Its route's points: z their height over the planet's round
where it is kept, up to 100 km, x and y across it, 1,000 km at most; its Speed up to 2,000 m/s and its Speeds up to 30 m/s²,
a rocket's 3 g (every other route keeps to 120 m/s, 10 m/s² and 10 km). Speeding up off its pad and slowing into its far
end and onto its pad again at its Speeds up, it goes √(2 · 30 · h) m/s h m along its way — slow by its pad, its top speed
only high up —; level all the way, nothing to lean into, facing where its trip takes it: its far end going out, where it
is kept coming back, turned round at either end while it stops. Its way straight up off its pad and straight down onto it
(a point a kilometre up with a handle along z, another high up the same: the curve keeps to its handles), and level up
there: from higher than anything built is drawn (4 km), what is kept round its rider stays where it set off, so that it
does not follow them across parcels many a second; coming down straight onto its pad, it is there.

- **For one**: one seat, its pilot's and its passenger's — `"seat": { "pose": "quaternius/driving" }` under a canopy of
  glass, a click on it sitting one at its controls. A ship large enough to stand in has its cockpit walked in, as a coach's
  cabin (Its places): its outside's parts `passage` `"way": "in"` with where one stands in it, its nose `"both"` — out from
  inside —, and what it collides as slabs round its cockpit (its floor, its sides, its roof), its seat and panel held from
  its side walls over a glass floor.
- **By hand** it flies as a helicopter does, on its feet (legs, pads: what of it is lowest), never over its `ceiling`.
- **Its trip from its seat**: there, O — or the button over Stand up — sets it going with whoever sits there aboard,
  its controls let go where it is; from outside, O at its seat sets it going as any Auto. On its trip one stays seated:
  up from it, one is stood up once it is back. Once set going, its trip runs to its end — off up there, it would wait in
  space.
- **Its route**: `"behaviour": { "type": "route", "mode": "back", "points": [[0, 0, 1000, 0, 0, 300], [0, 0, 80000, 0, 0,
  20000], [0, 60000, 100000, 0, 30000, 0], [0, 300000, 100000]], "speed": 2000, "accel": 30, "stop": 20, "at": "ends",
  "face": "yes", "held": true }` — straight up to 80 km, rounding over to level at 100 km, 300 km on ahead of its nose, 20 s
  there turning round, and back the same way: 9 min 3 s from its pad back onto it, 20 s more there turning to face as kept.
- **Its pad**: level, open to the sky over it, as wide as it is.
- **Its engines**: `"particles": { "preset": "exhaust", "running": true }` on what they blow from, turned so that its +z
  points the way they blow, as a plane's — they blow on its trip and while it is flown. A thruster's `"thrust"`: `"ahead"`,
  longer and stronger the faster it goes along its own +y — its main engines —; `"up"`, the faster it goes up or down its own
  z — its lift engines under it, turned `[180, 0, 0]` to blow down —; each a third of itself while it does not.
- **Its sound**: every starship roars while its engines run — low on its pad, fuller and higher the harder they push,
  going ahead or up and down —, heard at full strength within 20 m, fainter the farther off as any sound in the world is — a fifth at
  100 m —, and fading from there to nothing at 400 m. Nothing to set.

```json
{ "name": "prim starship", "at": [0, 0], "vehicle": { "type": "starship", "speed": 60, "ceiling": 500 },
  "behaviour": { "type": "route", "mode": "back", "points": [[0, 0, 1000, 0, 0, 300], [0, 0, 80000, 0, 0, 20000], [0, 60000, 100000, 0, 30000, 0], [0, 300000, 100000]], "speed": 2000, "accel": 30, "stop": 20, "at": "ends", "face": "yes", "held": true },
  "prims": [
  { "name": "hull", "shape": "cube", "at": [0, 0, 1.4], "size": [2, 6, 1.4], "color": [0.85, 0.2, 0.18] },
  { "name": "canopy", "shape": "cube", "at": [0, 1.6, 2.6], "size": [1.1, 1.8, 1.3], "material": "glass/clear/float", "seat": { "at": [0, -0.1, -0.32], "turn": 0, "pose": "quaternius/driving" } },
  { "name": "wing", "shape": "cube", "at": [0, -1, 1.1], "size": [8, 2.4, 0.15], "color": [0.85, 0.2, 0.18] },
  { "name": "leg", "shape": "cylinder", "at": [0, 2.2, 0.35], "size": [0.12, 0.12, 0.7], "color": [0.55, 0.56, 0.58] },
  { "name": "leg", "shape": "cylinder", "at": [-0.8, -2, 0.35], "size": [0.12, 0.12, 0.7], "color": [0.55, 0.56, 0.58] },
  { "name": "leg", "shape": "cylinder", "at": [0.8, -2, 0.35], "size": [0.12, 0.12, 0.7], "color": [0.55, 0.56, 0.58] },
  { "name": "engine", "shape": "cylinder", "at": [0, -3.1, 1.4], "size": [0.8, 0.8, 0.3], "turn": [90, 0, 0], "color": [0.2, 0.2, 0.22], "particles": { "preset": "exhaust", "running": true, "thrust": "ahead" } },
  { "name": "lift jet", "shape": "cube", "at": [0, 0, 0.6], "size": [0.1, 0.1, 0.1], "turn": [180, 0, 0], "color": [0.2, 0.2, 0.22], "particles": { "preset": "exhaust", "running": true, "thrust": "up" } }
] }
```

### A boat that takes people round

Not every boat is driven. A tour boat that takes people round and brings them back to its port is an
object with a **`route`** (effects.md) and seats, and no `vehicle`: `"water": "yes"` keeps it on the
sea, `"at": "ends"` stops it only at its port — where it is kept — `"stop"` seconds for people to
get on and off, and whoever sits on its benches goes round with it. Keep its points where the water
is deep enough for its hull, as a driven boat's way.

```json
{ "name": "tour boat", "at": [0, 0], "behaviour": { "type": "route", "points": [[0, 30, 0], [40, 60, 0], [0, 90, 0], [-40, 60, 0]], "speed": 3, "stop": 30, "at": "ends", "mode": "round", "face": "yes", "water": "yes" }, "prims": [
  { "name": "hull", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.2, "at": [0, 0, 0.1], "size": [2.6, 7, 1], "color": [0.9, 0.9, 0.88], "surface": { "gloss": 0.85, "reflect": 0.2 } },
  { "name": "bow", "shape": "prism", "at": [0.65, 4.25, 0.1], "size": [1.3, 1, 1.5], "turn": [-90, 0, 0], "color": [0.9, 0.9, 0.88], "surface": { "gloss": 0.85, "reflect": 0.2 } },
  { "name": "bow", "shape": "prism", "at": [-0.65, 4.25, 0.1], "size": [1.3, 1, 1.5], "turn": [-90, 180, 0], "color": [0.9, 0.9, 0.88], "surface": { "gloss": 0.85, "reflect": 0.2 } },
  { "name": "stripe", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.05, "segments": 2, "at": [0, 0, 0.35], "size": [2.64, 7.04, 0.12], "color": [0.03, 0.12, 0.4], "surface": { "gloss": 0.85, "reflect": 0.2 } },
  { "name": "deck", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.02, "segments": 2, "at": [0, 0, 0.63], "size": [2.4, 6.8, 0.06], "material": "wood/planks/brown-planks-03", "surface": { "rotation": 90 } },
  { "name": "bench", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.04, "segments": 2, "at": [-0.55, 2, 0.785], "size": [0.9, 0.45, 0.25], "material": "wood/planks/planks-brown-10", "seat": true },
  { "name": "bench", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.04, "segments": 2, "at": [0.55, 2, 0.785], "size": [0.9, 0.45, 0.25], "material": "wood/planks/planks-brown-10", "seat": true },
  { "name": "bench", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.04, "segments": 2, "at": [-0.55, 0, 0.785], "size": [0.9, 0.45, 0.25], "material": "wood/planks/planks-brown-10", "seat": true },
  { "name": "bench", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.04, "segments": 2, "at": [0.55, 0, 0.785], "size": [0.9, 0.45, 0.25], "material": "wood/planks/planks-brown-10", "seat": true },
  { "name": "bench", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.04, "segments": 2, "at": [-0.55, -2, 0.785], "size": [0.9, 0.45, 0.25], "material": "wood/planks/planks-brown-10", "seat": true },
  { "name": "bench", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.04, "segments": 2, "at": [0.55, -2, 0.785], "size": [0.9, 0.45, 0.25], "material": "wood/planks/planks-brown-10", "seat": true },
  { "name": "post", "shape": "cylinder", "at": [-1.15, 2.8, 1.46], "size": [0.06, 0.06, 1.6], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 } },
  { "name": "post", "shape": "cylinder", "at": [1.15, 2.8, 1.46], "size": [0.06, 0.06, 1.6], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 } },
  { "name": "post", "shape": "cylinder", "at": [-1.15, -2.8, 1.46], "size": [0.06, 0.06, 1.6], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 } },
  { "name": "post", "shape": "cylinder", "at": [1.15, -2.8, 1.46], "size": [0.06, 0.06, 1.6], "material": "metal/bare/metal-050a", "surface": { "gloss": 0.95, "metal": 1 } },
  { "name": "canopy", "kind": "bevel", "base": "box", "edge": "round", "radius": 0.03, "segments": 2, "at": [0, 0, 2.29], "size": [2.5, 6, 0.06], "color": [0.75, 0.12, 0.1] }
] }
```

### A train

A train keeps to its line: an object with a **`route`** behaviour (effects.md) and
`"vehicle": { "type": "train" }`. Left alone it runs its timetable, stopping at its station:
`"stop": 25, "at": "ends"` holds it 25 s a round where it is kept and nowhere else — time to get
on; build its platform beside where it is kept. Its driver takes it from where the timetable has
it, W faster, S slower and then back, no further than its ends; left again, its timetable goes on
from there. One object makes the whole train — an engine and a carriage or two —
so give its line curves of 10 m or more and keep it short (8–12 m). Lay the line's bed as a `road`
through the same points (format.md), in the build's frame. Build it along its +y, its engine ahead, facing the way its
route sets off: a route turns what follows it from how it stands at its start, so a train laid aslant of its way runs
its whole line askew, and its rollers, lying along no axis of it, are no wheels. On a line there and back
(`"mode": "back"`) a train keeps its front: it runs back the way it came, tail first — give it ends alike, or its
engine at the end it sets off from. A `railcar` of the vehicle kind (format.md, *A car in one part*) is a train's car in
one part: two on the same route, the second `"behind"` the first by a car's length and 0.6 m (below) — 16.6 m for two of
16 m: by a car's length alone their ends touch —, run coupled.

**A train one walks into** is made of the `coach` kind's cars (format.md), one object a coach: its body hollow — a floor
0.78 m over its rails, a band of windows, two doorways a side 1.5 m wide, benches along its sides, poles, a ceiling that
lights it, a bogie under each end —, 3 m across and 3.6 m high, `length` 10 to 20 m (16 its own) along its y, its front
+y. `ends` says what each end is: `lead` a cab with a rounded nose at its front and a gangway at its back, `middle` a
gangway at both, `tail` a cab at its back, `single` a cab at both — a train of two is a lead and a tail, of four two
middles between them. `doors` is the side its platforms are on (`left`, its −x; `right`; `both`): its recipe stands two
leaves to each doorway there, which slide aside while the train stands at a stop of its route and shut before it leaves
(the `slide` behaviour, `"trigger": "stops"`), and benches, sat on; the other side's doors are drawn shut. It stands its
fittings too — one part a car, walked through: a strip of its line's stops over each doorway that opens, the next lit, a display
over each end's way through (NEXT STOP or THIS STOP and its name, where it lies from its line's middle; NOT IN SERVICE on no
line), buttons by its doors, an extinguisher and an alarm at each end — which show its route's stops as it goes, by the world's
clock (the `indicator` behaviour): write nothing of what they show. And its places for adverts, hung indoors: a poster either
side of each end's way through, a car card in its cove over its windows, dealt as every place is. Its ceiling's luminaires glow
by night, its inside lit by them (its car's `light` as `coachOf` gives it). `livery` dresses it as an operator dresses its
trains — its outside, its inside and its seats drawn up together: `commuter` (white, a blue band), `regional` (red, grey
doors), `metro` (silver, red doors), `intercity` (white, a burgundy band), `express` (graphite, an amber band), `heritage`
(maroon and cream), `coastal` (yellow, blue doors) —, each its walls, its floor and its seats' moquette of the bank's; left out,
its `paint` and `tone`. Give every coach of a train one livery, and dress each part with `coachDressing` of its own parameters
(`coachOf({ …, livery })` does it for its car; its leaves and its benches come with it). A bus stands the coach kind's pieces alone where its own plan wants them — a next-stop display behind its
driver and a strip of its stops over its door (both `"behaviour": { "type": "indicator" }`), stop buttons by its door, an
extinguisher, car cards (the billboard kind's `card`, `indoor: 1`) leaning out of its ceiling over its windows: ours' bus does,
and the vehicle kind's bus stands them itself. Nothing on a coach's roof nor a bus's: no air conditioning (the piece `air` is
withdrawn, drawn as nothing — stand none). One walks in
from the platform, along it and through its gangways into the next coach, and is carried as it goes. Give every coach of
a train the first coach's `turn` and route, its `at` where it stands behind the first at rest (along a straight first
stretch, a coach's length back along it), and each after it `"behind"`: how far back along its line it runs from the
first — a coach's length for the second, two for the third (m), so that their gangways' bellows meet. Each rides the
line on its own bogies — its first axle and its last both on the line, 6.4 m apart for a coach of ten metres (its length
less 3.6 m), its middle a little inside a curve: its car's kind says what it rides on — and so, on a
curve, bends from the next at its gangway, never the train as one body. And `"vehicle":
{ "type": "train", "driven": "no" }`: nobody drives it, its seats are its passengers'. Lay its track with the `track`
kind — two rails on sleepers, 0.27 m high; a corner one part that bends (`bend`, the degrees it turns), a viaduct's
length one part on a deck of its own (`bed` `deck`) — and put each coach's `at` on the rails' tops; a platform level with its
floor stands 1.05 m over what the track lies on, a hand's gap (15 cm) from the coaches' sides. A stop its doors open at
lasts 6.9 s at the least — they begin to open half a second after it stops, take 1.2 s to open and as long to shut, are shut
a second before it leaves and stay open 3 s at the least (a slide of 1 s of your own, 6.5 s): at a shorter stop they stay
shut. Give its line curves wide for its length: two coaches' bodies stay clear of each other while one is
turned no more than 22° from the next — a coach's length round a ring 2.6 times as wide in radius, 26 m for coaches of 10 m
and 42 m for those of 16 —, so a line that turns tighter takes shorter coaches. A line that closes on itself is a route that
goes `round`: its points through the ends and the middle of each quarter of a ring, each with a handle 0.265 times the
ring's radius along its way there, and each place it calls at among its `calls`. Round a curve a coach's middle runs on
its line and the outer corners of its ends swing out past it — 1.9 m from the line for coaches of 10 m round a ring of
26 m, 2.2 m for those of 16 round 42, where on a straight its sides are 1.5 m from it —: keep what stands beside its track
that far off, a platform on a straight five metres past a curve's end, and lay the track itself in straight lengths of 15°
of the ring or less. It is heard by itself as it goes, no sound to write, as any vehicle is: its wheels from the point of
its length nearest, the faster the louder, silent standing — twice as loud as a bus, heard twice as far: some 90 m off at
its fastest, nothing past 140 —; its drive as it sets off, its brakes as it slows into a stop; its doors' chime and beeps,
at a stop they open at, from where they are. Its coaches are one train
by their `"behind"` — each coach after the first that far behind it along one line, of the first's route alike.

```json
{ "name": "coach", "at": [0, 0, 0.27], "turn": [0, 0, 90],
  "vehicle": { "type": "train", "driven": "no" },
  "behaviour": { "type": "route", "points": [[0, 120, 0, 0, 2, 0]], "speed": 12, "accel": 0.8, "stop": 20, "mode": "back", "face": "yes" },
  "prims": [{ "name": "car", "kind": "coach", "ends": "single", "doors": "left", "length": 16, "at": [0, 0, 1.8] }] }
```

(A coach alone, a cab at each end. A train of two: a second object as this one, 16 m behind it along its line, the first
`"ends": "lead"`, the second `"tail"`. Its track, in an object of its own: `{ "name": "track 1", "kind": "track",
"length": 64, "at": [-32, 0, 0.135], "turn": [0, 0, 90] }`, a part every 64 m of its line.)

A train built of parts by hand, with its driver:

```json
{ "name": "train", "at": [0, 0], "turn": [0, 0, -90],
  "vehicle": { "type": "train", "speed": 8, "accel": 0.8 },
  "behaviour": { "type": "route", "points": [[0, 15, 0], [10, 25, 0], [20, 15, 0], [20, -15, 0], [10, -25, 0], [0, -15, 0]], "speed": 4, "stop": 25, "at": "ends", "mode": "round", "face": "yes" },
  "prims": [
  { "name": "chassis", "shape": "cube", "at": [0, 0, 0.55], "size": [1.5, 8.6, 0.25], "material": "metal/painted/metal-029" },
  { "name": "boiler", "shape": "cylinder", "at": [0, 2.6, 1.25], "size": [1.15, 1.15, 2.6], "turn": [90, 0, 0], "color": [0.05, 0.25, 0.12], "surface": { "gloss": 0.7 } },
  { "name": "chimney", "shape": "cylinder", "at": [0, 3.5, 2.05], "size": [0.32, 0.32, 0.6], "material": "metal/painted/metal-029", "particles": [{ "preset": "smoke", "scale": 1.2, "amount": 1.5 }] },
  { "name": "cab roof", "shape": "cube", "at": [0, 0.55, 2.43], "size": [1.7, 1.9, 0.08], "material": "metal/painted/metal-029" },
  { "name": "driver's seat", "shape": "cube", "at": [0.35, 0.25, 0.95], "size": [0.5, 0.5, 0.1], "material": "fabric/leather/brown-leather", "seat": true },
  { "name": "bench", "shape": "cube", "at": [0, -2.4, 1.0], "size": [1.4, 0.45, 0.1], "material": "wood/planks/planks-brown-10", "seat": true }
] }
```

Its route's points are in its own frame — turned with it: here its +y runs along the build's +x.

### Within budget

A car of 25–35 parts (this roadster: 7,100 triangles up close, 2,800 at the next level), a bike of
15–20 (3,700), a bicycle of about 50 (12,000: its tyres the most), a boat of 10–15 (3,000), a train of 20–35 — each its object's share of the build's
parts and triangles (budget.md). Rounds cost triangles: two `segments` for a small one. Headlamps
are lights of the build's, lit at night only; two for a car. A pier of eleven sections drawn as
clones: 200 parts, 30,000 triangles. The check says why a vehicle could not be driven: no wheels for
a car or a bike, no route for a train, no seat; a bicycle with no crank, or a saddle nobody pedals.


## 7. Delivery: from your JSON to the world

### What you give

- **One JSON object** — nothing else in it, no comments — that follows the build file (format.md).
  In a chat, in one code block; better, as a file or at an address (below).
- **With a survey**, its `anchor` as it is (`"exact": true`): the build stands exactly where the
  survey says, its front towards where the person looked. **Without one**, no anchor: the person
  puts it where they point.
- **What you simplified, and why** (plan.md), and what each part of it is: the person reads it
  before they place it.
- **Your parts**: your own parts per object, clones aside, and, wherever several boxes remain, why they could not be one `solid`.

### How the person brings it in

In the world, in build mode (Ctrl+B), the **Builds as JSON** panel (the `{ }` icon in the bar):

1. **Paste** the JSON, or **drop** its `.json` file, or paste its **address** — a gist, a file on
  GitHub (its page or its raw file), any https address that serves it. Or open the world with
  `?import=<address>`: `https://…/?walk=…&import=https://gist.github.com/landi/1f2e…` — the editor
  opens on it.
2. It is **checked** as every peer will keep it: what it cannot be (an unknown material, kind,
  species or parameter, an object past 256 parts, past the budget's *most*) is said, and it cannot
  be placed; what is past *fair*, or held to a range, is noted. Fix what is said, give it again.
3. **Place it**: a ghost where its anchor says — a click places it; R lets it go to follow the
  pointer instead; Esc cancels — or, without an anchor, a ghost under the pointer, its front to the
  camera, R turning it, a click placing it.
4. Placed, it is **theirs**: signed with their identity, shared with everyone in the room, and one
  Ctrl+Z takes it all away.

### Changing it

1. The person selects what to change and clicks **Export selected**: the build as JSON, its anchor
   exact, every object, clone and tree with its `id`.
2. They give it to you with what to change. You give back **the whole build**, keeping the anchor
   and every `id`; new things without an id; an object left out stays as it is.
3. Pasted back, it says **Change N where they stand**: each object it names gets its parts as you
   wrote them, in one step of undo.

### Before you give it, when you cannot run the scripts

`check.mjs` and `plan.mjs` are not in your hands: walk the build in your head as the avatar (1.8 m tall, 0.6 m
wide, a step up of 0.3 m at most), from outside into every room, and fix what stops you before you give it.

1. **Every door and doorway** is at least 0.8 × 1.9 m clear — a `door` box of 1.0 × 2.2 m outside, 0.9 × 2.1 m
   inside, its box being the frame and the opening smaller (method.md, Scale) — and the wall is cut round it
   (method.md, Walls with openings): a door set before an uncut wall blocks the way.
2. **Every threshold, step or ledge** is 0.3 m at most, or stairs with risers of 0.2 m at most.
3. **Headroom** 2.1 m under beams, lofts and stair landings; rooms at least 4 × 4 m with ceilings of 2.8 m.
4. **A clear way** of 1 m from the door through each room, and past the foot and the top of every stair: furniture against the walls.
5. **Every name** — kind, parameter, material, species — is in the guide or `catalog.json`, and no object has
   more than 256 parts.
6. **Carve, don't pile.** Count your parts. Carved blocks are preferred: a wall of boxes round a gap, a part to a leg, a row of
   identical parts side by side are each one `solid` (recipes.md). And no overlapping pieces of one surface, no boxes touching round an opening, no two
   faces in one plane, no open joint between a wall and its opening. Redo them before you give it.

### Sharing it

A build at an address can be brought in by anyone: with an exact anchor it lands where it was
written for — share one without an anchor (or say so) when it is meant for anyone's place. A build
can be placed by anyone who brings it in; what it becomes is theirs.

### A whole parcel: a land

A **land** is a parcel (~300 m, the status's `F5:11145,19300`) saved whole — Second Life's
and OpenSim's region archive (OAR). It is a build file that names its parcel, so everything above holds
for it, and it holds:

- `"parcel": { "face", "x", "y" }`, and an exact `anchor` at that parcel's centre, its +y the parcel's
  own;
- everything that stands in the parcel by its root (an object's centre, a clone's, a tree's foot), with
  an object's parts however far they reach, under their ids;
- `"seeds"`: each seed standing there (*Seeds*, format.md) as its few numbers — never what it makes, which
  every visitor makes again —; an object of what it made that its keeper changed by hand is written whole,
  its every part, under its id, and stands over what the seed makes there;
- `"chunks"`: its ground where it was shaped (terraformed), each chunk as the world keeps it — never
  write or change these by hand: they are the ground to the centimetre;
- `"sky"`: the parcel's own sky, when it has one (time, clouds, rain — which falls as snow where the
  ground is snowy, the terrain's high snow band).

In *Builds as JSON*, **Save land** (in the panel's *Land* section) saves the parcel where the camera looks
and downloads its file. A land pasted, dropped — that file, say — or opened by its address is checked as a whole parcel: counted, not held to
one build's budget, but to what a newcomer is sent of the world at once (about 1.6 MB compressed, which
the panel says). Its parcel's keeper then chooses:

- **Load in its place**: the parcel becomes what the land holds, as it was saved: what it names is
  changed where it stands, what it no longer holds is taken away — a change of yours over what one of its
  seeds makes is taken back, and what the seed makes shows there again —, its ground and sky are put back.
- **Load here**: the same, into the parcel where the camera looks — moved to that parcel's centre, under
  new ids, its whole ground laid there. A smaller parcel that it would not fit refuses it.

Either is one Ctrl+Z. **Reset land** (in the same *Land* section, beside *Save land*) makes the
parcel where the camera looks the planet's own again, its keeper alone, after a dialog that names it and what goes: their objects, clones, trees and herds
there taken away, its ground and sky the world's, its published land unpublished (its Gist stays); what is
another's or locked is left. Also one Ctrl+Z.

To **rethink a land** (in recipes, say), keep its `parcel`, `anchor`, `chunks`,
`sky` and every `id` as they are; change the objects as you would a build's export (Changing it, above).
An object left out is taken away when it is loaded in its place.


## 8. Verification: look at it, fix it, measure it

A build is done when it has been seen — from outside and inside, by day and by night — and
measured. Pictures find what no check does: a roof floating, a door turned inward, a palette that
clashes, a village hidden behind its own trees.

### What to look for

- Does it stand on the ground everywhere? Look at the footings, steps, paths, fence posts, lamp feet.
- Does each thing face the way it should — doors outward, houses to the square, stairs up?
- Are the roofs closed and on their walls? Openings filled? Nothing pokes through anything?
- Do the windows sit between their pillars and the glass within the skin, to a millimetre and a half? Is each material on the
  faces it was meant for, and on no others (a floor's carpet on the pillars)? Measure it, do not trust the eye (method.md,
  *Glass between pillars*).
- Do materials read at their size (bricks the size of bricks, tiles of tiles) and go together?
- Is there one thing to look at? Is the square open, the way through clear?
- Inside: is there room for the camera; is the room lit; can the avatar walk in (doors open)? Where glass closes its rooms,
  its furniture shows only from before its windows, within 6 m, or from in it (budget.md, Insides): look from there.
- At night: are the ways lit where people walk, warm, not flooded? Do lit rooms show through the
  windows? Does the smoke rise from the chimneys that burn?

If you cannot see the world yourself, ask the person to look — the ghost shows the build before it
is placed — from where people arrive, inside, and at night (`[` and `]` move the sun, `P` holds or
runs the day), and to tell you or show you what is wrong; then give the build again. Their frame
rate is the last word: if it drops where the build is, simplify (budget.md).

## The catalog in brief

The whole of it, with every material, preset and range: catalog.json, beside this guide.

### Kinds

- **`rock`** — A rock of one of seven forms: a boulder (a sculpted sphere, lumped and chipped by its seed and cut flat underneath), a crag (the same cut into upright faces, for rocks of metres), layered (strata, ledges between them), a pile of stones heaped as they would rest, crystals (quartz prisms out of a stone of their own), a passage (two pillars either side of a way through, a lintel resting across them, blocks at their feet) or an outcrop (tall stones and blocks leaning together). Its length (x) is its width (y) drawn out by its elongation; a few hundred triangles to 1,500, a formation 200 a stone, the detail left to its texture's relief. Its second face is its cover — moss, snow or sand on what faces up, as far down as its cover says — or the stone its crystals grow out of. Passages and outcrops collide stone by stone: one walks under a lintel. Faces: boulder: 0 surface, 1 cover; crag: 0 surface, 1 cover; layered: 0 surface, 1 cover; pile: 0 surface, 1 cover; crystals: 0 crystals, 1 stone; passage: 0 surface, 1 cover; outcrop: 0 surface, 1 cover. Size: its width (y) and height (z) its own; its length (x) its width drawn out by its elongation.
  - `form` `boulder` / `crag` / `layered` / `pile` / `crystals` / `passage` / `outcrop`, default `boulder`: Boulder: a lumpy, chipped stone. Crag: a rock of metres cut into upright faces and ribbed. Layered: strata, bands one on another with ledges between. Pile: stones heaped as they would rest. Crystals: quartz prisms ending in points, out of a stone of their own. Passage: two pillars either side of a way through, a lintel resting across them, blocks at their feet. Outcrop: tall stones and blocks leaning together.
  - `roughness` 0–1, default 0.5: How broken its surface is: 0 a smooth, lumpy pebble; 1 jagged, chipped all over. Crystals: how far apart they lean.
  - `edges` 0–1, default 0: How its facets meet: 0 faceted, low-poly, each facet flat with hard edges; 1 rounded, shaded smoothly across them.
  - `base` 0–1, default 0.3: How much of its underside is cut flat, to sit on the ground: 0 none, 1 up to half its height. A pile: how far its stones are sunk.
  - `elongation` 0–1, default 0.25: How long it is for its width: its length (x) is 1 + 2 × this times its width (y).
  - `layers` 2–8, default 5: Its strata, bottom to top.
  - `stones` 3–12, default 8: The stones of the pile, the passage (its two pillars and lintel among them) or the outcrop.
  - `crystals` 3–24, default 16: Its crystals, the largest upright in the middle; at a distance the least are left out.
  - `cover` 0–1, default 0: How far down its second face, its cover, reaches: the facets that face up, for moss, snow or sand — 0 none, 1 down past its sides.
- **`bevel`** — A box or a cylinder with its edges rounded or chamfered by a radius in metres, whatever its size: real geometry, its faces numbered as the prim's, each running on over its half of the edges round it with its texture. Faces: box: 0 top, 1 -y, 2 +x, 3 +y, 4 -x, 5 bottom; cylinder: 0 top, 1 side, 2 bottom. Size: its own, in metres.
  - `base` `box` / `cylinder`, default `box`: What is bevelled: a box, its twelve edges; a cylinder, the rims of its top and bottom.
  - `edge` `round` / `chamfer`, default `round`: How its edges are cut: round, a quarter circle; chamfer, one flat cut at 45°.
  - `radius` 0–1, default 0.05: How far its edges are cut back from each face, in metres: a round's radius, a chamfer's setback. At most half its thinnest side.
  - `segments` 2–12, default 4: Steps round each rounded edge at the finest level; fewer far away. A chamfer has one.
- **`stairs`** — A straight flight of stairs rising towards +y: its steps, height and tread make its box (width × steps' run × height). Built as a solid block or as treads between two stringers, with a landing half way up and a railing on either side if asked; the railing stands above its box. Faces: 0 treads, 1 risers, 2 sides, 3 underside, 4 railing. Size: made by its parameters: width × the steps' run × height.
  - `steps` 1–40, default 4: How many steps, each a riser and a tread: the last one's top is the stairs' height.
  - `height` 0.1–12, default 0.72: From the ground to the top of the last step (m); each riser is this over the steps.
  - `tread` 0.1–1.5, default 0.28: How deep each step is, front to back (m).
  - `width` 0.3–8, default 1: How wide the stairs are, side to side (m).
  - `structure` `solid` / `stringers`, default `solid`: Solid: a block down to the ground. Stringers: treads housed between two sloping beams, open between the steps.
  - `landing` 0–4, default 0: A flat landing half way up, this deep (m); 0, or no deeper than a tread, for none.
  - `railing` `none` / `left` / `right` / `both`, default `none`: A handrail on posts along the left side, the right, both or neither, going up.
- **`door`** — A door in its frame: two jambs and a head round its opening, its leaf plain, panelled or glazed, hung on one side and swinging out towards the front (−y) as far as it is open, a handle each side away from its hinges. Its box is the frame's: width, a wall's thickness, height. Faces: 0 frame, 1 leaf, 2 glass, 3 handles. Size: its own, in metres.
  - `frame` 0.02–0.3, default 0.08: How wide its jambs and head are (m).
  - `leaf` 0.02–0.12, default 0.045: How thick the door itself is (m); no thicker than its frame is deep.
  - `style` `plain` / `panelled` / `glazed` / `none`, default `panelled`: Plain: one flat slab. Panelled: four raised panels each side. Glazed: glass in its upper half. None: its frame alone, an open passage framed — no leaf, no handles.
  - `hinge` `left` / `right`, default `left`: The side it hangs on, seen from in front (−y); its handles on the other.
  - `jambs` `both` / `hinge`, default `both`: Its frame's uprights: both; or hinge, only the one it hangs on — one leaf of a double door, its other side open to the leaf that meets it: two such doors side by side, hung on the outer sides, are a double door with nothing between its leaves.
  - `open` 0–110, default 0: How far it stands open (°), swinging out towards the front: its leaf turns on its hinges, its mesh the same. A behaviour opens and shuts it so.
  - `lit` `no` / `yes`, default `no`: Its glass closes a room: by night a faint neutral light from inside, as a house's windows have, in a house's object (the house kind sets it on its outer doors and its sliding panes).
- **`window`** — A window: its frame round its opening, glass in it divided into columns and rows of panes by bars, and a sill standing out to the front (−y) if asked. Its box is the frame's: width, a wall's thickness (or less), height; the sill stands out of it. Faces: 0 frame, 1 bars, 2 glass, 3 sill. Size: its own, in metres.
  - `frame` 0.02–0.3, default 0.06: How wide its frame is round the glass (m).
  - `columns` 1–8, default 2: Panes across, divided by upright bars.
  - `rows` 1–8, default 2: Panes up, divided by level bars.
  - `bar` 0.01–0.1, default 0.03: How wide the bars between its panes are (m).
  - `sill` 0–0.3, default 0.05: How far a sill under it stands out to the front (m); 0 for none.
  - `lit` `no` / `yes`, default `no`: Its glass closes a room: by night a faint neutral light from inside, as a house's windows have, in a house's object (the house kind sets it on its outer doors and its sliding panes).
- **`roof`** — A roof over a rectangle: gabled (its ridge along x), hipped (sloping on all four sides) or a single slope (low at the front, −y). Its box is all of it, eaves to ridge — its pitch is its height for its depth — solid, the space under it closed, or only its slabs. Faces: 0 roof, 1 ends, 2 underside, 3 eaves. Size: its own, in metres.
  - `type` `gable` / `hip` / `shed`, default `gable`: Gable: two slopes, its ridge along x. Hip: four slopes. Shed: one slope, rising to the back.
  - `structure` `solid` / `slabs`, default `solid`: Solid: the space under it closed, its ends walls. Slabs: only the roof itself, open underneath.
  - `thickness` 0.02–0.6, default 0.15: How thick its slabs are, and so its edge at the eaves (m).
- **`column`** — A column: on a base (a square plinth and a moulding) its shaft, round or square, narrowing towards its top, fluted if asked, under its capital (a moulding widening to a square slab). Its box is all of it, its width the plinth's. Faces: 0 shaft, 1 base, 2 capital. Size: its own, in metres.
  - `shaft` `round` / `square`, default `round`: Its shaft round or square.
  - `base` 0–1, default 0.2: How high its base is (m); 0 for none.
  - `capital` 0–1, default 0.25: How high its capital is (m); 0 for none.
  - `taper` 0–0.3, default 0.1: How much narrower its shaft is at its top than at its foot, a share of it.
  - `flutes` 0–32, default 0: Grooves down its round shaft; 0 for a smooth one.
- **`arch`** — An arch: a wall with an arched opening through it, two piers and the wall over its crown, the arch round, pointed or segmental. Its box is all of it, its width the piers' and the opening's, its depth the wall's. Faces: 0 faces, 1 opening, 2 outside, 3 feet. Size: its own, in metres.
  - `shape` `round` / `pointed` / `segmental`, default `round`: Round: a half circle. Pointed: two arcs meeting at a point, as tall as an equilateral triangle. Segmental: a shallow arc, a quarter of its span high.
  - `pier` 0.05–3, default 0.4: How wide each pier is either side of the opening (m).
  - `crown` 0.05–3, default 0.3: How much wall stands over the top of the arch (m).
- **`fence`** — A fence or railing along a path of points, its foot at each point's height so that it follows the land: a post on each point and others along each length as far apart as asked, between them pickets on rails, rails alone, or balusters between a bottom rail and a top one. Two points make a straight length; a last point on the first closes it round. Its box is what it makes. Faces: 0 posts, 1 rails, 2 pickets. Size: what its points, thickness and height make (m).
  - `style` `pickets` / `rails` / `balusters`, default `pickets`: Pickets: upright boards on two rails behind. Rails: level rails alone. Balusters: spindles between a bottom rail and a top one.
  - `height` 0.1–4, default 1: How high it stands over its foot (m).
  - `spacing` 0.3–6, default 2: How far apart its posts are at most along each length (m): they share it evenly.
  - `post` 0.03–0.4, default 0.1: How wide its posts are along it (m), no wider than it is thick.
  - `rails` 1–6, default 3: How many rails between its posts.
  - `gap` 0.01–0.3, default 0.05: The gap between two pickets or balusters (m).
  - `thickness` 0.03–0.4, default 0.1: How thick it is across its path (m): its posts, its rails within it.
  - `points` -31.5–31.5, default -1.95,0,-0.5,1.95,0,-0.5: The points its path runs through, a post on each: [x, y, z] in metres in its own frame, z its foot there; two at least; a last one on the first closes it round.
- **`road`** — A road or path along points, on the ground: a ribbon as wide as asked, its edges mitred at each point, its surface on the heights of the ground sampled under it about every metre along it and every metre and a half across, a slab under it as deep as asked. Levelled over the land, its surface is straight across and along it the smoothest line between its ends, never under the ground and no more than its fill over it — its rises gone over, its dips filled, its low side and its ends raised on walls down to the ground —, the land left as it is. Two points make a straight length; a last point on the first closes it round. Its box is what it makes. Faces: 0 surface, 1 sides, 2 underside. Size: what its points, width and depth make (m).
  - `width` 0.5–12, default 3: How wide it is (m).
  - `depth` 0.05–1, default 0.3: How far its slab goes down under its surface (m), so that where the ground is not quite where its samples say, no gap shows.
  - `lift` 0.02–0.5, default 0.1: How far its surface stands over the ground (m): 10 cm, so that no bulge between two samples shows through; a ring that roads run into stands a little more over them, so that they do not fight.
  - `level` `none` / `over`, default `none`: Whether its surface lies on the ground as it is (none) or is levelled over the land: straight across within its cross-fall, and along it as straight as it can be between its ends — bent only where the ground or its fill makes it —, never under the ground — a dip filled, its low side and its ends raised on walls —, the land itself left as it is.
  - `fill` 0–8, default 2: Levelled, how far over its ground it may stand to keep level (m), over the highest of the ground across it: a dip filled up to so much, its walls as much taller; a valley deeper it goes down into, so much over it; 0 keeps every rise and dip of it.
  - `grade` 1–100, default 30: Levelled, the most it may ever climb or fall along (%): 30 as the road tool lays it. It keeps to 12.5 % (a bridge's grade) wherever its ends and the ground let it, steeper only where they force it — the taut line over the ground between its ends —; on the ground within its fill where its walls keep it so, raised on columns up to 10 m over the ground where they cannot (a valley deeper it goes down into), a barrier along each deck on a side that drops more than a barrier stands, none along its walls. None: as steep as its fill makes it, on its walls.
  - `fall` 0–100, default 2: Levelled, how much it may lean across (%): as the ground leans, but no more; where the ground leans more, its low side stands raised on a wall. 2 % is a real road's; 0 level from edge to edge.
  - `round` `sharp` / `rounded`, default `sharp`: Whether it rounds its own corners — every point it turns more than 15° at — as the road tool rounds a road it lays: arcs of 6 m or twice its width, a tangent no more than 45 % of a straight, a point every 8°, whatever made its points (the tool, a point dragged in the editor, a file). Rounded, it no longer runs through the point at a corner. A road with a grade rounds them too; one written with neither runs through its points as they are.
  - `columns` `square` / `round` / `arches`, default `square`: Under a grade, what holds it up where it stands on a deck: square columns, an eighth of its width a side (as the road tool laid them before it had this), round ones as wide, or arches as a stone bridge's — a pier across the road at each column's place, between each two an arch, a semicircle where the ground leaves room and flatter where it is near, solid stone where too low —, open under it: what walks or drives under passes through. Of what it stands on (its sides' face).
  - `barrier` `parapet` / `guardrail` / `none`, default `parapet`: Under a grade, what bars its decks where they drop: a parapet 1.05 m tall and 0.25 m thick, a steel guardrail (a beam 0.75 m over the road on posts 2 m apart) or none. Said, its barriers wear a face of their own (its fourth); a road written without it barred with a parapet of what it stands on. Whatever it is drawn as, a barrier collides as a wall 3 m tall; none collides as nothing.
  - `points` -31.5–31.5, default -4,0,0.1,4,0,0.1: The points it runs through: [x, y, z] in metres in its own frame, z the ground there; two at least; a last one on the first closes it round.
  - `ground` -31.5–31.5, default : The ground's height under it (m, in its own frame), as the editor that laid it measured it: at each place sampled along it, from its left edge to its right; none: straight between its points' heights.
  - `water` -31.5–31.5, default : The water's surface over it (m, in its own frame), as the editor that laid it measured it, at each place sampled along it: where water stands over the ground there; else the lowest of the ground across it. None: dry. Levelled under a grade, its underside stands 0.3 m over the water and it is a deck there, on columns down to the bed.
  - `ends` -32–32, default : Levelled, its start and its end as the road tool levelled the whole road through them, so that its parts meet as one whichever is levelled again: each [rise, grade, lean] — its middle over the ground there (m), how much it rises along it and to its left across it (m a m) —, under a grade with two more, its barrier's height there on its left and its right (a share of it, 0–1: so that a barrier goes on into the next part as one), "ground" where it runs under a ring (on the ground there, as the ring is), or null: free, level across as the rest of it, resting on the highest of its ground.
- **`bridge`** — A bridge from A to B over ground that falls away between them: its deck from bank to bank, evenly spaced spans across the gap on piers — of logs, of stone arches, of slabs laid on piles (clapper), of planks hung on ropes (rope), of a deck on girders or of a deck hung from cables between towers (suspension). It keeps its two points (their z the deck's height there), the ground under the chord, and how far the deck is raised over water; the bridge is worked out from them. One part, 60 m at most; a longer crossing is two bridges that meet on a pier. Its box is what it makes. Faces: 0 deck, 1 structure, 2 rails. Size: what its points, width and the ground under it make (m).
  - `style` `timber` / `stone` / `clapper` / `rope` / `girder` / `suspension`, default `timber`: Logs: planks on stringers and bents of posts, spans to 8 m, piers to 10 m. Stone: arches, spans to 12 m, piers to 16 m. Clapper: slabs on piles of blocks over a stream, spans to 3 m, piles to 2.5 m, no railings. Rope: planks hung on ropes from an anchor post at each bank, one span to 60 m, no piers, 2 m wide at the most. Girder: a deck of concrete on girders over hammerhead piers, spans to 20 m, piers to 18 m. Suspension: a stiff deck hung from cables over a tower at each support, spans to 60 m, piers to 25 m.
  - `width` 0.8–12, default 2.4: How wide the deck is, railings included (m): 2–3 for walkers, 4–6 for a lane.
  - `railing` `none` / `both` / `open`, default `both`: Along both sides: none; both — posts and two rails of logs, a parapet of stone, a rope and a second below it, steel posts and two rails —; open — posts and a rope of logs, a low wall of stone, one rope, one steel rail. A clapper bridge has none.
  - `arch` `round` / `pointed` / `segmental`, default `round`: The shape of the stone arches: round (a semicircle where there is room), pointed (two arcs meeting at a crown, taller; round where the ground leaves no room for the point) or segmental (a flat quarter of the opening).
  - `lamps` `none` / `ends` / `piers` / `spaced`, default `none`: A post and a lantern on it: none; at the ends (a pair at each); at the piers and the ends, in turn on each side; or spaced down the deck, in turn on each side. Never more than 8. The lanterns are parts of their own (kind lantern), kept at their posts by the editor and added by the importer.
  - `spacing` 12–40, default 16: How far apart spaced lamps stand down the deck (m): 12 at the least, so that the lights of a place stay within its budget.
  - `lights` `off` / `night`, default `night`: Whether the lanterns are lit: off, dark glass; at night, glowing and lighting 8 m round them from dusk. Each lantern's own light can be changed on its card.
  - `rise` 0–4, default 0: How far the deck is raised in the middle over the straight line between its ends (m), by ramps no steeper than 1 in 8: to clear water, or a hump. A deck hung from ropes (rope) is never raised: this takes the slack out of its sag instead, no more than its sag.
  - `points` -31.5–31.5, default -4,0,0,4,0,0: Its two ends, A and B: [x, y, z] in metres in its own frame, z the deck's height there, where it meets the bank.
  - `ground` -31.5–31.5, default : The ground under the chord (m, in its own frame), as the editor that laid it measured it: evenly from A to B, about every metre; none: nothing to cross.
- **`house`** — A modern house worked out from a few numbers: storeys of walls between slabs with their windows cut and glazed, a stair up through them, terraces with glass rails where a storey stands back, a flat, single-pitch, gabled, butterfly, steep or hipped roof, and a base down past the ground with steps up to its door — or a storey on past the one under it, storeys shifted between slabs that stand out, a pavilion on a roof that is a terrace. Its front is its +y. `width` and `depth` are its ground storey's — 14 m or more each way with `scale` game for a house built now —; its box is what it makes (eaves, a storey out over the front, its steps). One part, at most 5,000 triangles (a mansion 6,000); its doors are parts of their own (kind door) that open into the house as someone comes, its lights and their switches too (`lighting`), the platform and call buttons of a lift (`lift`), the panes of glass that slide (`sliding`) and the door of a garage. With `rooms` its storeys are divided — a hall, a toilet, bedrooms, bathrooms — by partitions with their doorways. With `forms` varied its variation shapes it more: a canopy, a carport, balconies, a pergola, a chimney, an accent band. With `furnished`, and its storeys divided, it comes furnished: each of its rooms a part of the room kind laid out by what it is — beds, sofas, tables and their chairs, a kitchen's units, baths, wardrobes, rugs, pictures, plants —, what is sat on in them parts of their own, seats. Walked into: rooms, floors and stairs collide as drawn. Faces: 0 walls, 1 walls apart, 2 trim, 3 glass, 4 roof, 5 floors, 6 inside. Size: what its width, depth, storeys and roof make (m): a size given sets its width and depth.
  - `style` `box` / `wood` / `glass` / `stack` / `chalet` / `lodge` / `barn` / `manor` / `villa` / `cabin` / `cantilever` / `plates` / `terrace` / `ell` / `platform` / `arm` / `zed`, default `box`: Box: rendered walls, ribbon windows, a parapet, an upper storey that may stand back from a terrace. Wood: timber cladding, upright windows, eaves. Glass: glass from floor to ceiling between slabs that stand out past it. Stack: each storey a volume of its own, the upper one out over the door and a terrace beside it. Chalet: a steep roof swept out over the front, a bay of glass through every storey in the middle of the front under a vault of its own, the door in a porch beside it under a balcony, another balcony at its other side. Lodge: a long steep roof gone on past both ends over a covered terrace each, a bay under a gable of glass in the middle of the front, the door in a porch beside it that opens onto a terrace. Barn: a hall under a ridged roof, the end of it away from its stair all glass up to the roof with a terrace before it under a flat canopy, and behind the hall the back of the house low under a flat roof that goes on past its other end as a wing — a garage, its door sliding aside as someone comes, a ramp down to the ground before it —: an L, the front door by the corner the wing makes. Manor: a mansion, the same either side of its middle — its front door, two leaves, in the middle under a portico of four or six columns as tall as two storeys, an entablature and a pediment over them and steps as wide; tall windows in line from storey to storey; a cornice and a hipped roof; a chimney at each end; its ground storey dressed apart from those over it, its columns and trim marble. Divided into rooms: a hall through its middle from the door to the back wall, the stair in it, the living room and the study either side of it at the front, the dining room and the kitchen behind them, bedrooms at the corners of the storeys over; with doors, the doorways from the hall into the living room and the study have two leaves each, hinged — or, with sliding glass, sliding into the wall. Villa: a modern mansion, the same either side of its middle — glass from floor to ceiling on every side under a flat roof 2.2 m out past its walls; every floor out 1.8 m past them: a terrace all round each storey over the ground one, railed with glass, a way out onto it from the landing — and, with sliding glass, a pane of each bay —, and a podium round the ground storey, steps down from it before the door; its door, two leaves, in the middle; inside, a mansion's hall and rooms. Cabin: a log cabin — walls of logs, a round log standing at each corner, a porch all along the front on log posts under the roof swept out over it (or under a shelter of its own), railed with logs, a chimney of stone up one end wall; its door in the front wall, under the porch. Cantilever: the storeys over the ground one larger than it — on past the end of it away from its stair, 3.6–6 m at a game's scale (no storey wider than 40 m: a ground storey that leaves them less has none), their end all glass —, over a terrace the house's floor goes on as, a way out onto it from the ground storey; a third storey as the second, or back at the ground one's end over a terrace of its own. Layered: each storey a box of its own between slabs that stand out a metre past it and a roof farther, shifted against the one under it — out past the far end and back from the front over a terrace, then back from the far end and out over the front, or the other way round first —, glass from floor to ceiling before and at its far end, and with a stair the wall it stands beside gone on as a blade in the second wall material: thicker, out before the front and a metre up past the roof. Roof terrace: the top storey a pavilion in the corner its stair stands in — a third to a half of the width, back from the front —, the roof under it a terrace round two sides of it railed with glass, a way out onto it, its own roof 1.2 m out over it; of three storeys the one between as the ground one, or back from its far end over a terrace too. L-shaped: an arm of glass standing out of the front at its far end, flush with the house's side, 2.4 m out (3.6 m at a game's scale) and nearly half the front wide, in the second wall material — as high as the house under its flat roof gone on over it, its glass one pane from its floor to that roof, the ground storey open to it and the storeys over it looking into it across a rail: a hall two storeys high; or (one house in three, of two storeys or three) a storey lower, its roof a terrace railed with glass, a way out onto it —; the door by the corner the two make, in a porch under a balcony. Platform: every floor 2.4 m out past its walls — a podium round the ground storey, a terrace railed with glass all round each storey over it —, and the top storey a pavilion in the corner its stair stands in, the floor it stands on far wider than it, its own roof 1.2 m out. L wing: an arm with rooms of its own — a volume against the front at its far end, flush with the house's side, two fifths of the front wide (6.5–10 m at a game's scale) and 6 m out, its walls and windows its storeys' (the side flush with the house's end blank), two storeys high at the most — under a house of three, the lower volume —, the house's flat roof gone on over it where it is as high —: a room on each storey, come into from the room behind it — open to it from floor to ceiling where that is one walked through, by a doorway from a bedroom, a study or a kitchen —, a dining room or a study below, a study or a lounge above; the door in its recess in the front the arm leaves. Z-shaped: two such arms at opposite ends, one at the front by the stair's end and one at the back at the far end — the back one a storey high, the lowest of its volumes: a dining room off the kitchen, or a study off a bedroom; none where a bathroom lies behind it.
  - `width` 6–40, default 13: How wide its ground storey is, along its front (m).
  - `depth` 6–40, default 10: How deep its ground storey is, front to back (m).
  - `floors` 1–3, default 2: How many storeys, a stair between them: each 3.2 m from floor to floor, 4 m at a game's scale.
  - `roof` `flat` / `mono` / `gable` / `butterfly` / `steep` / `hip`, default `flat`: Over its top storey: flat; mono, one pitch rising to the front; gable, two pitches from a ridge along its width; butterfly, two pitches down to a valley along its width; steep, two steep pitches from a ridge along its width, as high as three fifths of its walls (5.5 m at the most), the storey under it open up to them — a chalet's own, its front swept out flatter over its balconies; hip, four pitches up from its eaves to a ridge along its longer side, standing on a flat slab that is the top storey's ceiling — the house under it as under a flat roof, without a parapet.
  - `glazing` 0–1, default 0.5: How much of its walls is glass: 0.5 its style's own, less towards 0, more towards 1.
  - `variant` 0–9999, default 0: Which of its style's houses it is: where its door and stair are, which storeys stand back and how far, which bays are glazed. One number, one house.
  - `plinth` 0.1–3, default 0.3: How far its base goes down under its floor (m): past the lowest ground under it. Its floor is its box's bottom raised by this.
  - `stoop` 0–1.5, default 0.15: How far the ground before its door lies under its floor (m): steps go down to it, one for every 0.19 m.
  - `entrance` `single` / `double` / `suited`, default `single`: Its front door, larger than any door inside. single: one leaf — 1.1 m wide and 2.3 m high, 1.8 × 3 m at a game's scale (a door inside is 0.9 × 2.1 m, and 1.4 × 2.7 m). double: two leaves that meet in one doorway, nothing between them — 2 m, 2.8 m at a game's scale —, its landing as much wider. suited: by the house's size — two leaves where its front is 22 m or more at a game's scale (14 m at a person's), one under that.
  - `lighting` `none` / `storey` / `room`, default `storey`: Lights on its ceilings, each storey a zone with a switch of its own — by the front door, and by the stair on the storeys over it — that a click turns on and off and that turns them on by itself while someone is in the storey: none; storey, one linear light to each (what a house says by saying nothing); room, two. Six lights at the most, off while nobody is in.
  - `lift` `none` / `platform`, default `none`: A lift between its storeys, of two or three: a platform in a shaft of glass in the corner by the stair, open to the room on each storey, that a click on it sends to its next stop and a button by it on each storey calls — 1.3 m across, or 2.1 m, for four, at a game's scale. None with one storey.
  - `sliding` `none` / `doors` / `all`, default `none`: Glass that slides: none; doors — the door onto each terrace two panes of glass in a doorway of 2 m, one sliding over the other as someone comes or on a click, and one pane of each bay glazed from floor to ceiling that has floor outside it (on the ground storey, onto a terrace) sliding on a click; all — besides, one pane of every window of two panes or more, on a click. Eight sliding panes a house at the most.
  - `forms` `plain` / `varied`, default `plain`: What its variation may give it besides: plain, nothing; varied, some of — a band of its front and one side in its second wall material, a canopy with a fin over its door (at a person's scale: a game's recess is its shelter), a carport beside it, a balcony before an upper storey, a pergola over a terrace, a chimney — each by a chance of its own, as its style allows: two houses of one style and size differ in outline.
  - `rooms` `open` / `rooms` / `doors`, default `open`: How its storeys are divided: open, each one room; rooms — on the ground storey a toilet off the foot of the stair, the kitchen and the dining room along the back and the living room open, a study where it is wide; on the storeys over it a bathroom and a closet by the landing, a passage and bedrooms across the front, a lounge where they leave room; in a house of one storey the bedrooms and their bathrooms across the back, each with its door on the living room, and the kitchen beside them — their doorways open; doors, a door besides in each bathroom's, bedroom's, closet's and study's doorway, eight at the most (a mansion twelve), opening as someone comes. At the scale houses were first made at, a hall besides behind the front door, closed across from it. A storey too small for it stays open.
  - `scale` `real` / `game`, default `real`: What it is sized for. real: a person, as houses were first made — storeys 3.2 m, a stair 1 m wide, doors 1.1 m. game: an avatar and the camera behind and over it — storeys 4 m, doors 1.4 m wide and 2.7 m high, a stair 2 m wide on the same steps, a lift for four, windows half as wide again, rooms a camera stays inside (bedrooms 5 m across at the least, passages 3 m, doorways 1.4 m), and its front door set back 3 m from the street's face of the house in a recess under the storey over it, sheltered. A game's where its ground storey is at least 11 × 12.5 m: a smaller house keeps a person's; and a house over 24 m a side, larger than a person's ever were, is at a game's whatever is asked — or, too narrow for one, 24 m at the most.
  - `bedrooms` 0–4, default 0: With `rooms`, how many bedrooms each storey of bedrooms has — a storey over the ground one, or the one storey of a house of one —: 0, as many as its width suits (one fewer one time in three); 1 to 4, that many where it holds them — fewer in a storey too narrow. A storey over the ground one is not cut narrower than those asked for need.
  - `drive` 0–1.5, default 0.15: Of a house with a wing: how far the ground before its garage door lies under its floor (m) — a ramp goes down to it, six times as long.
  - `furnished` `none` / `oak` / `walnut` / `white`, default `none`: With `rooms`, whether it comes furnished and in which palette: none; oak — oak and linen —, walnut — walnut and bouclé —, white — white and charcoal. Each of its rooms is then a part of the room kind, laid out by what it is from the house's own plan — a bed between its side tables and a wardrobe; a sofa before a low table on a rug, armchairs, a television; a table between its rows of chairs; a kitchen's run, its tall units and an island with its stools; a bath, a toilet, a basin, a shower; a desk; rugs, pictures, plants —, the ways between its doors kept clear, nothing before a window higher than its sill; what is sat on — sofas, armchairs, chairs, stools, beds, toilets, baths — parts of their own of the furniture kind, each a seat. Which pieces and where follows its `variant`. Nothing in a house of open storeys.
  - `genre` `style` / `classic` / `modern` / `country` / `sumptuous`, default `style`: What it is, which the furniture on its terraces matches: classic (slatted loungers or loungers under a cushion), modern (low, light loungers on slim legs of metal), country (loungers of solid timber), sumptuous (loungers under a thick cushion). Left out, its style's: the manor and the villa sumptuous; the flat roofs and the glass modern; the chalet, the lodge, the barn house and the log cabin country.
- **`building`** — A block of flats or a tower worked out from a few numbers: storeys of flats either side of a core — a hall from the street's door, set back in a recess, to a stair of two flights behind a slot of glass, and beside the door a lift for a dozen in a shaft glazed to the street, a double door on the hall of every storey that slides open while the car stands there and calls it on a click, a button a storey in the car —, their windows in columns up its fronts, balconies between screens, a flat roof behind a parapet, one that stands out past its walls, or four pitches, and a base down past the ground with steps up to its door. Its front is its +y. Sized for the avatar and the camera behind it, as a house at a game's scale: storeys of 4 m, doors 1.4 m wide, a stair 2 m wide. `width` and `depth` are the rectangle it stands on; its box is what it makes (its balconies, its eaves, its steps). One part: from near at most 900 triangles and 1,250 more a storey — a block of five storeys, 30 × 16 m, 3,800 —, from a street away 350 and 190 more a storey — that block, 530. Its doors are parts of their own (kind door) that open as someone comes — the street's, of two leaves, into the hall, and with `doors` one into each flat —, its lights and their switches too (`lighting`); all made, moved and taken away with it. Laid on the ground, give it the `plinth` and `stoop` that ground asks. Faces: 0 walls, 1 walls apart, 2 trim, 3 glass, 4 roof, 5 floors, 6 inside. Size: what its width, depth, storeys and roof make (m): a size given sets its width and depth.
  - `style` `block` / `brick` / `concrete` / `glass` / `hipped`, default `block`: Block: rendered walls, punched windows, balconies between screens of timber, a roof of sheet out past its walls. Brick: brick walls, tall windows close together, a parapet or four pitches. Concrete: board-marked concrete, slits of glass in pairs, panels of dark metal, a pavilion on its roof. Glass: glass from floor to ceiling between slim piers, a band at each floor's edge. Hipped: stucco walls, wide windows, four pitches of tiles over eaves.
  - `width` 14–40, default 30: How wide it is, along its front (m). Under 20.4 m its core stands at one end, a flat beside it.
  - `depth` 12–24, default 16: How deep it is, front to back (m).
  - `floors` 2–32, default 5: How many storeys, the stair and the lift up through all of them: thirty-two at the most — its lift's stops, a storey each. Over what one part's 64 m hold with its base and its roof — fifteen of 4 m, sixteen of 3.6 m — it stands in sections, each a part of this kind on the one under it.
  - `storey` 3.6–4.8, default 4: How tall each storey is, floor to floor (m): 4 m, a house's at a game's scale; its stair takes a riser more or fewer of 0.19 m.
  - `core` `centre` / `left` / `right`, default `centre`: Where its core stands — the street's door, the hall, the stair and the lift —: in the middle, flats either side of it; or at one end (seen from the street), flats at the other side alone, its lift in the corner, glazed to the side too. In the middle only where its width holds a flat either side (20.4 m).
  - `flats` `through` / `double`, default `double`: How each side of the core is laid on every storey: through — one flat from the front to the back —; double — one at the front and one at the back, where its depth holds both their doors on the hall (12.8 m with storeys of 4 m), else through.
  - `balconies` `none` / `front` / `both`, default `front`: A balcony to each flat on the storeys over the ground one, 5 m wide and 2 m out between two screens that run up the building, a way out onto it from the flat: none; at the front; at the front and the back.
  - `ground` `flats` / `open` / `hotel` / `shops`, default `flats`: What its ground storey is: flats, as the storeys over it; open — the building on columns over the ground, its core alone walled; hotel — one hall round its core, its windows' columns glass from the floor to the ceiling on the street, the core's walls open onto it: a hotel's lobby, come into by the building's own door (with `reception`, furnished as one); shops — a shop either side of the core, each a room from the front to the back, its windows' columns glass from the floor to the ceiling and the one nearest its middle its way in, open on the street (1.4 m wide at the least), steps down to the street all along its front (with `premises`, furnished by what each is).
  - `roof` `flat` / `eaves` / `hip`, default `flat`: Over its top storey: flat, behind a parapet its walls go on as; eaves, a flat slab out past its walls; hip, four pitches up from eaves to a ridge along its longer side.
  - `glazing` 0–1, default 0.5: How wide its windows are: 0.5 its style's own, narrower towards 0, wider towards 1.
  - `variant` 0–9999, default 0: Which of its style's buildings it is: which end of each flat its balcony stands at, whether the wall between its windows is dressed apart, whether a pavilion stands on its roof, which side of the street's door its lift stands at. One number, one building.
  - `plinth` 0.1–3, default 0.3: How far its base goes down under its floor (m): past the lowest ground under it. Its floor is its box's bottom raised by this.
  - `stoop` 0–1.5, default 0.15: How far the ground before its door lies under its floor (m): steps go down to it, one for every 0.19 m.
  - `doors` `open` / `doors`, default `open`: The way from the hall into each flat: open, a doorway; doors, a door in it besides, opening into the flat as someone comes — a part each, four a storey at the most.
  - `lighting` `none` / `halls`, default `none`: A light on the ceiling of each storey's hall, its storey a zone with a switch of its own that turns it on while someone is there: none; halls, one a storey.
  - `reception` `none` / `lobby` / `lounge`, default `none`: What stands in its ground storey's hall: none; lobby — its reception, furnished by what the hall is; lounge — that, and in a hotel's hall a streaming lounge at its end away from its core (the room kind's `streaming`: a big screen whoever stands before it shares to the room, a voice zone of its own, rows of armchairs), open onto the rest across its depth — where the hall is wide enough to keep its reception. A block's (the room kind's `lobby`): a concierge's desk facing the street's door, in the hall's wing where it has room, mailboxes by the door, a bench or a pair of armchairs, a runner, pictures and plants by its size, every way through it — to the lift, the stair and each flat's door — kept clear. A hotel's, where its ground storey is one (`ground` hotel; the room kind's `reception`): a long counter with its keys behind it, groups of seats on rugs, a luggage trolley, leaflets, in all its ground storey. One part, and one more to each seat. None in construction.
  - `civic` `none` / `hospital` / `school` / `library` / `police` / `bank` / `cinema`, default `none`: What the hall of a ground storey that is a hotel's is for: none (or left out), a hotel's; or a public building's — a hospital, a school, a library, a police station, a bank, a cinema —, keeping that one's opening hours: shut, its hall dark, its lamps and its sign off, its reception keeping them too; and where it shuts at all (neither a hospital nor the police), its glass on the street behind roller shutters, rolled up as it opens and down as it shuts.
  - `premises` `empty` / `furnished`, default `empty`: What stands in the shops of a ground storey that is shops': empty; furnished — each by what it is, the word over its way in (the room kind's `bar`, `cafe`, `restaurant`, `shop` by its trade, `office`): a bar's counter, its bottles and its stools, a café's display and its tables, a restaurant's tables, a shop's counter facing the way in with shelving along its walls and islands on its floor — groceries, bread, books, medicines, newspapers, clothes on rails and mannequins at its window —, an office's desks; every way through it kept clear. One part a shop, and one more to each row of seats. None in construction.
  - `shop` `own` / `cafe` / `bakery` / `books` / `pharmacy` / `bar` / `market` / `restaurant` / `fashion` / `news` / `office` / `club` / `post` / `arcade`, default `own`: What its first shop is — its left one, seen from the street, or its only one —: own (or left out), by its variation — a café, a bakery, books, a pharmacy, a bar or a market —; or the one named: those, a restaurant, fashion (a clothes shop), news (a newsagent's), an office, a club, post (a post office, furnished as an office: its counter facing the way in, a corner to wait in). Its sign says it, and furnished it is fitted as it; its shutters keep its opening hours.
  - `shop2` `own` / `cafe` / `bakery` / `books` / `pharmacy` / `bar` / `market` / `restaurant` / `fashion` / `news` / `office` / `club` / `post` / `arcade`, default `own`: What its second shop is — its right one —, as its first.
  - `stage` `finished` / `frame`, default `finished`: How far it is built: finished; or frame — its columns, its floors, its core and its stair alone, no wall round it, no glass, no door, no lift in its shaft: a building in construction.
  - `signs` `none` / `signs`, default `signs`: A sign over the way in of a ground storey that is a hotel's — «HOTEL», over its street door — or shops' — a word each, what the shop is: by its variation a café, a bakery, books, a pharmacy, a bar or a market, or the one its `shop` or `shop2` names —, their letters lit by night (the sign kind's). A part each. None on flats or on columns.
  - `crane` `none` / `tower` / `still`, default `tower`: What stands by it while it is in construction: none; a tower crane (the crane kind's) behind it, its mast eight metres over its frame — fifty-four at the most —, its jib over it, at work; or the same standing still, nothing of it moving by itself (what moves by itself counts against a build's budget). A part of its own, made, moved and taken away with it. Nothing once it is finished.
  - `wings` `none` / `left` / `right` / `both`, default `none`: What its plan has besides its bar: none; a wing behind its left end or its right one (seen from the street) — an L, a corner's block —; or one behind each — a U round a court. A wing is in line with the bar's end, as wide as the flat it goes on from at the most and no wider than the bar is deep, as many storeys as the bar, one more room of that flat on every storey, come into through the bar's back wall. Never behind its core: one asked there stands behind the other end.
  - `reach` 6–30, default 12: How far each wing goes back behind the bar (m).
  - `wide` 6–24, default 10: How wide each wing is (m): as wide as the flat it goes on from at the most, and no wider than the bar is deep. Narrower than its flat, the flat keeps windows on the court beside it.
  - `corner` `none` / `left` / `right`, default `none`: Whether an end of it stands on a second street — a corner's building: none; its left end, or its right one (seen from the street). On a ground storey that is a hotel's or shops', that end's wall — and the wing's along it — is glazed as the front is: from the floor to the ceiling, in its windows' columns. Where its core stands at that end, or its ground storey is flats or open, as it was.
  - `section` `building` / `middle` / `top`, default `building`: What part of a tower it is: the building itself — over what one part holds (64 m), its recipe stands the storeys over it as parts of this kind —; a middle section, storeys of flats with no base, door, roof or lift car of its own; the top one, under its roof. Its lift car and every landing's doors are the building's, through all of them.
  - `first` 0–99, default 0: A section's: which storey of its tower is its first — what its landings' numbers count from (docs/decisions.md «A lift's floors numbered, its car's floor shown»).
  - `inside` `with` / `near`, default `with`: How what is inside its storeys comes: with (or left out) — what its `reception`, its `premises` and its `doors` say is stood with it, parts of its own, and its flats are bare —; near — its flats are furnished by what they are (the flat kind: partitions, rooms, what is sat on, a door to each on the hall), and every storey's inside — its flats', its lobby or its hotel's reception (`reception`), its shops' (`premises`) — is laid only for whoever is at that storey's level within twenty metres of the building, from outside or from inside, and taken away past twenty-eight: seen through its glass from the street, a terrace, a balcony or in flight; farther off a storey is its shell. Its walls, its floors, its stair and its lift are always there. It shapes nothing of its own mesh.
- **`lift`** — A piece of a lift, a few boxes each: car — a floor, a ceiling that lights it, a post at each corner, glass behind and at both sides, a panel either side of its way in (its −y) and over it —; leaf — one leaf of a door, a panel in its frame —; button — a plate on a wall, its face lit, an arrow on it dark in its face of panels if it says a way (`way`: up, down) —; display — the floor its car is at and the way it goes, shown by its behaviour: over a landing's doorway, the one place its floor is shown —; panel — a car's buttons, one part, a plate and its number a storey, the one its car goes to lit; trip — a screen of its car's way, a line from its first stop to its last with its car on it, how high it is and how long it has left, shown by its behaviour (`ends` names its two ends); ring — a ring of light round its car's way, its corners cut, one of a band lit round its car while it goes between its stops: its place in the band (`ring`), `every` m apart up its way, shown between `low` and `high` m up it, by its behaviour; at rest nothing — objects of their own along its way stand them, each a stretch of it where its way names a cell, every ring kept `kept` m up its way, a part of its car's group as it stands along its way. plate — a landing's number beside its doorway, withdrawn: kept for the parts that name it, drawn as nothing; stand none. Its size is its box. What moves it is its behaviour, a lift's (`lift`): give the car and its buttons the same `group` and `stops`, each button `button: stop` and its `stop` (a panel `button: panel`), each leaf `door` — how far it slides open along its own x — and, a landing's, the `landing` it stays at. A building's recipe stands them in its shaft. Faces: 0 frame, 1 floor, 2 glass, 3 lit, 4 panel. Size: its box (m): a car's across, front to back and floor to top; a leaf's width, thickness and height; a button's plate; a panel's buttons' extent (panelSize).
  - `piece` `car` / `leaf` / `button` / `display` / `panel` / `trip` / `ring`, default `car`: Which piece of a lift it is: its car, a leaf of a door, a button, a display of the floor its car is at, its car's panel of buttons, a screen of its car's trip, a ring of light round its way lit round its car while it goes. (A plate of its landing's number is withdrawn: kept for the parts that name it, drawn as nothing.)
  - `door` 0.8–4, default 1.8: A car's: how wide its way in is, in the middle of its front (m) — its landings' doorways' width.
  - `head` 2–4, default 2.7: A car's: how high its way in is over the floor it stands on (m) — its landings' doorways' head.
  - `label` 0–99, default 0: A withdrawn floor plate's: its landing's number, as the parts that name it keep it.
  - `count` 1–32, default 8: A car's panel's: how many buttons it has, a stop each from where its car is kept, the ground storey's 0, up.
  - `rows` 1–16, default 8: A panel's: how many buttons a column holds, from its foot up; the next column on its right.
  - `rise` 0.05–0.5, default 0.2: A panel's: how far apart its rows are (m).
  - `gap` 0.05–0.5, default 0.2: A panel's: how far apart its columns are (m).
  - `cell` 0.03–0.3, default 0.16: A panel's: how wide and high each of its buttons is (m).
  - `order` `up` / `down`, default `up`: A panel's: its first stop's button at the foot of its first column, the next over it (`up`), or at its top, the next under it (`down`: a lift that goes down from where it is kept, a vessel's).
  - `lit` -1–31, default -1: A panel's: the stop of its button lit — its car going there —, −1 none; set by its behaviour as it is drawn, its recipe writing −1.
  - `floor` 0–99, default 0: A display's: the floor it shows — its car's, set by its behaviour as it is drawn.
  - `way` `none` / `up` / `down`, default `none`: A display's: the way its car goes — none at rest, up, down —, set by its behaviour as it is drawn. A button's: the arrow on its face, none, up or down — a call's, the way it calls its car to go; a car's that sends it on (its behaviour's `button` `next`), the way it goes next, set by its behaviour as it is drawn.
  - `ends` `ground` / `plaza` / `hangar`, default `ground`: A trip screen's: what it names its levels from the lowest up — its way's first stop and its last, or the level under its way (its `base`) besides.
  - `height` 0–100000, default 0: A trip screen's: how high its car is over its first stop (m) — set by its behaviour as it is drawn.
  - `left` 0–3600, default 0: A trip screen's: how long its car has left to go (s), at rest how long its way takes — set by its behaviour as it is drawn.
  - `top` 0–100000, default 0: A trip screen's: how high its car's last stop is over its first (m) — set by its behaviour as it is drawn.
  - `base` 0–100000, default 0: A trip screen's: how far under its way's first stop a level of its own stands (m) — a climber's plaza, under its stations —, named first, every height it shows from it; 0 none.
  - `ring` -16–16, default 0: A ring's: its place in the band lit round its car — 0 the one at the stop of its way nearest its car, 1 the next up, −1 the next down —: where it stands as its car goes, not its shape.
  - `every` 2–1000, default 30: A ring's: how far apart its band's rings stand up its way (m), from its foot — at least twice as far as its car goes in a frame at 120 a second, or they would seem to stand still or go back.
  - `low` 0–100000, default 0: A ring's: how high up its way (m) one stands at the lowest — clear of what is built round its foot —; under that, none is shown.
  - `high` 0–100000, default 0: A ring's: how high up its way (m) one stands at the highest — clear of what is built round its top —; over that, none is shown.
  - `kept` 0–100000, default 0: A ring's: how high up its way (m) its part stands as it is kept — its lowest, left out —: what it is posed from.
  - `shown` 0–1, default 0: A ring's: whether it is shown — while its car goes between its stops, within its lowest and highest —, set by its behaviour as it is drawn, its recipe writing 0.
- **`furniture`** — A piece of furniture worked out from a few numbers: a sofa (square or rolled arms, with a chaise, low and modular, a Chesterfield), an armchair, a chair, a stool, a bed with its headboard (a panel, padded, tufted, channelled, slatted, with wings, arched), a dining table, a coffee table, a side table or a desk; what dresses a room — a rug (a rectangle, round, a runner, a fitted carpet), a picture of a painting of the bank (framed, a canvas, mounted: its look the painting; a board, framed: what its face shows across its canvas whole — a clothes shop's item of the wardrobe), a plant, an ornament (a vase, a bowl, a lidded jar, books, a sculpture, candles), a lamp (floor, arc, table), a coat rack (standing, a coat tree, on a wall, a clothes rail); storage — a wardrobe (doors, sliding, open), shelves (a bookcase, cubes, a ladder), a sideboard (doors, drawers, on legs), a television (on a stand, on the wall) —, a bathroom — a toilet (on the floor, hung on the wall), a basin (on a cabinet, on a pedestal, double), a bath (built in, freestanding), a shower (a tray and frame, walk-in) — a kitchen (a run of units with its sink, hob and upper units — from five units a washing machine at its left end —, an island, tall units), a fireplace (built in, low and wide; under a mantelpiece: what burns in it glowing, lighting nothing, stood by a room) — what stands in a castle's bailey and on its walls: a cannon (on a field carriage, on a truck for a wall, a pile of shot), stores (a crate, a stack of crates, sacks, a bale of hay), a ladder leaning back against what is behind it, a gallows or a gibbet, a market stall under its awning or a hand cart, a flag on its pole or a standard, a lantern (of stone, on a post, a standing candelabrum: lit by night), a fire on the ground (with a spit and a cauldron), a statue (a knight on his plinth, a cross of stone) — and what a lobby is fitted with: a reception counter (panelled, slatted, of stone: a ledge before a work top, a screen on it), mailboxes (letterboxes, a hotel's pigeonholes and keys), a bench (slatted, padded, a block), a luggage trolley (a bellman's cart, a flatbed), a stand of leaflets (tiers on a panel, a tower) — and what a shop, a bar and a café are: a shop counter (with a till, a display of goods open to its front, a bar's with its taps and its foot rail), shop shelving along a wall (packets and boxes, bottles, baskets of bread, magazines, folded clothes), a shop island for the middle of the floor (shelves either side, crates of fruit, a table of stacks), clothes on a rail (straight, a round rack), a mannequin (standing, a torso on a pole) — and what dresses any premise: a wall clock (round, large as a station's, square: its hands at ten past ten), a mirror (framed, round, gilded and carved under a crest, arched over a mantelpiece, wall to wall: its glass the face its `art` is, polished silver), a floor mirror (full length leaning back on its wall, a cheval tilted between its posts: its glass the same), a menu board (a blackboard, three boards side by side: its lines chalked on it), a planter (a trough of greens, a trough under a slatted screen: what divides a room's spaces), shelves on a wall (cups, jars, pots of greens), a café's table and its seats as one piece (a round table for two, a square one for four, a booth — two high-backed benches across a table —: each place a seat turned to the table), a window bar (a high top along the glass on legs and a foot rail, or on a panel), a workstation (two desks back to back, a low screen between them, a chair before each: each place a seat), a bookcase (against a wall to its `height`, a room's ceiling, or freestanding with books both sides), a ceiling light (a globe on its cord, a dome over a glowing disc, a panel: hang its top at the ceiling; give what glows of it — face 2 — `emissive` and the part a light of range 0), a grocer's cooler (an open case of tiers against a wall, its light under its canopy — face 2, glowing as a ceiling light does —, or a low well open at its top), a baker's oven against a wall (decks of steel behind glass, a dome of brick round its mouth: what bakes in it face 2 — give it `emissive` and a warm tint, the part a light of range 0 —), a pharmacy's cross hung on a wall (on its own, on a panel: what glows of it face 2, a green tint), a clothes shop's fitting rooms against a wall (cubicles side by side behind curtains or doors, one to each metre or so of its width), an office's whiteboard hung on a wall (wiped clean, or written on: a title, boxes and the arrows between them in two colours of marker) and its copier against a wall (on its drawers of paper, or a printer on its cabinet). Its front is its +y — where one sits facing, a bed's foot, a picture's painting —, its bottom the floor (a picture's where it hangs). `width` and `depth` are along its front and from front to back, each held to its type's range (a picture's `width` and `height`; a plant, an ornament, a lamp, a coat rack its model's size); its height is its type's, a person's measures whatever the room. A counter's front is its visitor's side, its staff behind it — a shop's and a bar's too. Seats, beds, stools and benches are sat on where the part's `seat` says (the import gives the kind's); a picture's painting covers its canvas once (its face's `scale`, given by the import). A club's pieces (a DJ booth, a speaker, a dance floor, a laser throwing a fan of beams down `height` m from its head under the ceiling, a mirror ball on its rod) give off no light of their own but a laser's beams: give each a light of range 0, its floor's tiles a pattern, a laser and a ball the `spin` behaviour. A piano and its bench, one piece — a grand (its lid open on its stick, or closed), an upright — in black, in white or in walnut (its looks): its keys face its +y, its bench before them; sat at, whoever sits plays one of fifty melodies known the world over — Für Elise, The Entertainer, Ode to Joy, the Moonlight Sonata, Swan Lake, The Blue Danube, Amazing Grace, Silent Night and more —, the next each time one sits and on into the one after it, heard by everyone near, until they stand up (its seat's pose `ovgrid/piano`); a football table (`foosball`: oak, walnut or black), played at with E by up to four — two a side, each a station of its side's rods, slid and turned with W S A D, or one a side holding all four —, the first side to five goals: it stands its eight rods (`foosrod`) and its ball (`gameball`) by itself, parts of their own that a match moves — never write them in a build; a pool table (`pooltable`: oak, walnut or black, a green cloth), played at with E by two, by turns — eight-ball: A D aim the cue, W S draw it back, Space shoots; alone, practice —: it stands its sixteen balls, its cue and its aiming line (`poolcue`) by itself, never written either; keep 1.2 m clear round it; a ping-pong table (`pingtable`: blue, green or black), for parks and courtyards, played at with E by two — A D move one's bat along one's end, Space serves, W drives and S drops; the first to eleven, two clear; alone, practice against its other end —: it stands its two bats (`pingbat`) and its ball by itself, never written either; keep 2 m clear behind each end; a basketball hoop (`hoop`: steel, black or blue), for parks and courtyards, played at with E by one, or by two in turn — hold E and let go to throw: the longer held, the harder, back and forth; the band shown is where it goes in —, a round of ten shots each, two from each of five spots round it: it stands its ball (a `gameball`) by itself, never written; write it a part of its floor's object, that floor level and reaching 8 m before it (its +y), 2 m behind and 5 m to each side: its ball goes no further. And what stands out of doors: a sun lounger (slatted, under a cushion, low and light — a thin cushion on slim legs of metal, a modern house's —, of solid timber — a rustic house's —: lain on flat, its back raised behind the head), a table under its parasol (a round table for four, a table for two: its chairs round it turned to it, each a place of its seat; its parasol's pole through it), a hot tub (for four, for eight: a bench inside all round, sat in facing its middle; its water a part of its own of the bank's water, as a pool's is, which its recipe stands). One part, 320 triangles at the most; nothing drawn from far; what dresses a room collides with nothing. Faces: 0 frame, 1 cover, 2 bedding, 3 throw, 4 metal, 5 top, 6 art. Size: what its type, model, width and depth make (m): a size given sets its width and depth.
  - `type` `sofa` / `armchair` / `chair` / `stool` / `bed` / `table` / `coffee` / `side` / `desk` / `rug` / `picture` / `plant` / `ornament` / `lamp` / `rack` / `wardrobe` / `shelf` / `sideboard` / `tv` / `toilet` / `basin` / `bath` / `shower` / `kitchen` / `counter` / `mailbox` / `bench` / `trolley` / `stand` / `throne` / `banquet` / `barrel` / `chest` / `weapons` / `trophy` / `tapestry` / `sconce` / `brazier` / `chandelier` / `hearth` / `altar` / `cage` / `fourposter` / `flame` / `cannon` / `stores` / `ladder` / `gallows` / `stall` / `flagpole` / `lantern` / `campfire` / `statue` / `till` / `shelving` / `gondola` / `garments` / `mannequin` / `booth` / `speaker` / `dancefloor` / `laser` / `discoball` / `grand` / `upright` / `clock` / `mirror` / `menu` / `planter` / `wallshelf` / `bistro` / `ledge` / `workstation` / `bookcase` / `pendant` / `cooler` / `oven` / `cross` / `fitting` / `whiteboard` / `copier` / `pinball` / `vending` / `jukebox` / `dartboard` / `bartv` / `umbrellas` / `fireplace` / `floormirror` / `lounger` / `patio` / `hottub` / `arcade` / `foosball` / `foosrod` / `gameball` / `pooltable` / `poolcue` / `pingtable` / `pingbat` / `hoop` / `console` / `wallpanel` / `machine` / `cargo` / `poster` / `lightbox` / `waysign` / `seating`, default `sofa`: What it is: a sofa, an armchair, a chair, a stool, a bed, a dining table, a coffee table, a side table or a desk; what dresses a room; storage, a bathroom's, a kitchen's; a reception counter, mailboxes, a bench, a luggage trolley, a stand of leaflets; a shop counter, shop shelving, a shop island, a clothes rail, a mannequin; a club's DJ booth, a speaker, a dance floor of lit tiles, a laser and its fan of beams, a mirror ball; a grand piano, an upright piano, each with its bench, played at; a football table, played at (its rod and a game's ball: what it stands by itself); a pool table, played at (its cue: what it stands by itself); a ping-pong table, played at (its bat: what it stands by itself); a basketball hoop, played at; a space station's console, wall panel, machine, cargo, poster, lightbox and way sign; a wall clock, a mirror, a menu board, a planter, shelves on a wall, a café's table and its seats, a window bar, a workstation, a bookcase, a ceiling light; out of doors, a sun lounger, a table under its parasol, a hot tub.
  - `sofa` `track` / `rolled` / `chaise` / `modular` / `chesterfield`, default `track`: Which sofa it is: square arms, rolled arms, with a chaise, low and modular, chesterfield.
  - `armchair` `lounge` / `club` / `wing`, default `lounge`: Which armchair it is: lounge, club, wingback.
  - `chair` `dining` / `upholstered` / `shell`, default `dining`: Which chair it is: wooden, upholstered, shell.
  - `stool` `bar` / `low`, default `bar`: Which stool it is: bar stool, low stool.
  - `headboard` `panel` / `padded` / `tufted` / `channel` / `slatted` / `wing` / `arched`, default `panel`: Which bed it is: panel, padded, tufted, channelled, slatted, wings, arched.
  - `table` `legs` / `trestle` / `round`, default `legs`: Which dining table it is: four legs, trestles, round.
  - `coffee` `slab` / `legs` / `round`, default `slab`: Which coffee table it is: slab, four legs, round.
  - `side` `cube` / `legs` / `round`, default `cube`: Which side table it is: cube with a drawer, four legs, round.
  - `desk` `legs` / `drawers`, default `legs`: Which desk it is: four legs, with drawers.
  - `rug` `rectangle` / `round` / `runner` / `fitted`, default `rectangle`: Which rug it is: rectangle, round, runner, fitted carpet.
  - `picture` `framed` / `canvas` / `mounted` / `board`, default `framed`: Which picture it is: framed, canvas, mounted, board.
  - `plant` `tall` / `bush` / `cactus` / `vase`, default `tall`: Which plant it is: tall, bush, cactus, a floor vase of flowers.
  - `ornament` `vase` / `bowl` / `jar` / `books` / `sculpture` / `candles`, default `vase`: Which ornament it is: vase, bowl, lidded jar, books, sculpture, candles.
  - `lamp` `floor` / `arc` / `table`, default `floor`: Which lamp it is: floor lamp, arc lamp, table lamp.
  - `rack` `standing` / `tree` / `wall` / `rail` / `coats`, default `standing`: Which coat rack it is: standing, coat tree, on a wall, clothes rail, a coat tree, its coats on it.
  - `wardrobe` `doors` / `sliding` / `open`, default `doors`: Which wardrobe it is: doors, sliding doors, open.
  - `shelf` `books` / `cubes` / `ladder`, default `books`: Which shelves it is: bookcase, cubes, ladder.
  - `sideboard` `doors` / `drawers` / `legs`, default `doors`: Which sideboard it is: doors, drawers, on legs.
  - `tv` `stand` / `wall`, default `stand`: Which television it is: on a stand, on the wall.
  - `toilet` `floor` / `wall`, default `floor`: Which toilet it is: on the floor, hung on the wall.
  - `basin` `vanity` / `pedestal` / `double`, default `vanity`: Which basin it is: on a cabinet, on a pedestal, double.
  - `bath` `built` / `free`, default `built`: Which bath it is: built in, freestanding.
  - `shower` `tray` / `walk`, default `tray`: Which shower it is: tray and frame, walk-in.
  - `kitchen` `run` / `island` / `tall` / `counter`, default `run`: Which kitchen it is: a run of units, island, tall units, base units.
  - `counter` `panel` / `slats` / `stone`, default `panel`: Which reception counter it is: panelled, slatted, stone.
  - `mailbox` `doors` / `keys`, default `doors`: Which mailboxes it is: letterboxes, pigeonholes and keys.
  - `bench` `slatted` / `padded` / `block`, default `slatted`: Which bench it is: slatted, padded, block.
  - `trolley` `bellman` / `flat`, default `bellman`: Which luggage trolley it is: bellman's cart, flatbed.
  - `stand` `leaflets` / `tower`, default `leaflets`: Which leaflet stand it is: tiers on a panel, a tower.
  - `throne` `high` / `canopied`, default `high`: Which throne it is: high-backed, under a canopy.
  - `banquet` `trestle` / `high`, default `trestle`: Which banquet table it is: on trestles, a high table under its cloth.
  - `barrel` `upright` / `lying` / `stack`, default `upright`: Which barrel it is: on its end, on its side, a stack of three.
  - `chest` `plain` / `banded` / `open`, default `plain`: Which chest it is: plain, banded with iron, open, gold in it.
  - `weapons` `spears` / `halberds` / `armour` / `anvil` / `sword`, default `spears`: Which weapons it is: a rack of spears, a rack of halberds, a suit of armour, an anvil on its block, a sword in an anvil.
  - `trophy` `swords` / `shield`, default `swords`: Which trophy of arms it is: crossed swords, a shield.
  - `tapestry` `woven` / `banner`, default `woven`: Which tapestry it is: tapestry, banner.
  - `sconce` `torch` / `candles`, default `torch`: Which sconce it is: a torch, two candles.
  - `brazier` `bowl` / `basket` / `stand`, default `bowl`: Which brazier it is: a bowl on three legs, a fire basket, a standing torch.
  - `chandelier` `ring` / `tiers`, default `ring`: Which chandelier it is: a ring of iron, two tiers.
  - `hearth` `hall` / `kitchen`, default `hall`: Which hearth it is: a great hearth, with a spit and a cauldron.
  - `altar` `altar` / `lectern` / `font`, default `altar`: Which altar it is: an altar, a lectern, a font.
  - `cage` `cage` / `stocks` / `pallet`, default `cage`: Which dungeon piece it is: an iron cage, stocks, a pallet of straw.
  - `fourposter` `canopy` / `posts`, default `canopy`: Which four-poster bed it is: a canopy and curtains, four posts.
  - `flame` `fire` / `blaze` / `embers` / `glow`, default `fire`: Which flame it is: a torch's, a brazier's, a hearth's, candlelight.
  - `cannon` `field` / `wall` / `shot`, default `field`: Which cannon it is: on a field carriage, on a truck, for a wall, a pile of shot.
  - `stores` `crate` / `crates` / `sacks` / `bale`, default `crate`: Which stores it is: a crate, a stack of crates, sacks, a bale of hay.
  - `ladder` `long` / `short`, default `long`: Which ladder it is: a long ladder, a short ladder.
  - `gallows` `gallows` / `gibbet`, default `gallows`: Which gallows it is: on its scaffold, a gibbet and its cage.
  - `stall` `awning` / `cart`, default `awning`: Which stall it is: under an awning, a hand cart.
  - `flagpole` `pole` / `standard`, default `pole`: Which flag it is: on a pole, a standard.
  - `lantern` `stone` / `post` / `candelabrum`, default `stone`: Which lantern it is: of stone, on a post, a standing candelabrum.
  - `campfire` `logs` / `spit`, default `logs`: Which fire on the ground it is: logs in a ring of stones, with a spit and a cauldron.
  - `statue` `knight` / `cross`, default `knight`: Which statue it is: a knight, a cross of stone.
  - `till` `plain` / `display` / `bar`, default `plain`: Which shop counter it is: with a till, a display of goods, a bar's.
  - `shelving` `goods` / `bottles` / `bread` / `magazines` / `folded` / `drawers`, default `goods`: Which shop shelving it is: packets and boxes, bottles, baskets of bread, magazines, folded clothes, drawers of medicines.
  - `gondola` `goods` / `crates` / `table` / `papers`, default `goods`: Which shop island it is: shelves either side, crates of fruit, a table of stacks, magazines either side.
  - `garments` `rail` / `round`, default `rail`: Which clothes rail it is: a straight rail, a round rack.
  - `mannequin` `standing` / `torso`, default `standing`: Which mannequin it is: standing, a torso on a pole.
  - `booth` `decks`, default `decks`: Which dj booth it is: decks and a mixer.
  - `speaker` `stack` / `column`, default `stack`: Which speaker it is: a stack of two, a column.
  - `dancefloor` `tiles`, default `tiles`: Which dance floor it is: lit tiles.
  - `laser` `fan`, default `fan`: Which laser it is: a fan of beams.
  - `discoball` `hung`, default `hung`: Which mirror ball it is: hung on its rod.
  - `lid` `open` / `closed`, default `open`: Which grand piano it is: its lid open, its lid closed.
  - `upright` `classic`, default `classic`: Which upright piano it is: upright.
  - `clock` `round` / `large` / `square`, default `round`: Which wall clock it is: round, large, a station's, square.
  - `mirror` `framed` / `round` / `gilded` / `arched` / `wall`, default `framed`: Which mirror it is: framed, round, gilded, carved, arched, over a mantelpiece, wall to wall.
  - `menu` `chalk` / `panels`, default `chalk`: Which menu board it is: a blackboard, three boards side by side.
  - `planter` `trough` / `screen`, default `trough`: Which planter it is: a trough of greens, a trough under a slatted screen.
  - `wallshelf` `cups` / `jars` / `greens`, default `cups`: Which wall shelves it is: cups, jars, pots of greens over cups.
  - `bistro` `two` / `four` / `booth`, default `two`: Which café table and its seats it is: a round table for two, a square table for four, a booth, two benches across a table.
  - `ledge` `legs` / `panel`, default `legs`: Which window bar it is: on legs, a foot rail, on a panel.
  - `workstation` `pair`, default `pair`: Which workstation it is: two desks back to back.
  - `bookcase` `wall` / `double`, default `wall`: Which bookcase it is: against a wall, to the ceiling, freestanding, books both sides.
  - `pendant` `globe` / `dome` / `panel`, default `globe`: Which ceiling light it is: a globe on its cord, a dome over a glowing disc, a panel under the ceiling.
  - `cooler` `open` / `chest`, default `open`: Which cooler it is: an open case of tiers, its light over them, a low well, open at its top.
  - `oven` `deck` / `brick`, default `deck`: Which oven it is: decks of steel behind glass, a dome of brick round its mouth.
  - `cross` `cross` / `panel`, default `cross`: Which pharmacy cross it is: a cross that glows, a cross on a panel.
  - `fitting` `curtain` / `doors`, default `curtain`: Which fitting rooms it is: behind curtains, behind doors.
  - `whiteboard` `blank` / `written`, default `blank`: Which whiteboard it is: wiped clean, written on.
  - `copier` `copier` / `printer`, default `copier`: Which copier it is: a copier on its drawers of paper, a printer on its cabinet.
  - `pinball` `pinball`, default `pinball`: Which pinball it is: on its legs, its backbox lit.
  - `vending` `drinks` / `snacks`, default `drinks`: Which vending machine it is: of drinks, of snacks.
  - `jukebox` `arched`, default `arched`: Which jukebox it is: under its arch of light.
  - `dartboard` `board`, default `board`: Which dartboard it is: on its board.
  - `bartv` `bracket`, default `bracket`: Which bar television it is: high on its bracket, the match on.
  - `umbrellas` `stand`, default `stand`: Which umbrella stand it is: its umbrellas in it.
  - `fireplace` `modern` / `mantel`, default `modern`: Which fireplace it is: built in, low and wide, under a mantelpiece.
  - `floormirror` `leaning` / `cheval`, default `leaning`: Which floor mirror it is: leaning on the wall, a cheval, tilted on its stand.
  - `lounger` `slatted` / `padded` / `sling` / `timber`, default `slatted`: Which sun lounger it is: slatted, under a cushion, low and light, of solid timber.
  - `patio` `four` / `two`, default `four`: Which table under a parasol it is: a round table for four, a table for two.
  - `hottub` `square` / `large`, default `square`: Which hot tub it is: for four, for eight.
  - `arcade` `freight` / `cinder` / `soundings`, default `freight`: Which arcade cabinet it is: night freight: a crane's loads stowed on a barge, cinder bay: a fire boat under a volcano, soundings: a bay charted by its depths.
  - `foosball` `classic`, default `classic`: Which football table it is: on its legs, its rods across it.
  - `foosrod` `keeper` / `defence` / `midfield` / `attack`, default `keeper`: Which football table rod it is: its keeper's, its two backs', its five's, its three's.
  - `gameball` `foosball` / `solid` / `striped` / `ping` / `basket`, default `foosball`: Which game ball it is: a football table's, a pool table's, one colour, a pool table's, striped, a ping-pong table's, a basketball.
  - `pooltable` `bar`, default `bar`: Which pool table it is: a bar's, seven feet.
  - `poolcue` `maple` / `guide`, default `maple`: Which pool cue it is: a cue of maple, the line a shot is aimed along.
  - `pingtable` `park`, default `park`: Which ping-pong table it is: a park's, on a steel frame.
  - `pingbat` `rubber`, default `rubber`: Which ping-pong bat it is: its rubbers its side's colour.
  - `hoop` `park`, default `park`: Which basketball hoop it is: a park's, on a steel post.
  - `console` `desk` / `pedestal`, default `desk`: Which console it is: a desk, its screen over its keys, on a pedestal.
  - `wallpanel` `screen` / `gauges` / `vent`, default `screen`: Which wall panel it is: a screen over its keys, rows of lit gauges, a vent.
  - `machine` `generator` / `tank` / `rack` / `reactor` / `servers` / `turbine`, default `generator`: Which machine it is: a generator, a tank on its frame, a rack of units, a reactor, a row of servers, a turbine on its skid.
  - `cargo` `crate` / `container` / `canisters`, default `crate`: Which cargo it is: a crate, a container, canisters on a pallet.
  - `poster` `orbit` / `stations` / `hangar` / `safety`, default `orbit`: Which poster it is: to orbit, the stations, the hangar, safety first.
  - `lightbox` `ringed` / `nebula` / `galaxy` / `limb`, default `ringed`: Which lightbox it is: a ringed planet, a nebula, a spiral galaxy, a planet's limb and its tether.
  - `waysign` `climber-left` / `climber-right` / `climber-ahead` / `car-both` / `car-ahead` / `car-here` / `climber-here` / `garden-ahead`, default `climber-left`: Which way sign it is: the climber, to the left, the climber, to the right, the climber, ahead, the tether car, either way, the tether car, ahead, the tether car, up to the stations, the climber, down to the stations, the observation lounge, ahead.
  - `seating` `shells` / `bench` / `sofa` / `armchair`, default `shells`: Which station seating it is: moulded shells in a row on a beam, a padded bench on a plinth, a sofa on a plinth, an armchair on a plinth.
  - `width` 0–10, default 0: How wide it is along its front (m) — 0, its type's own —, held to its type's range: a sofa 1.5–3.4, an armchair 0.7–1.05, a chair 0.42–0.6, a bed 0.9–2 (the mattress 0.9 single, 1.4–1.6 double, 1.8–2 king), a dining table 0.8–3, a coffee table 0.6–1.6, a side table 0.38–0.65, a desk 1–2, a reception counter 1.2–6, mailboxes 0.6–4, a bench 1–3, a shop counter 1.2–6, shop shelving and a shop island 0.9–2.4, a clothes rail 1–2.4, a framed mirror 0.4–2.4 (a round one 0.4–1.2, a gilded one 0.6–1.8, an arched one 0.6–2, wall to wall 1.2–8), a floor mirror 0.55–1.2 (a cheval 0.55–0.9), a menu board 0.6–3 (three boards 1.8–4.8), a planter and shelves on a wall 0.8–2.4, a window bar 1.2–6, a bookcase 0.9–2.4 against a wall (1.2–3.6 freestanding), a cooler 1.2–3.6 (a low well 1.2–2.4), an oven 1.2–2 (of brick 1.4–2), fitting rooms 1–3.6, a whiteboard 0.9–3 (its `height` 0.6–1.5).
  - `depth` 0–10, default 0: How deep it is from front to back (m) — 0, its type's own —, held to its type's range: a sofa 0.85–1 (1.4–1.8 with a chaise), a bed 2.05–2.3, a round table its width, a reception counter 0.7–1, mailboxes 0.3–0.45, a bench 0.38–0.6, a shop counter 0.6–0.9, shop shelving 0.35–0.6, a shop island 0.7–1.1, a planter 0.35–0.6, a window bar 0.35–0.5.
  - `count` 1–6, default 1: Chairs or stools side by side in a row, one part — a dining table's side, a counter's stools —, each a place of its seat: 1 to 6, 0.6 m apart (stools 0.65).
  - `height` 0–6, default 0: How tall a picture is (m) — 0, its own: 0.75 —, 0.25–3: give it its painting's shape (PAINTINGS), its canvas covered once by it whatever its size; a laser, how far its beams reach down from its head to the floor — 0, its own: 3.6 —, 1.5–6: its room's height under it; a framed mirror 0.4–2.2 (0, its own: 1.2; a round one as tall as it is wide; an arched one 0.8–2, wall to wall 0.8–3.2); a floor mirror 1.5–2.2 (0, its own: 2; a cheval 1.5–1.9); a menu board 0.5–1.6 (0, its own: 0.9); a bookcase 1.2–4.6 (0, its own: 2.2 — against a wall, its room's height under its ceiling).
  - `tall` 0–1, default 0.5: How tall what stands up of it is, 0–1 (0.5, or left out, its model's own): a sofa's, an armchair's or a chair's back, a bed's headboard, a stool, a coffee or a side table, a wardrobe, shelves, a sideboard. A seat's top and a mattress's stay where a person sits and lies; a low modular sofa is as tall as it is.
  - `legs` 0–1, default 0.5: How high it stands on its legs, 0–1 (0.5, or left out, its model's own): a sofa's or an armchair's feet, a bed's plinth — low to the floor, or up on them. One that stands on no legs (a club armchair, a modular sofa) stays on the floor.
  - `stout` 0–1, default 0.5: How thick its arms, its legs and its top are, 0–1 (0.5, or left out, its model's own): slender, or stout — a sofa's arms, a chair's or a table's legs, a table's top.
  - `fabric` `own` / `ivory` / `sand` / `ochre` / `terracotta` / `rose` / `sage` / `teal` / `sky` / `slate` / `plum` / `graphite`, default `own`: The colour of what it is upholstered in — a sofa's or a chair's cover and the cushions one sits on, a bed's padded headboard and its sheets, a rug —: a tint over its look's own material, none added. own (or left out): the material as it is; ivory, sand, ochre, terracotta, rose, sage, teal, sky, slate, plum, graphite. A light cloth takes them clearest, a dark one hardly; what is thrown over it — scatter cushions, a duvet — stays its look's.
  - `wood` `own` / `honey` / `amber` / `chestnut` / `mahogany` / `smoke` / `ebony`, default `own`: The tone of whatever of it is wood — its frame, its legs, a top or fronts dressed in a wood of the bank —: a tint over its look's own material, none added. own (or left out): the material as it is; honey, amber, chestnut, mahogany, smoke, ebony. Tones darken: on a light wood, and on white paint, they show most.
- **`room`** — What a room holds that nobody sits on, in one part, laid out from what the room is (`type`: living, dining, kitchen, bedroom, bath, toilet, study, lounge, passage, landing, closet, hall; on a building's ground storey `lobby`, a block of flats' entrance hall, and `reception`, a hotel's lobby, each its desk facing where it is first come into — its first `ways`, the street door's landing; a castle's: `greathall`, `solar`, `chapel`, `cookhouse`, `armoury`, `dungeon`; and a premise on a street: `bar`, `cafe`, `restaurant`, `shop` — by its `trade`: groceries, bread, books, medicines, newspapers, clothes —, `office` and `club`: a dance floor of lit tiles, a DJ's booth facing it, lasers sweeping it and a mirror ball over it, a bar, sofas round it, its walls, floor and ceiling washed in colour on the beat), its floor (`width` × `depth`, its middle at the part's, its bottom the floor) and what its recipe is told of it: the stretches of wall it may stand against (`walls`: [side, from, to] — side 0 its back, 1 its right, 2 its front, 3 its left — along x or y in its own frame), its windows (`windows`: [side, from, to, sill]), where it is come into (`ways`: [x0, y0, x1, y1] — the landing before a doorway, a side open to the next room, the floor beside a stair —, each joined to every other by a way `way` m wide that nothing stands in), what nothing stands on (`keep`) and what is not walked through either (`closed`: a stair's well, a lift's shaft). What is sat on — a sofa, armchairs, a row of chairs, a bed, a toilet, a bath — stands as parts of their own of the furniture kind, seats, its recipe's; so do its pictures, its mirrors, its piano and what glows (a home's fireplace), and what is laid on a study's desk and a kitchen's worktops (the tableware kind's). `palette` dresses it and them alike; `variant` chooses among the ways it may be laid out. Faces: 0 wood, 1 fronts, 2 rug, 3 soft, 4 throw, 5 metal, 6 stone, 7 ceramic, 8 leaves, 9 dark, 10 art, 11 floor. Size: its floor and its height (m): what its width, depth and height make.
  - `type` `living` / `dining` / `kitchen` / `bedroom` / `bath` / `toilet` / `study` / `lounge` / `passage` / `landing` / `closet` / `hall` / `lobby` / `reception` / `greathall` / `solar` / `chapel` / `cookhouse` / `armoury` / `dungeon` / `streaming` / `bar` / `cafe` / `restaurant` / `shop` / `office` / `club` / `terrace`, default `bedroom`: What it is, what it is furnished as: a living room, a dining room, a kitchen, a bedroom, a bathroom, a toilet, a study, a lounge, a passage, a landing, a closet, a hall; a house's terrace, deck, veranda or porch out of doors (sun loungers, a table and its chairs — under its parasol where it is open to the sky —, a hot tub where it is large, planters); a block of flats' lobby (a concierge's desk facing the way in, mailboxes, a bench or armchairs, a runner, pictures, plants — by its size), a hotel's reception (a long counter, its keys or shelves behind it, leaflets, a luggage trolley, groups of seats on rugs — by its size). A lobby's, a reception's and a premise's way in is the first of its `ways`: the landing behind its street door. A castle's: a great hall (a throne under its canopy at its head, two long tables and their benches down it, a great hearth, chandeliers, tapestries, banners, trophies of arms, torches), a solar (a four-poster, a chest, a table, an armoire, a brazier), a chapel (an altar, a lectern, a font, pews down an aisle, banners), a cookhouse (a hearth with its spit, a long table, barrels), an armoury (racks of spears and halberds, suits of armour, chests), a dungeon (a cage, stocks, pallets of straw, a torch). A premise on a street: a bar (its counter with its taps and bottles behind it, stools along it, long tables between rows of chairs), a café (a display counter and stools along it, tables, a bench along a wall, armchairs), a restaurant (tables between rows of chairs, a sideboard, by its size a bar at its back and stools along it), a shop (its counter and its till facing the way in, shelving along its walls and islands on its floor, by its `trade`), an office (a desk facing the way in and a corner to wait in, a table to meet at with its screen and a whiteboard, desks along its walls each with its chair, a copier, bookcases, by its size a corner to make coffee and rows of workstations). A club: its dance floor of lit tiles where the floor is farthest from its way in, a DJ's booth facing it from a wall with a speaker either side, two lasers sweeping it and a mirror ball hung over its middle, a bar facing the way in and stools along it, sofas and their low tables along its walls — what is in it, its walls, its floor and its ceiling washed in colour on the beat, the world's clock's. A streaming lounge: a large screen on its longest wall over a media console — a live screen whoever stands before it shares to the room, and a small voice zone of its own —, rows of modern shell chairs facing it.
  - `palette` `oak` / `walnut` / `white` / `heraldic` / `azure` / `night`, default `oak`: What it and what is sat on in it are dressed in: oak and linen, walnut and bouclé, white and charcoal; a castle's, dark oak with red and gold (`heraldic`) or with blue and steel (`azure`); a club's, black, steel and velvet (`night`).
  - `variant` 0–9999, default 0: Which of the ways its pieces may be laid out it is, and which of them it has: one number, one room.
  - `trade` `grocer` / `bakery` / `books` / `pharmacy` / `news` / `clothes` / `arcade`, default `grocer`: A shop's: what it sells, and so what stands in it — a grocer's (shelves of packets and bottles, crates of fruit), a bakery (a display counter, baskets of bread), a bookshop (bookcases, tables of books), a pharmacy (shelves behind its counter and along its walls), a newsagent's (magazines in tiers, a tower of postcards), a clothes shop (clothes on rails along its walls and on round racks, folded on shelves and tables, mannequins at its window), an arcade (cabinets along its walls and in rows back to back, each a game played standing at it). Left out: a grocer's.
  - `hours` 0–63, default 0: Whose opening hours it keeps, where they are not what it is furnished as: its business by its place among the uses businesses keep hours by — a post office furnished as an office, a shopping centre's unit the centre's. Left out, a premise keeps its own: a bar's, a café's, a shop's by its trade. Shut, it is dark inside.
  - `dines` `no` / `yes`, default `no`: A living room's: whether its dining table is in it too, where the storey has no dining room of its own. A terrace's: whether it is open to the sky (a table under its parasol, a hot tub where it is large) or under a roof (a café's table, no parasol).
  - `tub` `no` / `yes`, default `no`: A terrace's: whether a hot tub stands on it, in a corner against the house, where it is open to the sky and large — 28 m² and 3.2 m across. A house stands one on the largest of its terraces that may hold one (room-house.js `terraceParts`). Left out: none.
  - `outdoors` `classic` / `modern` / `country` / `sumptuous`, default `classic`: A terrace's: its house's genre, so that what stands on it matches it — classic (a slatted lounger or one under a cushion), modern (a low, light lounger: a thin cushion on slim legs of metal), country (a lounger of solid timber), sumptuous (a lounger under a thick cushion). A furnished house says it by its own (house.js `genreOf`). Left out: classic.
  - `piano` `no` / `yes` / `size`, default `size`: A living room's: whether a piano stands in it, the last of what is laid in it, played by whoever sits at it, on its rug. None; a grand free on its floor where it is left, else an upright against a wall — a mansion's (the house kind's manor and villa); or, left out, by its floor: an upright from 60 m² walked on, a grand first from 150 m² (room-home.js PIANO_FROM) — a house's and a flat's living room. A hotel's reception and its streaming lounge stand one wherever their floor is left.
  - `width` 1–40, default 5: Its floor along x (m).
  - `depth` 1–40, default 4: Its floor along y (m).
  - `height` 2–10, default 3.75: From its floor to its ceiling (m): a great hall's up to ten.
  - `walls` -20–20, default : The stretches of wall it may stand against: [side, from, to] — side 0 its back (−y), 1 its right (+x), 2 its front (+y), 3 its left (−x) —, from and to along x (its back and front) or y (its sides), in its own frame. None given: all four walls whole.
  - `windows` -20–20, default : Its windows: [side, from, to, sill] — what is taller than its sill stands nowhere before one.
  - `way` 0.6–3, default 1.4: How wide the ways between where it is come into are kept, clear of what stands and of its walls (m): its house's doorways' width.
  - `ways` -20–20, default : Where it is come into and gone out of: [x0, y0, x1, y1] in its own frame — the landing before a doorway, a side open to the next room, the floor beside a stair or before a lift. Each is joined to every other by a way `way` m wide.
  - `keep` -20–20, default : What nothing stands on: [x0, y0, x1, y1] in its own frame — its doorways' landings, the floor beside a stair and before a lift, behind the front door, before a switch.
  - `closed` -20–20, default : What nothing stands on and is not walked through either: [x0, y0, x1, y1] — a stair's well, a lift's shaft, the front door's recess, a smaller room inside it.
  - `edition` 1–2, default 1: Which of its layouts it is: left out, its first — as every room laid before there were others —; its second, a castle chapel's candles on two standing candelabra either side of its altar, where they hung on the wall over it. Every other room is laid out as its first.
  - `floor` `the building's` / `its own`, default `the building's`: What its floor is laid in: left out, the building's under it — as every room laid before —; its own, its look's `floor` (a premise's parquet, every other room its palette's wood) a hair over the building's, whole but for what is not walked (`closed`).
  - `tall` 0–1, default 0.5: How tall what stands up of its furniture is, 0–1 (0.5, or left out, each model's own): the backs of what is sat on, a bed's headboard, its low tables, its wardrobe, its shelves, its sideboard — low and wide, or tall. What stands before a window stays under its sill, and a picture hangs clear over what is under it.
  - `legs` 0–1, default 0.5: How high its sofa, its armchairs and its bed stand on their legs, 0–1 (0.5, or left out, each model's own): low to the floor, or up on them.
  - `stout` 0–1, default 0.5: How thick the arms, the legs and the tops of its furniture are, 0–1 (0.5, or left out, each model's own): slender, or stout.
  - `fabric` `own` / `ivory` / `sand` / `ochre` / `terracotta` / `rose` / `sage` / `teal` / `sky` / `slate` / `plum` / `graphite`, default `own`: The colour of its cloth — its rugs, and what is sat on in it is upholstered in, a bed's sheets —: a tint over its palette's own materials, none added. own (or left out): as they are. Its throws, its scatter cushions and its duvets stay its palette's: the accent beside the colour.
  - `wood` `own` / `honey` / `amber` / `chestnut` / `mahogany` / `smoke` / `ebony`, default `own`: The tone of its wood — its tables, its storage, its fronts, and the frames of what is sat on in it, whatever of them is dressed in a wood of the bank —: a tint over its palette's own, none added. own (or left out): as it is.
- **`pool`** — A pool to swim in: a basin lined with tiles, raised over the ground it stands on (a build does not dig: its basin's floor stands over the highest ground under it, so its rim is its water's depth and 0.27 m over that ground), a coping and a deck of paving round it at its rim's level, steps up to the deck from the ground and steps down into the water. `length` and `width` are its basin's, inside; its box is what it makes — its deck round the basin, its steps past the deck, from its base's foot up to its rim —, and its origin its basin's middle at its rim. Its water is a part its recipe stands in it (a box of the bank's water: a body of water, swum in from 1.3 m deep): an object that holds a pool holds its water too. `plinth` and `stoop` are how far the ground lies under its rim — under all of it, and at the foot of its steps —: the editor measures them where it is placed; on level ground they are its depth and 0.57 m, and its depth and 0.27 m, its box's top — its rim — that second measure over the ground. Faces: 0 paving, 1 lining, 2 sides. Size: what its basin, its deck, its steps and its base make (m): a size given sets its basin's length and width.
  - `style` `stone` / `timber`, default `stone`: What its deck is of, which its looks go by: stone — paving, its base rendered or of stone —; timber — boards, its base clad in them.
  - `length` 4–30, default 10: How long its basin is inside, along its x (m).
  - `width` 2.5–15, default 5: How wide its basin is inside, along its y (m).
  - `depth` 0.4–2, default 1.4: How deep its water is (m): from 1.3 m it is swum in; shallower, waded.
  - `deck` 0–6, default 1.5: How far its deck goes on round it past its coping (m): 0, its coping alone, 0.45 m.
  - `steps` `end` / `side`, default `end`: Where its steps are — those up to the deck from the ground, and before them those down into the water —: in the middle of its +x end, or of its +y side.
  - `water` `calm` / `rippled`, default `calm`: How rippled its water is: the bank's calm water, or its rippled one.
  - `plinth` 0.6–6, default 1.97: How far its base goes down under its rim (m): past the lowest ground under it — never less than its water, its rim over it and its floor take.
  - `stoop` 0–6, default 1.67: How far the ground at the foot of its steps lies under its rim (m): a step for every 0.19 m.
  - `loungers` `none` / `yes` / `modern`, default `none`: Sun loungers on its deck — slatted in teak, or (`modern`) low and light, a thin cushion on slim legs of metal — along its side away from its steps (its −y), parts of their own of the furniture kind, lain on: across it, their feet to the water, where its deck is 2.6 m wide or more; along it, end to end, where it is narrower but 1.2 m; none on a narrower one.
- **`lantern`** — The housing of a lamp's light: a base, a box of glass that glows, a pointed cap — in a small box whose middle is the flame, where the part's light sits. Give it a light (At night) or leave it dark; stand it on a post. Under a metre, so its light passes it as its own fixture. Faces: 0 glass, 1 frame. Size: its own, in metres.

- **`sculpt`** — A sculpted prim, as Second Life and OpenSim have them: its surface a map of points (its sculpt map), stitched as a sphere, a torus, a plane or a cylinder. Never written by hand: a part written with "sculpt" — a lathe, a box, a loft, a sweep or a model — is made one by the sculpt tool, and an OpenSim import brings its own; its stitching, mirror and invert set on its card. Faces: 0 surface. Size: its own, in metres.
  - `stitch` `sphere` / `torus` / `plane` / `cylinder`, default `sphere`: How its map closes on itself: a sphere (poles pinched, round its columns), a torus (both ways round), a plane (open), a cylinder (round its columns).
  - `mirror` `no` / `yes`, default `no`: Whether its map is mirrored across its x.
  - `invert` `no` / `yes`, default `no`: Whether its faces look inward: its winding turned.
  - `columns` 1–128, default 1: The sides across its map, as its finest level samples it.
  - `rows` 1–128, default 1: The sides down its map, as its finest level samples it.
  - `map` 0–6400, default : Its sculpt map as its finest level samples it: (columns + 1) × (rows + 1) points, R, G, B each, row by row from the map's top, as base64 (its range is its length in characters).
- **`blocks`** — A square-cornered solid in one part: boxes on a grid of its own, each of one of up to eight colours, meshed as one surface — only what shows from outside, nothing between two boxes. Never written by hand: what rebuilds a model makes one of its square-cornered solids (a staircase, a block with its steps cut, a figure of voxels), exact to its corners. Faces: 1 colour: 0 colour 1; 2 colours: 0 colour 1, 1 colour 2; 3 colours: 0 colour 1, 1 colour 2, 2 colour 3; 4 colours: 0 colour 1, 1 colour 2, 2 colour 3, 3 colour 4; 5 colours: 0 colour 1, 1 colour 2, 2 colour 3, 3 colour 4, 4 colour 5; 6 colours: 0 colour 1, 1 colour 2, 2 colour 3, 3 colour 4, 4 colour 5, 5 colour 6; 7 colours: 0 colour 1, 1 colour 2, 2 colour 3, 3 colour 4, 4 colour 5, 5 colour 6, 6 colour 7; 8 colours: 0 colour 1, 1 colour 2, 2 colour 3, 3 colour 4, 4 colour 5, 5 colour 6, 6 colour 7, 7 colour 8. Size: its own, in metres.
  - `colours` `1 colour` / `2 colours` / `3 colours` / `4 colours` / `5 colours` / `6 colours` / `7 colours` / `8 colours`, default `1 colour`: How many colours its boxes take, each a face of the part: 0 one, 7 eight.
  - `blocks` 0–32768, default : Its grid and its boxes, as base64: each axis's planes as fractions of its box, then each box between two planes along each axis, of a colour; at most 32,768 cells and 2,048 boxes.
- **`outline`** — A flat shape drawn out through its box, bottom to top: rings of points round its outside and round holes right through it — whatever lies inside an odd number of rings solid —, each edge of one of up to eight colours, its two ends theirs. Never written by hand: what rebuilds a model makes one of its solids drawn out along a way (a gateway's arch, a wall with round windows, a letter, a beam of any section), exact to its corners. Faces: 1 colour: 0 colour 1; 2 colours: 0 colour 1, 1 colour 2; 3 colours: 0 colour 1, 1 colour 2, 2 colour 3; 4 colours: 0 colour 1, 1 colour 2, 2 colour 3, 3 colour 4; 5 colours: 0 colour 1, 1 colour 2, 2 colour 3, 3 colour 4, 4 colour 5; 6 colours: 0 colour 1, 1 colour 2, 2 colour 3, 3 colour 4, 4 colour 5, 5 colour 6; 7 colours: 0 colour 1, 1 colour 2, 2 colour 3, 3 colour 4, 4 colour 5, 5 colour 6, 6 colour 7; 8 colours: 0 colour 1, 1 colour 2, 2 colour 3, 3 colour 4, 4 colour 5, 5 colour 6, 6 colour 7, 7 colour 8. Size: its own, in metres.
  - `colours` `1 colour` / `2 colours` / `3 colours` / `4 colours` / `5 colours` / `6 colours` / `7 colours` / `8 colours`, default `1 colour`: How many colours its edges and ends take, each a face of the part: 0 one, 7 eight.
  - `outline` 0–4096, default : Its rings, as base64: each ring's points as fractions of its box across x and y, and each edge's colour; at most 64 rings and 512 points.
- **`solid`** — A solid in one part: what fills its box (a box, a cylinder, a cone, a ball or a wedge), then bodies added to it, cut out of it or kept where they meet it, one after another — boxes, cylinders, cones, balls and wedges, hulls round points or balls, profiles revolved or extruded, lofts through sections and profiles swept along paths, each placed, sized and turned in metres about its middle, mirrored or repeated if asked —, with smoothing steps among them: a wall with its door and windows, an arch, a boat's hull with its flare, a rail, a vase, a wheel and its spokes. Each face of what is left takes the colour of the body it came from — or of its own face, a box body's six or an extrude's caps and sides, or of a spot on it: the facet there and the surface smooth round it, a hull's facet, an extrude's side, an arch's intrados —, up to eight. Faces: 1 colour: 0 colour 1; 2 colours: 0 colour 1, 1 colour 2; 3 colours: 0 colour 1, 1 colour 2, 2 colour 3; 4 colours: 0 colour 1, 1 colour 2, 2 colour 3, 3 colour 4; 5 colours: 0 colour 1, 1 colour 2, 2 colour 3, 3 colour 4, 4 colour 5; 6 colours: 0 colour 1, 1 colour 2, 2 colour 3, 3 colour 4, 4 colour 5, 5 colour 6; 7 colours: 0 colour 1, 1 colour 2, 2 colour 3, 3 colour 4, 4 colour 5, 5 colour 6, 6 colour 7; 8 colours: 0 colour 1, 1 colour 2, 2 colour 3, 3 colour 4, 4 colour 5, 5 colour 6, 6 colour 7, 7 colour 8. Size: its own, in metres.
  - `base` `box` / `cylinder` / `cone` / `ball` / `wedge`, default `box`: What fills its box before any body is added or cut: a box, a cylinder, a cone, a ball or a wedge (upright at its front, −y, its slope from its top front edge down to its bottom back one).
  - `sides` 3–64, default 32: Sides round its base where it is round: 6 a hexagon, 32 smooth; a ball's a multiple of four.
  - `colours` `1 colour` / `2 colours` / `3 colours` / `4 colours` / `5 colours` / `6 colours` / `7 colours` / `8 colours`, default `1 colour`: How many colours its faces take, each a face of the part: 0 one, 7 eight.
  - `join` `union` / `none`, default `union`: How its bodies come together: joined into one surface (union, its base and its ways as they say), or drawn as they are side by side (none: its added bodies alone, nothing cut, kept or smoothed) — a model's faces rebuilt as plates, exact where they meet, in the fewest triangles.
  - `faces` 0–7, default : Its base box's faces each their own colour (−x +x −y +y −z +z, 0–7), as a box body's: what a union shows of its base, each side picked alone.
  - `inside` 0–7, default : Its colours that are a room's inside (0–7: a vehicle's cabin, its floor, its seats): lit by its object's rooms' lamps as a room is (docs/decisions.md «Interiors lit by their rooms' lamps») — by night, while its lamps are on. It shapes nothing.
  - `spots` 0–64, default : Its base's faces by a spot on each, as a body's spots: fractions of its box (−0.5 to 0.5) and a colour.
  - `bodies` 0–32, default : Its bodies and smoothing steps, one after another, at most 32: each `{ "add" | "cut" | "keep": <shape>, "at": [x, y, z], "size": [x, y, z], "turn": [x, y, z], "colour": n, "faces": [n, …], "spots": [[x, y, z, n], …], "flat": true, "mirror": "x" | "y" | "z", "repeat": { "count": n, "step": [x, y, z] } or { "count": n, "around": degrees, "at": [x, y] } or both, a helix }` — in metres about the middle of its box, its turn ° about x, then y, then z, its colour 0 (its box's) to 7, a box's faces each their own (−x +x −y +y −z +z) or an extrude's (its −z cap, its +z cap, its sides), its spots each a spot on its surface (fractions of its box along its own axes, −0.5 to 0.5) and the colour of the facet nearest it and of the surface smooth round it (64 at most), flat to shade each facet alone and make it a face of its own (a faceted model's look) —, its shape box, cylinder, cone or ball (with "sides"), wedge, hull ("points", "round", "hollow"), revolve ("profile", "sides", "angle"), extrude ("profile", "holes", "twist", "scale"), loft ("points", "count", "hollow") or sweep ("path", "profile", "across", "scale", "twist", "closed"), its points packed (packPoints) as fractions of its box; or `{ "smooth": 1 | 2 | 3 }`, what came before it smoothed. At most 5,000 triangles before smoothing.
- **`hall`** — A hall worked out from a few numbers: one tall storey of wide spans on columns, or two. A supermarket behind a front of glass under a canopy, a band over it, its upper floor up a pair of moving ramps; a museum behind a portico of piers and steps, lit from a lantern on its roof, a gallery round its hall up a stair; a shopping centre of two storeys, shops either side of a concourse open to a roof of glass, galleries along it, moving ramps in it, come into at both ends; a market's roof of two pitches on columns, open all round; a filling station's canopy on columns over its pumps' islands, a kiosk behind. Its front is its +y. Sized for the avatar and the camera behind it: ways in two doors wide at the least. `width` and `depth` are the rectangle it stands on; its box is what it makes. One part — a supermarket 2,300 triangles from near at the most and 500 from a street away, a shopping centre 4,800 and 600, a market 500 and 380. With `fit` what stands in it are parts of their own, made, moved and taken away with it: its fixtures (kind fixture) — its moving ramps among them, which carry whoever stands on them up or down —, a museum's stair and its pictures (kinds stairs and furniture) — sixty-four at the most. Laid on the ground, give it the `plinth` and `stoop` that ground asks. Faces: 0 walls, 1 walls apart, 2 trim, 3 glass, 4 roof, 5 floors, 6 inside, 7 ceiling. Size: what its width, depth, height and storeys make (m): a size given sets its width and depth.
  - `type` `supermarket` / `museum` / `mall` / `market` / `station`, default `supermarket`: Supermarket: a front of glass in bays under a band and a canopy, a strip of windows under its ceiling along its sides, aisles of shelves, chillers along its back, checkouts by its way in. Museum: stone walls and tall slits of glass, a portico of piers up a flight of steps, a lantern on its roof, plinths down its hall and pictures on its walls. Shopping centre: two storeys of shops either side of a concourse under a roof of glass, galleries and moving ramps, a way in at each end. Market hall: a roof of two pitches on columns, open all round, stalls in rows. Filling station: a canopy on columns over its pumps, a kiosk behind.
  - `width` 16–60, default 36: How wide it is, along its front (m).
  - `depth` 12–48, default 28: How deep it is, front to back (m).
  - `height` 4–10, default 6: How high a storey of it is, from its floor to its ceiling (m): 6 m a supermarket's, 8 m a museum's, 5 m a shopping centre's.
  - `floors` 1–2, default 1: How many storeys: one, or two — a supermarket's upper floor up a pair of moving ramps, a museum's gallery round its hall up a stair. A shopping centre has two, a market and a filling station one, whatever is asked.
  - `variant` 0–9999, default 0: Which of its type's halls it is: which side its way in stands to, where its moving ramps are, what its fixtures hold. One number, one hall.
  - `plinth` 0.1–3, default 0.3: How far its base goes down under its floor (m): past the lowest ground under it. Its floor is its box's bottom raised by this.
  - `stoop` 0–1.5, default 0.15: How far the ground before its way in lies under its floor (m): steps go down to it all along its front, one for every 0.19 m.
  - `fit` `bare` / `fitted`, default `fitted`: What stands in it: bare, nothing; fitted — a supermarket's aisles of shelves, its chillers and its checkouts, a museum's plinths and pictures, a shopping centre's shops' shelving and tables, a market's stalls, a filling station's pumps —, a part each; its moving ramps either way.
  - `sign` `none` / `sign`, default `sign`: A sign over its way in saying what it is (the sign kind's): on the edge of a supermarket's or a shopping centre's canopy, on a museum's portico, under a market's eave, on a filling station's canopy; its letters lit by night. A part of its own.
  - `lighting` `none` / `night`, default `night`: Lights under its ceiling, on once the sun has set: none; night — four at the most. Its ceiling's own panels glow either way.
  - `inside` `with` / `near`, default `with`: A shopping centre's shops: with (or left out) — each as it is fitted (`fit`): shelving and a table of goods —; near — each furnished as a premise by what it is (the room kind's: a clothes shop and its boards, a bookshop, a café, a pharmacy, a bakery, a newsagent's, a restaurant, a grocer's; one clothes shop a storey at the most), laid only for whoever is within twenty metres of the hall, both its storeys at once — its gallery is seen from its concourse —, and taken away past twenty-eight; farther off they are its shell.
- **`fixture`** — What a shop, a market, a museum or a filling station is fitted with, worked out from a few numbers: an aisle's shelving with its goods on both sides, shelving against a wall, a chiller cabinet behind doors of glass, a checkout, a table of goods, a market's stall under its awning, a plinth with a sculpture on it — in a case of glass, some —, a fuel pump. Its front is its +y. Its heights are a person's. `width` is its length along its front, `depth` from front to back, each within its type's range; its height is its type's. One part, 340 triangles at the most from beside it, a third from a few metres off, nothing from far. Its goods are three colours of one material: its `goods` tints them. Faces: 0 frame, 1 boards, 2 goods, 3 goods, second, 4 goods, third, 5 glass, 6 accent. Size: its width and depth, within its type's range; its height its type's (m): a size given sets its width and depth.
  - `type` `gondola` / `shelving` / `chiller` / `checkout` / `table` / `stall` / `plinth` / `pump` / `travelator`, default `gondola`: Aisle shelving: shelves and their goods on both sides of a spine, a rail over it. Wall shelving: the same against a wall. Chiller cabinet: shelves of goods behind doors of glass, a band over them. Checkout: a counter with its belt, a till, a place to pack. Table of goods: a low table, goods stacked on it. Market stall: a table of crates under an awning on four posts. Plinth and sculpture: a block of stone, a figure on it, some in a case of glass. Fuel pump: its body, its panel either side, a sign over it. Moving ramp: a belt between two rails of glass, its length its `depth`, along its own y; pitched along a slope and given the `belt` behaviour, it carries whoever stands on it from one floor to the next.
  - `width` 0.8–12, default 6: How long it is, along its front (m): within its type's range — shelving and chillers 1.2 to 12 m.
  - `depth` 0.45–24, default 1.1: How deep it is, from front to back (m): within its type's range — a moving ramp's length, 3 to 24 m.
  - `variant` 0–9999, default 0: Which of its type's it is: how its goods are laid along its shelves, which figure stands on a plinth and whether in a case. One number, one fixture.
  - `goods` `mixed` / `produce` / `dairy` / `bottles` / `bakery` / `clothes` / `toys` / `books`, default `mixed`: The colours of its goods and of its accent: what it sells. They tint its faces; its shape is the same.
- **`street`** — What stands in a street, worked out from a few numbers: a lamp on its post, one on an arm over the carriageway, one of two arms for the middle of a road; a traffic signal; a bench one sits on; a litter bin; a bus stop's shelter with its bench; a cone; a bollard; a planter; a hydrant; a road sign on its post — which, its `variant` says: stop, give way, a limit, a crossing, parking, no entry, a roundabout, one way, a bus stop, works —; an awning over a shop's window; the stripes of a crossing, laid on the road; and, for a square or a park: a fountain — its water the bank's, a jet from a nozzle stood in it by whoever stands it —, a kiosk with its counter, a rack of bicycles, a café's table and its two chairs under their parasol, an advertising column, a playground's swing — its frame, which stands its two seats on their chains, each a part of its own: a `swingseat`, swung to and fro while someone sits on it —, slide and spring rocker — its base, which stands its animal on its spring, a part of its own: a `rockerbody`, rocked on it while someone sits on it —, a see-saw — its stand, which stands its beam on its axle: a `seesawbeam`, its two ends up and down while someone sits on it —, a barrier round roadworks, a pergola to shade a bench; a street's details: a recycling container — its colour by its `variant`: what is packed, paper, glass, the rest; its indicator on its front and its sides, white, its pictogram — a can and a carton, a folded sheet, a bottle, a tied bag — and on its front its word: packaging, paper and card, glass, waste —, a letter box, a phone box, a parking meter, a manhole's cover and a drain's grate laid flat in the road, a chain between two bollards as long as its `width`; a tilting litter bin — a Spanish street's papelera: its bucket hung on its pivot from a short post, a ring round its rim, in its district's styles —; a modern street's square litter bin on its foot under its lid, a slot in its lid's front; a park's game table — its board inlaid in its top, a stool at each side facing it, two players sat at it, chess or checkers played on it by whoever sits there — and a game piece, small as a hand's, which its `variant` says: a pawn, a knight, a bishop, a rook, a queen, a king, a checker, a crowned checker; and, along a shore: a promenade's railing as long as its `width`, a beach's shower on its duckboard, a lifeguard's tower — its chair up on its platform, sat on —, a marina's pontoon on its floats as long as its `width`, walked on, its foot laid 0.2 m under the water, a quay's mooring bollard, a mooring buoy. Its front is its +y. Its sizes are a person's: a bench's seat 0.45 m, a lamp 6 m unless its `height` says. One part, 300 triangles at the most from beside it, a third from a few metres off; from far a lamp is its post, a fountain its basin, a kiosk and a column a box, the rest nothing. A bench, a shelter, a café's chairs, a swing's seats, a rocker's animal, a see-saw's beam and a game table's stools — two, facing each other, each pair — are sat on. Its lamp's glass and a signal's lens glow where its part is lit: give a lamp a light by night, or leave it its glow alone; a bollard's white band and a chained pair's white heads glow by night of themselves, lighting nothing. Faces: 0 metal, 1 body, 2 lamp, 3 glass, 4 colour, 5 colour, second, 6 colour, third, 7 colour, fourth. Size: its piece's own (m); a lamp's, a signal's and a sign's height its `height`, a planter's, an awning's and a crossing's width its `width`: a size given sets those.
  - `piece` `lamp` / `arm` / `double` / `signal` / `bench` / `bin` / `shelter` / `cone` / `bollard` / `planter` / `hydrant` / `roadsign` / `awning` / `zebra` / `line` / `arrow` / `fountain` / `kiosk` / `rack` / `table` / `advert` / `swing` / `slide` / `rocker` / `barrier` / `pergola` / `helipad` / `windsock` / `railing` / `shower` / `lifeguard` / `pontoon` / `mooring` / `buoy` / `swingseat` / `rockerbody` / `seesaw` / `seesawbeam` / `container` / `postbox` / `phonebox` / `meter` / `manhole` / `drain` / `chain` / `slideseat` / `tiltbin` / `squarebin` / `gametable` / `chessman`, default `lamp`: Which it is: a lamp on its post; one on an arm over the carriageway; one of two arms; a traffic signal; a bench; a litter bin; a bus shelter; a cone; a bollard; a planter; a hydrant; a road sign; an awning; a crossing's stripes; a painted line; a lane's arrow; a fountain; a kiosk; a rack of bicycles; a café's table; an advertising column; a swing; a slide; a spring rocker; a works barrier; a pergola; a promenade's railing; a beach shower; a lifeguard's tower; a pontoon; a mooring bollard; a mooring buoy; a swing's seat on its chains (a swing's frame stands two); a spring rocker's animal on its spring (a rocker's base stands it); a see-saw's stand; its beam (a see-saw stands it); a recycling container; a letter box; a phone box; a parking meter; a manhole's cover; a drain's grate; a chain between two bollards; a slide's rider (a slide stands it); a tilting litter bin on its post; a square litter bin; a game table, its board inlaid (two sit at it, facing each other); a game piece.
  - `height` 0–12, default 0: How high a lamp, a signal or a sign's post stands (m) — 0, its own: a lamp 6 m, one on an arm 8 m, a signal 3.6 m, a sign 2.9 m.
  - `width` 0–24, default 0: How wide a planter, an awning or a crossing is, how long a railing, a pontoon or a chain between bollards (m) — 0, its own: a planter 1.6 m, an awning 3 m, a crossing 7.5 m, a road's width, a railing 3 m, a pontoon 12 m, a chain 3 m.
  - `style` `modern` / `classic` / `oldtown` / `industrial`, default `modern`: Its shape's style, for a lamp, a bench, a bin, a bus shelter, a fountain, a kiosk, a café's table, an advertising column and a pergola — another silhouette, not another look: modern, the kind's own — a square basin round a block of stone, a kiosk of glass under a flat roof, a square table, a lit panel —; classic, cast iron — a stepped base, a swan's neck, a lantern of four panes under a cap; a fountain of two bowls over a basin of eight sides, a kiosk of eight sides under a dome, a round table, a column under a dome —; old town — a lantern hung from a bracket, a bench of stone, a bin of slats, a shelter of timber under two pitches; a trough before a pillar with its spout, a hut of timber under tiles, a barrel and two stools, a notice board under a little roof —; industrial — a plain post and a flood lamp, a plank on a plinth, a drum, a roof of one pitch; a round tank and a standpipe, a hut of sheet with a hatch, a table with its two benches, a hoarding on two legs. A district's furniture is of one style.
  - `variant` 0–9999, default 0: Which of its piece's it is: a road sign's plate — stop, give way, a limit, a crossing, parking, no entry, a roundabout, one way, a bus stop, works, in turn —, a bench with a back or without, which lens of a signal is lit, an awning's stripes, a parasol's and a kiosk's, how many bicycles stand in a rack (two, three, one, none), a poster's colours, a swing's and a slide's, a game piece — a pawn, a knight, a bishop, a rook, a queen, a king, a checker, a crowned checker, in turn.
- **`sign`** — A board with a word on it, worked out from a few numbers: which word — hotel, hospital, school, market, supermarket, museum, mall, pharmacy, cafe, bar, books, bakery, parking, police, fuel, cinema, bank, library, station, taxi, bus, open, sale, ovgrid, restaurant, fashion, news, office, club, sausages, post —, how wide and how high its board is, and its colours. Its back is a wall's: its front is its +y. Its letters are a font five by seven, a few rectangles each: 260 triangles at the most from before it, each letter one rectangle from a few metres off, the board alone from farther, nothing from far. Its letters glow where its part is lit: give it a light by night that lights nothing round it. Faces: 0 frame, 1 board, 2 letters. Size: its `width` — its word's own where 0 — and its `height` (m); 0.12 m thick: a size given sets them.
  - `word` `hotel` / `hospital` / `school` / `market` / `supermarket` / `museum` / `mall` / `pharmacy` / `cafe` / `bar` / `books` / `bakery` / `parking` / `police` / `fuel` / `cinema` / `bank` / `library` / `station` / `taxi` / `bus` / `open` / `sale` / `ovgrid` / `restaurant` / `fashion` / `news` / `office` / `club` / `choripan` / `sausages` / `post` / `arcade`, default `hotel`: The word on it.
  - `width` 0–16, default 0: How wide its board is (m) — 0, as wide as its word asks at its height; narrower than that, its letters are smaller.
  - `height` 0.4–2.4, default 0.9: How high its board is (m): its letters three fifths of it.
  - `colour` `red` / `blue` / `green` / `yellow` / `black` / `white` / `gold` / `cream`, default `red`: Its board's colour and its letters': tints, which shape nothing.
- **`crane`** — A tower crane worked out from a few numbers: a mast of lattice two metres a side on a pad, a slewing unit and a cab at its top, a jib along its +y with a trolley and its hook under it, a counter-jib behind with its weight, a tower top over them and the bars from it to both. `height` is its mast's, to under its jib (16–54 m); `jib` its jib's length (16–40 m), its counter-jib that over 2.4. Turn it and it slews. One part: 1,450 triangles at the most from near — its lattices flat strips in their faces' planes —, half from a street away, its mast and its jibs solid from farther. It stands on the ground: its mast's foot is its frame's origin, its box what its jibs make. Faces: 0 paint, 1 concrete, 2 glass, 3 dark, 4 lamp. Size: what its mast's height and its jib's length make (m): a size given sets them.
  - `height` 16–54, default 30: How high its mast stands, from the ground to under its jib (m): eight metres over what it builds.
  - `jib` 16–40, default 30: How long its jib is, from its mast out (m); its counter-jib is that over 2.4, its tower top that over 5.
  - `variant` 0–9999, default 0: Which of them it is: how far out its trolley stands, how low its hook hangs, which side its cab is; at work, where its yard is, what it lifts and when.
  - `piece` `whole` / `tower` / `slewing` / `trolley` / `rope` / `hook` / `load`, default `whole`: Whole (or left out): one part, standing still. A piece of a crane at work, a part of its own each in one object, moved by its `crane` behaviour: its tower, its slewing unit (its jib, its cab, its lamps), its trolley, a length of its rope (as many as it says), its hook, its load — a pallet, a beam or a skip by its variation.
  - `land` 0–50, default 0: A crane at work's: how high over its mast's foot it sets its load down (m) — its building's top, where it builds; 0, the ground.
- **`castle`** — A piece of a castle worked out from a few numbers. A wall: a stretch of curtain wall along its x, three metres thick, its outside its +y — a wall walk 2.2 m wide along its top, `height` over its floor, behind a parapet of merlons, a rail on its inner side, open at both ends so that the walk goes on into what it meets; with `gap`, an opening in that rail at its middle, where a stair comes up. A tower: round (twelve flat faces) or square, `girth` across, solid up to the wall walk, a chamber there that the walk goes through — by its −x and its +x (`through`, along a wall) or by its −x and its −y (`corner`) —, a platform `rise` over the walk behind battlements, or a cone. The end of a wall that meets a tower goes inside its stone: as far as the tower's face less 2 cm, in a round one no farther than (girth / 2 − 0.75) / 0.866 − 0.02 m from its middle. One part: a wall 600 triangles at the most from beside it, a tower 400. A gate: a gatehouse `length` long between two towers, its front two metres out past the wall's face — a way through 3.6 m wide under a pointed arch, floored level with its floor, the wall walk over it, a house over its way at its front. A portcullis: a grille of iron bars `length` wide, as high as the crown of the way of a gatehouse of its `height`; give it a `slide` behaviour up its z and it rises and falls. A keep: the great tower inside the walls, `length` × `depth`, its front its +y — an undercroft of three rooms come into by a door in its front, a hall `height` high over it come into by a door up a flight of stone along its front, chambers and a chapel over that, a roof behind battlements; off its −x side at its back a square turret with a winding stair from the ground to the roof, a door from it into each storey; windows of leaded glass; its doors parts of their own, opening as one comes. A well: a curb of stone 2.2 m across round its shaft, a windlass between two posts under a little roof, a bucket on the curb. A stable and a smithy: a lean-to `length` long (6–20 m) and 4.6 m deep, its back (its −y) to a wall, posts along its open front, a roof falling from 4.2 m at its back — a stable with stalls between its posts and a manger along its back, a barrel and a chest in it; a smithy with its forge, which burns, its anvil, a quench barrel and a rack of spears, parts of the furniture kind its recipe stands. Laid on the ground, give it the `plinth` that ground asks: how far its base goes down under its floor. Faces: 0 walls, 1 walk, 2 trim, 3 glass, 4 roof, 5 floors, 6 inside, 7 stained. Size: what its piece, its length or its girth and its heights make (m): a size given sets a wall's length or a tower's girth.
  - `piece` `wall` / `tower` / `gate` / `portcullis` / `keep` / `well` / `stable` / `smithy` / `lodging`, default `wall`: Wall: a stretch of curtain wall with its wall walk and its merlons. Tower: a round or square tower the wall walk goes through. Gate: a gatehouse — a pointed way through under the wall walk, a house over it. Portcullis: the grille that hangs in that way. Keep: the great tower inside the walls — an undercroft, a hall over it, chambers over that, a roof behind battlements, a stair turret at its side. Well, stable, smithy, lodging: what stands in its courtyard — a well under its little roof; a lean-to against a wall, its stalls or its forge; or closed with a wall of stone, a door and windows, pallets and chests in it: lodgings.
  - `length` 2–60, default 24: How long a wall or a gatehouse is, along its x (m); how wide a portcullis, six metres at the most; how long a keep, 16 to 26 m; a stable or a smithy, 6 to 20 m.
  - `depth` 12–20, default 14: How deep a keep is, front to back (m).
  - `girth` 8–14, default 10: How wide a tower is, face to face (m).
  - `height` 5–10, default 7: How high its wall walk stands over its floor (m): a tower's chamber's floor is level with it; a portcullis is as high as the way of a gatehouse of this height; a keep's hall is this high.
  - `rise` 4–9, default 5: How far a tower's platform stands over the wall walk (m): its chamber is that high, less the slab over it.
  - `shape` `round` / `square`, default `round`: A round tower — twelve flat faces — or a square one.
  - `joins` `through` / `corner`, default `through`: Where the ways through a tower's chamber are: through — by its −x and its +x, a tower along a wall, its outside its +y —; corner — by its −x and its −y, its outside between its +x and its +y.
  - `top` `battlements` / `cone`, default `battlements`: What is over a tower: a platform behind a parapet of merlons, or a cone — a pyramid on a square one.
  - `stair` `none` / `vice`, default `none`: A tower's winding stair, under battlements: a vice from its chamber up to its platform — steps two metres wide round a solid core, a hatch in the platform where they come up. With it the way between a tower's two ways goes round the core.
  - `armed` `none` / `cannon`, default `none`: A tower under battlements armed: a cannon on its truck — the furniture kind's — on a step of stone 0.5 m high, behind the crenel nearest the way it looks out of a castle (along a wall its +y, at a corner between its +x and its +y), its muzzle at its parapet, square to its face; where its stair's hatch and the floor its flight comes up onto leave that crenel no room, the next nearest that looks out; none where none does. Left out, its platform bare.
  - `gap` `none` / `gap`, default `none`: An opening 2.4 m wide in a wall's inner rail at the middle of the walk that is level, where a stair comes up onto its wall walk.
  - `drop0` 0–12, default 0: How far a wall's walk steps down at its −x end, to a tower that stands lower (m) — no farther than a hand over its own base: a flight of steps along the walk there, a raking parapet beside it. Its two flights together leave two metres of the walk level.
  - `drop1` 0–12, default 0: How far a wall's walk steps down at its +x end (m).
  - `furnished` `none` / `heraldic` / `azure`, default `none`: A keep's furniture: none, or its rooms furnished by what they are — a cookhouse, an armoury and a dungeon in its undercroft, its great hall, two solars and a chapel over it — in dark oak with red and gold (`heraldic`) or with blue and steel (`azure`). Each room a part of the room kind, what is sat on and what burns in it parts of their own.
  - `rooms` 1–2, default 1: Which of the room kind's layouts a keep's rooms are laid out by (room.js `edition`): left out, their first; 2, its chapel's candles on two standing candelabra either side of its altar.
  - `style` `own` / `norman` / `gothic` / `alcazar` / `moorish` / `fairytale` / `ruined`, default `own`: Its style: own — square merlons, a pointed gate, a cone three quarters of its tower's girth —; norman — broad merlons, a round arch, low caps, narrow windows —; gothic — tall cones, battlements out on corbels —; alcazar — merlons with pointed caps, a round arch, corbels —; moorish — stepped merlons, a horseshoe arch —; fairytale — cones half again as tall as their towers are wide, tinted blue, corbels —; ruined — its parapets breached, merlons gone, its towers open to the sky.
  - `dressed` `plain` / `dressed`, default `plain`: A wall or a tower dressed: a wall with buttresses along its outside, one every 7.5 m at the most, and a course of trim under its parapet — it stands 0.9 m out past its face, where plain it stands 0.12 —; a tower with a course of trim round it at its wall walk and loops through its chamber's wall, narrow slits one looks out by. A keep dressed: a pier at each of its corners but its turret's, standing 0.3 m out past its two faces, a pinnacle over each, and a course of trim under its battlements. Left out, plain: as every piece was.
  - `bays` `few` / `bays`, default `few`: A keep in bays: each of its faces cut into bays of about 4.5 m either side of the walls inside it, a window in every bay of its hall's storey and of its chambers' — but where its door into its hall stands, and none in its undercroft —, and a course of trim under each of their floors round its walls. Left out, its windows are two a face a storey, as they were.
  - `stained` `leaded` / `stained`, default `leaded`: A keep's chapel glazed in stained glass: the windows of its chapel — over its hall, in the corner of its front and its right side, along both — of the bank's stained glass, lit from inside by night as its other windows are. Left out, leaded as the rest.
  - `plinth` 0.1–24, default 0.5: How far its base goes down under its floor (m): past the lowest ground under it — on a slope or at a cliff's edge, as far as the ground falls.
- **`vehicle`** — A car from a few numbers, driven as any car is: its body one part — a compact, a saloon, an estate, an SUV, a pickup, a van, a lorry or a bus —, its four wheels and its passengers' door parts of the same kind its recipe stands. Put its body in an object that says `"vehicle": { "type": "car", … }`: whoever acts on its body sits at its wheel and drives it, whoever acts on its passengers' door — on the side away from the driver — rides. Its front is its +y, its driver at +x; its `at` is its box's middle, the ground under its wheels half its height below. `paint` its colour, one of twelve; `livery` a taxi's, the police's or an ambulance's in its place, with its sign or its lights on its roof — or a bus line's, blue, yellow, red or green, its body and its roof that colour and nothing on its roof. Some four hundred triangles from beside it, a third from a street away; from far a box. Its lamps and its livery's sign glow where its part is lit by night. Faces: 0 paint, 1 glass, 2 dark, 3 headlamps, 4 rear lamps, 5 inside, 6 second tone, 7 livery, rim. Size: its body's own (m): a size given sets its `length`, within what its body takes.
  - `piece` `body` / `wheel` / `door`, default `body`: Which part of it: its body — the car, which stands the others —; one of its wheels; its passengers' door.
  - `body` `compact` / `saloon` / `estate` / `suv` / `pickup` / `van` / `lorry` / `bus` / `railcar`, default `saloon`: What it is: a compact, a saloon, an estate, an SUV, a pickup, a van, a lorry or a bus.
  - `length` 0–20, default 0: How long it is (m) — 0, its body's own: a compact 4.3 m, a saloon 5.1, an estate and an SUV 5.2, a pickup 5.9, a van 5.7, a lorry 8.2, a bus 11.6, a railcar 16.
  - `paint` `white` / `silver` / `graphite` / `black` / `red` / `burgundy` / `blue` / `navy` / `green` / `sand` / `yellow` / `orange`, default `white`: Its colour: white, silver, graphite, black, red, burgundy, blue, navy, green, sand, yellow or orange.
  - `livery` `none` / `taxi` / `police` / `ambulance` / `ices` / `blue-line` / `yellow-line` / `red-line` / `green-line`, default `none`: A service's colours in place of its paint, and what stands on its roof: a taxi's sign or an ice cream van's; the police's or an ambulance's bar of lights; a bus line's colours — blue, yellow, red or green, as ours' bus wears them —, nothing on its roof.
  - `variant` 0–9999, default 0: Which of its body's it is: a van with windows along its sides (odd) or without, a pickup's cab of one row or two.
- **`auditorium`** — An auditorium: a hall shut round its audience — raked tiers of seats rising away from a stage, aisles of steps along its side walls, a dark screen wall at its front, glass at its back, a flat roof —, a door at the foot of each aisle. Its recipe stands a huge screen on its screen wall (a live `screen`: whoever is on the stage shares a camera or a screen to the whole hall), the stage's voice (a live `voice` whose `who` is `stage`: only those standing on the stage go on air, and the whole hall hears them; one in the audience raises a hand and is brought onto it), a lectern with a file drop, and light strips along the stage's edge that glow by night. Its front its −y, its stage there; its origin its box's middle. Faces: 0 floors, 1 wood, 2 seats, 3 glass, 4 ceiling, 5 screen wall. Size: what its walls, its tiers and its roof make (m): a size given sets its width and how many rows it has.
  - `style` `oak` / `walnut` / `white`, default `oak`: What it is dressed in: oak and navy seats, walnut and cedar, or white and terrazzo.
  - `width` 12–32, default 18.6: How wide it is inside, wall to wall (m): its aisles 1.2 m each along its side walls, seats between them.
  - `rows` 3–14, default 7: How many tiers of seats rise away from its stage, 1.4 m deep each.
  - `rise` 0.2–0.6, default 0.45: How much each tier rises over the one before it (m): steps up its aisles, two or three a tier.
  - `stage` 3–10, default 5: How deep its stage is from its screen wall (m).
  - `clear` 3–8, default 4.2: How high its roof is over its last tier (m): its screen as tall as its front allows.
- **`billboard`** — A place for an advert: its front (+y) shows the advert dealt to it from OVGrid's list (GenosDB and OVGrid's own when the list cannot be had), near as a picture or a page, still from farther, lit by itself as a backlit panel is — fully bright day and night, indoors and out, lighting nothing round it; one of its own (`own`) shows what its maker put on its face instead, a station's map of its line, and is dealt nothing. Its format — a billboard 6 × 3 m, a poster 1.2 × 1.75 m, a banner 1.4 × 5 m, a mural 8 × 5 m, a screen 4 × 2.25 m, a car card 0.71 × 0.28 m, a panel 1.75 × 1.2 m (a poster on its side) — sizes it, its mount holds it: flat on a wall (a shelter's pane, a column's face, a gable), on two posts from the ground up its back, on legs on a roof, on a stand — two round posts under its board's sides, each on a round plate, its advert a metre over the ground: a panel along a platform or a passage, its back to a rail or a wall. 92 triangles at the most from before it on a stand, 32 otherwise; its board's two sides alone from far. Faces: 0 frame, 1 advert. Size: its format's, `scale` times, over its posts, legs or stand (`lift`): a size given scales it.
  - `format` `billboard` / `poster` / `banner` / `mural` / `screen` / `card` / `panel`, default `billboard`: How large its advert is: which adverts of the list it takes.
  - `mount` `wall` / `posts` / `roof` / `stand`, default `posts`: What holds it up.
  - `lift` -1–12, default -1: How high its board stands over its foot (m): −1, its mount's own (posts 3.5, a roof 1.2, a stand 1, a wall 0).
  - `scale` 0.5–2, default 1: Its format's size times this.
  - `slot` 0–65535, default 0: Its number among the places a build or a seed deals adverts to: what tells two of them apart when they are dealt.
  - `indoor` `no` / `yes`, default `no`: Whether it hangs inside a room — a train's coach —: its frame lit by its room's lamps as the room is (docs/decisions.md «Interiors lit by their rooms' lamps»), by night and while they are on; its advert lights itself wherever it hangs.
  - `own` `no` / `yes`, default `no`: Whether it shows what its maker put on its face — a station's map of its line — and is dealt no advert: lit by itself all the same.
- **`ride`** — A piece of a fair, worked out from a few numbers. A carousel: a drum `radius` across (4–9 m) under a canopy on a column, bulbs round its valance — give its object a `spin` and it turns. A carousel horse: on its pole, its front its +y — a part of a carousel's object, given a `bounce` it hops. A Ferris wheel: two rims `radius` round (8–28 m), `count` spokes a side and as many ties across, modelled in its x–y with its axle along its z — turn its object [90, 0, 90] onto its stand and give it a `spin`. A gondola: an enclosed cabin of glass for four, hung from its pivot, the middle of its box, its up its +x, its front its +y and its axle its z — a part of the wheel's object at a tie turned [0, 0, 90], given a `spin` as fast the other way it hangs level; sat on. Wheel lights: bulbs along a wheel's rims and spokes, a quarter of them by its `variant` — give each its light's `cycle` and they chase round. A wheel stand: the legs that hold a wheel of `radius` on its axle along its x: its A-frames on two pads, a boarding platform where its gondolas pass, steps up to it at one end and a ramp at the other. A drop tower: its mast `height` high (24–60 m). A drop ring: eight seats round the mast — give its object a `move` up the tower. A booth: by its `variant`, a food stall, a game or a shooting gallery — a counter on its −y under an awning. A target: a gallery's plate on its stick — give it a `treasure` and it is a prize found with E. A coaster track: a straight stretch `length` long, two rails on ties over a spine — stretches laid end to end along a coaster's line, each turned along it. A coaster car: light, open, a bench for two, its `variant` 0 the train's first with a nose, else one behind — give its object a `track`; sat on. A roundabout: a playground's, a deck 2.8 m across on its foot, a post at its middle, by its `variant` four rails, a canopy over them or a bowl with a bench round its rim — give its object a `spin` and it goes round, sat on at its edge. A horse, a gondola and the drop ring's seats are sat on: give the ring's object a `move` with a `fall` and it is hauled up, dropped and caught, whoever rides it kept under its bar till it is down. Its bulbs glow where its part is lit by night. Faces: 0 paint, 1 trim, 2 cloth, 3 bulbs, 4 floor, 5 plastic, 6 glass. Size: what its piece and its numbers make (m).
  - `piece` `carousel` / `horse` / `wheel` / `gondola` / `stand` / `tower` / `ring` / `booth` / `target` / `lights` / `roundabout` / `rail` / `car`, default `carousel`: Carousel, its horse; Ferris wheel, its gondola, its stand; drop tower, its ring of seats; a booth, a gallery's target.
  - `radius` 4–28, default 6: A carousel's (4–9 m) or a Ferris wheel's (8–28 m), its stand's the same.
  - `height` 24–60, default 40: How high a drop tower's mast stands (m).
  - `count` 6–32, default 16: How many spokes a side a wheel has, and ties across: a gondola can hang from each.
  - `length` 0.5–8, default 2: How long a stretch of coaster track is, along its y (m): its rails' top 0.18 m under its frame, where a car's frame runs.
  - `variant` 0–9999, default 0: Which of them it is: a booth's kind (food, game, gallery by its rest over 3), a horse's pose.
- **`track`** — A length of railway track in one part: two steel rails a standard gauge apart (1.435 m) on sleepers every 0.65 m, along its y — `length` m of it, its middle at the part's, its rails' tops its box's top, 0.27 m over what it is laid on: a deck, a slab, or the ground under a bed of ballast (`bed`). With `bed` deck it lays its own: a slab 0.8 m thick `left` and `right` m to either side of its middle, a wall 1 m high along each edge (`walls`) — a length of viaduct whole, stood on. `bend`: a curve of a ring, the degrees it turns over its length (to its left where positive), its rails and sleepers turning with it; `rise`: how much its end stands over its start. `street`, on no bed: a tram's, its rails alone, embedded in the street it is laid in — no sleepers, its rails' tops where they were, its box no wider than they are. A train runs on its rails' tops (a `route`'s points there). Faces: 0 rails, 1 sleepers, 2 bed, 3 its deck's underside. Faces: none: 0 rails, 1 sleepers, 2 bed; ballast: 0 rails, 1 sleepers, 2 bed; deck: 0 rails, 1 sleepers, 2 bed, 3 under. Size: its sleepers' length across, its length along and its rails' height (m): what its length and its bed make.
  - `length` 1–64, default 30: How long it is along its y (m).
  - `bed` `none` / `ballast` / `deck`, default `none`: What lies under its sleepers: nothing — it is laid on a deck or a slab — or a bed of ballast 0.3 m thick, for track on the ground (its box that much higher, its rails' tops still its top).
  - `bend` -180–180, default 0: How much it turns over its length (°), to its left where positive: a curve of a ring — its radius its length over its turn —, its rails and its sleepers turning with it. 0: straight.
  - `rise` -16–16, default 0: How much higher its end stands than its start (m): it climbs evenly along its line.
  - `left` 1.3–8, default 2.2: How far its deck reaches to the left of its middle (m).
  - `right` 1.3–8, default 2.2: How far its deck reaches to the right of its middle (m).
  - `walls` `both` / `left` / `right` / `none`, default `both`: The low walls along its deck's edges: both, one alone — none along a platform —, or none.
  - `street` `no` / `yes`, default `no`: A tram's, on no bed: its rails alone, embedded in the street it is laid in — no sleepers —, their tops where they were (0.27 m over what it is laid on). Lay the street's surface a few centimetres under its rails' tops.
- **`coach`** — A piece of a train one walks into, by `piece`. car — a coach's body, hollow: 3 m across and 3.6 m high from its rails' tops, `length` m along its y (its front +y), its floor 0.78 m over its rails, a band of windows along each side, two doorways a side 1.5 m wide, benches along its sides, poles, a ceiling that lights it, a bogie of four wheels under each end; `ends` says what each end is — lead: a cab with a rounded nose at its front and a gangway at its back; middle: a gangway at both; tail: a gangway at its front, a cab at its back; single: a cab at both —, `doors` which sides' doors open (left, its −x; right; both: the others are drawn shut). Its recipe stands its doors' leaves and its benches, parts of their own: a leaf slides aside while its train stands at a stop of its route and shuts before it leaves; a bench is sat on. leaf — one leaf of a sliding door, 0.75 × 0.05 × 2.08 m, a window in it. bench — a bench `long` m along its x, its back to its −y, a place every 0.55 m. fittings — what hangs on a car's walls that shows its line, one part a car, walked through: over each doorway that opens a strip of its line's stops, the one it goes to lit, and a button either side; over each end's way through a display — NEXT STOP or THIS STOP and its name, where it lies from its line's middle (north, north east… centre), NOT IN SERVICE on no line —; an extinguisher and an alarm at each end; what they show its behaviour sets (`indicator`), from its object's route. A car's recipe stands its fittings and its places for adverts (the billboard kind's, lit as its inside is): a poster either side of each end's way through, a card in its cove over its windows. What shows a line's stops, alone, for whatever carries passengers on a route to stand where it wants them (a bus), each its front +y: display — a next-stop display 1.1 × 0.2 m, saying what a car's say; strip — a strip of its line's stops 1.2 × 0.12 m, the one shown lit (both with behaviour `indicator` in an object with a route, as fittings); button — a stop button, its push red; extinguisher — 0.15 × 0.15 × 0.5 m. air — a roof's air-conditioning unit, withdrawn: kept for the parts that name it, drawn as nothing; stand none. Put a car in an object with a route (behaviour: route) and `vehicle: { type: "train", driven: "no" }`, its bottom on its rails' tops (the track kind's, 0.27 m over what the track lies on); coaches of one train a car's length apart on one route. `livery` dresses a car, its leaves and its benches as an operator dresses its trains, its outside, its inside and its seats drawn up together: commuter — white, a blue band, light grey walls, a black rubber floor, navy seats; regional — red, grey doors and band, warm white walls, dark seats on a black floor; metro — silver, a navy band, red doors, white walls, blue vinyl seats on a blue-grey floor; intercity — white, a burgundy band, beige walls, a blue carpet, blue-grey padded seats; express — graphite, an amber band, grey walls, a grey carpet, dark leather seats; heritage — maroon, a cream band, cream walls, a brown linoleum, red velvet seats; coastal — yellow, blue doors and band, light grey walls, teal seats; own (or left out) — `paint` its body's colour and `tone` its stripe's and its seats', the vehicle kind's paints, on its own look: white and blue unless said. One train in one livery: its cars alike. Faces: 0 body, 1 stripe, 2 band, 3 glass, 4 under, 5 floor, 6 lining, 7 cloth, 8 metal, 9 lit, 10 tail. Size: a car's box (m): 3 across, its length, 3.6 up from its rails; a leaf's and a bench's their own.
  - `piece` `car` / `leaf` / `bench` / `fittings` / `display` / `strip` / `button` / `extinguisher`, default `car`: Which piece it is: a coach's car, a leaf of a door, a bench, a car's fittings — its stops shown, its buttons, its extinguishers and alarms —; or one thing of them alone, for whatever carries passengers on a route to stand where it wants it (a bus): a next-stop display, a strip of its line's stops — both showing its route's, as fittings do —, a stop button, an extinguisher. (A roof's air-conditioning unit is withdrawn: kept for the parts that name it, drawn as nothing.)
  - `length` 10–20, default 16: A car's: how long it is along its y (m), its cabs and its gangways' bellows in it — its fittings', the car's they are of.
  - `ends` `lead` / `middle` / `tail` / `single`, default `single`: A car's: what each of its ends is — a cab with a rounded nose, its lamps and its windscreen, or a gangway to the next coach, walked through. A train of two: a lead and a tail; of four, two middles between them.
  - `doors` `left` / `right` / `both`, default `left`: A car's: which sides' doors open — the side its platforms are on. Its recipe stands leaves there; the other side's doors are drawn shut.
  - `long` 0.6–8, default 2.2: A bench's: how long it is along its x (m); a withdrawn roof unit's, along its y, as the parts that name it keep it.
  - `livery` `own` / `commuter` / `regional` / `metro` / `intercity` / `express` / `heritage` / `coastal`, default `own`: A car's, a leaf's and a bench's: what an operator dresses its trains in, its outside, its inside and its seats drawn up together — commuter, regional, metro, intercity, express, heritage, coastal —; own (or left out), its `paint` and its `tone`. Random gives one of them whole. Chosen on a car, its leaves and its benches wear it too.
  - `paint` `white` / `silver` / `graphite` / `black` / `red` / `burgundy` / `blue` / `navy` / `green` / `sand` / `yellow` / `orange`, default `white`: Its body's colour, in its own livery: one of the vehicle kind's paints.
  - `tone` `white` / `silver` / `graphite` / `black` / `red` / `burgundy` / `blue` / `navy` / `green` / `sand` / `yellow` / `orange`, default `blue`: Its stripe's colour and its seats', in its own livery: one of the vehicle kind's paints.
  - `stops` 0–12, default 0: Fittings': how many stops its line has, a dot each on the strip over each doorway; 0, on no line — NOT IN SERVICE.
  - `stop` 0–11, default 0: Fittings': which of its line's stops is shown — the one it goes to, or stands at —, its dot lit.
  - `here` `going` / `here`, default `going`: Fittings': whether it stands at the stop shown (THIS STOP) or goes to it (NEXT STOP).
  - `called` `north` / `north east` / `east` / `south east` / `south` / `south west` / `west` / `north west` / `centre`, default `north`: Fittings': the stop shown's name — where it lies from its line's middle.
  - `nth` 0–9, default 0: Fittings': where two stops of its line have one name, which of them it is (from 1); 0, none.
- **`flat`** — A flat's inside in one part: the partitions that divide its floor (`width` × `depth`, its middle at the part's, its bottom the floor) into rooms, each with its doorways 1.4 m wide, laid out from where it is come into — `door`, on its left side (−x) — and what is in its walls (`windows`, `ways`): a living room on the wall its door is in and, behind it, a row of rooms along the wall farthest from the door — bedrooms and a bathroom, each with its door on the living room, the kitchen at the row's end, open to it —; a flat under 7.6 m wide, a bedroom across the end away from its door and a bathroom beside it; a small one, a room to live in and its bathroom. A partition stands between two windows, never across one. Its recipe stands each room furnished by what it is (the room kind, whose own recipe stands what is sat on) and, with `doors`, a door in each bathroom's doorway; the door of its way in is its building's. For the storeys of a building it is laid by nearness (the building kind's `inside`); placed by hand, it furnishes any floor between four walls. Faces: 0 walls. Size: its floor and its height (m): what its width, depth and height make.
  - `width` 5–40, default 10.8: Its floor along x, from the wall its door is in to the wall farthest from it (m).
  - `depth` 5–40, default 15.5: Its floor along y, along the wall its door is in (m).
  - `height` 2.4–8, default 3.75: From its floor to its ceiling (m).
  - `door` -20–20, default 0: Where its way in is on its left side (−x): its middle along y, from the flat's middle (m); 1.4 m wide.
  - `windows` -20–20, default : The windows in its walls: [side, from, to, sill] — side 0 its back (−y), 1 its right (+x), 2 its front (+y), 3 its left (−x) —, from and to along x (its back and front) or y (its sides) from its middle, the sill over its floor. No partition meets one, and each room is furnished by those of its own walls.
  - `ways` -20–20, default : The other ways through its walls: [side, from, to] — onto a balcony, into a room behind (a wing's). Kept clear, as a window is of partitions and as a doorway is of furniture.
  - `beds` `suits` / `1` / `2` / `3` / `none`, default `suits`: How many bedrooms its row has, where its length holds them: as it suits — one to each 7.5 m past a kitchen's —, or one, two or three; none — a room to live in, its bathroom and, where it is wide, its kitchen across its far end: a flat whose bedroom is elsewhere (a wing's room behind it).
  - `palette` `oak` / `walnut` / `white`, default `oak`: What its rooms and what is sat on in them are dressed in (the room kind's): oak and linen, walnut and bouclé, white and charcoal.
  - `variant` 0–9999, default 0: Which of the ways its rooms may be furnished it is — each room's own variation, its wood tone, its pieces' proportions, a cloth colour to each room: one number, one flat. Its partitions stand the same.
  - `cloth` 0–11, default 0: A turn through the room kind's cloth colours, added to each room's own: flats alike but for it — a building's, storey over storey — are furnished alike in other colours, and share every mesh. Left out, or 0: each room's own.
  - `doors` `open` / `doors`, default `doors`: What stands in its bathrooms' doorways: nothing; or a door each, opening into the bathroom as someone comes — a part each. Its other doorways are open.
- **`bumper`** — A fair's bumper ride, from a few numbers. A rink: a floor of steel plate `width` by `length` (10–30 m by 8–24 m), a cushioned barrier round it with a gap at the middle of its −y side to walk in by, poles round it holding a grid `height` over its foot (3.2–5 m) — what its cars' poles spark on — under a canopy, bulbs along its valance; its origin the middle of its foot, its floor 0.2 m over it. A bumper car: round, 1.7 m across, a tub on a ring of rubber, a seat and a wheel, its pole up to its rink's grid (`height` the rink's); its origin the middle of its foot, on the rink's floor — put it in an object with `"vehicle": { "type": "bumper" }` and whoever comes to it drives it. A basin: a round pool's wall `radius` m inside (3–14 m), its rim 0.35 m over its water, which stands 0.55 m over its foot, steps up to its rim at its −y; give its object a cylinder of the bank's water inside it, from 0.05 m to 0.55 m. A bumper boat: an inflatable ring 2 m across round a tub, a seat, a wheel and its outboard; its origin its middle at its waterline — an object with `"vehicle": { "type": "bumperboat" }`, at its basin's water. A car and a boat collide as their ring: Jolt bounces them off one another, the barrier and the wall, level always. Faces: 0 paint, 1 metal, 2 rubber, 3 floor, 4 cloth, 5 bulbs, 6 seat. Size: what its piece and its numbers make (m).
  - `piece` `rink` / `car` / `basin` / `boat`, default `rink`: A rink, a bumper car; a basin, a bumper boat.
  - `width` 10–30, default 20: How wide a rink's floor is, along its x (m).
  - `length` 8–24, default 14: How long a rink's floor is, along its y (m).
  - `height` 3.2–5, default 4: How high a rink's grid is over its foot (m): a car's pole reaches it.
  - `radius` 3–14, default 7: How far a basin's water goes from its middle to its wall (m).
- **`tableware`** — What is laid on a table, a whole table's setting in one part — very light, colourful, drawn from near alone (from about 18 m nothing) and walked through. Its `setting`: a bar's table (a drink at each place — a beer, a cocktail, a glass of wine, a tumbler —, a bowl of snacks, a bottle); a café's (a cup on its saucer at each place, a croissant or a slice of cake at some, a sugar pot, a glass of water); a restaurant's (at each place a plate, a knife and a fork, a napkin, a wine glass and a tumbler, food served on some — pasta, a pizza, a salad, a burger and fries —, a bread basket, salt and pepper, a vase and its flower or a candle, bottles of wine and water, a tablecloth unless `cloth` is 0); a terrace's (drinks — a soda and its glass, a beer, a cocktail, a coffee, an ice cream —, a menu holder, an ashtray); along a counter (glasses upturned on a rack at its back, a few bottles, drinks at its front, a bowl of snacks); a bar's shelf (a row of bottles — wine, spirits, soda, water); a home's study's desk (a notebook or a computer, papers, a mug, its lamp); a kitchen's worktop (a microwave, a kettle, a bowl of fruit, a bread basket, mugs, clear of its sink and its hob — an island's a bowl of fruit and a vase); or one `piece` alone. Its origin is the middle of the table's top, its front +y: `width` and `depth` the top's (m), `round` a round top, `places` how many sit at it, `sides` where they sit — along both long sides, or along its back alone (a café's two chairs behind its table) —, `pole` a parasol's pole through its middle, kept clear. `variant` deals what is served and its colours: eight of each, so that tables alike share one mesh. Its box reaches 0.2 m under the top, where a tablecloth hangs. Faces: 0 china, 1 glass, 2 metal, 3 beer, 4 wine, 5 drink, 6 drink, second, 7 baked, 8 red, 9 green, 10 dark, 11 cloth, 12 accent, 13 screen. Size: its top's width and depth (m), and as tall as what stands on it: a size given sets the width and depth.
  - `setting` `bar` / `cafe` / `restaurant` / `terrace` / `counter` / `shelf` / `piece` / `tapas` / `desk` / `meeting` / `public` / `study` / `kitchen`, default `bar`: How the table is laid: a bar's, a café's, a restaurant's, a terrace's, along a counter, bottles on a bar's shelf, or one piece alone.
  - `piece` `tumbler` / `wine` / `beer` / `cocktail` / `cup` / `mug` / `winebottle` / `beerbottle` / `water` / `soda` / `spirits` / `burger` / `fries` / `pizza` / `pasta` / `salad` / `croissant` / `cake` / `icecream` / `plate` / `cutlery` / `napkin` / `bread` / `menu` / `vase` / `candle` / `cruet` / `sugar` / `ashtray` / `bowl` / `rack` / `kettle` / `fruit` / `microwave`, default `tumbler`: Which piece, laid alone: a tumbler, a wine glass, a glass of beer, a cocktail glass, a cup and saucer, a mug; a bottle of wine, of beer, of water, of soda, of spirits; a burger, fries, a pizza, a plate of pasta, a salad, a croissant, a slice of cake, an ice cream; a plate, a knife and fork, a napkin, a bread basket; a menu holder, a vase and its flower, a candle, salt and pepper, a sugar pot, an ashtray, a bowl of snacks, glasses on a rack; a kettle, a bowl of fruit, a microwave.
  - `width` 0.2–6, default 0.8: The table top's width, along its x (m): a café's table 0.6–0.8, a restaurant's 1.3 for four, 1.9 for six, 2.4 for eight, a counter up to 6.
  - `depth` 0.2–1.4, default 0.8: The table top's depth, from its back to its front (m).
  - `round` 0–1, default 0: 1: a round top, as wide as its width; its places round it.
  - `places` 1–8, default 2: How many sit at it: each a place laid.
  - `sides` `both` / `back`, default `both`: Where its places are: along both its long sides, or all along its back (−y) — a street café's two chairs side by side behind its table.
  - `pole` 0–1, default 0: 1: a parasol's pole through its middle — kept clear, what stands in the middle stood aside.
  - `cloth` 0–1, default 1: A restaurant's table under its tablecloth (1) or bare (0).
  - `variant` 0–7, default 0: Which of eight settings it is: what is served at each place, its drinks' colours, its cloth's and its flower's.
- **`festive`** — What a season dresses a place in: a Christmas tree — tiers of green, baubles, a spiral of lights, a star on top, its `height` 0.8 to 14 m —, a wreath for a door with its bow (`height` its width, 0.3 to 1.2 m), a string of lights hung between its two ends with a sag, `length` long (1 to 40 m), a gift tied with a ribbon, a pumpkin with a lit face carved in it (`height` 0.25 to 1.2 m), or a cobweb for a corner (`height` its reach, 0.3 to 1.5 m). Its bulbs, baubles and star glow by their faces, by day and night, and light nothing round them; its gifts are red, blue, green, gold or purple paper with a ribbon and bow. The theme of the day lays them by itself (Christmas from 20 November to 6 January); one may stand them by hand too. Faces: 0 greenery, 1 trunk or paper, 2 red baubles, 3 gold baubles and tinsel, 4 red bulbs, 5 blue bulbs, 6 green bulbs, 7 warm bulbs and star, 8 ribbon. Size: set by its piece: a tree's height, a wreath's width, a string's length and sag, a gift's side.
  - `piece` `tree` / `wreath` / `lights` / `gift` / `pumpkin` / `cobweb`, default `tree`: A Christmas tree, a wreath for a door, a string of lights, a gift, a carved pumpkin, or a cobweb.
  - `height` 0.3–14, default 3: A tree's height (0.8 to 14 m), a wreath's width (0.3 to 1.2 m), a gift's side (0.3 to 1 m).
  - `length` 1–40, default 8: A string of lights' length between its ends (m), along its x.
  - `sag` 0–3, default 0.5: How far a string of lights hangs below its ends at its middle (m).
  - `variant` 0–9999, default 0: Which of its piece's it is: how its baubles are laid, its gift's shape.
- **`coaster`** — A big roller coaster's pieces, worked out from a few numbers. A track stretch: steel rails on ties over a box spine, `length` long along its y (0.5–8 m), its rails' top 0.2 m under its frame — stretches laid end to end along a coaster's line, each turned and leant as its line is there. A column: a steel tube `height` high (0.5–60 m) on a concrete footing, a saddle at its top under the spine. A car: four seats in two rows under lap bars, its front its +y, its frame on the line; its `variant` 0 the train's first, with a nose — give its object a `track` with `bank` and sit on it. A tunnel: a stretch of concrete shed `length` long over its track where it runs low — a straight, the foot of a drop —, its rails' line through it at its frame, its walls down past the ground: stretches end to end make a dark run. A beam: a steel tube `length` long along its y, level, across under a track through its spine where no column can stand under it — it loops, or other track runs under it —, on a column at either end (a portal), or at one. Faces: 0 paint, 1 steel, 2 seats, 3 bulbs, 4 trim, 5 footing. Size: what its piece and its numbers make (m).
  - `piece` `rail` / `column` / `car` / `tunnel` / `beam`, default `rail`: A stretch of its track, a column under it, a car of its train, a stretch of tunnel over its track, a beam across under it.
  - `length` 0.5–8, default 3: How long a stretch of track, of tunnel, or a beam is, along its y (m).
  - `height` 0.5–60, default 4: How high a column stands, from its foot to under the spine (m).
  - `variant` 0–9999, default 0: A car's place in its train (0 the first, with a nose); a stretch's bulbs (every other one lit by its rest over 2).
- **`ghost`** — A ghost train's pieces. A house: a dark shed `width` × `depth` (12–40 × 10–32 m) and `height` high (6–12 m) of old planks under a crooked roof, its front its −y with two doorways (in at its −x quarter, out at its +x), a gable, a skull over them; walls collide, its doorways open. A track stretch: a low rail on the floor `length` long along its y, its line 0.02 m over its top. A car: a tub for two with a skull on its nose, its frame on the line — give its object a `track` (slow, `drive`) and sit on it. A monster by its `variant`: a skeleton, a ghoul, a ghost in its sheet, a spider, a bat — give its object a `move` timed to the train and it jumps out. A neon: a glowing tube `length` long along its x — straight, zigzag, a pair of eyes, an arrow — its colour its part's tint. A door: a leaf that fills a doorway — give it a `move` up, timed to the train. A haunted keep: a castle's keep `width` × `depth` (20–40 × 16–32 m), `floors` of five metres (2–4), of old stone under battlements, its slit windows glowing, its way in at the middle of its front on its first floor and its way out near its +x end on its top floor; its floors are its build's own. A coffin car: a carved coffin for two, its lid propped up behind them, a skull on its nose, a lantern on a post, a lap bar. Faces: 0 walls, 1 trim, 2 roof, 3 bone, 4 flesh, 5 cloth, 6 glow, 7 floor. Size: what its piece and its numbers make (m).
  - `piece` `house` / `rail` / `car` / `monster` / `neon` / `door` / `keep` / `coffin`, default `house`: Its house, a stretch of its track, a car, a monster, a neon, a door.
  - `width` 12–40, default 24: A house's or a keep's width along its front (m).
  - `depth` 10–32, default 20: A house's or a keep's depth (m).
  - `floors` 2–4, default 4: A haunted keep's floors, five metres each.
  - `height` 6–12, default 8: A house's walls' height (m).
  - `length` 0.3–8, default 2: A track stretch's length along its y, a neon's along its x (m).
  - `variant` 0–9999, default 0: A monster's kind, a neon's shape (by its rest over their count); a car's place in its train.
- **`casino`** — A casino's pieces, worked out from a few numbers. Its hall: a carpeted floor `width` by `depth` (16–48 m), walls `height` high (4.5–8 m) round it with a way in 4 m wide at its +y, a ceiling, bands of neon round its walls under the ceiling and round its way in outside, a marquee over it — give face 3 `emissive` and the part a light of range 0. A slot machine: its cabinet 0.72 × 0.62 × 1.85 m, its front one panel 0.64 × 1.26 m on its +y from 0.9 m up — its name, its pays, its reels' window, its machine's picture —, its topper of neon, its lever on its +x. Video poker: a bar-top machine, its screen sloped to its +y. A roulette table: 2.8 × 1.3 m, its felt at 0.82 m, its wheel's bowl at its −x end. A roulette wheel: its rotor and turret 0.84 m across — set into the bowl, give its object a `spin`. A blackjack table: a half-moon of felt 2.2 m across, its dealer at its −y edge, its players round its curve at +y. A dice table: a tub of felt 3 × 1.4 m in its rail. A cashier's desk: a counter 3 m long, a screen of glass over it, a band of neon. A roulette's ball: round its axis at 0.3 m, at its wheel's place — give it a `spin` as fast as its wheel's and it rests in a pocket; the casino sets it running and lands it. A wheel of fortune's stand, 2 m high, and its wheel, 1.3 m across, thirty segments of values, its pegs. Its front is its +y — where a player stands —; its games are its parts' `game` behaviour (slots, roulette, blackjack, poker, dice), played with E for coins alone. One part; a hall 170 triangles near at the most, a piece 130. Faces: 0 body, 1 trim, 2 felt, 3 neon, 4 screen, 5 carpet, 6 wall, 7 ceiling, 8 red, 9 black, 10 c0, 11 c1, 12 c2, 13 c3, 14 c4, 15 c5, 16 c6, 17 c7, 18 panel, 19 marquee. Size: what its piece and its numbers make (m).
  - `piece` `hall` / `slots` / `poker` / `roulette` / `wheel` / `blackjack` / `dice` / `cashier` / `ball` / `fortune` / `fortuneWheel`, default `slots`: Its hall; a slot machine, video poker; a roulette table and its wheel; a blackjack table; a dice table; a cashier's desk; a roulette's ball; a wheel of fortune's stand and its wheel. A slot's reel is withdrawn: drawn as nothing, its machine's front drawing its reels.
  - `width` 16–48, default 24: A hall's width along its x (m).
  - `depth` 16–48, default 20: A hall's depth along its y, its way in at its +y (m).
  - `height` 4.5–8, default 5.5: A hall's height from its floor to its ceiling (m).
  - `variant` 0–2, default 0: A withdrawn reel's machine, as the parts that name it keep it: 0 classic, 1 a fruit machine, 2 a video slot.
- **`shutter`** — A roller shutter: a curtain of metal slats with a heavier bottom bar, outside a business's glass in the reveal of its opening, rolled up into the wall over its head and down to its floor. Its box is its opening: as wide and as high as it, a hand deep; its front is its +y, the street. `rolled` says how far up it is, in 24 lengths: 0 down, 24 up — its bottom bar at the top of its opening. Give it the `shutter` behaviour and the use whose hours it keeps (a bakery, a bank…) and it rolls up as that business opens and down as it closes, by the world's clock, smoothly over 8 s, every peer alike. Down — till a person fits under its bar — it shuts its business: a wall to whoever comes at it from its street, walked out through by whoever is in it. Very light: a few triangles, from about 100 m nothing. Faces: 0 curtain, 1 bar. Size: its opening's width and height (m), a hand deep.
  - `rolled` 0–24, default 0: How far up it is, in 24 lengths of its travel: 0 down to its floor, 24 up — its bottom bar at the top of its opening, the rest rolled up into the wall over it. Its `shutter` behaviour sets it as its business's hours roll it.

### Behaviours

- **`spin`** — Turns round its own up (z) without stopping: a carousel, a fan, a sign. `speed` -360–360 °/s (default 30).
- **`crane`** — A piece of a tower crane at work (the crane kind's `piece`): every so often, by the world's clock, its hook goes down to its load, takes it up, its jib slews and its trolley runs out to where it goes, its hook sets it down there and comes up again; then it rests. A cycle from its yard to its building, the next back; each crane a phase of its own, by its variation. Each piece of one crane in one object, each with this. `index` 0–15 (default 0).
- **`bounce`** — Hops up along its own up (z) and falls back without stopping, as a ball does: as high as it is asked, as fast as gravity brings it down. `height` 0.05–20 m (default 1).
- **`move`** — Goes from where it is to a point and back, waiting at either end: an elevator, a moving platform. `x` -64–64 m (default 0), `y` -64–64 m (default 0), `z` -64–100000 m (default 3), `speed` 0.1–20 m/s (default 1), `ease` `smooth` / `accel` (default smooth), `accel` 0.01–20 m/s² (default 1), `decel` 0.01–20 m/s² (default 1), `wait` 0–60 s (default 2).
- **`call`** — On a click, brings what goes and comes back near it — a platform, a lift — down to where it is kept at once, to set off again from there; a lift near it, to its stop nearest the button: a call button. `reach` 0.5–64 m (default 8).
- **`lift`** — Goes from stop to stop up and down its frame — a part up and down its object's, a thing of its own its own — on a click on it or on a call button by a stop, and waits at each till it is called again: a platform lift, an elevator. The parts of an object whose lift has the same group go as one: a platform, its rails, its buttons; those that are its doors (`door`) slide open while it stands at a stop and shut before it goes, and those that stay at a landing (`landing`) do not go with it — a landing's doors, open only while it stands there, a click on them calling it. `speed` 0.1–8000 m/s (default 0.8), `ease` `accel` / `smooth` (default accel), `ramp` 0.5–60 s (default 5), `button` `none` / `next` / `stop` / `panel` (default next), `stop` 0–31 (default 0), `door` -4–4 m (default 0), `landing` -1–31 (default -1).
- **`switch`** — Switches its object's lights in its zones, for everyone: on a click, on or off — one by a room's door, one for a whole floor, one for every light of it — or, a presence detector, on while someone is near and off once all have gone. Lights on at night still come on and go off by themselves; switched by hand, they stay as they were left till the next nightfall or daybreak; by presence, each lights as far as its own light lets it (On, or At night only). Prims only. `trigger` `click` / `near` / `both` (default click), `reach` 0.5–10 m (default 4), `stay` 0–600 s (default 30).
- **`door`** — Swings open on a click or as someone comes near, and shuts by itself, on its hinges along one of its sides; a door of the door kind opens its own leaf. Prims only. `angle` -170–170 ° (default 90), `hinge` `left` / `right` (default left), `trigger` `click` / `near` / `both` (default click), `reach` 0.5–10 m (default 2.5), `time` 0.2–5 s (default 1), `stay` 0–60 s (default 5).
- **`slide`** — Slides aside on a click or as someone comes near, and back by itself: a sliding door, a window, a hatch. A part of what follows a route may open at its vehicle's stops instead (`trigger`: `stops`): a train's doors. `x` -64–64 m (default 1), `y` -64–64 m (default 0), `z` -64–64 m (default 0), `trigger` `click` / `near` / `both` / `stops` (default click), `reach` 0.5–10 m (default 2.5), `time` 0.2–5 s (default 1), `stay` 0–60 s (default 5).
- **`belt`** — Carries whoever stands on it along its own y: an escalator (stairs rise along their y), a moving walkway. `speed` -5–5 m/s (default 0.5).
- **`passage`** — A click on it, or E, takes whoever aims at it in or out, standing: from outside its object to its place inside (x, y, z of its object) — into a vehicle by a click on its hull —, from inside out across its thinnest side, past it, onto what is there — out of it by its door. Inside its object is within the box round its solid parts' middles. `way` `both` / `in` / `out` (default both), `x` -64–64 m (default 0), `y` -64–64 m (default 0), `z` -64–64 m (default 1), `depth` 0.3–5 m (default 1).
- **`route`** — Goes from where it is through its points, round and on again or to the last and back, stopping a while if asked — at each point, or only at its ends: a boat on a tour that comes back to port, a train on its line with its station, a ship on its autopilot. Held, it waits where it was left until it is run again, and then comes back onto it from there. Run once, it goes round or there and back once and stays where it is kept. `speed` 0.1–120 m/s (default 3), `accel` 0.1–10 m/s² (default 1), `stop` 0–120 s (default 0), `at` `each` / `ends` (default each), `mode` `round` / `back` (default round), `face` `no` / `yes` (default yes), `water` `no` / `yes` (default no).
- **`track`** — A roller coaster's car: round a closed track through its points from its station (the first), hauled up by a chain to its highest point, then on by its height alone — as fast as its fall gives it, less its rolling —, slowed by its brakes into its station, where it waits. Cars with the same points and timing are one train, each its own gap behind the first. `lift` 0.5–6 m/s (default 2.5), `brake` 0.5–6 m/s² (default 2.5), `stop` 0–120 s (default 8), `behind` 0–60 m (default 0).
- **`treasure`** — Found with E: gives its points and coins once to each player who finds it. They count when whoever set it is OVGrid's master account or an issuer it certified: its voucher is signed as it is set. `points` 0–1000 XP (default 50), `coins` 0–100 coins (default 10).
- **`game`** — A piece of a game with prizes: a race's start, its checkpoints in order and its finish — passed through on foot or driven —, or a shooting gallery's start and its targets — hit with a click. What a match gives is signed by whoever set it, its referee, and counts when that is OVGrid's master account or an issuer it certified, within its game's caps. `game` `race` / `gallery` / `hunt` / `bumper` / `ride` / `slots` / `roulette` / `blackjack` / `poker` / `dice` / `fortune` / `board` (default race), `variant` `classic` / `fruit` / `video` (default classic), `role` `start` / `checkpoint` / `finish` / `target` (default start), `order` 0–63 (default 0), `par` 5–1800 s (default 60), `reach` 1–20 m (default 4).
- **`garden`** — A piece of Mossbright Gardens' grounds (docs/garden-game-plan.md), used with E: a plot's sign claims it, a bed is sown, watered and harvested, a water butt fills one's can, the shop sells seed packets, the stall buys one's harvest. What grows is each player's own records; coins only from the stall's owner's signed award. `role` `bed` / `sign` / `water` / `shop` / `stall` (default bed), `plot` 0–63 (default 0), `bed` 0–17 (default 0).
- **`garment`** — Put on with a click or E: an item of the wardrobe — a clothes shop's board shows its picture —, worn at once and kept as one's look; a second click takes it off, what it took the place of put back. .
- **`swing`** — Swings to and fro about the middle of its top — or of its foot, or its own middle —, along its own x, while someone sits on it: a playground's swing, its seat hung on its chains; a spring rocker, its animal on its spring; a see-saw, its beam on its axle. Under way as they sit, higher swing by swing till it goes as far as it is asked; once they have stood up, lower and lower till it is still again. As a pendulum as long as it is tall, or as often as it is asked, by the clock every peer shares: whoever sits on it is seen swinging by all. Prims only. `angle` 5–60 ° (default 30), `about` `top` / `foot` / `middle` (default top), `period` 0–6 s (default 0).
- **`chute`** — Carries whoever sits on it once along its points, a point every `step` s, from where it is kept: a playground's slide's rider, up its ladder, over its top, down its chute and off its foot. Under way as they sit on it, held at its last point while they still do, back where it is kept once nobody does. Whoever sits on it is carried along on every page, each from when it saw them sit. Prims only. `step` 0.02–1 s (default 0.05).
- **`indicator`** — A part of what follows a route — a train's fittings — that shows its vehicle's stops: the one its route goes to next, or stands at, its name and where among them it is, by the world's clock — the same for everyone, nothing sent. Of a kind that shows them (the coach kind's fittings); on no route, it shows it is in no service. Prims only. .
- **`shutter`** — A business's roller shutter (the shutter kind's): rolled up as its business opens and down as it closes — over 8 s, smoothly —, by the opening hours of its use in the world's day where it stands: every peer alike, nothing sent, nothing kept. A part of another kind it leaves as it is. Prims only. `use` `cafe` / `bakery` / `books` / `pharmacy` / `bar` / `market` / `restaurant` / `fashion` / `news` / `office` / `club` / `post` / `supermarket` / `museum` / `mall` / `market hall` / `fuel` / `hospital` / `school` / `library` / `police` / `bank` / `cinema` / `hotel` / `arcade` (default cafe).

### Vehicles

- **`car`** — Driven on its wheels — its cylinders lying across it — the front ones steering: W and S throttle and brake, A and D steer, Space the hand brake. `power` 50–3000 N·m (default 500), `speed` 2–60 m/s (default 25), `steer` 5–45 ° (default 30), `mass` 50–5000 kg (default 1000), `grip` 0.4–3 × (default 2), `drive` `all` / `front` / `rear` (default all), `brake` 0.25–3 × (default 1), `suspension` 0.8–4 Hz (default 1.5), `travel` 0.1–1 m (default 0.3), `steering` `front` / `rear` / `all` (default front).
- **`bike`** — Driven on its two wheels — its front and back cylinders lying across it — leaning into its turns: W and S throttle and brake, A and D steer. `power` 10–600 N·m (default 150), `speed` 2–70 m/s (default 30), `steer` 5–45 ° (default 30), `mass` 50–5000 kg (default 250).
- **`bicycle`** — Ridden on its two wheels as a motorbike is, leaning into its turns, and pedalled: W pedals, S brakes, A and D steer. A cylinder lying across it between its wheels is its crank: it turns, and what lies within it — its arms, its pedals —, as its rider pedals (the seat's pose Pedalling), Gear times slower than its back wheel. `power` 5–200 N·m (default 45), `speed` 1–20 m/s (default 8), `steer` 5–45 ° (default 8), `mass` 50–5000 kg (default 90), `gear` 1–5 (default 2.8).
- **`train`** — Along its route (Does: follows a route), its driver setting its speed: W faster, S slower and then back; left, it goes on with its timetable from there. `speed` 1–60 m/s (default 20), `accel` 0.1–3 m/s² (default 0.8), `driven` `helm` / `no` (default helm).
- **`boat`** — Afloat on the sea, its hull its parts: W and S ahead and astern, A and D its rudder. `power` 50–5000 (default 600), `speed` 1–30 m/s (default 8), `steer` 5–45 ° (default 30), `mass` 50–5000 kg (default 800).
- **`ship`** — Afloat at its waterline — its frame's z = 0, as it was built to float, whatever its decks carry — and as heavy as the water it moves: slow to get going and to stop, turning wide on its rudder as it goes and slowly on its bow thrusters when it does not, never skidding sideways. W and S ahead and astern, A and D the helm. `speed` 1–25 m/s (default 10), `accel` 0.05–3 m/s² (default 0.5), `turn` 1–30 °/s (default 6), `thrusters` 0–10 °/s (default 2).
- **`submarine`** — A ship that dives: at the surface afloat with its hull's top level with the water — all that is inside it under the water and dry, wherever its frame is —, and under it down to the depth its driver takes it, held there and level, never through the sea's floor. W and S ahead and astern, A and D the helm, Space up and C down. `speed` 1–25 m/s (default 6), `accel` 0.05–3 m/s² (default 0.6), `turn` 1–30 °/s (default 8), `thrusters` 0–10 °/s (default 3), `dive` 0.2–5 m/s (default 1), `depth` 2–500 m (default 60).
- **`helicopter`** — Flies on its rotors: Space takes it up and C down, and between them it holds its height, never into the ground nor over its ceiling; once off the ground W and S fly it ahead and back, its nose down as it goes, and A and D turn it, on the spot or banking as it goes. On the ground it rests on what it stands on — land, a roof, the sea. Its parts that turn (Does: turns) are its rotors: they turn while it runs, driven or on its Auto, and stand still once it is parked. Up from its controls in the air, it lands first. `speed` 2–80 m/s (default 25), `accel` 0.5–10 m/s² (default 3), `turn` 5–120 °/s (default 45), `climb` 0.5–20 m/s (default 5), `ceiling` 10–3000 m (default 500).
- **`plane`** — Flies on its wings. On its wheels W speeds it up along its way, S or C brake it, A and D steer it; once as fast as its take-off speed, Space lifts it off. In the air W and S speed it up and slow it down, Space takes it up and C down, and between them it holds its height, never into the ground nor over its ceiling; slower than its take-off speed it sinks; A and D turn it, banking. Back on its wheels it rolls on. On its Auto it flies its route by itself: along its runway, off it, round and down again. `speed` 20–300 m/s (default 80), `accel` 0.5–15 m/s² (default 4), `lift` 10–120 m/s (default 40), `turn` 3–60 °/s (default 15), `climb` 1–50 m/s (default 10), `ceiling` 100–15000 m (default 3000).
- **`starship`** — Flies by hand as a helicopter does — on its feet, Space up and C down, W and S ahead and back, A and D turning it — never over its ceiling; on its Auto it goes its trip: up from where it is kept, out of the sky into space, across the planet and back the same way down onto it, as its route says. At its controls, O sets its trip going with whoever sits there aboard; up from its seat on its trip, one stays seated till it is back. `speed` 2–120 m/s (default 60), `accel` 0.5–15 m/s² (default 6), `turn` 5–120 °/s (default 60), `climb` 0.5–30 m/s (default 10), `ceiling` 10–3000 m (default 500).
- **`bumper`** — A fair's bumper car on a rink's floor: round, on a ring of rubber, sat in and driven by whoever comes to it — nothing of it signed, never parked anywhere but its own place —, W and S ahead and back, A and D turning it, on the spot too. It bumps and bounces off what it meets and spins, level always: it never turns over. Only while its ride runs (`round`, `pause`, on the world's clock, the same for everyone); up from it, it goes back to its place at the rink's edge. `speed` 1–8 m/s (default 4), `accel` 0.5–8 m/s² (default 3), `turn` 30–360 °/s (default 150), `bounce` 0–1 (default 0.8), `round` 30–900 s (default 150), `pause` 0–300 s (default 30), `mass` 50–600 kg (default 160).
- **`bumperboat`** — A bumper car on water: round, inflatable, afloat at its waterline — its frame's z = 0 — on a pool's water, bobbing, driven by whoever comes to it as a bumper car is, W and S ahead and back, A and D turning it. It bumps off the others and the pool's rim and spins, never over; slower and softer than a bumper car, its water splashing where it bumps. `speed` 0.5–5 m/s (default 2.2), `accel` 0.2–5 m/s² (default 1.2), `turn` 20–240 °/s (default 90), `bounce` 0–1 (default 0.6), `bob` 0–0.2 m (default 0.05), `round` 30–900 s (default 150), `pause` 0–300 s (default 30), `mass` 50–600 kg (default 200).

### Particles

Presets: `fire`, `smoke`, `sparks`, `steam`, `fog`, `fountain`, `snow`, `snowflakes`, `rain`, `fireflies`, `magic`, `bubbles`, `confetti`, `leaves`, `exhaust`. Kits: `campfire` (fire, sparks, smoke), `torch` (fire, smoke), `chimney` (smoke). Modifiers: `amount` 0.1–4, `scale` 0.1–10, `tint` [r, g, b].

### Patterns on a face

Every pattern takes `scale` 0.25–20 (default 2), `width` 0.01–0.3 (default 0.06), `glow` 0–1 (default 0.5), `power` 0.5–10 (default 3), `speed` 0–5 (default 1), `background` 0–1 (default 1), two `colors` and `multicolor`; and its own:

- **`grid`** — Lines along and across, a square in every cell.
- **`hex`** — A honeycomb of hexagons.
- **`circuit`** — A grid with pads where its lines cross. `pads` 0–6 (default 3), `pad` 0–1 (default 0.5).
- **`pulse-grid`** — A grid with pulses running along its lines. `every` 1–16 (default 4), `length` 0.01–0.4 (default 0.04), `base` 0–1 (default 0.4).
- **`plasma`** — Bands of a glow flowing and shifting. `bands` 1–12 (default 4).
- **`scan`** — Scan lines, a brighter band sweeping up them. `every` 0.5–20 (default 2), `sweep` 0–0.45 (default 0.05).
- **`matrix`** — Columns of glyphs raining. `glyphs` 0–1 (default 0.7), `drop` 0.5–20 (default 2).
- **`glitch`** — Scan lines torn by bands that jump and flicker. `bands` 0–1 (default 0.15), `shift` 0–2 (default 0.3), `flicker` 0–1 (default 0.3).
- **`dots`** — A dot in every cell. `softness` 0–1 (default 1), `stagger` 0–0.5 (default 0).
- **`stripes`** — Stripes at an angle, drifting if asked. `angle` 0–180 (default 45), `fill` 0.05–0.95 (default 0.5), `drift` -2–2 (default 0).
- **`plaid`** — Bands along and across, as on a woven cloth. `band` 0.05–0.9 (default 0.4), `crossings` 0–1 (default 1).
- **`tesla`** — Electric arcs crackling up the face. `bolts` 1–4 (default 2), `reach` 0–0.45 (default 0.25), `crackle` 0–40 (default 20).
- **`dna`** — Double helices turning, rungs between their strands. `radius` 0.1–0.45 (default 0.3), `turn` 0.5–8 (default 2), `rungs` 0–12 (default 5).
- **`reactor`** — Rings and spiral arms round a core pulsing at the face's middle. `arms` 0–8 (default 3), `twist` -1–1 (default 0.2), `core` 0–4 (default 1).
- **`fire`** — Flames rising from the face's foot. `height` 0.5–20 (default 4), `tongues` 0.25–4 (default 1).
- **`ember`** — Glowing cracks between plates, the plates flaring and fading. `cracks` 0–1 (default 0.7), `embers` 0–1 (default 0.6), `smoulder` 0–2 (default 0.2).
- **`fluid`** — Lines of a flowing liquid. `flow` 0–2 (default 1), `foam` 0–1 (default 0.3).
- **`vein`** — A network of veins, pulses running through it. `warp` 0–1 (default 0.3), `branches` 0–2 (default 1), `pulse` 0–1 (default 0.8).
- **`shockwave`** — Rings bursting out from points here and there. `spread` 1–12 (default 4), `fade` 0.5–4 (default 2).
- **`heartbeat`** — Heart traces running along every row, over a faint grid. `beat` 2–40 (default 6), `height` 0.05–0.5 (default 0.35), `grid` 0–1 (default 0.15).
- **`stargate`** — Rings of symbols turning round the face's middle. `rings` 1–8 (default 5), `symbols` 0.05–0.9 (default 0.3), `spin` 0–3 (default 1).
- **`firefly`** — Glowing specks drifting and blinking. `density` 0–1 (default 0.6), `wander` 0–1 (default 0.5), `blink` 0–6 (default 2).
- **`rune`** — Glyphs in circles, glowing in turn. `ring` 0–1 (default 0.3), `pulse` 0–2 (default 0.3), `dim` 0–1 (default 0.15).
- **`pcb-trace`** — Traces and pads of a circuit board, signals running along them. `pads` 0–1 (default 0.2), `signal` 0–1 (default 0.7), `traces` 0–1 (default 0.25).
- **`warp`** — Streaks rushing out from the face's middle. `streaks` 4–64 (default 16), `dashes` 0.05–1 (default 0.3), `core` 0–4 (default 1).
- **`synapses`** — Nerve cells with their branches, firing. `branches` 1–8 (default 3), `firing` 0–2 (default 0.5), `dendrites` 0–1 (default 0.25).
- **`nano`** — A hexagonal lattice of discs, a cross spinning in each. `spin` 0–4 (default 1), `disc` 0–1 (default 0.3), `cross` 0–1 (default 0.5).
- **`radar`** — A sweep turning round the face's middle, blips lit in its wake. `trail` 0.02–1 (default 0.25), `blips` 0–1 (default 0.15), `rings` 0–1 (default 0.15).
- **`sonar`** — Pings spreading out in rings from points here and there. `spread` 1–12 (default 4), `echoes` 1–3 (default 3), `fade` 0.5–4 (default 2).
- **`dot-wave`** — Dots swelling in waves. `swell` 0–6 (default 3), `wave` 0.1–2 (default 1), `calm` 0–1 (default 0.3).
- **`dot-orbit`** — Dots circling the middle of every cell. `dots` 1–3 (default 3), `orbit` 0.05–0.4 (default 0.3), `centre` 0–1 (default 0.2).
- **`ic-chip`** — Chips with their pins, blinking. `pins` 0–8 (default 4), `die` 2–16 (default 8), `blink` 0–10 (default 3).
- **`bus-line`** — Lanes of bits running, a clock above them. `lanes` 1–12 (default 6), `bits` 0.5–8 (default 2), `clock` 0–1 (default 1).
- **`motherboard`** — Traces, vias and signals of a board. `traces` 0–1 (default 0.55), `vias` 0–1 (default 0.3), `signal` 0–1 (default 0.7).
- **`led-grid`** — A grid of LEDs lit in waves, in sparks or in a spiral. `show` 0 each / 1 waves / 2 sparks / 3 spiral (default 0), `size` 0.1–1 (default 0.6).
- **`signal`** — Oscilloscope traces along every row, sine and square. `amplitude` 0.05–0.5 (default 0.27), `frequency` 0.25–4 (default 1), `grid` 0–1 (default 0).
- **`particles`** — Specks swirling round two cores in every cell. `count` 1–8 (default 5), `swirl` 0.05–0.3 (default 0.15), `cores` 0–1 (default 0.5).
- **`p2p-mesh`** — Nodes linked to their neighbours, packets running between them. `links` 0–1 (default 0.6), `packets` 0–1 (default 0.6), `jitter` 0–0.45 (default 0.3).
- **`fluid-plus`** — A flowing liquid, shaded by its depth. `flow` 0–2 (default 1), `foam` 0–1 (default 0.3), `depth` 0–1 (default 0.15).
- **`lava-flow`** — Plates of crust on glowing lava, flowing down. `flow` 0–1 (default 0.4), `heat` 0.02–0.5 (default 0.2), `crust` 0–1 (default 0.4).

### Tree species

`bush` Bush (plant, 2.1–2.8 m tall, crown 1.6–2.1 m); `oleander` Oleander (plant, 3.2–4 m tall, crown 2.1–2.7 m); `fern` Fern (plant, 0.7–0.8 m tall, crown 1.1–1.2 m); `agave` Agave (plant, 1.1–1.2 m tall, crown 1.1–1.3 m); `saguaro` Saguaro (plant, 5.6–6.6 m tall, crown 0.8–1 m); `bamboo` Bamboo (plant, 7.5–8.9 m tall, crown 3.7–4.2 m); `banana` Banana (plant, 3.4–4.6 m tall, crown 2.1–2.3 m); `joshua` Joshua tree (plant, 5.7–8.2 m tall, crown 2–3.4 m); `hosta` Hosta (plant, 0.3–0.4 m tall, crown 0.4–0.5 m); `monstera` Monstera (plant, 0.9–1.1 m tall, crown 1.1–1.3 m); `strelitzia` Bird of paradise (plant, 1.3–1.3 m tall, crown 0.9–1.1 m); `cordyline` Cordyline (plant, 2.1–3.7 m tall, crown 1.1–1.5 m); `sunflower` Sunflower (flower, 1.6–2 m tall, crown 1.2–1.5 m); `rudbeckia` Black-eyed Susan (flower, 0.6–0.8 m tall, crown 0.5–0.8 m); `daisy` Oxeye daisy (flower, 0.4–0.7 m tall, crown 0.4–0.6 m); `poppy` Poppy (flower, 0.6–0.7 m tall, crown 0.3–0.5 m); `lily` Lily (flower, 0.9–1.1 m tall, crown 0.3–0.4 m); `gladiolus` Gladiolus (flower, 1.2–1.4 m tall, crown 0.3–0.4 m); `columbine` Columbine (flower, 0.5–0.8 m tall, crown 0.3–0.4 m); `heather` Heather (flower, 0.5–0.6 m tall, crown 0.4–0.5 m); `pampas` Pampas grass (grass, 3.2–3.7 m tall, crown 1.4–2 m); `meadowGrass` Meadow grass (grass, 0.9–1.2 m tall, crown 0.6–0.6 m); `sedge` Sedge (grass, 0.7–0.8 m tall, crown 0.6–0.8 m); `papyrus` Papyrus (grass, 2.4–3.1 m tall, crown 1–1.5 m); `waterLily` Water lily (water, 0–0 m tall, crown 0.3–0.4 m); `floweringWaterLily` Water lily in flower (water, 0.1–0.1 m tall, crown 0.3–0.4 m); `cattail` Cattail (water, 1.9–2.4 m tall, crown 0.7–0.8 m); `reed` Common reed (water, 3–4 m tall, crown 1.3–1.7 m); `rush` Rush (water, 1.1–1.2 m tall, crown 0.3–0.3 m); `coconut` Coconut palm (palm, 12.8–16.3 m tall, crown 6.9–7.8 m); `date` Date palm (palm, 11.8–14.5 m tall, crown 4.1–4.4 m); `fanPalm` Fan palm (palm, 14.2–18.1 m tall, crown 2.9–3.3 m); `royal` Royal palm (palm, 15.6–16.4 m tall, crown 4.2–4.6 m); `bottle` Bottle palm (palm, 4.1–5.3 m tall, crown 2.2–2.4 m); `areca` Areca palm (palm, 4.7–6.3 m tall, crown 3.9–4.5 m); `sago` Sago palm (palm, 2.1–2.5 m tall, crown 1.4–1.6 m); `curvedCoconut` Curved coconut palm (palm, 10.9–14.6 m tall, crown 8.1–10.2 m); `dateClump` Clustered date palm (palm, 13–15.2 m tall, crown 10.8–13.5 m); `spindle` Spindle palm (palm, 7.6–11.8 m tall, crown 2.9–3.1 m); `christmas` Christmas palm (palm, 6.7–8.3 m tall, crown 3.6–4.7 m); `fir` Fir (conifer, 12.4–15.4 m tall, crown 5.2–6.9 m); `pine` Stone pine (conifer, 15–19.4 m tall, crown 5.5–9.6 m); `cypress` Cypress (conifer, 12.1–16 m tall, crown 1.3–1.5 m); `sugi` Japanese cedar (conifer, 18.7–25.2 m tall, crown 6.3–7.6 m); `redwood` Redwood (conifer, 25.3–32.9 m tall, crown 6.6–7.9 m); `dawnRedwood` Dawn redwood (conifer, 16.4–20.8 m tall, crown 6.4–7.5 m); `blackPine` Black pine (conifer, 14.2–18.3 m tall, crown 6.4–9 m); `oak` Oak (broadleaf, 13.5–17.9 m tall, crown 6.1–8.4 m); `birch` Birch (broadleaf, 15.5–18.2 m tall, crown 4.9–5.6 m); `poplar` Poplar (broadleaf, 15.5–18.9 m tall, crown 2.3–2.7 m); `acacia` Acacia (broadleaf, 11.1–15.3 m tall, crown 7.2–9.7 m); `maple` Maple (broadleaf, 12.5–15.2 m tall, crown 3.7–5.5 m); `cherry` Cherry blossom (broadleaf, 8.2–9.5 m tall, crown 6.4–7.4 m); `willow` Weeping willow (broadleaf, 10–12.4 m tall, crown 5.7–6.6 m); `olive` Olive (broadleaf, 8.6–9.6 m tall, crown 4.8–6.9 m); `baobab` Baobab (broadleaf, 14.1–19.1 m tall, crown 3.5–5.7 m); `eucalyptus` Eucalyptus (broadleaf, 19.7–26 m tall, crown 5.4–7.8 m); `plane` Plane tree (broadleaf, 18.4–26.4 m tall, crown 7.5–10.7 m); `zelkova` Zelkova (broadleaf, 16.2–20.2 m tall, crown 6.7–9.5 m); `camphor` Camphor tree (broadleaf, 12.3–16.1 m tall, crown 9.5–12.2 m); `hackberry` Hackberry (broadleaf, 14.6–17.5 m tall, crown 4.8–7.9 m); `chestnut` Sweet chestnut (broadleaf, 14.8–20.4 m tall, crown 7.8–9.3 m); `beech` Beech (broadleaf, 18–24.3 m tall, crown 6.6–9.5 m); `alder` Alder (broadleaf, 12.9–15.1 m tall, crown 4–6.1 m); `feverTree` Fever tree (broadleaf, 17.6–21.9 m tall, crown 9.4–11.1 m); `blueGum` Blue gum (broadleaf, 22.1–29.1 m tall, crown 6.8–9.5 m); `dead` Dead tree (broadleaf, 9.1–13.6 m tall, crown 3.2–5.1 m).

### Animals

Put as herds (format.md, Animals): `elephant` (2–4 in a herd, walking up to 150 m, 4.4 m long); `horse` (2–5 in a herd, walking up to 150 m, 2.67 m long); `cow` (3–6 in a herd, walking up to 80 m, 2.67 m long); `sheep` (3–7 in a herd, walking up to 70 m, 1.04 m long); `dog` (1–2 in a herd, walking up to 140 m, 1 m long); `cat` (1 in a herd, walking up to 60 m, 0.59 m long); `goose` (3–6 in a herd, walking up to 50 m, 0.8 m long); `chicken` (3–6 in a herd, walking up to 30 m, 0.44 m long); `tyrannosaurus` (1–2 in a herd, walking up to 200 m, 11.9 m long); `triceratops` (2–5 in a herd, walking up to 150 m, 8.48 m long); `stegosaurus` (1–3 in a herd, walking up to 120 m, 8.98 m long); `apatosaurus` (2–5 in a herd, walking up to 200 m, 21.97 m long); `parasaurolophus` (3–8 in a herd, walking up to 150 m, 9.5 m long); `velociraptor` (3–6 in a herd, walking up to 120 m, 2 m long); `zombie` (1–6 in a herd, walking up to 60 m, 1.8 m long).

### Starter materials

Up to three of each subcategory of the bank (3450 in all in the catalog):

- `masonry/brick/red-brick` — Red Brick, 1.4 × 1.4 m a tile, #8f6852
- `masonry/brick/red-brick-03` — Red Brick 03, 1 × 1 m a tile, #6b564e
- `masonry/brick/brick-4` — Brick 4, 0.5 × 0.5 m a tile, #977252
- `masonry/stone-blocks/rustic-stone-wall-02` — Rustic Stone Wall 02, 1.5 × 1.5 m a tile, #88765d
- `masonry/stone-blocks/stone-wall` — Stone Wall, 2 × 2 m a tile, #a3947c
- `masonry/stone-blocks/castle-wall-slates` — Castle Wall Slates, 2.5 × 2.5 m a tile, #8d8169
- `masonry/rubble/rock-wall-02` — Rock Wall 02, 2 × 2 m a tile, #5a4f37
- `masonry/rubble/rock-wall-13` — Rock Wall 13, 2 × 2 m a tile, #4f463d
- `masonry/rubble/rock-wall-10` — Rock Wall 10, 1.8 × 1.8 m a tile, #503c27
- `plaster/concrete/concrete-layers-02` — Concrete Layers 02, 2 × 2 m a tile, #7d7b74
- `plaster/concrete/concrete-wall-003` — Concrete Wall 003, 3 × 3 m a tile, #d0bba1
- `plaster/concrete/concrete-floor-01` — Concrete Floor 01, 2 × 2 m a tile, #776c59
- `plaster/plaster/beige-wall-001` — Beige Wall 001, 3 × 3 m a tile, #9e8c78
- `plaster/plaster/grey-plaster` — Grey Plaster, 1 × 1 m a tile, #8c8775
- `plaster/plaster/plastered-wall` — Plastered Wall, 2 × 2 m a tile, #b0a99c
- `plaster/wallpaper/wallpaper-001a` — Wallpaper 001 A, 1 × 1 m a tile, #e0e0dc
- `plaster/wallpaper/wallpaper-002c` — Wallpaper 002 C, 1 × 1 m a tile, #b5b4aa
- `plaster/wallpaper/wallpaper-002b` — Wallpaper 002 B, 1 × 1 m a tile, #dadbd6
- `plaster/ceiling/wood-ceiling-coffers-001` — Wood Ceiling Coffers 001, 2 × 2 m a tile, #615e3d
- `plaster/ceiling/wood-ceiling-coffers-003` — Wood Ceiling Coffers 003, 2.4 × 2.4 m a tile, #4e717a
- `plaster/ceiling/wood-ceiling-coffers-004` — Wood Ceiling Coffers 004, 2.4 × 2.4 m a tile, #4a382f
- `wood/planks/wood-table-worn` — Wood Table Worn, 0.55 × 0.55 m a tile, #533016
- `wood/planks/brown-planks-03` — Brown Planks 03, 1 × 1 m a tile, #6d655b
- `wood/planks/wood-planks-dirt` — Wood Planks Dirt, 2 × 2 m a tile, #755c46
- `wood/floor/laminate-floor-02` — Laminate Floor 02, 1.7 × 1.7 m a tile, #9b8164
- `wood/floor/weathered-brown-planks` — Weathered Brown Planks, 1.8 × 1.8 m a tile, #604d3a
- `wood/floor/wood-floor` — Wood Floor, 1.7 × 1.7 m a tile, #806042
- `wood/panel/plywood` — Plywood, 0.5 × 0.5 m a tile, #7e6240
- `wood/panel/oak-veneer-01` — Oak Veneer 01, 1.83 × 1.83 m a tile, #a17f58
- `wood/panel/rosewood-veneer-1` — Rosewood Veneer1, 2.43 × 2.43 m a tile, #6e3310
- `wood/siding/wood-siding-006` — Wood Siding 006, 2 × 2 m a tile, #4c3b31
- `wood/siding/wood-siding-001` — Wood Siding 001, 2 × 2 m a tile, #38291f
- `wood/siding/wood-siding-011` — Wood Siding 011, 1.4 × 1.4 m a tile, #655a4e
- `wood/painted/white-painted-boards` — White painted boards, 3 × 1.2 m a tile, #e3e3e0
- `wood/painted/painted-wood-008c` — Painted Wood 008 C, 1.5 × 1.5 m a tile, #5e4a2f
- `wood/painted/painted-wood-003` — Painted Wood 003, 1.5 × 1.5 m a tile, #bb160a
- `wood/logs/bark-brown-02` — Bark Brown 02, 1 × 1 m a tile, #615844
- `wood/logs/bark-brown-01` — Bark Brown 01, 1 × 1 m a tile, #75603a
- `wood/logs/bark-willow` — Bark Willow, 1 × 1 m a tile, #42372b
- `wood/stylized/wood-floor-010-3dtextures` — Wood Floor 010 (3DTextures.me), 2.24 × 2.24 m a tile, #cda363
- `wood/stylized/wood-herringbone-tiles-004` — Wood Herringbone Tiles 004, 1.6 × 1.6 m a tile, #562b07
- `metal/bare/container-side` — Container Side, 1.94 × 1.94 m a tile, #5c8950
- `metal/bare/worn-shutter` — Worn Shutter, 1.37 × 1.37 m a tile, #423d37
- `metal/bare/metal-049a` — Metal 049 A, 1 × 1 m a tile, #fcfbf6
- `metal/sheet/metal-plate` — Metal Plate, 0.5 × 0.5 m a tile, #3e341d
- `metal/sheet/blue-metal-plate` — Blue Metal Plate, 2.5 × 2.5 m a tile, #2a3f4d
- `metal/sheet/diamond-plate-009` — Diamond Plate 009, 1 × 1 m a tile, #6f6356
- `metal/corrugated/factory-wall` — Factory Wall, 3 × 3 m a tile, #62774d
- `metal/corrugated/corrugated-iron` — Corrugated Iron, 1.12 × 1.12 m a tile, #aab3af
- `metal/corrugated/corrugated-iron-02` — Corrugated Iron 02, 2.7 × 2.7 m a tile, #595951
- `metal/rusted/green-metal-rust` — Green Metal Rust, 1 × 1 m a tile, #3f4d34
- `metal/rusted/rust-coarse-01` — Rust Coarse 01, 2.2 × 2.2 m a tile, #643b21
- `metal/rusted/rusty-metal-02` — Rusty Metal 02, 1 × 1 m a tile, #ac9164
- `metal/painted/hazard-stripes` — Hazard stripes, painted yellow and black, 0.4 × 0.4 m a tile, #ad8f1b
- `metal/painted/painted-metal-shutter` — Painted Metal Shutter, 2 × 2 m a tile, #7f8486
- `metal/painted/metal-027` — Metal 027, 1 × 1 m a tile, #2e2d35
- `roofing/tiles/roof-09` — Roof 09, 4 × 4 m a tile, #897663
- `roofing/tiles/ceramic-roof-01` — Ceramic Roof 01, 3.5 × 3.5 m a tile, #927855
- `roofing/tiles/grey-roof-tiles-02` — Grey Roof Tiles 02, 1.5 × 1.5 m a tile, #787b79
- `roofing/slate/roof-slates-03` — Roof Slates 03, 3 × 3 m a tile, #717069
- `roofing/slate/roof-slates-02` — Roof Slates 02, 3 × 3 m a tile, #918776
- `roofing/slate/red-slate-roof-tiles-01` — Red Slate Roof Tiles 01, 2.5 × 2.5 m a tile, #9a916f
- `roofing/thatch/thatch-roof-angled` — Thatch Roof Angled, 0.54 × 0.54 m a tile, #55514a
- `roofing/thatch/reed-roof-04` — Reed Roof 04, 2.5 × 2.5 m a tile, #9d8868
- `roofing/thatch/reed-roof-03` — Reed Roof 03, 2.5 × 2.5 m a tile, #8c785d
- `roofing/solar/solar-panel-002` — Solar Panel 002, 1.3 × 1.3 m a tile, #3f5a72
- `roofing/solar/solar-panel-001` — Solar Panel 001, 1.3 × 1.3 m a tile, #3f5a71
- `roofing/solar/solar-panel-004` — Solar Panel 004, 1.3 × 1.3 m a tile, #324352
- `paving/tiles/floor-tiles-06` — Floor Tiles 06, 3 × 3 m a tile, #7c726d
- `paving/tiles/tiled-floor-001` — Tiled Floor 001, 1.5 × 1.5 m a tile, #725c4a
- `paving/tiles/square-floor` — Square Floor, 2 × 2 m a tile, #474746
- `paving/stone/marble-01` — Marble 01, 1.5 × 1.5 m a tile, #b19d7a
- `paving/stone/granite-tile` — Granite Tile, 2.3 × 2.3 m a tile, #4e4e4e
- `paving/stone/granite-tile-04` — Granite Tile 04, 2 × 2 m a tile, #716556
- `paving/cobblestone/cobblestone-floor-04` — Cobblestone Floor 04, 1.5 × 1.5 m a tile, #8f826a
- `paving/cobblestone/grassy-cobblestone` — Grassy Cobblestone, 2 × 2 m a tile, #7a6852
- `paving/cobblestone/cobblestone-floor-08` — Cobblestone Floor 08, 2 × 2 m a tile, #948e82
- `paving/pavers/gravel-embedded-concrete` — Gravel Embedded Concrete, 2 × 2 m a tile, #958f84
- `paving/pavers/gravel-concrete-03` — Gravel Concrete 03, 2.1 × 2.1 m a tile, #5a5a53
- `paving/pavers/rock-tile-floor` — Rock Tile Floor, 1.96 × 1.96 m a tile, #948f84
- `paving/asphalt/asphalt-01` — Asphalt 01, 2.08 × 2.08 m a tile, #595147
- `paving/asphalt/asphalt-02` — Asphalt 02, 3 × 3 m a tile, #5b5a55
- `paving/asphalt/aerial-asphalt-01` — Aerial Asphalt 01, 30 × 30 m a tile, #666267
- `paving/roads/road-007-mouth` — Road 007, a crossing's mouth: stripes, a stop line and an arrow, 7.5 × 7.5 m a tile, #848481
- `paving/roads/road-007-mouth-in` — Road 007 one way in: stripes, a stop line across it, an arrow a lane, 7.5 × 7.5 m a tile, #898986
- `paving/roads/road-007-mouth-out` — Road 007 one way out: a crossing's stripes, 7.5 × 7.5 m a tile, #7c7c7a
- `paving/stylized/sandbox-grid` — Sandbox grid, 10 m ruled in metres, circles of 4 to 10 m, 10 × 10 m a tile, #c5c9ce
- `paving/stylized/cobblestone-irregular-floor-001` — Cobblestone Irregular Floor 001, 2 × 2 m a tile, #4c4749
- `paving/stylized/stone-floor-007` — Stone Floor 007, 2.4 × 2.4 m a tile, #a3a2a1
- `ground/soil/brown-mud-dry` — Brown Mud Dry, 1.3 × 1.3 m a tile, #745c3f
- `ground/soil/brown-mud-02` — Brown Mud 02, 1.3 × 1.3 m a tile, #4e4538
- `ground/soil/mud-cracked-dry-03` — Mud Cracked Dry 03, 1.5 × 1.5 m a tile, #cfaa82
- `ground/sand/sand-01` — Sand 01, 1.5 × 1.5 m a tile, #a69670
- `ground/sand/sand-03` — Sand 03, 2 × 2 m a tile, #6c604f
- `ground/sand/forrest-sand-01` — Forest Sand 01, 2 × 2 m a tile, #816c58
- `ground/gravel/gravel-stones` — Gravel Stones, 2 × 2 m a tile, #4f4f4d
- `ground/gravel/gravel-floor-02` — Gravel Floor 02, 2 × 2 m a tile, #aaa79c
- `ground/gravel/rocky-gravel` — Rocky Gravel, 1.81 × 1.81 m a tile, #694526
- `ground/grass/leafy-grass` — Leafy Grass, 2 × 2 m a tile, #97845a
- `ground/grass/sparse-grass` — Sparse Grass, 2 × 2 m a tile, #4f3e16
- `ground/grass/grass-path-2` — Grass Path 2, 1 × 1 m a tile, #8f8265
- `ground/rock/rock-face-03` — Rock Face 03, 2.7 × 2.7 m a tile, #846a51
- `ground/rock/rock-boulder-dry` — Rock Boulder Dry, 1.8 × 1.8 m a tile, #a99d8e
- `ground/rock/rock-01` — Rock 01, 1.5 × 1.5 m a tile, #756b5d
- `ground/snow/snow-01` — Snow 01, 2 × 2 m a tile, #b9b7b6
- `ground/snow/snow-02` — Snow 02, 2 × 2 m a tile, #a5a5a7
- `ground/snow/snow-03` — Snow 03, 2 × 2 m a tile, #a19f9b
- `ground/leaves/forest-leaves-04` — Forest Leaves 04, 1.5 × 1.5 m a tile, #83613d
- `ground/leaves/forest-leaves-03` — Forest Leaves 03, 2.3 × 2.3 m a tile, #463821
- `ground/leaves/forest-leaves-02` — Forest Leaves 02, 3.001 × 3.001 m a tile, #90723d
- `fabric/cloth/fabric-pattern-07` — Fabric Pattern 07, 0.4 × 0.4 m a tile, #9c665e
- `fabric/cloth/fabric-pattern-05` — Fabric Pattern 05, 0.5 × 0.5 m a tile, #929481
- `fabric/cloth/velour-velvet` — Velour Velvet, 0.284 × 0.273 m a tile, #ad2e47
- `fabric/carpet/dirty-carpet` — Dirty Carpet, 0.6 × 0.6 m a tile, #353026
- `fabric/carpet/carpet-016` — Beige wool carpet, 1.7 × 1.7 m a tile, #bcb093
- `fabric/carpet/carpet-012` — Dark blue carpet, 1 × 1 m a tile, #353b49
- `fabric/leather/leather-red-02` — Leather Red 02, 0.6 × 0.6 m a tile, #4f2d1b
- `fabric/leather/brown-leather` — Brown Leather, 0.4 × 0.4 m a tile, #512e10
- `fabric/leather/leather-white` — Leather White, 0.3 × 0.3 m a tile, #959380
- `fabric/wicker/wicker-013` — Bamboo weave, 0.5 × 0.5 m a tile, #b07d3f
- `fabric/wicker/bamboo-weave-001` — Bamboo Weave 001, 0.6 × 0.6 m a tile, #e5b678
- `fabric/wicker/wood-wicker-002` — Wood Wicker 002, 0.6 × 0.6 m a tile, #80563c
- `fabric/patterned/fabric-0001` — Camouflage Pattern Vinyl Fabric, 0.5 × 0.5 m a tile, #5e5842
- `fabric/patterned/fabric-0003` — Scottish Checkered Pattern Fabric Texture, 0.5 × 0.5 m a tile, #a65356
- `fabric/patterned/fabric-005-3dtextures` — Fabric 005 (3DTextures.me), 0.5 × 0.5 m a tile, #433a3a
- `fabric/upholstery/fabric-0015` — Red Tufted Leather Texture for Sofas and Chairs, 0.5 × 0.5 m a tile, #b22612
- `fabric/upholstery/fabric-0017` — Red Worn Sofa Leather Texture with Nails, 0.5 × 0.5 m a tile, #51211f
- `fabric/upholstery/fabric-0020` — Padded Coat and Jacket Texture, 0.5 × 0.5 m a tile, #f1f2f2
- `fabric/lace/fabric-lace-004` — Fabric Lace 004, 0.3 × 0.3 m a tile, #2f2f2f, cut-out
- `fabric/lace/fabric-lace-005` — Fabric Lace 005, 0.3 × 0.3 m a tile, #941200, cut-out
- `fabric/lace/fabric-lace-007` — Fabric Lace 007, 0.3 × 0.3 m a tile, #000000, cut-out
- `fabric/stylized/fabric-quilt-002` — Fabric Quilt 002, 0.5 × 0.5 m a tile, #a7a7a7
- `openwork/fence/fence-007a` — Metal grate fence, 0.95 × 0.95 m a tile, #a1a3a5, cut-out
- `openwork/fence/fence-008a` — Large metal grate fence, 1.9 × 1.9 m a tile, #000000, cut-out
- `openwork/fence/fence-003` — Wire mesh fence, 2 × 2 m a tile, #000000, cut-out
- `openwork/grate/metal-walkway-010` — Metal walkway grid, 1 × 1 m a tile, #313038, cut-out
- `openwork/grate/metal-walkway-013` — Fine metal walkway grid, 1 × 1 m a tile, #302f37, cut-out
- `openwork/grate/metal-walkway-011` — Metal Walkway 011, 1 × 1 m a tile, #35353c, cut-out
- `openwork/net/net-001a` — Net 001 A, 1.3 × 1.3 m a tile, #000000, cut-out
- `openwork/net/chainmail-001` — Chainmail 001, 0.3 × 0.3 m a tile, #555657, cut-out
- `openwork/net/net-002b` — Net 002 B, 1.3 × 1.3 m a tile, #6f6549, cut-out
- `openwork/plants/iron-railing-flower-boxes-ivy` — Wrought-iron railing on a stone ledge, ivy climbing its bars, white boxes of pink and purple flowers, 3.9 × 1.17 m a tile, #9f9a89, cut-out
- `openwork/plants/iron-railing-flowers-ivy` — Wrought-iron railing on a stone ledge, ivy climbing its bars, flowers along its foot, 5.6 × 1.17 m a tile, #7f7a60, cut-out
- `openwork/plants/hanging-ivy` — Ivy hanging down a wall, thick at its top, thinning to its foot, 2.4 × 5 m a tile, #3e622f, cut-out
- `facade/facade/tudor-timber-frame-brick-grass` — Tudor wall: dark timber posts and beams, brick between them, plaster panels braced at the top, grass at its foot, 10 × 5 m a tile, #7d6750
- `facade/facade/tudor-timber-frame-plaster-leaded-window` — Tudor wall: dark timber frame, cream plaster panels, a leaded window of two lights in its middle, 6.8 × 7.3 m a tile, #8f836d
- `facade/facade/cream-wallpaper-lace-window-balustrade` — Cream wallpaper between wooden bands, a window with a lace curtain over a turned wooden balustrade, 4.8 × 4.4 m a tile, #c4b29e
- `facade/stylized/others-0021` — Office Building Facade Texture, 24 × 24 m a tile, #7f828d
- `facade/stylized/others-0022` — Office Building Facade Texture, 33 × 33 m a tile, #91877d
- `facade/stylized/others-0025` — Old Office Building Facade, 19.2 × 19.2 m a tile, #a2a29d
- `synthetic/plastic/plastic-013a` — Plastic 013 A, 1 × 1 m a tile, #edeae9
- `synthetic/plastic/plastic-010` — Plastic 010, 1 × 1 m a tile, #a3a7ac
- `synthetic/plastic/plastic-006` — Plastic 006, 1 × 1 m a tile, #07070a
- `synthetic/rubber/rubber-004` — Rubber 004, 0.75 × 0.75 m a tile, #2a2c31
- `synthetic/rubber/rubber-001` — Rubber 001, 0.75 × 0.75 m a tile, #1b1d1e
- `synthetic/rubber/rubber-002` — Rubber 002, 0.75 × 0.75 m a tile, #212a2e
- `synthetic/foam/acoustic-foam-001` — Acoustic Foam 001, 1 × 1 m a tile, #1d1d1d
- `synthetic/foam/acoustic-foam-002` — Acoustic Foam 002, 1 × 1 m a tile, #1d1d1d
- `synthetic/foam/styrofoam-005` — Styrofoam 005, 1 × 1 m a tile, #b6b7ba
- `synthetic/tech/chip-005` — Chip 005, 0.5 × 0.5 m a tile, #383137
- `synthetic/tech/chip-006` — Chip 006, 0.5 × 0.5 m a tile, #616a63
- `synthetic/tech/chip-002` — Chip 002, 0.5 × 0.5 m a tile, #7f6e6e
- `paper/paper/paper-002` — Paper 002, 0.5 × 0.5 m a tile, #c3b9b3
- `paper/paper/paper-006` — Paper 006, 0.5 × 0.5 m a tile, #a58768
- `paper/paper/paper-005` — Paper 005, 0.5 × 0.5 m a tile, #c9a879
- `paper/cardboard/cardboard-004` — Cardboard 004, 1 × 1 m a tile, #b98f4d
- `paper/cardboard/cardboard-001` — Cardboard 001, 1 × 1 m a tile, #b08e58
- `paper/cardboard/cardboard-003` — Cardboard 003, 1 × 1 m a tile, #b99050
- `paper/cork/cork-001` — Cork 001, 1 × 1 m a tile, #c08268
- `paper/cork/cork-004` — Cork 004, 1 × 1 m a tile, #aa703d
- `paper/cork/cork-003` — Cork 003, 1 × 1 m a tile, #c2834a
- `glass/clear/float` — Float glass, 1 × 1 m a tile, #e2ecea, see-through
- `glass/clear/old` — Old cylinder glass, 0.6 × 0.6 m a tile, #d0e4d2, see-through
- `glass/clear/bronze` — Bronze tinted glass, 1 × 1 m a tile, #967456, see-through
- `glass/textured/frosted` — Frosted glass, 0.5 × 0.5 m a tile, #ecf0f2, see-through
- `glass/textured/hammered` — Hammered glass, 0.3 × 0.3 m a tile, #e4ecec, see-through
- `glass/leaded/diamond-quarries` — Leaded diamond panes, 0.3 × 0.42 m a tile, #c4d5c4, see-through
- `glass/leaded/square-quarries` — Leaded square panes, 0.6 × 0.6 m a tile, #c7d6c9, see-through
- `glass/leaded/stained` — Stained glass, 0.6 × 0.6 m a tile, #9c776a, see-through
- `glass/glazing/glass-window-002` — Glass Window 002, 1.5 × 1.5 m a tile, #93a5ab, see-through
- `glass/glazing/glass-window-005` — Glass Window 005, 2 × 2 m a tile, #4f5056, see-through
- `glass/blocks/glass-blocks-001a` — Glass Blocks 001a, 1.6 × 1.6 m a tile, #b9c5bb
- `effects/water/calm` — Calm water, 4 × 4 m a tile, #183e46, see-through, moves
- `effects/water/rippled` — Rippled water, 4 × 4 m a tile, #183e46, see-through, moves
- `effects/lava/lava-001` — Lava crust, 3 × 3 m a tile, #54393c, glows, moves
- `effects/lava/lava-004` — Molten lava, 3 × 3 m a tile, #b04730, glows, moves
- `effects/lava/lava-005` — Lava 005, 3 × 3 m a tile, #84423d, glows, moves
- `effects/portal/event-horizon` — Event horizon, 5 × 5 m a tile, #3563a9, glows, moves
- `effects/mirror/silvered` — Mirror, silvered, 1 × 1 m a tile, #f3f5f4, mirrors
- `effects/mirror/antique` — Antique mirror, foxed and hazed, 1 × 1 m a tile, #dedcd3, mirrors
- `images/paintings/a-cottage-in-the-woods` — A Cottage in the Woods — Meindert Hobbema, c. 1662, 1.114 × 0.84 m a tile, #716f67
- `images/paintings/portrait-of-a-couple` — Portrait of a Couple — Northern Italy, late 16th century, c. 1580–88, 1.405 × 0.998 m a tile, #4e473a
- `images/paintings/portrait-of-a-man` — Portrait of a Man — Bartolomeo Veneto, c. 1510s, 0.292 × 0.394 m a tile, #555459
- `images/textiles/dianas-return-from-the-chase` — Diana's Return from the Chase (from Set of Ovid's Metamorphoses) — Gobelins Manufactory, 1704–1731, 3.26 × 3.225 m a tile, #6e5c45
- `images/textiles/dido-and-aeneas-seek-shelter-from-a-storm` — Dido and Aeneas seek shelter from a storm — Giovanni Francesco Romanelli, 1679, 4.188 × 4.164 m a tile, #756a44
- `images/textiles/peacock-and-dragon` — Peacock and Dragon  — William Morris, 1878, 1.747 × 2.066 m a tile, #8a7359
- `images/ceramics/footed-dish-soucoupe-a-pied` — Footed Dish (soucoupe à pied) — Sèvres Porcelain Factory, 1786, 0.224 × 0.224 m a tile, #736f6d
- `images/ceramics/delftware-plate-bristol` — Plate — Bristol Porcelain Factory, mid-1700s, 0.264 × 0.264 m a tile, #6e7677
- `images/ceramics/dish-depicting-the-expulsion` — Dish Depicting the Expulsion — France, Lyon, late 1500s, 0.235 × 0.235 m a tile, #8e8870
- `images/glass/two-windows-depicting-the-annunciation-and-adora` — Two Windows Depicting the Annunciation and Adoration of the Magi — Austria, Styria, 15th century, c. 1410–20, 0.49 × 0.72 m a tile, #625e58
- `images/glass/stained-glass-panel-with-male-donor` — Stained Glass Panel with Male Donor — France, c. 1480, 0.435 × 1.56 m a tile, #b4b4b1
- `images/glass/saint-george` — Saint George — England, 15th century, c. 1440–1450, 0.311 × 0.34 m a tile, #b1aca2
- `images/signs/ground-floor-sign` — Sign, «GROUND FLOOR», 0.5 × 0.47 m a tile, #ebebe8
- `images/signs/1st-floor-sign` — Sign, «1ST FLOOR», 0.5 × 0.47 m a tile, #eaeae7
- `images/signs/2nd-floor-sign` — Sign, «2ND FLOOR», 0.5 × 0.47 m a tile, #eaeae7
- `images/objects/rocker-switch` — Rocker switch, up and down, 0.09 × 0.09 m a tile, #e7e7e4
- `images/objects/control-screen` — Control screen, a ring and lit bars, 0.5 × 0.5 m a tile, #4b341e
- `images/objects/cast-iron-fireplace` — Cast-iron fireplace, arched, 1.2 × 1.2 m a tile, #29282e
