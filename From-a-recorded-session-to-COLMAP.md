<!--
blog-meta
status: draft
date: 2026-08-20
slug: from-a-recorded-session-to-colmap
description: Posed camera frames with a GPS track alongside are what photogrammetry and Gaussian splatting want. The AR session already produces them.
tags: colmap, gaussian-splatting, photogrammetry, reconstruction
-->

# From a recorded session to COLMAP and Gaussian splatting

A recorded AR session contains what 3D reconstruction tools need as input:
camera frames that are already **posed**, captured on a walk, with a GPS track
alongside. The recorder writes them into the session ZIP together with a COLMAP
model (`sparse/0/`: cameras, images and points).

## Why posed frames matter

Structure-from-motion pipelines like COLMAP normally begin by working out
where each photo was taken. That step (feature matching between images, then
bundle adjustment) is the slow and fragile part. It is where reconstructions
fail on textureless walls, repeated patterns and slow-moving capture, and it
scales badly with image count.

An AR session already has an estimate. The device's visual-inertial odometry
tracks the camera pose at frame rate, using both camera and IMU, and when the
recorder captures a camera frame it captures the pose alongside it.

So the input to reconstruction is a folder of photos with known extrinsics,
which is a substantially easier problem than a folder of photos. The poses can
be used as initialisation, which converges faster and more reliably, or as
constraints.

## Posed, not georeferenced

A conventional structure-from-motion reconstruction is correct only up to an
unknown similarity transform: right shape, but arbitrary scale, position and
orientation. Getting it into world coordinates normally means ground control
points or manual alignment.

A recording has the raw material for absolute position and scale, because it
also carries a GPS track, time-synchronised with the poses. The transform
between local and world coordinates is what the whole system estimates anyway.

**The export does not apply that transform.** The camera poses are written in
the AR session's own frame, with only a fixed axis flip so that viewers show the
model upright. Whoever holds both the poses and the GPS track can georeference
the result themselves.

When you do that, **do not use earth-centred coordinates.** Every common
Gaussian-splatting trainer stores geometry in 32-bit floats, and at
earth-radius magnitudes the gap between two representable values is half a
metre. Positions snap to that lattice, and the gradients that should nudge them
are smaller than one step, so the optimiser stalls. A local east-north-up frame
with a recorded origin survives the whole chain. COLMAP's model files have
nowhere to record that origin, so it has to travel in a sidecar file of your
own.

## What people do with it

- **Gaussian splatting** wants many posed images from varied viewpoints.
  Recorded ZIPs can be opened directly in third-party tools such as
  [LichtFeld-Studio](https://github.com/MrNeRF/LichtFeld-Studio) and viewed
  with [colmapview.github.io](https://colmapview.github.io/).
- **Site documentation:** walk a site once and keep a 3D record of how it
  looked on that date, with the GPS track to place it.
- **Content authoring:** reconstruct the place and author AR content against
  the reconstruction indoors rather than on site. Without georeferencing this
  works within a session's own frame, not across devices.
- **Evaluation:** a reconstruction is an independent check on the alignment.
  If your fused trajectory and the trajectory recovered by structure-from-motion
  disagree, one of them is wrong.
- **ML training data:** synchronised camera, depth, pose and GPS form a
  multimodal dataset that is hard to collect at scale by other means.

None of this needs a capture rig, only a session recorded with every channel.
That is a reason to capture more than the immediate task demands: recordings
made to debug alignment are also a dataset.

## Limits

- **Phone frames captured while walking are not survey photography.** Motion
  blur, rolling shutter and automatic exposure changes all hurt. The recorder's
  [image-quality gate](https://github.com/cs-util-com/location-based-webxr/wiki/The-blur-gate)
  drops the worst frames before they are stored.
- **Odometry poses drift.** They are excellent locally and accumulate error
  over a long walk, so they are a strong *initialisation* rather than ground
  truth.
- **GPS gives metres, not centimetres.** Georeferencing inherits GNSS
  accuracy, which is the right precision for placing a building and the wrong
  one for aligning to a doorframe.
- **Coverage is what the user walked.** Reconstruction quality follows
  viewpoint variety, and a person walking a path provides much less of it than
  someone deliberately orbiting a subject.
