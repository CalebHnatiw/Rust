# Rust base building knowledge

Everything learned while building Everfrost and Keystone, so any future base starts from it. `CLAUDE.md` holds the short rules; this file holds the full reasoning, numbers and sources. Read both before designing a base.

## What Caleb wants in every base
- Original designs. Use existing tutorial bases as knowledge, never as a template to shrink or copy.
- Research a technique from tutorial videos or their full transcripts before building it into a base.
- Peek downs from the roof of every section of the base.
- A compound around the base. Outer buildings are connected to the main base by corridors, not detached external TCs. Corridors have a door on both sides so you can enter from either yard.
- Exactly 4 ground-level compound turrets. They must be visible in the model and cover every angle of the compound, while staying protected from people outside. Turrets hidden behind closed garage doors did not count for him.
- Roofs drawn and used exactly like real Rust roofs.
- Duo or trio bases have been the target size so far.

## Building pieces and geometry
- Grid: a foundation is 3 m square. Triangles are equilateral, 3 m a side. A wall is 3 m wide and 3 m tall. A half wall is 1.5 m and a low wall is just under 1 m.
- In the engine, 1 unit = 1 foundation = 3 m, and 1 storey = 1 unit of height (`LY(L)`).
- Square plus triangle combos: a 3x3 square keep with triangles on every outer edge and gap triangles between them makes a straight honeycomb row of 5 triangles per side (3 upright, 2 inverted). At each keep corner the two end triangles leave a 150 degree notch.
- A hexagon is 6 triangles around one point (`hexOn` in the engine).

## Real costs (twig to place, then upgrade)
- The tables are `TWIG`, `UPG` and `DEPCOST` in `builds/everfrost/index.html`. Keystone copies them.
- Roofs cost the same as a floor, square and triangle alike: 25 wood twig, then 100 wood, 150 stone or 100 metal fragments.
- High external stone wall: the Rust wiki recipe is 4,000 stone plus 1 sheet metal for 3 walls, so about 1,334 stone each. Keystone uses this. Everfrost still uses the old 500.
- High external stone gate: 3,000 stone and 5 gears.

## Roofs
- A square roof is one sloped tile covering one square. You aim at the top edge of a wall, it snaps on at floor height and slopes up from that wall. The far edge rises a full wall height (about 3 to 3.25 m to the ridge, so about 45 degrees).
- A triangle roof is one slanted face. It rises from the edge it snaps to and peaks at wall height on the opposite corner. It is not a pyramid. It was added in the August 2020 update for roofs above triangle footprints.
- Two roofs facing each other across the base meet in a ridge. Side gaps under a lone roof stay open.
- A roof takes the wall socket at its low end, so that slot holds either a roof or a wall, not both. Nothing is built inside or on top of a roof (there is no roof frame).
- Roofs can connect to foundations, walls and floors.
- Engine: `ROOF(poly, L, tier, {low: edge})` sets the edge the roof snaps to. `roofGeo` draws one sloped tile rising 1 storey. Without `low`, it picks the full wall edge nearest the base centre. The build check flags any wall sitting in a roof's low socket.
- Peek down roofs snap on the side nearest you (the roof or door side) and climb outward. Turret nest roofs snap on the outside back wall, so the turret shoots out under the high side.

## Peek downs
Sources: Cosmonatic Films (Javelin, Garrison 2x2, Raptor 2.0) and Evil Wurst (Retaliator) tutorial transcripts on Corrosion Hour, LevelSkip's wide gap peek guide, Falcon Rust's advanced building guide and RustBases.gg.
- A peek down is a covered spot where you look and shoot straight down at people against your walls. Without them, someone standing against your wall can't be shot without leaving the base.
- Types: inner peek downs over the door path or core, roof peeks, breach peeks over a wall section, offset peeks on a shooting floor, and wide gap peeks (a separate shooting floor across a gap).
- Standard pillbox peek (used in Keystone):
  - A triangle floor frame snapped onto the roof edge, hanging over the side.
  - Upgraded to sheet metal, because it takes rocket splash.
  - A floor grill in the frame to look straight down.
  - A doorway and door on the edge you walk in from.
  - Window frames with metal embrasures on its outside faces.
  - A roof on top, snapped on the near side, so nobody can shoot in from above.
- Put a peek down right above every door to the outside, so door campers are under you.
- Every section's roof gets its own peek downs: the main roof, each wing or honeycomb deck, and the combat spawn roof.
- Leave that edge open in the roof's low wall ring and build the peek there.
- Build any ladder hatch frames near a peek before the peek, or the peek clips into them.
- Plug cracks between peeks and walls (siren lights or barricades in game). Sheet metal frames and floors give the peeks stability, so most survive a raid.
- Low deployables like a small box or campfire inside a peek help you crouch and see out.
- Wide gap peeks: 5 square foundations out, keep the 5th, destroy 4, build a triangle half moon back toward the base. Check the gap with a wall frame and a floor before committing.

