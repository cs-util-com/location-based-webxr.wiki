<!--
blog-meta
status: draft
date: 2026-08-20
slug: from-zero-to-a-gps-anchored-cube
description: The smallest useful location-based AR app: a store, a session, a reticle, and one object that stays where you put it.
tags: tutorial, webxr, three.js, gps
-->

# From zero to a GPS-anchored cube

The smallest end-to-end example in this project starts a GPS-aligned AR session,
tracks real surfaces under the screen centre with a reticle, and lets you tap to
place an object that stays where you put it.

It is deliberately close to the stock three.js `webxr_ar_hittest` example, so if
you have read that, only the location-aware parts are new. You can
[open it in the browser](https://gps.csutil.com/minimal/) or read it in
[the repository](https://github.com/cs-util-com/location-based-webxr).

## What you install

```bash
pnpm add gps-plus-slam-app-framework three @zip.js/zip.js h3-js
```

The framework brings the alignment core with it, along with Redux Toolkit and
`gl-matrix`. `three` is a peer dependency so your app owns the version. Leaflet
and Sentry are optional, needed only if you use the map overlay or error
reporting.

## The three moving parts

**A store.** The framework is composable around a Redux store you create:

```ts
import { createSlamAppStore } from 'gps-plus-slam-app-framework/state';
import { NullStorageBackend } from 'gps-plus-slam-app-framework/storage';

const store = createSlamAppStore({ storageBackend: new NullStorageBackend() });
```

`NullStorageBackend` is the right choice while learning: it satisfies the
interface and persists nothing. Swap it later when you want recording.

**A session.** Entering AR needs a support check, permissions, sensor watches
and the session itself. The framework bundles these in a headless controller
with observable state:

```ts
import { createEnableGpsArController } from 'gps-plus-slam-app-framework/ar';

const controller = createEnableGpsArController(/* … */);
```

- Your app renders whatever button it likes over that state and calls
  `controller.enable(...)` from the tap. The framework never owns your UI.
- By default the controller asks for two permissions: the location first, then
  the device orientation. Without the location it does not start AR; a refused
  orientation does not stop it. It asks for depth only if you set
  `requestDepth`. Any prompt the browser shows for AR itself comes after these,
  when the session starts.
- GPS fixes reach the store through
  `createGpsPositionHandler({ store, getArPose: getCurrentArPose })`, which the
  example calls from the `onGpsPosition` callback of `enable`. The handler
  ignores fixes until a recording session is active, so the example dispatches
  `startSession(...)` once AR runs, also with the storage backend that keeps
  nothing.
- The example also calls `enableArWorldGroupAlignment` once, so that the camera follows
  the alignment with GPS.

**A reticle.** Surface detection uses the WebXR hit-test feature, which the
session must opt into (`requestHitTest: true` in the call to `enable`).
`startHitTestReticle` is the turnkey driver: it gives you a reticle that tracks
the surface under the screen centre, where the user expects to place things.

## Two objects on each tap

The example places **two** objects on tap, side by side, and the difference
between them is the point of the project:

- **The "floater"**, an orange cube, is parented to the **scene root** at world
  coordinates. Its world pose is exactly right and never changes.
- **The anchor**, a green sphere, is created through `createGpsAnchor`. It sits
  inside the AR tracking frame (`arWorldGroup`), and its target position is
  always derived from its GPS coordinate. (The demo uses a sphere so that you can
  tell the two apart; a cube works the same way.)

The floater is the one that is *correct*, and it looks wrong anyway. When the
alignment is corrected, the **camera** shifts with the AR group while the
floater stands still, and a stationary object seen from a moving camera looks
like a moving object. The anchor rides the group with the camera, so it holds
still on screen, and it is corrected toward its coordinate while you are not
looking at it.

Place both, then walk twenty metres and look back. At first they sit a short
fixed distance apart. As the phone's tracking and GPS disagree over time, the
gap opens, and watching it teaches the distinction between "correct in world
coordinates" and "looks correct on screen" faster than any explanation.

The mechanism, and a third placement for content the user creates during the
session, are in [the scene-graph convention](https://github.com/cs-util-com/location-based-webxr/wiki/The-scene-graph-convention).

## What to expect on your first run

- **Android, Chrome, ARCore.** iOS does not expose WebXR AR; see
  [capability gating](https://github.com/cs-util-com/location-based-webxr/wiki/Capability-gating-that-cannot-hang)
  for what to show the visitors who cannot run it.
- **HTTPS or localhost.** WebXR and geolocation both require a secure context;
  for phone testing, either deploy or use a tunnel.
- **Outdoors, and walk before judging stability.** Standing still in a doorway
  is the worst case for both GPS and the alignment, which has no evidence until
  you have moved. Give it minutes, not seconds;
  [Knowing the alignment works](https://github.com/cs-util-com/location-based-webxr/wiki/Knowing-the-alignment-works)
  has the measured numbers.

## Where to go next

- Decide for each piece of your content whether it should be
  [session-local or GPS-anchored](https://github.com/cs-util-com/location-based-webxr/wiki/Session-local-or-GPS-anchored).
- Make placements survive a reload and a share. The
  [persistent-anchor starter](https://gps.csutil.com/starter/) is the same idea
  plus URL-based persistence, so a placement can be opened on someone else's
  phone and shows up at about the same place. It runs in a browser, so you can try
  that before writing any code.
