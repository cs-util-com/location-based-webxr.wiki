<!--
blog-meta
status: draft
date: 2026-08-20
slug: from-zero-to-a-gps-anchored-cube
description: The smallest useful location-based AR app: a store, a session, a reticle, and one object that stays where you put it.
tags: tutorial, webxr, three.js, gps
-->

# From zero to a GPS-anchored cube

The smallest end-to-end example in this project does one thing: it starts a
GPS-aligned AR session, tracks real surfaces under the screen centre with a
reticle, and lets you tap to place an object that stays where you put it.

It is deliberately close to the stock three.js `webxr_ar_hittest` example, so
if you have read that, the shape is familiar and only the location-aware parts
are new.

## What you install

```bash
pnpm add gps-plus-slam-app-framework three @zip.js/zip.js h3-js
```

The framework brings the alignment core with it, along with Redux Toolkit and
`gl-matrix`. `three` is a peer dependency so your app owns the version.
Leaflet and Sentry are optional, needed only if you use the map overlay or
error reporting.

## The three moving parts

**A store.** The framework is composable around a Redux store you create:

```ts
import { createSlamAppStore } from 'gps-plus-slam-app-framework/state';
import { NullStorageBackend } from 'gps-plus-slam-app-framework/storage';

const store = createSlamAppStore({ storageBackend: new NullStorageBackend() });
```

`NullStorageBackend` is the right choice while learning — it satisfies the
interface and persists nothing. Swap it later when you want recording.

**A session.** Entering AR needs a support check, three permissions, sensor
watches, and the session itself. Rather than an opinionated button component,
the framework exposes a headless controller with observable state, and your
app renders whatever button it likes over it:

```ts
import { createEnableGpsArController } from 'gps-plus-slam-app-framework/ar';

const controller = createEnableGpsArController(/* … */);
```

This matters more than it looks: it means the framework never owns your UI. It
orchestrates; you render.

**A reticle.** Surface detection uses the WebXR hit-test feature, which the
session must opt into (`features.requestHitTest`). `startHitTestReticle` is
the turnkey driver — it gives you a reticle that tracks the surface under the
screen centre, which is where the user expects to place things.

## The instructive part

The minimal example places **two** objects on tap, and the difference between
them is the entire point of the project:

- One is an ordinary object dropped into the scene — an uncompensated
  "floater". It sits in the AR session's local coordinate frame.
- The other is created through `createGpsAnchor`, which ties it to a GPS
  coordinate and keeps it positioned from that coordinate as the alignment
  refines.

Place both, then walk twenty metres and look back. Early in a session, before
the alignment has evidence, they sit close together. As you walk, the anchored
one gets corrected toward where it actually belongs while the floater stays
wherever the local frame happened to think it was. Watching the gap open is
considerably more convincing than reading about it.

## Where content belongs in the scene

There is one convention to internalise: world-anchored content goes inside the
AR world group, not directly in the scene root. That group is what the
alignment transform is applied to, so anything inside it inherits corrections
automatically, and anything outside it does not.

That is also how you get the *other* behaviour deliberately. Content that
should stay put in the session regardless of GPS — a trail of the user's own
path, a temporary marker they placed by hand — goes outside the group and is
never touched by alignment updates. Not everything in a location-based app
wants a location.

## What to expect on your first run

- **Android, Chrome, ARCore.** iOS does not expose WebXR AR.
- **HTTPS or localhost.** WebXR and geolocation both require a secure context;
  for phone testing, either deploy or use a tunnel.
- **Outdoors, and walk.** Standing still in a doorway is the worst case for
  both GPS and the alignment estimator.
- **Give it fifteen seconds of walking** before judging stability. That is not
  a disclaimer, it is how the estimator gets its evidence.

## Where to go next

Once the cube stays put, the interesting questions are which object type each
piece of your content should be, and how to make placements survive a reload
and a share. The persistent-anchor starter is the next rung: the same idea plus
URL-based persistence, so a placement can be sent to someone else's phone.
