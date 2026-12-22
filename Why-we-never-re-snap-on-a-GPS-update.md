<!--
blog-meta
status: draft
date: 2026-08-20
slug: why-we-never-re-snap-on-a-gps-update
description: The teleporting-content bug in every naive location-based app, and the one architectural decision that removes it.
tags: gps, ar, sensor-fusion
-->

# Why we never re-snap on a GPS update

The typical bug of a naive location-based AR app is an architecture chosen by
accident:

```js
navigator.geolocation.watchPosition((pos) => {
  marker.position.copy(gpsToLocal(pos.coords)); // <- the mistake
});
```

Every GPS update moves the content. Consecutive GPS readings differ by metres,
so the content jumps by metres, several times a minute, for as long as the app
runs. Users call this "glitchy" and conclude that browser AR is not ready. What
they have seen is a design that treats each reading as truth.

## What the jump really is

The content did not move. Your *estimate of where the content is* moved, and
you rendered the estimate directly. Two quantities are involved:

- **Where the object is in the world.** A waypoint at a fixed latitude and
  longitude never moves. It is a constant of your application.
- **The alignment: the transform between the AR session's local frame and the
  world.** It is unknown at session start, estimated from evidence, and changes
  as evidence arrives.

Assigning a new position to the object on every reading takes error in the
second quantity and shows it as motion of the first. The user's visual system
is extremely good at detecting motion and knows nothing about your estimator,
so it reads that as the world being unstable.

## Where the correction goes instead

Keep the object where it is in the world, and put the correction into the
alignment:

- The object sits at its GPS coordinate, converted through the current
  alignment, inside the AR world group (`arWorldGroup`, the three.js group that
  also holds the camera).
- Each GPS reading is an **observation** that refines the alignment. It is one
  among many, and outliers are rejected, so one multipath reading off a glass
  façade does not drag the fit.
- The framework writes each new alignment to the matrix of that group in the
  frame it arrives, without easing. The camera and everything in the group move
  together, so no object slides against the others while the user looks at it.
  [Why outdoor WebXR drifts](https://gps.csutil.com/blog/why-outdoor-webxr-drifts/)
  describes this step and what an app can add to it.

After such a change an object can be off its coordinate.
`createGpsAnchor` holds that remaining correction back while the object is on
screen, however large it is, and applies it once the object is out of view.
The rules and the exceptions are in
[Correcting anchors while nobody is looking](https://github.com/cs-util-com/location-based-webxr/wiki/Correcting-anchors-while-nobody-is-looking).

## Why this is a framework's job

Without it, every app that fuses GPS and AR tracking would have to implement
this itself, and most would write the naive version, because that is one line
and looks correct in a demo where you stand still. The failure only appears
when someone walks around outdoors for two minutes. That is the situation the
product exists for, and the least convenient one to test.

## The general principle

This holds outside AR too. Whenever you render an estimated quantity directly,
estimator noise becomes motion the user can see. The fix nearly always has the
same shape: separate the thing being estimated from the thing being displayed,
apply corrections to the model and not to the view, and decide deliberately
which corrections the user is allowed to see.
