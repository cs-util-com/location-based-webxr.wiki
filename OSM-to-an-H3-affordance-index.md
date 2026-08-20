<!--
blog-meta
status: draft
date: 2026-08-20
slug: osm-to-an-h3-affordance-index
description: "Can I spawn a virtual object here?" is not a question a map tile answers. Score the world into hexagons and it is.
tags: openstreetmap, h3, spatial-index, ar
-->

# OSM → an H3 affordance index

A location-based AR app repeatedly needs an answer to a question maps are not
designed to give: **can something happen here?**

Not "what is here" — a map answers that. But "is this a place a person can
stand", "is this walkable", "can I put a virtual object at this spot without
placing it in a canal or on a motorway". Those are *affordances*, and they are
what game logic actually consumes.

## Why raw OSM does not answer it

OpenStreetMap is extraordinarily rich and shaped for cartography and routing.
Asking it "can I spawn here" means, every time, re-deriving an answer from
tags: is this polygon a park or a car park, is this way a footpath or a
motorway, is that a building footprint or a courtyard, does this fence enclose
something.

Doing that per query, per frame, per object placement, is both slow and
inconsistent — different call sites end up with slightly different notions of
"walkable", and the divergence is invisible until something spawns in a
hedge.

## The shape of the fix

Do the interpretation **once**, at ingest, and store the conclusion in a
spatial index:

1. **Fetch** raw OSM data around the user.
2. **Index it per H3 cell.** H3 is a hexagonal hierarchical grid: every cell
   has a stable identifier, uniform-ish area, and a parent at every coarser
   resolution.
3. **Score each cell** against a pluggable rule table that maps OSM features to
   affordances.
4. **Query the index** — a cell identifier in, a set of scores out.

The result is that "can I spawn here" becomes a lookup rather than a
derivation, and the definition of "walkable" lives in exactly one place where
it can be argued about and changed deliberately.

## Why hexagons, and why H3 specifically

Square grids have an ugly property: a cell has eight neighbours at two
different distances, so "adjacent" is ambiguous and anything that propagates
across the grid inherits the ambiguity. Hexagons have six neighbours, all
equidistant, so neighbour logic stops needing special cases.

With one asterisk, because it will surprise you eventually: a hexagonal grid
cannot tile a sphere exactly, so H3 contains **twelve pentagons at every
resolution**. They are deliberately positioned over ocean, where almost nobody
will meet one — but code that assumes "always six neighbours" is wrong rather
than merely imprecise, and the day it meets a pentagon it will be far from
this decision.

H3 adds hierarchy, which is what makes zoom behaviour tractable: a fine cell
has a coarse parent, so a fine-grained index aggregates upward for display or
coarse queries.

One correction worth passing on, learned here: **coarsening an H3 cell means
asking the library for its parent**, not truncating the identifier string. The
identifiers are structured bit fields, not a prefix hierarchy, and string
truncation produces cells that look plausible and are wrong.

## The rule table is the interesting part

Deliberately pluggable, because "can you play here" is not a fact about the
world — it is a fact about **your** experience:

- A children's treasure hunt wants to avoid roads entirely and prefers
  enclosed green space.
- A city walking tour wants pavements and plazas and does not care about
  grass.
- An industrial inspection tool wants exactly the areas the others avoid.

Same OSM data, same index structure, different scoring. Making the rules a
table rather than code means a consumer changes the table instead of forking
the interpretation.

## Keeping it a data package

The OSM package here has no dependency on Three.js, on the AR framework, or on
the alignment core. Persistence, workers and rendering are all injected or
left to the consumer.

That constraint is worth defending because it keeps the package usable in
places its authors did not anticipate: a server pre-computing an index, a
worker in a non-AR web app, a test harness with no rendering at all. The moment
a data package imports a renderer, it stops being a data package.

## Where it stops

- **OSM is not complete or uniformly current.** Rural coverage varies, tags
  are inconsistent, and someone's idea of `surface=grass` is not yours.
- **The scoring is a heuristic**, not ground truth. It is a prior about where
  content probably belongs, not a guarantee about where a person can safely
  stand.
- **Cell resolution is a real trade.** Fine cells mean more data and more
  precision; coarse cells mean cheap queries and blurred boundaries.

Used as a prior — "prefer these cells, avoid those" — it is genuinely useful.
Used as truth, it will eventually place something in a river that OSM believes
is a footpath.

The [demo](https://gps.csutil.com/osm/) puts the scored grid beside the same features drawn in
3D, so a disagreement between the two panes is geometry rather than data — and
hovering a cell shows the OSM elements that produced its score, each linked
back to the map. That provenance is what turns "that looks wrong" into "that is
wrong, because of this way".