## Compounds
Sources: Corrosion Hour's grub-proof compound guide and the base tutorial transcripts above, Rustafied's building guide, Falcon Rust and the Rust wiki.
- High external stone walls have 500 HP and need explosives. Place them flush against each other with no gaps, ending flush on a gatehouse or an outer building.
- Every wall must be inside a TC's building privilege, or it decays and people can build up against it. A TC covers about 16 m out from every connected wall and foundation.
- Keystone uses connected outer buildings (Caleb's choice): each joins the base through a 2 square corridor, so the whole base is one building on the main TC.
  - A connected building can only have that one TC.
  - Upside: its privilege covers the whole wall line.
  - Downside: there's no backup TC. If the main TC is raided, raiders get building rights everywhere.
- Outer buildings sit in the wall line, half in and half out, and stay lower than the high walls so nobody can build twig off them to clear the wall.
- Metal barricades on outer building and gatehouse roofs, and anywhere a grub could stand.
- The entrance is a gatehouse, not a bare gate:
  - an airlock with an outer double door, then an inner door;
  - embrasure windows on the outside faces, so you can see and shoot door campers;
  - high visibility, so there are few places to hide.
- Don't leave valuables in the compound overnight. Keep vehicles behind locked doors or in sight of a turret that can't easily be baited.

## Auto turrets
Sources: the Rust wiki, Corrosion Hour's auto turret page and grub-proof compound guide, the Physgun and Ludo turret guides, and the tutorial transcripts.
- A turret scans a 180 degree arc facing the way it was placed. Range is about 30 m. It needs 10 power, and if power is cut it retracts until power returns.
- Placement matters more than turret count. Spread them out instead of clustering, and make the arcs overlap so attackers can't find a safe spot.
- Avoid blind spots, and don't place turrets where objects block their arc.
- Protect them:
  - put them behind windows, embrasures or chainlink;
  - keep them low to the ground;
  - face them into the compound;
  - make them hard to reach, so attackers are exposed while the turret stays covered.
- Turrets shoot through chainlink at full damage, while players' bullets and melee do 0 through it. Splash damage and fire still hurt them.
- Have other turrets cover your turrets ("one piece protects another").
- Peacekeeper mode only shoots hostile players. Attack All suits deep inside a compound.
- Keystone's method for exactly 4 ground turrets:
  1. Work out which yards the base splits the compound into. Connected outer buildings and corridors block line of sight between yards.
  2. Put 1 turret per yard, in the corridor square against the base, as deep in the compound as possible.
  3. Face each across its yard so the 180 degree arc reaches both far corners within about 30 m (Keystone's farthest point is about 22 m).
  4. Put chainlink in front of each turret and a floor (roof) over it, with roof turrets and peek downs watching it from above.

## Base layout lessons
- Seal the TC first. Keystone's first step is 1 square with 3 walls, the TC door, a floor and the TC: 6 pieces and you're sealed.
- Ring rooms around the TC square give a loop of loot rooms. A honeycomb skirt of triangles adds walls to break before reaching the TC (Keystone has 3 from any side).
- An airlock is outer door, then a small room, then an inner door, so only one door is open at a time.
- Jump ups are a floor frame with a ladder hatch, and 2 large boxes stacked (or a vending machine) under it.
- An open core means a floor left out over a central square for 2 storeys, with railings (half walls) or doors around it to shoot down from.
- Stepped shapes (a lower honeycomb whose roof becomes a deck, with a taller keep) give extra fighting positions and natural peek down spots.
- A combat spawn is a bed room with its own exits, no door into the main base, a shooting room above it and a turret nest on its roof.
- Turret nests on the roof: full walls on the outside edges, chainlink on the inside edges, a roof snapped on the outside wall.
- Max 15 building pieces per guide step. Split anything bigger, for example walls in one step and the roof in the next.

## Engine notes for new builds
- Reuse the engine from `builds/everfrost/index.html`. Keystone's page is generated from it plus its own layout code: the step system, shape map, 3D renderer, costs and build check stay the same.
- The page remembers the viewer's step per build and per version, and opens on the finished base by default.
- Home page links carry `?v=<steps>` so browsers fetch new versions (GitHub Pages caches pages for 10 minutes).
- Run the build check (0 problems) and look at the 3D render before publishing, then check the live page.
