<!--
blog-meta
status: draft
date: 2026-08-20
slug: osm-to-an-h3-affordance-index
description: "Can I spawn a virtual object here?" is not a question a map tile answers. Score the world into hexagons and it is.
tags: openstreetmap, h3, spatial-index, ar
-->

# OSM → an H3 affordance index

A location-based AR app repeatedly needs to know: **can something happen
here?** Is this a place a person can stand, is it walkable, can I put a virtual
object at this spot without placing it in a canal or on a motorway? A map
answers "what is here". These questions are about *affordances*, and they are
what game logic consumes.

The OSM package in this repository answers them by interpreting OpenStreetMap
data once and storing the result per hexagonal cell, so each question becomes a
lookup.

## Why raw OSM does not answer it

OpenStreetMap is extraordinarily rich and shaped for cartography and routing.
Asking it "can I spawn here" means, every time, re-deriving an answer from
tags: is this polygon a park or a car park, is this way a footpath or a
motorway, is that a building footprint or a courtyard, does this fence enclose
something.

Doing that per query, per frame, per object placement, is both slow and
inconsistent: different call sites end up with slightly different notions of
"walkable", and the divergence is invisible until something spawns in a
hedge.

## Interpret once, then look up

1. **Fetch** raw OSM data around the user.
2. **Index it per H3 cell.** H3 is a hexagonal hierarchical grid: every cell
   has a stable identifier, uniform-ish area, and a parent at every coarser
   resolution.
3. **Score each cell** against a pluggable rule table that maps OSM features to
   affordances.
4. **Query the index:** a cell identifier in, a set of scores out.

The definition of "walkable" then lives in exactly one place, where it can be
argued about and changed deliberately.

## Why hexagons, and why H3 specifically

In a square grid a cell has eight neighbours at two different distances, so
"adjacent" is ambiguous and anything that propagates across the grid inherits
the ambiguity. Hexagons have six neighbours, all equidistant, so neighbour logic
needs no special cases, with one exception: a hexagonal grid cannot tile a
sphere exactly, so H3 contains **twelve pentagons at every resolution**. They
are deliberately positioned over ocean, where almost nobody will meet one, but
code that assumes "always six neighbours" is wrong there.

H3 adds hierarchy, which makes zoom behaviour tractable: a fine cell has a
coarse parent, so a fine-grained index aggregates upward for display or
coarse queries. **To coarsen an H3 cell, ask the library for its parent**; do
not truncate the identifier string. The identifiers are structured bit fields,
not a prefix hierarchy, and a truncated one is an invalid cell, not the parent.

## The rule table

The table is pluggable because "can you play here" is not a fact about the
world. It depends on **your** experience:

- A children's treasure hunt wants to avoid roads entirely and prefers
  enclosed green space.
- A city walking tour wants pavements and plazas and does not care about
  grass.
- An industrial inspection tool wants exactly the areas the others avoid.

The OSM data and the index structure are the same; only the scoring differs.
Because the rules are a table rather than code, a consumer changes the table
instead of forking the interpretation.

## Keeping it a data package

The core of the package has no dependency on Three.js, on the AR framework, or
on the alignment core. Persistence, workers and rendering are injected or left
to the consumer. The one exception is opt-in: a separate entry point,
`osm-h3/three`, turns a built city into three.js objects, and only that entry
loads three.js.

That keeps the core usable in places its authors did not anticipate: a server
pre-computing an index, a worker in a non-AR web app, a test harness with no
rendering at all.

## Where it stops

- **OSM is not complete or uniformly current.** Rural coverage varies, tags
  are inconsistent, and someone's idea of `surface=grass` is not yours.
- **The scoring is a heuristic**, not ground truth. Use it as a prior about
  where content probably belongs ("prefer these cells, avoid those"), not as a
  guarantee about where a person can safely stand. Used as truth, it will
  eventually place something in a river that OSM believes is a footpath.
- **Cell resolution is a trade-off.** Fine cells mean more data and more
  precision; coarse cells mean cheap queries and blurred boundaries.

The [demo](https://gps.csutil.com/osm/) puts the scored grid beside the same
features drawn in 3D, so a disagreement between the two panes is geometry
rather than data. Hovering a cell shows the OSM elements that produced its
score, each linked back to the map. That turns "that looks wrong" into "that is
wrong, because of this way".
