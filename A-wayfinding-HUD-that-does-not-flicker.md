<!--
blog-meta
status: draft
date: 2026-08-20
slug: a-wayfinding-hud-that-does-not-flicker
description: Any indicator driven by a threshold will strobe at the threshold. The fix is two thresholds, and it applies to far more than AR.
tags: ux, hud, ar, wayfinding
-->

# A wayfinding HUD that does not flicker

An AR wayfinding overlay has three simple parts: an arrow at the edge of the
screen for targets that are out of view, a ring around targets in view, and a
distance label so people know whether "ahead" means ten metres or two hundred.
Built the obvious way, with one threshold per decision, it strobes. Two
thresholds with a gap between them stop it.

## Where the strobing comes from

The parts appear and disappear on booleans derived from continuous quantities:

- "Is the target off-screen?" is derived from an angle.
- "Is the user close enough to hide the indicator?" is derived from a distance.

Continuous quantities are noisy. Distance to a waypoint is computed from a
position that moves with the user's gait, GPS updates and alignment
refinements. When that distance sits near your threshold, it crosses it
several times a second, and the indicator appears, disappears, appears. The
code does exactly what it was told, and the user reads it as the app
malfunctioning.

## Two thresholds instead of one

The fix is hysteresis: separate the condition for *appearing* from the
condition for *disappearing*, and leave a gap (a deadband) between them.

- **Show** the indicator when the target is further than X.
- **Hide** it when the user gets closer than Y, where Y is meaningfully
  smaller than X.

Between Y and X, the state simply persists. Small oscillations cannot cross
both boundaries, so to change the state the user has to move. The width of the
deadband becomes a design decision (how far must someone move for the interface
to change its mind?) instead of an accident of sensor noise.

The same problem appears well outside AR:

- Connection-status indicators flapping between online and offline.
- "Nearby" lists reordering constantly as two items trade places.
- Auto-scaling systems adding and removing capacity in a loop.
- Battery-saver modes toggling at the threshold percentage.

Any boolean derived from a noisy continuous signal needs either hysteresis or
a minimum dwell time.

## The other choices

**Edge arrows must say which way to turn.** The mapping from a 3D direction to
a position on a 2D screen edge is where implementations differ. Getting it
wrong produces an arrow that is technically pointing at the target and useless
to a human.

**Distance labels should not claim more precision than there is.** "127.3 m"
implies precision the system does not have and updates distractingly. "≈130 m"
is more honest and calmer. The framework's own label does not round like this:
it prints one decimal.

**Multiple targets need a policy.** Six waypoints and six arrows is a mess.
Show only the nearest, cap the number, or group them, but decide it.

## Testing it

The [demo](https://gps.csutil.com/wayfinding/) runs on a phone in AR and on a
desktop as a walk simulator: WASD to move, drag to look, no phone needed. The
simulator drives the *real* HUD in explicit-tick mode rather than a mock of it,
and the end-to-end tests run against it.

Hysteresis is easy to assert this way: walk toward a target, cross Y, assert
hidden; walk back, cross Y again, assert *still hidden* until X. It is miserable
to verify by walking around outdoors hoping to catch a flicker.
