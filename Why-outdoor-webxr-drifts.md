<!--
blog-meta
status: published
date: 2026-12-21
slug: why-outdoor-webxr-drifts
description: Outdoor web AR content moves for two separate reasons: the phone's own tracking, and the fit between that tracking and GPS. What each layer does, and what a printed code adds.
tags: webxr, ar, gps, three.js
-->

# Why outdoor WebXR drifts, and which layer is to blame

Content in outdoor web AR can move for two separate reasons, and each has its own fix.

The phone's own **tracking can lose its footing**, or the **fit between that tracking and GPS** can be off. This project works mainly on the second. Knowing which layer moved tells you whether a printed QR code, a short walk or nothing at all will help.

## Layer one: the phone tracks itself

### When the tracking slips, *everything jumps together.*

When a page enters a WebXR `immersive-ar` session, the browser's AR runtime fuses the camera with the motion sensors and reports the phone's pose (position and rotation, 6 degrees of freedom) every frame. On Android that runtime is ARCore. The framework consumes this pose and does not reimplement it. It can, if an app switches it on, move placed content back after a jump of the tracking.

Layer one decides whether a virtual cube stays on the ground while you step around it. Its coordinate system starts wherever the session started and points wherever the phone pointed. It knows nothing about north or latitude.

The tracking can also creep slowly instead of jumping. Everything virtual still moves together.

#### Lawns, and which phones this works on

The framework README says that this odometry stays usable through short stretches with few visual features, such as a lawn.

The project supports this layer on Android with Chrome only. Safari and the other mainstream iOS browsers do not offer `immersive-ar` sessions, so on an iPhone the recorder app switches to replay mode and the tour page offers a "Copy link" button for a phone that can run AR.

## Layer two: fitting the local frame to the planet

### When the fit is off, the object *stands calmly in the wrong place.*

To put a model at a latitude and longitude, something has to estimate the transform between that arbitrary local frame and the Earth. The alignment core, the npm package `gps-plus-slam-js`, does that.

<!-- figure: fit -->

#### What the fit is made from

Each GPS fix is one noisy observation, paired with the odometry pose of the same moment; the core fits the transform to the fixes it holds, weighted and with outlier rejection, and refines it as fixes arrive instead of re-snapping to each one.

### *Walking* gives the fit its geometry.

The shape of the path in local coordinates has to match the shape of the path in GPS coordinates, and only some rotations and offsets make both agree. The same mechanism lets the heading come from the user's motion instead of the compass once they have walked a few metres.

Standing still teaches the estimate about receiver noise, not about geometry, so the first moments of a session are its weakest.

<!-- figure: walk -->

#### How fast does it improve?

The framework README deliberately quotes no single convergence time. The one measurement the project has, over 51 recordings, puts the median at about two minutes to come within a metre of the estimate's own final answer, with about 7 m still left at about twenty seconds. That number measures distance to the final answer, not to surveyed ground truth, and it rests on that one corpus.

No measurement against surveyed points exists yet, so the project makes no claim of sub-meter accuracy against the real world.

## How a correction reaches the screen

### The object moves *while you look away.*

<!-- figure: away -->

Single objects get one more rule. An object placed with `createGpsAnchor` holds its pose while any part of it is on screen. Once it and its new place are out of view, it takes its own remaining correction. Small differences are left alone: by default anything under about 2 m, and more for an object further away.

The exceptions, where it corrects at once, are a code lock, a tracking reset and the first placement of an anchor created with `skipBootstrap`.

#### Where the alignment is applied

An app switches the alignment on with one call, `enableArWorldGroupAlignment`. It is then applied in one place: the matrix of `arWorldGroup`, the group that holds the camera and the AR content. Since framework 1.32.0 (2026-11-24) every alignment change, large or small, is copied into that matrix in the frame it arrives. The framework does not ease it, so the camera and everything in the group move together, and nothing in the group slides against the rest while you look at it. An app that wants smoothing adds it itself; the recorder app does this for its live AR view.

