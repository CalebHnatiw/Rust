# Rust Builds: rules for every build

Read this before touching any build. These rules were settled while making Everfrost and Keystone and apply to every new base. `KNOWLEDGE.md` holds the full base-building knowledge (pieces, costs, roofs, peek downs, compounds, turrets, layout lessons, sources): read it before designing a base.

## What this repo is
- A static site of step by step 3D Rust base guides, live at https://calebhnatiw.github.io/Rust/ (GitHub Pages, served from `main`, `.nojekyll` at the root).
- `index.html` is the home page. Each build is one self-contained page at `builds/<name>/index.html` (three.js model, step strip, manual).
- To add a build: create `builds/<name>/index.html`, add it to the `BUILDS` list in `index.html` (slug, name, by, tags, steps, frags, stone), and add a line to the README's Builds list.
- `builds/everfrost/index.html` holds the engine: shape helpers, step system (`SUB`, `W`, `FLR`, `FFR`, `RAMP`, `DEP`), door tags, jump ups, shape map and build check. Reuse the engine, never rebuild it. Each new base gets its own original layout.

## Step rules
- Max 15 building pieces per step. Deployables (doors, boxes, turrets, TCs) don't count toward the 15.
- The base is sealed after every step: no open wall, floor or roof edge that lets someone walk in between steps.
- The TC goes down early and the first steps seal it in fast.
- Every step lists what to place (numbered on the shape map), doors placed, pieces to destroy, materials for the step and the running total.

## Real Rust proportions and rules
- Squares and triangles are exactly one foundation (3 m) per side with square corners. Triangles are equilateral.
- Nothing overlaps. Every wall sits on a foundation, floor, or the wall below it. Every floor and roof has a wall under it or a floor beside it.
- Stairs need open space above. Ramps only go on squares, never triangles.
- Doors only in doorways, garage doors only in wall frames, hatches and grills only in floor frames. Every deployable stands on a floor.
- Jump ups: a floor frame with a ladder hatch, and 2 large boxes stacked (or a vending machine) right under the hatch.
- Use real build and upgrade costs (the `TWIG`, `UPG` and `DEPCOST` tables in Everfrost).

## The build check
- Every build page runs the built-in check against all the rules above on every step. It must report zero problems before a build is published.

## Publishing
- Commit to `main` and push. GitHub Pages republishes the live site within a minute or two. Open the live page and confirm the new build loads before calling it done.

## Builds so far
- Everfrost: quad, open core, 4 walls to TC, 3 external TCs, combat spawns, turret nests, peek downs. 98 steps, about 140K frags and 90K stone. Based on the Limi Lab tutorial.
- Keystone (`builds/keystone`): original design, not a copy of Everfrost. Its layout code is its own (square keep, `HC` honeycomb sides, `SP` combat spawn, `OUT` outer buildings, gatehouse, compound `RUNS`); only the engine is shared with Everfrost. 4 outer buildings (west, east, back towers and the front gatehouse), each joined to the base by a 2 square corridor, so the whole base is one building on the main TC. 42 steps, about 47K frags and 71K stone priced. Corridors have a door on both sides so you can enter from either yard. Everfrost Lite was dropped at Caleb's request: new builds should be original designs that use Everfrost as knowledge, not as a template to shrink.
- Costs on the home card are this model's own priced totals (Whole base tab), not a creator's estimate.

## Roofs (Rust wiki item pages, Rusthub, Rustafied Building 3.0, building size and roof guides)
- A square roof is one sloped tile over one square. It snaps onto the top edge of a wall (at floor height) and slopes up from that wall, rising a full wall height (about 3 to 3.25 m) at the far edge. A triangle roof is one slanted face that rises from the edge it snaps to and peaks at wall height on the opposite corner. Neither is a pyramid, and two roofs facing each other make a ridge.
- A roof takes the wall socket at its low end: nothing else can sit in that wall slot. Nothing is built inside or on top of a roof.
- Both roof pieces cost the same as a floor: 25 wood twig, then 100 wood, 150 stone or 100 metal fragments to upgrade.
- In the engine, `ROOF(poly,L,tier,{low:edge})` sets the edge it snaps to. Peek down roofs snap on the side nearest you (the roof or door side) and climb outward. Turret nest roofs snap on the outside back wall so the turret shoots out under the high side. Without `low`, the engine picks the full wall edge nearest the base centre. The build check flags any wall placed in a roof's low socket.

## Peek downs (learned from tutorial transcripts: Cosmonatic Films' Javelin, Garrison and Raptor 2.0, Evil Wurst's Retaliator)
- Every section of a base gets peek downs from its roof: the main roof, each wing or honeycomb deck, the combat spawn roof. Put one right above every door to the outside, so door campers are under you.
- Standard pillbox peek: a triangle floor frame snapped onto the roof edge so it hangs over the side, upgraded to sheet metal (it takes rocket splash), with a floor grill to look straight down. Doorway and door on the edge you walk in from. Window frames with metal embrasures on its outside faces. A roof on top so nobody can shoot in from above.
- Leave the edge open in the roof's low wall ring and build the peek there. Build any ladder hatch frames near a peek before the peek, or the peek clips into them.
- Plug any cracks between peeks and walls (siren lights or barricades in game) and use sheet metal floors for stability.

## Compounds (same sources plus Corrosion Hour's grub-proof compound guide, Rustafied, Falcon Rust and the Rust wiki)
- High external stone walls (500 HP, need explosives) flush against each other with no gaps, ending flush on a gatehouse or external TC. Every wall must be inside some TC's building privilege or it decays, so anchor the wall line on external TCs.
- Caleb wants outer buildings connected to the main base (corridors), not detached external TCs behind wide gaps. A connected building can only have the one main TC, and its building privilege then covers the whole wall line. Outer buildings sit in the wall line and stay lower than the high walls, so nobody can build twig off them to clear the wall. Metal barricades on external TC and gatehouse roofs so nobody can stand there.
- Entrance is a gatehouse, not a bare gate: its own TC, airlock (outer double door, inner door), embrasure windows on the outside so you can see door campers, garage door to the yard.
- Ground turrets must be visible and always on in the compound, not shut away behind garage doors (Caleb did not count those). Caleb wants exactly 4: work out which yards the base splits the compound into (connected outer buildings block line of sight between yards) and put one turret per yard, so 180 degree arcs reach both far corners within about 30 m. Put them as deep in the compound as possible (in the corridor square against the base), low, behind chainlink, with a roof over them, so nobody outside the high walls can see or shoot them and the roof turrets and peek downs cover them. Auto turrets scan a 180 degree arc facing the way they were placed, about 30 m. Keep them low, face them into the compound, put them behind garage doors you open with Rust+, and spread them so their arcs overlap at every corner. Turrets shoot through chainlink at full damage, players' bullets and melee do nothing through it.
- Costs: high external stone wall is 4,000 stone (plus 1 sheet metal) for 3 per the Rust wiki, so price it at about 1,334 stone each. High external stone gate is 3,000 stone and 5 gears. Everfrost still prices high walls at the old 500 stone.
