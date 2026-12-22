<!--
blog-meta
status: draft
date: 2026-08-20
slug: correcting-anchors-while-nobody-is-looking
description: createGpsAnchor waits until content is out of view before it moves it to a corrected position, and it makes no exception for large corrections.
tags: ar, gps, ux, three.js
-->

# Correcting anchors while nobody is looking

Every refinement of the alignment between GPS and AR changes where
world-anchored content should be. A small movement is far more noticeable on an
object in the centre of the screen than on one behind the user's shoulder.
`createGpsAnchor` therefore applies an object's correction when the object is
out of view.

## Where the anchor's coordinate comes from

You can give the anchor a coordinate and skip its start-up phase
(`skipBootstrap`). Otherwise it takes a handful of samples (7 by default, one
per second) and uses their **median, not their mean**.

- By default each sample is the object's own world pose, converted to GPS. The
  anchor is pinned to the point where the object was placed, not to the phone,
  and no raw GPS fix enters the samples.
- If you supply a sampler that reads GPS directly, the median protects you.
  Multipath produces outliers that are large and one-sided; a mean chases them,
  a median mostly ignores them.

From then on the coordinate is the source of truth. The object's target
position inside the AR world group (`arWorldGroup`, which also holds the camera)
is derived from the coordinate and the current alignment, so a better alignment
produces a better target without any patching.

## When a correction is applied

In the default mode, `snap-when-offscreen`, the anchor compares the object's
position with its target:

- **Closer than a distance-scaled threshold:** no correction. The threshold is
  about 2 m and grows with the distance from the camera, for example to 4 m for
  an object 10 m away.
- **Further off, object out of view:** applied at once, in one step. The user
  looks away, looks back, and it is right. "Out of view" means that no part of
  the object is visible where it is, and none would be visible where it is
  going.
- **Further off, object in view:** held back, whatever the size.

Three events are exceptions, because they apply a correction in view:

- **The first placement of an anchor created with `skipBootstrap`.** It starts
  at the AR origin, which is effectively inside the user, and would stay there
  until they looked away. The exemption is used up by the first placement and
  never comes back. Anchors that go through the start-up phase are already
  placed at their starting pose and need no exemption.
- **A code lock:** the framework has recognised a printed QR code at a known
  position and cast its votes into the alignment.
- **A tracking reset:** the phone's tracking jumped to a new local frame. For a
  short time after it, corrections above the threshold are applied in view. This
  works only if `enableArWorldGroupAlignment` ran before the anchor was created.

If you would rather be right than smooth, set the mode `snap-every-tick`. It
applies every correction above the threshold at once, in view or not.

## Why a large correction gets no exception

The obvious worry is that holding a correction back leaves the object in a
stale place while the user stares at it, so a large correction should override
the wait. It should not.

A new alignment moves the camera and all content in `arWorldGroup` together, so
nothing in the group moves on screen. The anchor is then off its coordinate by
as much as the alignment changed at that spot. Closing that gap in view would
move this one object against everything around it: a visible jump in the one
place the user is looking.

The price is that an object the user keeps looking at stays off its coordinate,
by the whole correction, until they look away.

## Why "off-screen" and not "faded"

You could cross-fade the object between positions, or move it slowly enough to
stay under the motion-detection threshold. Both work against human vision, which
is extremely good at detecting motion and change, especially in peripheral
vision and for things that should be part of the world. A correction that is not
rendered at all is better than one rendered subtly.

This is an argument against **per-object** easing, where each object drifts on
its own schedule and the eye reads the scene as unstable. It is not an argument
against smoothing the alignment of the whole AR world, where everything shifts
as one rigid piece. The framework does not smooth that either, but an app can
add it above this layer, and the recorder app does so for its live AR view.

## Which objects should be anchors

Not every object: a decoration the user placed by hand should stay where they
put it. [Session-local or GPS-anchored?](https://github.com/cs-util-com/location-based-webxr/wiki/Session-local-or-GPS-anchored)
helps you decide per object.
