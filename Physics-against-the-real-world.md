<!--
blog-meta
status: draft
date: 2026-08-20
slug: physics-against-the-real-world
description: Balls that bounce off your actual furniture, reconstructed live from the depth stream, and the same thing running on a desktop from a recording.
tags: physics, depth, occupancy, three.js
-->

# Physics against the real world

In the [physics demo](https://gps.csutil.com/physics/), a virtual ball bounces off a real table. The app does not assume an invisible plane there: the ball hits the shape of the actual room, reconstructed while you look at it.

## From depth samples to something you can collide with

WebXR's depth feature gives you a per-frame depth buffer: for each pixel, roughly how far away that bit of the world is. It is a picture of distances from one viewpoint, which a physics engine cannot use. Turning it into geometry takes three steps:

1. **Unproject.** Each depth sample plus the camera intrinsics and pose gives a 3D point in world space. `unprojectDepthPoint` and the depth-grid helpers do this.
2. **Accumulate into voxels.** Points from many frames and viewpoints go into an `OccupancyGrid`, a sparse set of voxels (small cubes of space) that marks which cells contain surface. Walk around, and the parts you saw from different angles fill in.
3. **Mesh it.** `meshOccupiedCells` converts the voxels into a surface mesh plus a list of axis-aligned boxes. Either can back a collider. The demo uses the triangle mesh for both occlusion and physics, so the two can never disagree about where the wall is.

## Why voxels rather than a mesh straight from depth

Meshing each frame's depth directly is possible, but the surface shimmers, because depth noise changes every frame. A ball colliding with it jitters.

Voxels quantise. A cell is occupied or it is not, and small variations between frames do not change that. In the demo, an established cell also stays occupied when one frame's depth is nonsense; only repeated contradicting readings clear it. The result is a stable world to collide with. The price is coarse detail, which is right for physics and wrong for photorealistic rendering.

## The desktop half

The demo runs in two modes that share the reconstruction and the physics:

- **On a phone**, in a live WebXR session, it reconstructs the room around you as you look, and you launch balls along your aim.
- **On a desktop**, it replays a recorded walk. The same occupancy mesh is built from the *replayed* depth stream, in a deterministic world.

The second mode is what makes the first practical to develop. Tuning collisions is a loop of small changes and immediate judgement, which is miserable while standing in a room holding a phone. At a desk, against a recording of that room, the geometry is identical in every run.

It also makes the behaviour testable: a deterministic world and a deterministic launch produce a deterministic trajectory, which a test can assert.

## What is hard about it

- **Unobserved space is not empty space.** The grid knows only the surfaces the camera has seen. If you treat unknown as empty, balls fly through the wall you have not looked at yet.
- **Latency.** Reconstruction lags behind observation. A surface that just came into view is not collidable for a moment.
- **Depth quality outdoors.** Limited range and bright light [degrade depth outdoors](https://github.com/cs-util-com/location-based-webxr/wiki/Depth-on-the-web), so the demo works best indoors.
- **Voxel size.** Too coarse, and thin objects vanish. Too fine, and memory and meshing costs climb quickly.

## What else the grid is for

The occupancy grid is infrastructure beyond this demo. A solved marker pose can also be [checked against it](https://github.com/cs-util-com/location-based-webxr/wiki/Poses-that-contradict-the-world), so that a pose which puts a code in mid-air can be rejected.
