<!--
blog-meta
status: draft
date: 2026-08-20
slug: detection-duty-cycles
description: Running QR detection on every frame costs battery, thermal headroom and frame rate, and buys almost nothing.
tags: performance, webxr, mobile, qr
-->

# Detection duty cycles

Do not run QR detection on every frame. Five to ten detections per second are enough to notice a printed code, and on a phone in an outdoor AR session every further one costs frame rate, battery and heat. The framework's default is one captured frame every 125 ms, about 8 per second.

## What a detection costs

Each pass reads pixels back from the GPU, hands them to the detector and processes them. The session is already running AR tracking, rendering a 3D scene, holding GPS and orientation watches open and possibly writing a recording, and detection competes with all of it for the same budget. Three consequences, in increasing order of severity:

- **Frame rate.** Detection takes time from the render budget. A dropped frame in AR is not cosmetic: the world stutters.
- **Battery.** The user is walking, possibly for a while, and probably has other plans for that charge.
- **Thermal throttling.** A phone in direct sunlight, with camera and GPU running hard, reaches its thermal limits within minutes. The system throttles, and everything degrades at once: tracking quality, frame rate, GPS duty cycle. There is no warning. The experience gets worse the longer someone uses it.

## What detecting every frame would buy

Almost nothing. Someone who points a phone at a printed code is aiming, and holds it there for a second or more. At 10 Hz you get ten chances at that code. At 60 Hz you get sixty chances in which the phone has barely moved: consecutive frames are nearly identical and add no new information.

The extra frames during fast motion are no better. They are blurred, and the detections in them are poor.

Sixty per second is also the wrong number to start from. It is the *render* rate. How often a fresh camera image becomes available is a separate, usually lower number.

## The scheduler

`createDetectionScheduler` makes the rate explicit instead of leaving it to whoever wrote the frame loop. It starts at most one detection per interval, and none while another is still running, so frames are dropped rather than queued. The rate becomes a property of the app instead of the hardware it runs on.

The scheduler takes one interval and keeps it. An app can stop it for good (`dispose`). That fits an experience in which the code is only used for onboarding: detection can end once the alignment is seeded, which is a large saving.

## Changing the rate with the situation

A single interval cannot express these policies:

- **Search:** no marker seen recently. Detect at a moderate rate, because the user may be aiming at one.
- **Tracking:** a marker was just seen and its pose is stable. Detect *less* often: you already know where it is, and the stabiliser can work with what it has.
- **Idle:** no marker in a long while, and the user is walking. Detect rarely, or not at all.

The framework has a second building block for this, one step earlier, at the camera. `createTrackerCaptureGate` decides from moment to moment whether a frame is captured at all. The tour viewer uses it for visitors:

- the full rate, about 8 Hz, while the page asks for the code, while a code of the tour is near, and for 10 seconds after a code was read;
- 1 Hz otherwise, so that a code without a known position is still found.

It covers the search and idle cases. It does not slow down while a code is being tracked.

## Pair it with a quality gate

The duty cycle decides *how often* to look. Whether **this particular frame** is worth processing is a separate question: a motion-blurred or near-black frame will not yield a good detection, so it could be discarded before the expensive work. The framework has [an image-quality gate](https://github.com/cs-util-com/location-based-webxr/wiki/The-blur-gate) that judges this, but today it runs in the recorder's capture path, not in front of the detector. Pairing the two is the obvious next step.

## The general rule

Schedule sensor processing on mobile against **how fast the world changes and how fast the user acts**, not against how fast the hardware can produce data.
