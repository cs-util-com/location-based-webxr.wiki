<!--
blog-meta
status: draft
date: 2026-08-20
slug: a-qr-code-as-a-survey-point
description: The QR code that opens your experience can also tell it where it is, if you put the code somewhere you have measured.
tags: qr, ar, gps, onboarding
-->

# A QR code as a survey point

A QR code on a sign can do two jobs in a location-based web experience: it opens the AR scene, and it tells the scene where the phone is. The second job only works if you have measured the real-world position of the code.

## Two jobs, one code

**Job one is onboarding.** The user points the phone camera at the code, taps the notification, and the AR scene opens in the browser, without a store or a download.

**Job two is localisation.** A QR code is a flat target of known shape. Detect it in the camera feed and solve its 6-DoF pose (position and rotation) relative to the camera, and you know where the camera sits relative to the code. If you also know where the code sits in the world, because you surveyed it when you mounted it, you know where the camera is in the world. This position is available before the user has taken a step. With a good survey it can be more accurate than a GPS fix, but never better than the survey of the code.

## A seed for GPS, not a replacement

Treating the code as ground truth and ignoring GPS fails, because the user walks away and the code is out of view almost immediately. The framework feeds the code into the **same** fusion pipeline as GPS instead. `buildQrGpsVotes` turns a solved pose and the code's known geo-pose into synthetic GPS observations, called votes. The alignment code needs no special case for them.

- **Weight:** each vote weighs about as much as one GPS fix. The pull of a code comes from the number, the spread and the recency of its votes.
- **At the start:** the votes give the alignment between GPS and AR its evidence before the user has walked.
- **While walking away:** ordinary GPS observations keep arriving and keep refining the fit, so the alignment follows the user far past the code.
- **Afterwards:** the code does not have to be seen again, but its effect does not last by itself. The tour viewer keeps voting for it on every GPS fix, at full strength for two minutes after the last lock, then fading to zero over two more.

The tour viewer at [gps.csutil.com/tour](https://gps.csutil.com/tour/) uses this today; [Why outdoor WebXR drifts](https://gps.csutil.com/blog/why-outdoor-webxr-drifts/) has its behaviour and the measured numbers. The [QR demo](https://gps.csutil.com/qr-demo/) shows detection, size and pose only: it knows no geo-position and casts no GPS vote.

## When a code is a valid survey point

**The code has to be at a known, surveyed spot.** This decides whether you can use job two at all:

- A code **mounted at the trailhead**, whose position you measured once when you installed it, is a valid survey point.
- A code **printed on a flyer the user carries** is worthless as an anchor: it is wherever their hands are. Use it to open the experience only.
- A code **on a poster someone may move** is dangerous. A stale survey point is confidently wrong, which is worse than no anchor. The tour viewer compares a code with the phone's own GPS and ignores it once it reads as moved, but that takes some walking, and a code that was moved by 20 m or less without being turned far is not recognised.

The choice is per experience. In the framework it is a field in the code's level file: with a `geo` entry the code votes; without one it is detected but casts no vote, and GPS and the phone's own tracking do the grounding.

Looking for a code also costs battery, because it means processing camera frames on a phone that is already running an AR session outdoors. An experience that only needs the code to open should not keep looking for it.

## What you assemble

`createQrTrackingController` connects the parts; the app supplies the camera frames, the level file and the store that receives the votes. The parts are:

- **The detector.** The framework uses the browser's built-in `BarcodeDetector`.
- **The [pose solver](https://github.com/cs-util-com/location-based-webxr/wiki/Planar-PnP-without-OpenCV)**, which needs no computer-vision library.
- **The physical size of the code.** You state it, or the phone [measures it from the depth map](https://github.com/cs-util-com/location-based-webxr/wiki/Measuring-a-QR-codes-real-size-from-the-depth-map) when you leave it out.
- **Stabilisation over several frames**, because the corner positions of a single detection are noisy.
- **A [duty cycle](https://github.com/cs-util-com/location-based-webxr/wiki/Detection-duty-cycles)**, so that detection does not run on every frame.
- **Optionally, a [check against the reconstructed surface](https://github.com/cs-util-com/location-based-webxr/wiki/Poses-that-contradict-the-world)** around the user. It can reject an implausible pose. The controller has a slot for it, and no app fills it today.
