<!--
blog-meta
status: draft
date: 2026-08-20
slug: poses-that-contradict-the-world
description: A solved marker pose can fit the image perfectly and be physically impossible. A model built from depth can tell.
tags: computer-vision, depth, robustness, ar
-->

# Poses that contradict the world

A pose solver returns an answer for whatever you feed it. Its reprojection error tells you that the answer fits the *image*. It cannot tell you that the answer fits the *world*. A second source, the depth stream, can contradict it.

## How a pose with a small residual can be wrong

- **The two-fold ambiguity.** A flat target admits [two poses that reproject almost identically](https://github.com/cs-util-com/location-based-webxr/wiki/Planar-PnP-without-OpenCV). With the wrong one, the overlay is tilted the opposite way.
- **A misdetected quad.** If the detected corners are subtly wrong (motion blur, a partially hidden code, a reflection), the solver faithfully solves the wrong problem.
- **A wrong size.** A wrong edge length yields a pose at the wrong distance that is perfectly consistent in the image.
- **A code on a screen or in a reflection.** The detector sees a valid code that is not where the geometry says it is.

Demanding a lower reprojection error does not help, because these cases **have** low residuals. A tighter threshold rejects good detections at range and at awkward angles, and keeps the confidently wrong ones.

## What the depth model can say

From a session's depth stream, the framework can build an occupancy grid: a voxel model of which parts of the space are occupied ([how it is built](https://github.com/cs-util-com/location-based-webxr/wiki/Physics-against-the-real-world)). A printed marker is a physical thing on a physical surface, so a solved pose makes claims that the grid can check:

- **Is there a surface where the marker claims to be?** A code floating in empty space, a metre in front of the wall, is not a code.
- **Is anything solid between the camera and the marker?** If the line of sight passes through occupied space, the marker could not be seen from here.

`checkQrPlausibility` asks these two questions. Its verdicts are *plausible*, *floating*, *behind-surface* and *no-grid*.

**It is a function you can call, not a gate that is running.** The QR tracking controller has an optional slot for it (`isPlausible`), and no app fills that slot today.

## What it catches and what it does not

The check takes the marker's **centre point**, not its full pose.

- **A wrong size can be caught,** because it moves the centre toward or away from the camera, off the real surface. The error has to exceed the tolerance: 1.5 voxels by default, which is 24 cm at the framework's recommended voxel size of 16 cm.
- **The tilt flip is not caught.** The check does not compare the marker's plane with the wall it is taped to. What resolves the flip in most cases is a joint solve over several views from different angles, described in [Planar PnP without OpenCV](https://github.com/cs-util-com/location-based-webxr/wiki/Planar-PnP-without-OpenCV).
- **The occlusion test is a scan over the occupied cells,** not a ray traversal. The framework does have voxel traversal, but does not use it here; it carves free space into the grid with it.

## Practical limits

- **No depth, no check.** Without a grid the pose counts as unverified, not as rejected. Otherwise devices without depth would lose marker support entirely.
- **Early in a session the grid is empty.** A missing surface means nothing until the user has looked at that space.
- **Moving things break it.** A code held in someone's hand keeps disagreeing with a grid built a few seconds ago: correct, but not useful. A marker used as an anchor [has to be fixed and surveyed](https://github.com/cs-util-com/location-based-webxr/wiki/A-QR-code-as-a-survey-point) anyway.

## The principle: use a second sensor to find contradictions

Sensor fusion is usually discussed as combining measurements to reduce noise. It can also **detect contradictions**. When two sensors can answer the same question, their disagreement is an error signal, and it catches failures that a confidence score from one sensor cannot see. Here the solver reasons about the colour image and the grid comes from depth, so both would have to fail in a matching way to agree on a wrong answer.

The same idea applies elsewhere in this project: GPS observations are checked against the motion from the phone's tracking, and a marker's stated size can be checked against a measured one.
