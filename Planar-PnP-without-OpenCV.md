<!--
blog-meta
status: draft
date: 2026-08-20
slug: planar-pnp-without-opencv
description: Solving a flat marker's 6-DoF pose needs a few hundred lines of linear algebra, not a multi-megabyte WASM build.
tags: computer-vision, pnp, javascript, webxr
-->

# Planar PnP without OpenCV

To place a 3D overlay on a printed marker you need its pose: where it is and how it is turned, relative to the camera. This is the Perspective-n-Point (PnP) problem, and the usual answer on the web is an OpenCV build compiled to WebAssembly. For a flat marker you do not need it. The framework solves the pose in a few hundred lines of plain JavaScript and has no OpenCV dependency.

## What the problem is

You know three things:

- the marker's corners in its own coordinates: a square lying flat on `z = 0`;
- where those four corners landed in the image;
- the camera's intrinsics, which in WebXR you can derive from the session's projection matrix.

You want the rotation and translation that map the first onto the second.

The general PnP problem, with arbitrary 3D points, is involved. The **planar** case is a different and much smaller problem. All object points share a plane, and the mapping between two planes under perspective is a homography, a 3×3 matrix you can estimate directly by solving a small linear system. From a homography and known intrinsics you can decompose the rotation and translation analytically. The IPPE approach (Infinitesimal Plane-based Pose Estimation) does this.

## The two-fold ambiguity

A planar target viewed through a perspective camera admits **two** plausible poses: the plane tilts toward you or away. Both can reproject the corners almost equally well, most of all for a small code seen nearly head-on. A naive marker overlay then flickers between two orientations, because the solver switches between the two answers.

The single-frame solver, `PlanarPnpSquare`, generates the candidates and picks the one with the lowest reprojection error. It has no memory of the previous frame. That is simple and stateless, and it can pick the wrong tilt when the errors are nearly equal.

The tilt is resolved in a second step, over several frames. `solveQrPoseMultiView` solves one rotation jointly over several detections from different camera positions, which the phone's tracking supplies. A wrong tilt that fits one view does not fit the others. `createFusedQrPoseTracker` runs this over a window of recent detections and reports the pose as stable only once at least five views agree. The tour viewer and the recorder use this fused pose for their GPS votes. When all views are nearly head-on, some uncertainty about the tilt remains.

## The pieces

The single-frame solve is a handful of small functions:

- **`validateQuad`** and **`signedQuadArea`**: sanity checks on the detected quad before anything else runs.
- **`homographyFromCorrespondences`**: the linear system from four point pairs. The image points are normalised with the intrinsics first.
- **`solveLinear`**: a small dense solver.
- **`ippePoseCandidates`**: from the homography to the candidate poses.
- **`nearestRotation3x3`**: projects a nearly orthonormal matrix onto the closest true rotation, because floating-point errors leave it slightly off.
- **`reprojectionErrorPx`**: the residual as a quality signal. `solveQrPose` rejects a pose above 4 px by default.

Each is pure: numbers in, numbers out, no state, no I/O. So you can test the solver with generated input: take a random pose, project the corners through it, and assert that the solver recovers the pose to a tolerance. That test is worth more than any amount of visual inspection.

## Why not ship OpenCV

- **Size.** An OpenCV WASM build is megabytes, which matters on a page that people open outdoors on mobile data.
- **Startup cost.** Fetching, compiling and instantiating a large WASM module competes with getting the AR session running.
- **Surface area.** The whole library ships to use one function.
- **Debuggability.** When a pose is wrong, stepping through your own code beats bisecting a foreign build.
- **Determinism in tests.** Plain JavaScript runs in the same test runner as everything else, with no binary to load.

The counter-argument: OpenCV's implementations are tested against decades of edge cases, and rewriting numerical code is how subtle bugs are born. That is a strong argument **when you need the general case**. For a square target on a plane, the algorithm is small enough to understand completely and test exhaustively.

So before you import a large library for one function, work out whether your case is the general one or a special one with its own, smaller solution.
