# Rust Builds

Step by step 3D build guides for Rust bases. Open the site, pick a build, and follow along piece by piece.

**Live site:** https://calebhnatiw.github.io/Rust/

## Builds
- **Everfrost**, based on the tutorial by Limi Lab (https://www.youtube.com/watch?v=BUWjogmDxTQ). 98 steps, max 15 pieces each.
- **Keystone**, an original design for a duo or trio: 3x3 square keep with the TC in the middle, triangle honeycomb skirt, 2 floor open core, deck with peek downs, back combat spawn, 4 roof turret nests, 2 hexagon external TCs. 29 steps, about 33K frags and 13K stone.

## How it works
Every guide is a single HTML page with a three.js model. Steps show the squares and triangles to place, doors, jump ups, pieces to destroy, materials and upkeep. A built-in check verifies every step against Rust's building rules.

To add a build, put it in `builds/<name>/index.html` and add it to the `BUILDS` list in `index.html`.
