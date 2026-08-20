<!--
blog-meta
status: draft
date: 2026-08-20
slug: one-prompt-three-permissions
description: Camera, location and motion, each with its own dialog and its own way of failing. Ask well or lose the user at the door.
tags: permissions, webxr, ux
-->

# One prompt, three permissions

A GPS-aligned AR session needs the camera, the location and the motion
sensors. That is three permission dialogs, in a browser, from a user who
tapped a link thirty seconds ago and has not yet seen anything work.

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

Camera first is a defensible default, because it is the permission the user
most obviously expects from something described as AR, and granting it builds
a small amount of momentum for the next one.

Location second, with its purpose stated.

Motion/orientation last, because on the platforms that gate it, the dialog is
the most confusing of the three, and by then the user has already committed.

## The wider point

Permissions are the one part of a web AR experience where the browser's UI is
in charge and yours is not. Everything you control happens *around* those
moments: the button that triggers them, the sentence before them, and the
recovery after a refusal.

Treating that as UX work rather than plumbing is the difference between an
experience people get into and a link they close.