## What a printed code adds

### Once the code is read, the object *starts where the code puts it.*

GPS alignment is weakest at the start, and a printed QR code at a known position fills that gap. The framework detects the code with the browser's built-in `BarcodeDetector`, solves its pose in plain JavaScript and turns that pose into synthetic GPS observations.

A few detections in a row are enough. The placement can then be as accurate as the saved position of the code, not better.

A code does not overrule GPS for good, but in the tour viewer a code saved at the wrong spot pulls the placement toward it for several minutes. So take care over the position when you hang one.

The tour viewer at gps.csutil.com uses this today. A visitor scans the hung code, which opens the tour's start page, and taps "Start the tour". In AR the page places nothing until the phone has recognised the code and its votes have corrected the placement.

<!-- figure: code -->

#### Votes and hold times in the tour viewer

These votes enter through the same action as the phone's own fixes, and each weighs about as much as one fix, so the code does not rigidly re-anchor the scene. In a test with a code saved 15 m off, the placement had still not recovered five minutes after the code's last vote.

After 10 s without a lock the page offers "Continue with GPS only (less accurate)". After the last lock the code keeps voting on every device GPS fix: at full strength for two minutes, then fading linearly to zero over two more, so the hold passes back to GPS gradually. A tour whose file carries no measured code is placed by GPS at once, and the page says so.

The tour viewer casts 16 votes per lock. That number is a trade: with fewer votes GPS pulls the content off the code sooner, with more votes a bad detection is harder to outvote and every GPS fix costs more computing. It was chosen in a simulation. Its cost on a phone has not been measured, and a tour with several codes may want another number.

## What this means for a design

- **A printed code**\
  Content that must sit on one spot from the moment the code is read wants a printed code at a known position.
- **A short walk**\
  Content that must be roughly in a place and stable once you are there (a waypoint arrow, a label on a statue) fits GPS alignment, as long as the user walks for a minute or two first.
- **Neither**\
  Content the user creates during the session (a drawn path, a dropped marker) can stay in the local frame and never needs GPS.

## Try it

The anchor demo runs on an Android phone with Chrome and ARCore: place an object outside and walk around it.

