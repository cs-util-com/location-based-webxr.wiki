<!--
blog-meta
status: draft
date: 2026-08-20
slug: depth-on-the-web
description: WebXR gives you a per-frame depth buffer on supported devices. What it is good for, and where it will disappoint you.
tags: webxr, depth, mobile, computer-vision
-->

# Depth on the web

The WebXR depth-sensing API hands your page, per frame, an estimate of how far away the world is at each point. It can improve many features. It is too uneven, across devices, light and surfaces, to be what a feature depends on.

## What you get

You get a depth buffer aligned with the camera view, and what you need to turn a sample into a 3D point: intrinsics and the camera pose. From there you can:

- **Unproject one sample** to a point in world space (`unprojectDepthPoint`, `createDepthUnprojector`).
- **Sample on a grid** rather than per pixel (`DepthSampler`, `createDepthGridLookup`), since you rarely need full resolution and it is expensive on a phone.
- **Accumulate across frames** into a persistent model, the occupancy grid (`OccupancyGrid`), because a single frame describes only what is visible from one place.

These framework helpers save you from deriving the same projection maths again.

## What it is good for

- **Measuring physical objects.** The real edge length of a printed marker [can be measured from depth](https://github.com/cs-util-com/location-based-webxr/wiki/Measuring-a-QR-codes-real-size-from-the-depth-map) instead of being configured by a human, which avoids errors that are silent and hard to diagnose.
- **Occlusion.** Knowing that a real object is in front of a virtual one is what makes the composite look like a scene rather than a sticker.
- **Collision geometry.** Accumulated depth becomes a voxel model and then a mesh, which lets [virtual objects interact with real surfaces](https://github.com/cs-util-com/location-based-webxr/wiki/Physics-against-the-real-world).
- **Plausibility checks.** Depth can contradict a conclusion drawn from the colour image, for example a solved marker pose that floats a metre off the wall. This is the most valuable use of a second sensor and the one most often overlooked; [Poses that contradict the world](https://github.com/cs-util-com/location-based-webxr/wiki/Poses-that-contradict-the-world) describes it.

## Where it disappoints

- **Resolution is low.** It is far lower than the colour camera's, and often interpolated. Fine structure such as railings, wires and thin table legs is not reliably there.
- **Edges are the worst case.** At a depth discontinuity a sample may belong to either side, exactly where you most want accuracy. Sample slightly inside a boundary rather than on it.
- **Range is limited, and error grows with distance.** Depth is a near-field measurement: useful at room scale, not across a plaza. An outdoor scene mostly is not near-field, so outdoors this matters even more than the light.
- **Sunlight hurts.** Depending on the sensing technology, bright outdoor light degrades depth substantially.
- **Reflective and transparent surfaces give wrong values.** On glass, water and polished floors the depth is not noisy but wrong: it reports whatever is reflected.
- **Support varies.** Not every device or session exposes depth.

## The design consequence: an enhancement with a defined fallback

A feature that requires depth excludes devices without it, breaks in sunlight and fails on glass. A feature that uses depth when it is there is better where depth is good and ordinary where it is not. So define what each depth feature does when depth is missing, and know which of your features would vanish without it.

In this project, which is mostly about outdoor AR:

- **Marker size** can be measured from depth when none is stated. Without depth, a size has to be given or estimated from several views.
- **Marker poses** can be checked against reconstructed geometry, and count as unverified, not as rejected, when there is nothing to check against.
- **The physics demo** does require depth. It is a demo, and it works best indoors.
