# Rust Builds: rules for every build

Read this before touching any build. These rules were settled while making Everfrost and apply to every new base.

## What this repo is
- A static site of step by step 3D Rust base guides, live at https://calebhnatiw.github.io/Rust/ (GitHub Pages, served from `main`, `.nojekyll` at the root).
- `index.html` is the home page. Each build is one self-contained page at `builds/<name>/index.html` (three.js model, step strip, manual).
- To add a build: create `builds/<name>/index.html`, add it to the `BUILDS` list in `index.html` (slug, name, by, tags, steps, frags, stone), and add a line to the README's Builds list.
- `builds/everfrost/index.html` is the template and reference. Copy its shape code, step system (`SUB`, `W`, `FLR`, `FFR`, `RAMP`, `DEP`), door tags, jump ups, shape map, turret nests and build check. Change the layout, never rebuild what already exists.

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
- Everfrost Lite (`builds/everfrost-lite`): duo or trio cut of Everfrost. Keeps the star core, 2 floor open core, left and right pods, front combat spawn, 3 external TCs, roof turret nests and peek downs. Drops the back pod, the side combat spawns and the separate shooting floor (floor 4 shoots, roof sits on it). Side external TCs use a 10 piece twig ruler from the star; a high stone wall arc closes the back of the compound. 74 steps, about 69K frags and 33K stone priced.
- Costs on the home card are this model's own priced totals (Whole base tab), not a creator's estimate.