[Open the anchor demo](https://gps.csutil.com/starter/)

The [tour maker](https://gps.csutil.com/tour/) shows the code-first flow; [Make a location-based AR tour in your browser](https://gps.csutil.com/blog/make-a-location-based-ar-tour-in-your-browser/) explains how to build such a tour.

The framework and both apps are [on GitHub](https://github.com/cs-util-com/location-based-webxr) under the Apache License 2.0; the alignment core is a closed-source npm package ([What is open and what is not](https://gps.csutil.com/blog/what-is-open-and-what-is-not/)).

<!--
sources (all paths at main of cs-util-com/location-based-webxr, read 2026-12-21; URLs probed with curl, 200)
- Two layers, framework consumes ARCore odometry, usable through sparse features: GpsPlusSlamJs_AppFramework/README.md:52-58; README.md:48-52
- iOS has no immersive-ar; recorder switches to replay; project supports Chromium on Android: GpsPlusSlamJs_RecorderApp/README.md:304-306
- Tour page "Copy link" on a phone that cannot run AR: GpsPlusSlamJs_TourViewer/README.md:145-147
- Android + Chrome only: GpsPlusSlamJs_TourViewer/README.md:13-14; GpsPlusSlamJs_Landing/index.html:1518-1521
- Core aligns odometry with GPS, refines live, no re-snap: GpsPlusSlamJs_AppFramework/README.md:57; README.md:22 (outlier-rejected observations); GpsPlusSlamJs_AppFramework/src/ar/qr/qr-gps-vote.ts.md:3-4 (weighted alignment + outlier rejection)
- Walking gives the baseline (shape of tracks): GpsPlusSlamJs_AppFramework/README.md:64
- Heading from motion after a few metres: GpsPlusSlamJs_AppFramework/README.md:68
- Standing still = receiver noise, not geometry: README.md:52; first moments weakest: GpsPlusSlamJs_AppFramework/README.md:58
- No single convergence time; 51 recordings, median ~2 min to within 1 m of own final answer, ~7 m at ~20 s, different quantities: GpsPlusSlamJs_AppFramework/README.md:58,65; README.md:52
- No claim of sub-meter accuracy against the real world ("Global placement is as accurate as GPS; local placement can reach sub-meter consistency after some walking"): GpsPlusSlamJs_AppFramework/README.md:60; README.md:56
- arWorldGroup carries the camera: GpsPlusSlamJs_AppFramework/README.md:245
- Opt-in correction of placed content after a tracking jump (enableArSpaceCorrection, 1.32.0): GpsPlusSlamJs_AppFramework/CHANGELOG.md, "AR-space content correction"
- Anchor correction threshold, default 2 m, growing with distance: GpsPlusSlamJs_AppFramework/src/visualization/gps-anchor.ts:297,502
- 1.32.0 2026-11-24, alignment copied into arWorldGroup.matrix in the frame it arrives, no easing, smoothing belongs to the app: GpsPlusSlamJs_AppFramework/CHANGELOG.md:442-453; GpsPlusSlamJs_AppFramework/README.md:263 (end of item 3)
- Recorder adds its own smoothing for live AR: GpsPlusSlamJs_AppFramework/CHANGELOG.md:459-461; GpsPlusSlamJs_RecorderApp/src/ar/wire-ar-scene.ts:38,121
- createGpsAnchor defers on-screen correction regardless of size; corrects at once at code lock, tracking frame switch and the first placement of a skipBootstrap anchor: GpsPlusSlamJs_AppFramework/README.md:72,265; GpsPlusSlamJs_MinimalExample/README.md:34-41
- Session-local content in arWorldGroup: GpsPlusSlamJs_AppFramework/README.md:69,262
- QR detection with native BarcodeDetector: GpsPlusSlamJs_AppFramework/src/ar/qr/qr-frontend.ts.md:3-5; pure-JS pose solving: GpsPlusSlamJs_AppFramework/README.md:24 (pure-JS planar PnP)
- Tour viewer: a wrong saved code pulls for minutes: GpsPlusSlamJs_TourViewer/src/qr-vote-keep-alive.ts.md:101-111
- Votes through recordGpsEvent, about one GPS fix each, no rigid re-anchor: GpsPlusSlamJs_AppFramework/src/ar/qr/qr-gps-vote.ts.md:3-9
- Tour viewer feeds code votes into fusion: GpsPlusSlamJs_TourViewer/src/qr-vote-keep-alive.ts:36-39,201-210
- Start page and "Start the tour" first; places nothing until code recognised and votes corrected placement; 10 s GPS-only offer; no measured code = GPS at once and says so: GpsPlusSlamJs_TourViewer/README.md:29-34,152-162
- Keep-alive: re-votes after every device fix, 120 s hold, 120 s linear fade: GpsPlusSlamJs_TourViewer/src/qr-vote-keep-alive.ts.md:5-9,17-20; GpsPlusSlamJs_TourViewer/src/qr-viewer-mode.ts:120,127,260-263
- 16 votes per lock and what the number trades: GpsPlusSlamJs_TourViewer/src/qr-viewer-mode.ts:100-112
- Design guidance (marker for instant precision, GPS for roughly-placed stable content, local frame for user content): README.md:54; GpsPlusSlamJs_AppFramework/README.md:60,69
- Apache-2.0 repo, closed core: LICENSE; README.md:11
- Links: https://gps.csutil.com/starter/ (200), https://gps.csutil.com/tour/ (200), https://github.com/cs-util-com/location-based-webxr (200)
-->
