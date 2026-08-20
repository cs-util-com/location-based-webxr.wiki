<!--
blog-meta
status: draft
date: 2026-08-20
slug: from-a-recorded-session-to-colmap
description: Posed camera frames with GPS attached are exactly what photogrammetry and Gaussian splatting want. The AR session already produces them.
tags: colmap, gaussian-splatting, photogrammetry, reconstruction
-->

# From a recorded session to COLMAP and Gaussian splatting

A side effect of recording AR sessions is that you end up holding something
the 3D reconstruction world would like: camera frames that are already
**posed**, captured on a walk, with GPS attached.

## Why posed frames matter

Structure-from-motion pipelines like COLMAP normally begin by working out
where each photo was taken. That step — feature matching, then bundle
adjustment across every image pair — is the slow and fragile part. It is where
reconstructions fail on textureless walls, repeated patterns and slow-moving
capture, and it scales badly with image count.

An AR session skips it. The device's visual-inertial odometry already
estimated the camera pose for every frame, at frame rate, using both camera and
IMU. When the recorder captures a camera frame it captures the pose alongside
it.

So the input to reconstruction is not "a folder of photos" but "a folder of
photos with known extrinsics" — a substantially easier problem. Poses can be
used as initialisation, which converges faster and more reliably, or as
constraints.

## And GPS makes it georeferenced

The second thing the recording carries is a GPS track aligned to those poses.
That gives the reconstruction something photogrammetry usually lacks entirely:
**absolute position and scale**.

A conventional SfM reconstruction is correct up to an unknown similarity
transform — right shape, arbitrary scale, arbitrary position, arbitrary
orientation. Getting it into world coordinates means ground control points or
manual alignment. Here the alignment between local and world coordinates is
the thing the whole system estimates as a matter of course, so the output can
be placed on a map without extra survey work.

That is the difference between "a nice 3D model of a building" and "a 3D model
positioned where the building is".

## What people do with it

- **Gaussian splatting**, which wants many posed images from varied
  viewpoints — precisely the shape of data a walk produces. Recorded ZIPs can
  be opened directly in third-party tooling such as
  [LichtFeld-Studio](https://github.com/MrNeRF/LichtFeld-Studio), and viewed
  with [colmapview.github.io](https://colmapview.github.io/).
- **Site documentation** — walk a site once, keep a geo-anchored 3D record of
  how it looked on that date.
- **Content authoring** — reconstruct the place, author AR content against the
  reconstruction indoors, deploy it to the real location where the alignment
  puts it back in the same spot.
- **Evaluation** — a reconstruction is an independent check on the alignment.
  If your fused trajectory and the SfM-recovered trajectory disagree, one of
  them is wrong, and that is information you did not have before.
- **ML training data** — synchronised camera, depth, pose and GPS is a
  respectable multimodal dataset, and hard to collect at scale by other means.

## Honest limits

- **Phone frames captured while walking are not survey photography.** Motion
  blur, rolling shutter and automatic exposure changes all hurt.
  The image-quality gate helps by dropping the worst frames before they are
  ever stored.
- **Odometry poses drift.** They are excellent locally and accumulate error
  over a long walk, so they are a strong *initialisation* rather than ground
  truth to be trusted blindly.
- **GPS gives metres, not centimetres.** Georeferencing inherits GNSS
  accuracy, which is the right precision for placing a building and the wrong
  one for aligning to a doorframe.
- **Coverage is what the user walked.** Reconstruction quality follows
  viewpoint variety, and a person walking a path provides much less of it than
  someone deliberately orbiting a subject.

## The point

None of this required building a capture rig or a reconstruction pipeline. It
falls out of recording an AR session honestly — every channel, time-synchronised,
in a portable file.

Which is a reasonable argument for capturing more than the immediate task
demands. The recordings made to debug alignment turn out to be a dataset, and
datasets outlive the reason they were collected.
