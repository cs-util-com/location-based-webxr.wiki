<!--
blog-meta
status: draft
date: 2026-08-20
slug: permissions-are-where-web-ar-loses-people
description: Several browser dialogs stand between a tapped link and a working AR session, and one of them asks to scan a 3D map of the room. Ask badly and they leave.
tags: permissions, webxr, ux
-->

# Permissions are where web AR loses people

A GPS-aligned AR session needs the camera, the location, the depth data if the
app uses it, and the motion sensors on the platforms that gate them. That is a
run of browser permission dialogs, one of which asks in the system's own words
to scan a 3D map of the surroundings, shown to someone who tapped a link thirty
seconds ago and has not yet seen anything work.

How well that goes is almost entirely a design question, not a technical one.
The browser controls the dialogs. You control the button that triggers them, the
sentence before them, and the recovery after a refusal.

## Why the naive order fails

Requesting everything on page load produces a stack of dialogs before the user
knows what the page is. Each one is easy to decline, because nothing on screen
has yet justified the ask.

Requesting lazily, one at a time, as each API is first touched, interrupts the
user three separate times at unpredictable moments, and the third dialog appears
while they are holding the phone up outdoors.

## The arrangement that works

**One user gesture, then everything.** The user taps a button that clearly says
what it does, such as "Enable GPS AR", and the permission requests happen inside
that gesture. This also satisfies platform rules: some permissions require a
user activation, and asking outside one silently fails.

**Bundle related asks**, so the user experiences one intentional moment. The
framework has two functions for this, which ask in different orders (see "Order
matters" below):

- `createEnableGpsArController()` asks for what the session needs and then
  starts it.
- `requestAllPermissions()` asks for camera, GPS, orientation and XR with depth
  up front and leaves starting AR to the app. Its combined XR and depth request,
  `requestWebXRWithDepthPermission()`, can also be called on its own.

**Probe before asking.** `checkAllPermissions()` and its per-capability
counterparts report the current state without prompting. That lets you skip
dialogs that are already granted, and, more usefully, detect the *denied*
state before you start, so you can explain it instead of firing a request the
browser will silently reject.

**Say why, before the dialog.** Put a single line of your own UI immediately
before the native prompt: "we use the camera for AR and your location to
place content". The browser's terse dialog cannot explain your app. The depth
prompt needs this most, because a page asking to scan a 3D map of your
surroundings sounds far more alarming than a page asking for the camera.

## Order matters

- **`requestAllPermissions()`** asks for the WebXR session with its depth
  permission, then the camera, then orientation, and the location last. The AR
  and camera permissions come first, because a user expects them from something
  called AR. A location prompt between them would interrupt that flow just when
  the user is trying to get into the experience. The recorder uses this
  function.
- **`createEnableGpsArController()`** asks for the location first, then
  orientation, then depth only if the app sets `requestDepth`, and then starts
  the AR session. If the location, or a depth permission that the app asked for,
  is refused, it stops there and does not start AR. An app that does not need
  GPS sets `location: 'none'` and the location is never asked for. The minimal
  example and the tour viewer use the controller.

How many dialogs appear depends on the platform: the motion-sensor dialog only
exists where that API is gated, so the run you design for is not the run every
user sees. Do not hard-code a "step 2 of 4" counter into your onboarding.

## The denied state is a first-class state

A denied permission in a browser is often not re-requestable: the API returns
immediately with no prompt shown. The user must change it in site settings,
which they will not discover on their own. So:

- **Detect denial explicitly** rather than treating it as "not yet granted".
- **Explain what is now impossible**, specifically. "Without location, objects
  can't be placed at real coordinates" beats "permission required".
- **Tell them where the setting is**, per browser, because the path is not
  obvious on mobile.
- **Degrade if you can.** Location denied but camera granted still permits a
  [session-local](https://github.com/cs-util-com/location-based-webxr/wiki/Session-local-or-GPS-anchored)
  experience (with the controller, start it again with `location: 'none'`),
  which is better than a wall.
