<!--
blog-meta
status: draft
date: 2026-08-20
slug: replaying-a-real-walk-on-a-desktop
description: The same code, the same data, a deterministic world, and a camera you control. What replay makes possible that a phone never will.
tags: debugging, replay, three.js, testing
-->

# Replaying a real walk on a desktop

Replay runs the current code against the sensor data of a recorded walk, on a
desktop, with no phone and no WebXR involved. It is not a video player: the
[recording](https://github.com/cs-util-com/location-based-webxr/wiki/Record-once-debug-forever)
holds the *inputs* (tracked poses, GPS readings, depth samples, camera frames),
and replay feeds them back into the real pipeline.

## What that makes possible

- **A fix can be verified against the failure that motivated it.** Change a
  setting, replay the same walk, and see whether the drift is gone, instead of
  going outside again and hoping to meet the same conditions.
- **The world is deterministic.** Same inputs, same outputs, every run: weather
  and satellite geometry no longer change between two attempts.
- **Two versions can be compared on identical input.** Run the old and the new
  alignment over the same session and the difference is attributable to the
  code. On separate walks it never is, because the walks differ more than the
  code does.
- **The camera is yours.** Orbit the scene, move through it in first person,
  follow the recorded pose, or look at the moment of failure from above, a
  viewpoint the phone could never provide.
- **You see the estimate, not only the result.** On a phone you see content in
  the wrong place. The replay scene shows why: the walked path next to the GPS
  track, the alignment converging or not, the outlier readings that dragged it,
  and the depth-derived geometry. "It drifted" becomes a specific event at a
  specific second.

## Working on the parts that are not GPS

The [physics demo](https://gps.csutil.com/physics/) replays a recorded walk and
reconstructs the
[occupancy mesh](https://github.com/cs-util-com/location-based-webxr/wiki/Physics-against-the-real-world)
from the replayed depth stream, so you can develop collision behaviour against
real room geometry with no phone in the loop.

The QR demo is the desktop stand-in for on-device marker verification, but by a
different route: it runs live against a camera and depth source rather than
loading a recording, with a deterministic fake swapped in for its end-to-end
tests.

## Why replay runs the same code

If replay were a separate implementation that "simulates" the pipeline, it
would drift from the real one and start giving wrong answers, usually about the
exact edge case you are chasing.

The framework avoids that by consuming *poses and observations* rather than
reaching for the device directly. Whether those come from a live WebXR session
or from a ZIP is decided at the edge. Everything downstream (alignment, anchors,
scene management) is the same code.

The [wayfinding demo](https://github.com/cs-util-com/location-based-webxr/wiki/A-wayfinding-HUD-that-does-not-flicker)
relies on the same separation: a keyboard walk simulator drives the *real* HUD,
so its end-to-end tests assert the actual hysteresis behaviour rather than a
mock of it.

## The limits

- **Timing is not reproduced faithfully.** Replay runs on a desktop with
  different scheduling, no thermal throttling and different frame pacing. A
  bug that only appears at 20 fps on a hot phone will not appear here.
- **Only recorded channels exist.** If the cause is in something the recorder
  did not capture, replay cannot show it. That is an argument for capturing
  more than seems necessary at the time.
- **The corpus is what someone walked.** It over-represents the routes near
  wherever developers live, and that sampling bias shapes what the system is
  good at.
- **Determinism can mislead.** Replay makes a stochastic system look
  reproducible. A fix that works on three recordings may be tuned to those
  three walks. The corpus needs breadth, and it needs new recordings from
  places nobody has walked yet.

## Build it early

If your system consumes sensor data in the field, build the record-and-replay
path earlier than feels justified. It looks like tooling, but it turns bugs that
are nearly undebuggable into ordinary ones, and subjective judgements about
field behaviour into comparisons anyone can re-run.
