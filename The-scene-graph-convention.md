<!--
blog-meta
status: draft
date: 2026-08-20
slug: the-scene-graph-convention
description: One group node decides whether your content is corrected by GPS alignment or left exactly where you put it.
tags: three.js, ar, architecture
-->

# The scene-graph convention

There is one structural rule in this framework that, once understood, answers
a surprising number of "why is my object behaving like that" questions.

**World-anchored content goes inside the AR world group. Everything else does
not.**

## What the group is

The scene has a dedicated group node — retrievable via `getArWorldGroup()` —
which carries the current GPS↔AR alignment transform. When the estimator
refines the alignment, that node's transform is what changes.

Because three.js composes transforms down the graph, every descendant inherits
the correction automatically. Add a model to that group at the position
implied by its GPS coordinate, and it stays correct as the estimate improves,
without any per-object update code.

Content parented elsewhere — directly to the scene, or to the camera — is
untouched by alignment. That is not an oversight to route around; it is the
other half of the feature.

## Three places to put something

- **Inside the world group** — a waypoint, a POI label, a shared placement.
  Its truth is a coordinate on Earth; the alignment maps that to the session.
- **In the scene, outside the group** — the trail of the user's own path, a
  marker they placed by hand this session, a temporary effect. Its truth is
  where it is, in this session, and an alignment correction has no business
  moving it.
- **On the camera** — HUD elements, reticles, edge arrows. Its truth is screen
  space.

Almost every placement bug in a location-based app is one of these three
choices made wrong, and the symptom is usually blamed on tracking.

## The symptoms, mapped back

- **"My hand-placed decoration keeps sliding off the bench."** It is inside
  the world group and inheriting corrections. The user aimed it; leave it in
  the local frame.
- **"My waypoint is fine at first, then wrong after a walk."** It is *outside*
  the world group with a position computed once at placement time. It missed
  every correction since.
- **"My distance label swims when I turn my head."** It is world-parented when
  it should be camera-parented.
- **"Everything is in the right place but the whole scene is rotated."** The
  group's transform is doing exactly its job with a heading estimate that has
  not yet converged. Walk a few metres.

## Why a convention rather than an API

The framework could have offered `addWorldObject()` and `addLocalObject()` and
hidden the group. It exposes the graph instead, and the reason is that you are
writing a three.js app.

You already know how to parent, group, traverse, raycast and dispose. Wrapping
that in a bespoke object API would mean re-exposing all of three.js through a
narrower door and blocking anything the door did not anticipate. Naming a node
and documenting what it means costs one paragraph and blocks nothing.

The scene node names are available as constants (`SCENE_NODE`) so the
convention is greppable rather than folkloric, and `getScene()`,
`getArWorldGroup()`, `getCamera()` and `getCurrentArPose()` give you the live
graph whenever you need it.

## The rule of thumb

Before adding anything to the scene, ask what the object's *truth* is:

- A coordinate on Earth → world group.
- A position in this session → scene.
- A position on the screen → camera.

Then parent it accordingly, and the alignment system does the rest — including,
importantly, the part where it leaves your object alone.
