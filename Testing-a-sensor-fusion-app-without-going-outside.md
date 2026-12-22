<!--
blog-meta
status: draft
date: 2026-08-20
slug: testing-a-sensor-fusion-app-without-going-outside
description: Most of an outdoor AR system is testable at a desk. Which parts are, which are not, and how to split the work between them.
tags: testing, tdd, sensor-fusion
-->

# Testing a sensor-fusion app without going outside

"You can't really test this, you have to go outside" is half true, and the
half that is false is much larger than people assume. Most of the app can be
tested at a desk, much of it in milliseconds. The rest needs a person, a phone
and weather, so it pays to know exactly where the line runs.

## What is testable at a desk

**Pure mathematics.** Coordinate conversions, pose composition and inversion,
homography estimation, rotation orthonormalisation, quad validation,
reprojection error. These deserve property-based tests, not just examples:
generate a random pose, project points through it, assert the solver recovers
it within tolerance. A generator explores the input space more honestly than
any list of cases you would think to write.

**Policies and state machines.** Outlier rejection, when a correction is
applied and when it is deferred, hysteresis deadbands, detection duty cycling,
permission sequencing, and capability gating including the check that never
settles. All of these are decisions over inputs, and all are testable by
feeding inputs.

**Anything with an injected seam.** A module that receives its clock, its
sensor feed or its storage can be tested with a fake one, in Node,
deterministically. Most of the pure logic here is written that way on purpose.

**The AR layer is the exception.** Session state lives in a module-level
singleton behind the session-start call and the scene accessors. That is
convenient for consumers, but it is not an injected seam. Testing around it
means driving the real thing, which is what the replay path and the desktop
simulators exist for.

**Whole pipelines, against recordings.** This is the largest gain. A
[recorded session](https://github.com/cs-util-com/location-based-webxr/wiki/Record-once-debug-forever)
is a fixture, so end-to-end alignment behaviour can be exercised over real
sensor data (real GPS noise, real odometry, real multipath) with no device
present and no simulation of any of it.

## The trap: tests that assert nothing

**A passing property test is not evidence until you have confirmed that it
reaches the branch it claims to guard.**

An example from this project's blog generator: a property asserted that anything
the system publishes has a valid URL slug, and it passed. It was also
**vacuous**. The input was a random string, a random string never contains a
valid publication marker, so the published branch was never reached.

Building the input deliberately (a valid marker plus a random page name) made
the property fail immediately, on a real defect: a page named only of
punctuation was published to a broken URL.

The same failure in a fusion test would be a property about "rejected outliers"
whose generator never produces an outlier.

## What needs the outdoors

- **Real GNSS behaviour.** Multipath next to a glass facade, urban canyons,
  cold starts, the ionosphere. Recordings capture instances; they do not let
  you request a new one.
- **Device tracking quality.** How ARCore behaves on grass, in low sun, on a
  hot phone, is a property of the device and the day.
- **Thermal and battery behaviour.** Twenty minutes into a sunny walk the phone
  behaves differently than in the first minute, and no desk test reproduces
  that.
- **The perceptual question.** Whether content *looks* stable while you walk
  around it is a judgement no assertion makes for you.

One more blind spot needs no outdoors, only the real app in a real browser:
**anything the headless browser never requests.** A missing favicon can survive
many green runs, because headless Chromium never asks for one. A browser test that
watches for failed requests cannot catch that. Opening the app does, and so does a
test that checks for the file itself.

## The working arrangement

- **Push everything you can into pure functions** with injected seams, and
  test them hard.
- **Keep a corpus of recordings** as the integration layer, and grow it toward
  conditions you do not yet have.
  [Knowing the alignment works](https://github.com/cs-util-com/location-based-webxr/wiki/Knowing-the-alignment-works)
  describes how to compare a change across it.
- **Go outside on a schedule**, not only when something is broken: the outdoor
  pass samples the things tests structurally cannot see.
- **When a bug escapes, ask whether any test could have caught it.** Sometimes
  the answer is a missing test. Sometimes it is "no test could have", and saying
  so is more useful than inventing a guard that would not have fired.
