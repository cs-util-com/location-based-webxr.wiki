<!--
blog-meta
status: draft
date: 2026-08-20
slug: correcting-anchors-while-nobody-is-looking
description: createGpsAnchor defers small corrections until content is off-screen — and knows when deferring would be dishonest.
tags: ar, gps, ux, three.js
-->

# Correcting anchors while nobody is looking

An estimator that improves has to express improvements somewhere. In AR, the
place it usually expresses them is the one thing the user is staring at.

`createGpsAnchor` exists to route that improvement somewhere less rude.

## The problem in one sentence

Every refinement of the GPS↔AR alignment moves world-anchored content
slightly — and a small movement is far more noticeable when it happens to an
object in the centre of the screen than when it happens to one behind the
user's shoulder.

## What the anchor does

**It bootstraps from a median, not a mean.** When an anchor is created from
live GPS, the initial coordinate comes from the median of a handful of
samples. Multipath produces outliers that are large and one-sided; a mean
follows them and a median mostly does not. This single choice removes a class
of "why is my anchor ten metres into the river" bugs.

**It keeps the object positioned from its GPS target.** The object's job is
to sit at its coordinate, converted through the current alignment, inside the
AR world group. It is not given a fixed local position that then has to be
patched — the position is derived, so a better alignment produces a better
position for free.

**It defers small corrections until the object is off-screen.** This is the
part with taste in it. If the alignment shifts a little while the user is
looking straight at the marker, applying it now yields a visible twitch on the
object under maximum scrutiny. Holding the correction until the object leaves
the frustum, then applying it, means the user never sees a correction at all —
they look away, they look back, it is right.

**It applies large corrections regardless.** The deferral has a limit, and the
limit is what keeps the feature honest. If alignment has drifted far enough
that the content would otherwise sit in a genuinely stale spot, the correction
happens whether the user is watching or not. Content that is smoothly,
confidently ten metres wrong is worse than content that visibly moved once.

## Why "off-screen" and not "faded"

Alternatives exist. You could cross-fade the object between positions, or move
it slowly enough to sit under the motion-detection threshold.

Both fight human vision, which is extremely good at detecting motion and
change, especially in peripheral vision and especially for things that should
be part of the world. A slow drift reads as "the world is unstable", which is
precisely the impression this project exists to avoid. Not rendering the
correction at all is strictly better than rendering it subtly.

## Choosing this or not choosing it

Not every object should be a GPS anchor. The framework distinguishes
deliberately:

- **Session-local objects** live in the AR scene and stay at the same 3D
  position for the session, untouched by alignment updates. Perfect for
  content the user creates live — a 3D trail of the path they walked, a
  temporary marker, something they positioned by hand. These are *supposed*
  to be where the user put them, not where GPS thinks they should be.
- **GPS anchors** are for content that must survive a reload, be shared with
  another device, or be replayed later. The coordinate is the source of truth
  and the local position is derived from it.

The mistake is to make everything an anchor. A hand-placed decoration that
gets nudged by an alignment correction has been *corrected away from where the
user deliberately put it* — technically more accurate, experientially wrong.

## The general lesson

The interesting design question in interactive systems is rarely "how do we
compute the correct value". It is "when is the user allowed to see us change
our mind". Deferring a correction until it is unobservable, while refusing to
defer one that is large enough to matter, is a decent template for that
question well beyond AR.
