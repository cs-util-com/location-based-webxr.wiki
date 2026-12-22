<!--
blog-meta
status: draft
date: 2026-08-20
slug: record-once-debug-forever
description: Outdoor AR bugs happen outdoors, once, to someone holding a phone. Capture the session and the bug becomes a file.
tags: debugging, recording, ar, testing
-->

# Record once, debug forever

An outdoor AR bug happens once: in a park, twenty minutes ago, while someone
was walking. You cannot attach a debugger to a walk, ask GPS for the same
multipath error twice or re-run yesterday's satellite geometry. So the normal
debugging loop (reproduce, inspect, fix, verify) is unavailable where it is
needed most.

Recording the session brings the loop back: the sensor data goes into a file,
and the file can be replayed.

## What gets captured

The recorder app captures, in one session:

- **WebXR AR poses:** the device's tracked pose over time.
- **GPS positions:** every reading with its accuracy and timestamp.
- **Camera frames**, optionally.
- **Depth samples**, optionally.

All of it is time-synchronised and exported as a **single self-contained ZIP**.
That file can be emailed, attached to an issue, committed to a repository,
handed to a colleague who was not there, and replayed years later against code
that did not exist when it was recorded.

## Why a ZIP and not a service

- **No upload.** Recording works with no connectivity, which matters because
  the interesting environments are the ones without it.
- **No account.** The user who captured a problem does not need one.
- **Portable.** No infrastructure has to keep running for the file to remain
  readable in five years.
- **Reviewable.** Anyone can open a ZIP and look inside.
- **Extensible.** Apps add their own sections through a contributor interface,
  so an app's domain data travels alongside the sensor data in the same file.

## What it changes about development

**Bugs get an address.** "Alignment drifts near the bridge" becomes a ZIP
attached to an issue. Anyone can load it and see the same thing, on a desktop,
indoors, at any hour.

**Regressions become detectable.** A recorded session is a fixture: change
something, replay the whole corpus, and compare across every session at once.
[Knowing the alignment works](https://github.com/cs-util-com/location-based-webxr/wiki/Knowing-the-alignment-works)
covers that comparison, and why the impression from a single walk cannot
replace it.

**Rare conditions get preserved.** The pathological GPS you saw once between
two glass buildings becomes a permanent test case.

**Reviewers can check things.** A claim about outdoor behaviour normally cannot
be checked by anyone who was not standing there. With a recording, anyone can
check it.

## Replaying a recording

The desktop replay reconstructs the full 3D scene from the session: the poses,
the walked path, the GPS track and the depth-derived geometry. You can pause
where the alignment went wrong and look at it from above, an angle the user
never had.
[Replaying a real walk on a desktop](https://github.com/cs-util-com/location-based-webxr/wiki/Replaying-a-real-walk-on-a-desktop)
covers how it works and what it cannot show.

The [recorder](https://gps.csutil.com/recorder/) is deployed, and the repository
ships [real example sessions](https://github.com/cs-util-com/location-based-webxr/tree/main/GpsPlusSlamJs_ExampleRecordings),
so you can try replay before going outside.

## What it does not solve

Recordings replace *most* of the outdoor loop, not all of it. A cause outside
the recorded channels stays invisible, a desktop does not behave like a hot
phone, and the corpus only contains the places someone walked. So testing still
includes going outside with a phone periodically instead of trusting the
fixtures alone.
