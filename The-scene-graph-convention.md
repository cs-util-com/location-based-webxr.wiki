<!--
blog-meta
status: draft
date: 2026-08-20
slug: the-scene-graph-convention
description: Which parent you give an object decides whether it keeps its GPS position or keeps its place on the bench. The answer is less obvious than it looks.
tags: three.js, ar, architecture
-->

# The scene-graph convention

**The scene root is world space. The AR tracking frame is a group inside it.**
Most people assume the opposite on first reading, and this one fact answers a
surprising number of "why is my object behaving like that" questions.

## The layout

```
scene                          ← GPS-aligned (NUE) metres: the WORLD frame
├── arWorldGroup               ← carries the alignment matrix between GPS and AR
│   ├── camera                 ← the WebXR viewer pose
│   └── ar-content             ← anything fixed in AR space
└── ..objects at GPS coords..  ← waypoints, POIs, navigation arrows
```

NUE names the axes: north, up, east.

Most AR frameworks put the tracking frame at the root and hang world content
off a child. Here it is the other way round, deliberately: what is *known*, a
latitude and longitude converted to metres, sits at the root. What is
*estimated*, where the AR session's tracking frame sits in the world, is the
transform on the group.

Your app calls `enableArWorldGroupAlignment` once after AR starts. From then on
the framework writes every new alignment to `arWorldGroup.matrix` in the frame
it arrives, without smoothing it. **The camera lives inside that group, so the
camera moves. Objects parented directly to the scene do not.**

## Where to put an object

Take a waypoint that must stay at its GPS coordinate. The obvious place is the
scene root, at its NUE coordinates, and that is half right. The object's world
pose is then correct for good, because the number never changes. But every time
the alignment is corrected, the *camera* shifts, and to the user a stationary
object seen from a moving camera looks like a moving object. The waypoint
appears to float.

**Being correct in world coordinates and looking correct on screen are different
properties.** So ask what the object's truth is, and then whether it must also
*look* fixed. Three placements answer that:

- **Under the scene root**, at NUE coordinates: for a coordinate on Earth where
  a little floating is acceptable.
  - The world pose is exact and permanent; the object appears to shift whenever
    the alignment is corrected.
  - It is cheap and right for small markers such as reference-point spheres and
    bulk map pins.
- **Inside `arWorldGroup`, at a fixed local transform:** for a position the user
  chose in this session.
  - The object is welded to the AR-tracked world, so it stays visually nailed to
    the spot for the whole session.
  - Its GPS position drifts as the alignment is corrected, so it cannot be
    replayed or shared by coordinate.
  - Typical content: a trail of the path the user walked, a hit-test reticle, a
    decoration they placed by hand on a particular bench.
- **`createGpsAnchor`, inside `arWorldGroup`:** for a coordinate on Earth that
  must look nailed down.
  - The object rides the group with the camera, so it is visually stable.
  - Its target position is always derived from its GPS coordinate and the
    current alignment. The anchor moves the object there when the difference is
    large enough and the object is out of view:
    [how it corrects itself](https://github.com/cs-util-com/location-based-webxr/wiki/Correcting-anchors-while-nobody-is-looking).
  - The factory throws if the object is not a descendant of the group, because
    an anchor under the scene root would lose the stability it exists to
    provide.

The [framework README](https://github.com/cs-util-com/location-based-webxr/blob/main/GpsPlusSlamJs_AppFramework/README.md)
lists a fourth option, `deferredAnchor`, for GPS-world content that follows
corrections without moving while you look at it, except early in a session,
after a tracking reset and at a code lock.

An element at a position on the screen belongs to the camera, not to any of
these. Which kind of content needs which placement is the subject of
[Session-local or GPS-anchored?](https://github.com/cs-util-com/location-based-webxr/wiki/Session-local-or-GPS-anchored)

## Symptoms and their causes

- **"My hand-placed decoration keeps sliding off the bench."** It is a GPS
  anchor and should be a fixed local object inside `arWorldGroup`. The user
  aimed it; corrections move it away from where they aimed.
- **"My waypoint keeps shifting as I walk."** It is parented to the scene root,
  so the camera moves under corrections while it stands still. Make it a GPS
  anchor.
- **"My waypoint was fine, then wrong after a long walk."** It is inside
  `arWorldGroup` at a fixed local transform, so it has been drifting with the
  tracking frame all along.
- **"Everything is in the right place but the whole scene is rotated."** The
  alignment's heading estimate has not converged. Walk a few metres.

## Why a convention and not an API

The framework could have offered `addWorldObject()` and `addLocalObject()` and
hidden the graph. It exposes the graph because you are writing a three.js app:
you already know how to parent, group, traverse, raycast and dispose. A separate
object API would have to expose all of three.js again through a narrower door.

Reach the live graph through `getScene()`, `getArWorldGroup()`, `getCamera()`
and `getCurrentArPose()`. The exported `SCENE_NODE` constants cover the
framework's own internal nodes, not every node named in this article.
