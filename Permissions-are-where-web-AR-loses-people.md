<!--
blog-meta
status: draft
date: 2026-08-20
slug: permissions-are-where-web-ar-loses-people
description: Several browser dialogs stand between a tapped link and a working AR session, and one of them asks to scan a 3D map of the room. Ask badly and they leave.
tags: permissions, webxr, ux
-->

# Permissions are where web AR loses people

A GPS-aligned AR session needs the camera, the depth data, the location and —
on the platforms that gate it — the motion sensors. That is a run of browser
permission dialogs, one of which asks in the system's own words to scan a 3D
map of the surroundings, shown to someone who tapped a link thirty seconds ago
and has not yet seen anything work.

The permission sequence is where location-based web AR loses people, and it is
almost entirely a design problem rather than a technical one.

## Why the naive order fails

The tempting implementation requests everything on page load. It produces a
stack of dialogs before the user knows what the page is, and it makes each one
easy to decline — nothing on screen has yet justified the ask.

The other common failure is requesting lazily, one at a time, as each API is
first touched. Now the user is interrupted three separate times, at
unpredictable moments, mid-experience, and the third dialog appears while they
are holding the phone up outdoors.

## The arrangement that works

**One user gesture, then everything.** The user taps a button that clearly says
what it does — "Enable GPS AR" — and the permission requests happen inside
that gesture. This also satisfies platform rules: some permissions require a
user activation, and asking outside one silently fails.

**Bundle related asks.** The framework exposes `requestAllPermissions()` to
probe or request camera, GPS and XR together, and
`requestWebXRWithDepthPermission()` for the combined XR + depth case, so the
user experiences one intentional moment rather than three ambushes.

**Probe before asking.** `checkAllPermissions()` and its per-capability
counterparts report current state without prompting. That lets you skip
dialogs that are already granted, and — more usefully — detect the *denied*
state before you start, so you can explain rather than fire a request the
browser will silently reject.

**Say why, before the dialog.** A single line of your own UI immediately
before the native prompt — "we use the camera for AR and your location to
place content" — measurably outperforms letting the browser's terse dialog
speak for you. The browser's dialog cannot explain your app.

## The denied state is a first-class state

A denied permission in a browser is often not re-requestable: the API returns
immediately with no prompt shown. The user must change it in site settings,
which they will not discover on their own.

So denial deserves designed handling:

- **Detect it explicitly** rather than treating it as "not yet granted".
- **Explain what is now impossible**, specifically. "Without location, objects
  can't be placed at real coordinates" beats "permission required".
- **Tell them where the setting is**, per browser, because the path is not
  obvious on mobile.
- **Degrade if you can.** Location denied but camera granted still permits a
  session-local experience. Something is better than a wall.

## Order matters

The order this project settled on after field testing is: **the AR essentials
first — the WebXR session with its depth permission, then the camera — then
orientation, and geolocation LAST.**

The reasoning is not what you would guess from a desk. Camera-first is
defensible: it is the permission a user most obviously expects from something
called AR. But putting *location* second turned out to interrupt the
AR-and-camera flow at exactly the moment the user is trying to get into the
experience, so it moved to the end.

The depth prompt deserves particular care, because it is the one that sounds
alarming: a page asking to scan a 3D map of your surroundings reads very
differently from a page asking for the camera. Say what it is for before it
appears, or a meaningful share of users stop there.

The exact count is platform-dependent, which is itself worth knowing: the
motion-sensor dialog only exists on the platforms that gate that API, so the
run you design for is not the run every user sees. Do not hard-code a "step 2
of 4" counter into your onboarding.

## The wider point

Permissions are the one part of a web AR experience where the browser's UI is
in charge and yours is not. Everything you control happens *around* those
moments: the button that triggers them, the sentence before them, and the
recovery after a refusal.

Treating that as UX work rather than plumbing is the difference between an
experience people get into and a link they close.
