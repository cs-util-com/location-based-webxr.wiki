<!--
blog-meta
status: draft
date: 2026-08-20
slug: heading-without-trusting-the-compass
description: The magnetometer in a phone is wrong more often than people assume. You can recover heading from how the user walks instead.
tags: compass, sensors, gps, ar
-->

# Heading without trusting the compass

With the position right and the heading wrong, an AR overlay is worse than
useless, because it points confidently in the wrong direction. A navigation
arrow off by 30° sends someone down the wrong path with no indication that
anything is amiss.

The obvious source for heading is the magnetometer. It is also the least
reliable sensor in the device. How the user walks gives a better answer.

## Why the compass disappoints

A phone magnetometer measures the local magnetic field, which is the Earth's
field plus everything else nearby:

- **Hard-iron effects** from the phone's own speakers, vibration motor and
  battery: largely calibrated out, until a magnetic case is attached.
- **Soft-iron distortion** from the environment: cars, railings, reinforced
  concrete, street furniture, a laptop on the table beside the user.
- **Magnetic declination**, the difference between magnetic and true north,
  which varies by location and slowly over time. It is correctable and
  frequently forgotten.
- **Calibration state.** The figure-eight gesture exists because the calibration
  does lapse, and the API rarely tells you it has.

Outdoors near a steel structure, errors of tens of degrees are ordinary. The
sensor reports them with the same confidence as a correct reading.

## Heading from motion

The AR session tracks the user's motion precisely in its own local frame: "you
moved 8 metres along local +X". GPS reports where that motion happened on Earth:
"you moved 8 metres roughly north-east". Those two descriptions of the same walk
are related by exactly one rotation, and that rotation is the heading you are
looking for.

One pair of readings gives a noisy answer. Accumulated over a short walk, with
outliers rejected, they give a good one. This estimate is immune to every source
of error listed above: a steel railing does not change how far you walked.

The price is that it needs motion. Standing still produces no baseline and no
estimate, so the compass stays useful as an initial guess.

## The practical arrangement

- **Seed from device orientation.** At session start the compass is all you
  have. Use it, and treat the result as provisional.
- **Refine from motion.** Within a few metres of walking, comparing odometry
  with GPS constrains the heading far more tightly than the magnetometer can.
- **Then stop using the compass; do not average the two.** A bad compass reading
  averaged with a good estimate produces a slightly bad estimate.
- **Correct heading with more care than position.** A rotating world is more
  disturbing to look at than a translating one. The framework applies every
  alignment change, a rotation included, in the frame it arrives, and
  [GPS anchors](https://github.com/cs-util-com/location-based-webxr/wiki/Correcting-anchors-while-nobody-is-looking)
  take their own remaining correction while they are off-screen. If you want the
  view to turn gradually, your app has to add that smoothing.

## Heading errors grow with distance

A position error of two metres is often invisible: the label is on roughly the
right bench. A heading error of ten degrees is invisible at two metres and badly
wrong at fifty, because an error in angle scales with distance. For any
experience that points at something far away, wayfinding especially, heading
deserves more of your engineering attention than position does.

## When you need it right immediately

Motion-derived heading needs a walk, and some experiences need to be correct
before the user has taken a step. That is one of the strongest arguments for a
printed code at a known position: solving its pose yields position *and*
orientation at once. The tour viewer does this today;
[A QR code as a survey point](https://github.com/cs-util-com/location-based-webxr/wiki/A-QR-code-as-a-survey-point)
explains when a code qualifies.
