<!--
blog-meta
status: draft
date: 2026-08-20
slug: replaying-a-real-walk-on-a-desktop
description: The same code, the same data, a deterministic world, and a camera you control. What replay makes possible that a phone never will.
tags: debugging, replay, three.js, testing
-->

# Replaying a real walk on a desktop

A recorded session is a file. Replay is what turns the file back into
something you can reason about — and it is deliberately not a video player.

## What replay actually does

The recording holds the *inputs*: tracked poses, GPS readings, depth samples,
camera frames. Replay feeds those inputs back into the real pipeline, on a
desktop, with no phone and no WebXR involved.

That distinction is the whole point. You are not watching a recording of what
happened. You are running the current code against the data that produced the
problem, which means:

- **A fix can be verified against the failure that motivated it.** Change a
  setting, replay the same walk, and see whether the drift is gone — rather
  than going outside again and hoping to meet the same conditions.
- **The world is deterministic.** Same inputs, same outputs, every run. No
  weather, no satellite geometry, no "let me try walking it again".
- **The camera is yours.** Orbit the scene, follow the recorded pose, look at
  the moment of failure from above — a viewpoint the user never had and the
  phone could never provide.

The replay scene reconstructs the walked path, the GPS track, the alignment
state over time and the depth-derived geometry, with orbit and first-person
camera modes and controls for following the recorded pose.

## Where it changes the work

**Seeing the estimate, not just the result.** On a phone you see content in the
wrong place. In replay you can see *why*: the GPS track next to the odometry
track, the alignment converging or not, the outlier readings that dragged it.
The failure stops being "it drifted" and becomes a specific event at a
specific second.

**Comparing two versions on identical input.** Run the old and new alignment
over the same session and the difference is attributable. On separate walks it
never is — the walks differ more than the code does.

**Working on the parts that are not GPS at all.** The [physics
demo](https://gps.csutil.com/physics/) replays a recorded walk and reconstructs the
[occupancy mesh](https://gps.csutil.com/blog/physics-against-the-real-world/) from the replayed
depth stream, so you can develop collision behaviour against real room geometry
with no phone in the loop.

The QR demo is the desktop stand-in for on-device marker verification, but by a
different route: it runs live against a camera and depth source rather than
loading a recording, with a deterministic fake swapped in for its end-to-end
tests. Same goal — develop without a phone — different mechanism.

## The seam that makes it possible

None of this works if the code path in replay differs from the code path on
device. If replay is a separate implementation that "simulates" the pipeline,
it will drift from the real one and start lying — usually about the exact
edge case you are chasing.

What keeps it honest is that the framework consumes *poses and observations*
rather than reaching for the device directly. Whether those come from a live
WebXR session or from a ZIP is a detail at the edge. Everything downstream —
alignment, anchors, scene management — is the same code.

The same seam is why the wayfinding demo can drive the *real* HUD from a
keyboard walk simulator, and why its end-to-end tests assert the actual
hysteresis behaviour rather than a mock of it.

## The limits, stated honestly

- **Timing is not reproduced faithfully.** Replay runs on a desktop with
  different scheduling, no thermal throttling and different frame pacing. A
  bug that only appears at 20 fps on a hot phone will not appear here.
- **Only recorded channels exist.** If the cause is in something the recorder
  did not capture, replay cannot show it — which is an argument for capturing
  more than seems necessary at the time.
- **Determinism can mislead.** Replay makes a stochastic system look
  reproducible. A fix that works on three recordings may be tuned to those
  three walks. The corpus needs breadth, and it needs new recordings from
  places nobody has walked yet.

## The pattern worth stealing

If your system consumes sensor data in the field, build the record-and-replay
path early — earlier than feels justified. It looks like tooling and behaves
like leverage: it converts a category of bug that is nearly undebuggable into
an ordinary one, and it converts subjective judgements about field behaviour
into comparisons anyone can re-run.
