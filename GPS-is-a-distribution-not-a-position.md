<!--
blog-meta
status: published
date: 2026-12-23
slug: gps-is-a-distribution-not-a-position
description: Your phone reports a point. What it has is a cloud. Walk through a small park and see what follows for placing things in outdoor AR.
tags: gps, sensor-fusion, ar
-->

# GPS is a distribution, not a position

Your phone *reports a point*. What it has is a cloud.

`navigator.geolocation` hands you a latitude, a longitude and an accuracy
radius. The device does not know where it is; it knows where it probably is, as
a probability cloud, and the API boils that cloud down to a point and a radius.
Most of the difficulty in outdoor AR comes from taking that point literally.

## What the reported point actually is

The `accuracy` field is a *radius* within which the true position probably
lies. It is neither a bound nor a guarantee.

Altitude, when reported at all, is typically worse than horizontal by a
meaningful factor, so treat the reported height with care.

<!-- figure: accuracy -->

A GNSS fix is the solution to a system of range equations with more error terms
than most people expect: satellite geometry, ionospheric delay, **multipath off
the building you are standing next to**, and the receiver's own smoothing.

<!-- figure: glass -->

None of this is a defect. The receiver does something hard, and does it well.
But the number is a *sample from a distribution*, and the useful question is
what that sample tells you about the thing you are estimating.

<!-- figure: samples -->

## The thing you are estimating

An AR session has two coordinate systems.

**_The local frame_** is the tracking space the WebXR runtime gives you. Its
origin is wherever the session started, its orientation wherever the phone
happened to be looking. Within it your pose is known extremely well over short
intervals: visual-inertial odometry is very good at "how did I move in the last
two seconds", which is what GNSS is bad at.

**The world frame** is latitude, longitude, altitude.

<!-- figure: frames -->

What you need is the transform between them, **the alignment**. It is a small,
nearly fixed quantity, a translation and a heading, and every GPS reading is a
noisy measurement of it, taken from a different point in the local frame.

<!-- figure: align -->

This is why the estimate improves as the user walks and not while they stand
still.

*Twenty readings from the same spot* mostly tell you about the receiver's
noise.

<!-- figure: still -->

*Twenty readings along fifteen metres of walking* constrain the heading,
because only some rotations make the shape of the GPS track agree with the shape
of the **_odometry track_**.

[Why outdoor WebXR drifts](https://gps.csutil.com/blog/why-outdoor-webxr-drifts/)
shows how the framework uses this.

<!-- figure: walk -->

## What accuracy you can claim

Two claims behave differently and should be made separately.

**Global placement is as accurate as GPS.** No amount of odometry invents
absolute accuracy that GNSS never provided. That is good enough to put a *label*
at roughly the right bench, not good enough to put it on a specific slat.

<!-- figure: bench -->

**Local stability is what fusion buys.** After a few minutes of walking, local
placement can reach sub-metre consistency: with itself, not against surveyed
points. Each reading refines the alignment, not the object. What an object still
has to move, it moves while out of view, so it does not slide against its
surroundings as you look at it. Users perceive this as *"solid"*, even where the
absolute position is still off.

How long the estimate takes to settle depends on what you measure: over 51
recordings, the median time to come within a metre of the estimate's own final
answer was about two minutes.
[Knowing the alignment works](https://github.com/cs-util-com/location-based-webxr/wiki/Knowing-the-alignment-works)
sets out what that number covers and what it does not.

<!-- figure: solid -->

## Design consequences

### Do not snap to readings.

Refine the alignment and leave the content alone. A user who sees content jump
has learnt that your app is guessing.
[Why we never re-snap](https://github.com/cs-util-com/location-based-webxr/wiki/Why-we-never-re-snap-on-a-GPS-update)
has the code of that mistake.

<!-- figure: snap -->

### Reject outliers, do not average them.

One multipath reading off a glass façade can be tens of metres out, and a mean
is not robust to it.

### Use a median, not a mean, when an anchor samples raw GPS.

As long as most samples are good, the median of a handful is dramatically better
behaved;
[Correcting anchors](https://github.com/cs-util-com/location-based-webxr/wiki/Correcting-anchors-while-nobody-is-looking)
says when an anchor does that.

<!-- figure: median -->

### Prefer relative claims in your UI.

"12 m ahead" degrades gracefully; "you are here, exactly" does not.

<!-- figure: relative -->

### Plan for the first seconds.

No amount of fusion helps the user who opens your experience, stands still under
a balcony and judges it in the first three seconds: they see the estimate at its
worst. Product design handles that, not mathematics:

- an onboarding step that gets them walking, ideally for a minute or two: data
  collection, not a gimmick;
- an indicator that is honest about confidence;

<!-- figure: first -->

- or a
  [printed code whose position and direction you have measured](https://github.com/cs-util-com/location-based-webxr/wiki/A-QR-code-as-a-survey-point),
  which corrects the placement before they have walked, as well as you measured
  it.

<!-- figure: code -->

## Now do it outside.

Open the anchor demo in Chrome on an Android phone, walk until it says ready,
place something and walk around it.

[Try the anchor demo](https://gps.csutil.com/starter/)

<!-- figure: end -->
