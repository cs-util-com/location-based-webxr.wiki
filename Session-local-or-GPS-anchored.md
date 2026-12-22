<!--
blog-meta
status: draft
date: 2026-08-20
slug: session-local-or-gps-anchored
description: Not everything in a location-based app wants a location. A decision procedure for which frame each object belongs in.
tags: ar, architecture, gps
-->

# Session-local or GPS-anchored?

In a location-based AR app you decide per object, not once: does this thing live
in the session's local coordinate frame, or is it tied to a place on Earth?

A wrong choice does not crash. It shows up as a slow feeling of wrongness that
is hard to attribute later, so it is worth deciding deliberately.

## The two kinds of object

Both live inside the AR tracking frame (`arWorldGroup`), so both ride with the
camera and stay visually stable. They differ in **whether the local position is
fixed or derived from a coordinate**.

- **Session-local.** The object keeps a fixed position in the tracking frame and
  stays nailed to its spot for the whole session. Its GPS position drifts as the
  alignment is corrected, so it cannot be replayed or shared by coordinate. When
  the session ends it is gone unless you saved something yourself.
- **GPS-anchored.** The object's truth is a latitude and longitude. Created
  through `createGpsAnchor`, it is corrected toward that coordinate as the
  alignment improves. It survives a reload, can be replayed later, and can be
  handed to another device.

A third placement, the scene root, keeps the world pose exactly right but
appears to float; [the scene-graph convention](https://github.com/cs-util-com/location-based-webxr/wiki/The-scene-graph-convention)
explains why and when that is good enough.

## The decision procedure

Ask one question: **if a second person opened this experience on their phone,
should they see this object in the same physical place?**

If yes, it is GPS-anchored. If it is meaningless to them, because it exists only
in this session, for this user, as a result of something they just did, it is
session-local.

- **A trail of where the user walked** is session-local. An alignment update
  does not change where they walked, so it should not nudge the trail.
- **A waypoint on a tour** is GPS-anchored. It exists before the user arrives
  and after they leave.
- **A decoration the user placed by hand on a specific bench** is session-local,
  even though it is "in a place". The user meant *there, where I put it*, not
  *at these coordinates*. Correcting it toward GPS moves it away from where they
  aimed.
- **A shareable placement**, the thing another person opens by link, is
  necessarily GPS-anchored. There is nothing else to send.
- **A HUD element** is neither. It belongs to the camera, not the world, and in
  a WebXR session it has
  [its own set of rules](https://github.com/cs-util-com/location-based-webxr/wiki/HUD-stacking-in-WebXR).

## The failure modes

**Everything anchored.** Each individual correction is defensible, but over time
the app keeps moving things the user carefully positioned. Users read this as a
bug and are not wrong.

**Everything local.** Nothing persists and nothing can be shared. The app is a
diorama that is gone on reload, and its "location-based" claim comes down to a
proximity check at startup.

**Deciding by convenience.** Local is easier to implement, so early prototypes
tend to make everything local, and the persistence requirement then arrives as a
rewrite. Deciding per object up front costs nothing and prevents that.

## A worked example

A GPS-anchored scavenger hunt has five kinds of content in three different
frames, which is normal:

- **Hidden objects at fixed coordinates:** GPS-anchored. They are the game;
  every player must find them in the same physical spot.
- **A "found it!" burst of particles:** session-local, and momentary. Nobody
  else needs it.
- **The path the player walked, drawn behind them:** session-local.
- **A marker the player drops to remember where they parked:** session-local if
  it lasts one session, GPS-anchored as soon as it has to survive the app
  closing.
- **Distance and direction indicators:** camera-space HUD, driven by the
  anchored objects' positions.
