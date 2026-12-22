<!--
blog-meta
status: draft
date: 2026-08-20
slug: gps-is-a-distribution-not-a-position
description: Your phone reports a point. What it has is a cloud. Everything about outdoor AR placement follows from taking that seriously.
tags: gps, sensor-fusion, ar
-->

# GPS is a distribution, not a position

`navigator.geolocation` hands you a latitude, a longitude and an accuracy
radius. The device does not know where it is; it knows where it probably is, and
it reports a probability cloud as a single point because the API demands one.
Most of the difficulty in outdoor AR comes from taking that point literally.

## What the reported point actually is

A GNSS fix is the solution to a system of range equations with more error terms
than most people expect: satellite geometry, ionospheric delay, multipath off
the building you are standing next to, and the receiver's own smoothing.

- The `accuracy` field is a radius within which the true position probably lies.
  It is neither a bound nor a guarantee.
- Altitude, when reported at all, is typically worse than horizontal by a
  meaningful factor, which is why serious outdoor AR infers height and does not
  trust the reported value.

None of this is a defect. The receiver does something hard, and does it well.
But the number is a sample from a distribution, and the useful question is what
that sample tells you about the thing you are estimating.

## The thing you are estimating

An AR session has two coordinate systems:

- **The local frame** is the tracking space the WebXR runtime gives you. Its
  origin is wherever the session started, its orientation wherever the phone
  happened to be looking. Within it your pose is known extremely well over short
  intervals: visual-inertial odometry is very good at "how did I move in the
  last two seconds", which is what GNSS is bad at.
- **The world frame** is latitude, longitude, altitude.

What you need is the transform between them, the alignment. It is a small,
nearly fixed quantity, a translation and a heading, and every GPS reading is a
noisy measurement of it, taken from a different point in the local frame.

This is why the estimate improves as the user walks and not while they stand
still. Twenty readings from the same spot mostly tell you about the receiver's
noise. Twenty readings along fifteen metres of walking constrain the heading,
because only some rotations make the shape of the GPS track agree with the shape
of the odometry track. [Why outdoor WebXR drifts](https://gps.csutil.com/blog/why-outdoor-webxr-drifts/)
shows how the framework uses this.

## What accuracy you can claim

Two claims behave differently and should be made separately:

- **Global placement is as accurate as GPS.** No amount of odometry invents
  absolute accuracy that GNSS never provided. That is good enough to put a label
  at roughly the right bench, not good enough to put it on a specific slat.
- **Local stability is what fusion buys.** After some walking, local placement
  can reach sub-metre consistency. Corrections go into the alignment and not into
  the single object, so a placed object stops moving relative to its
  surroundings. Users perceive this as "solid", even where the absolute position
  is still off.

How long the estimate takes to settle depends on what you measure: over 51
recordings, the median time to come within a metre of the estimate's own final
answer was about two minutes.
[Knowing the alignment works](https://github.com/cs-util-com/location-based-webxr/wiki/Knowing-the-alignment-works)
sets out what that number covers and what it does not.

## Design consequences

- **Do not snap to readings.** Refine the alignment and leave the content alone.
  A user who sees content jump has learnt that your app is guessing.
  [Why we never re-snap](https://github.com/cs-util-com/location-based-webxr/wiki/Why-we-never-re-snap-on-a-GPS-update)
  has the code of that mistake.
- **Reject outliers, do not average them.** One multipath reading off a glass
  façade can be tens of metres out, and a mean is not robust to it.
- **Use a median, not a mean, when an anchor samples raw GPS.** The median of a
  handful of samples is dramatically better behaved;
  [Correcting anchors](https://github.com/cs-util-com/location-based-webxr/wiki/Correcting-anchors-while-nobody-is-looking)
  says when an anchor does that.
- **Prefer relative claims in your UI.** "12 m ahead" degrades gracefully; "you
  are here, exactly" does not.
- **Plan for the first seconds.** No amount of fusion helps the user who opens
  your experience, stands still under a balcony and judges it in the first three
  seconds: they see the estimate at its worst. Product design handles that, not
  mathematics:
  - an onboarding step that gets them walking a few metres, which is data
    collection and not a gimmick;
  - an indicator that is honest about confidence;
  - or a [printed code at a known position](https://github.com/cs-util-com/location-based-webxr/wiki/A-QR-code-as-a-survey-point),
    which corrects the placement before they have walked.
