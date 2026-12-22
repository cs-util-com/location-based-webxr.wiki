<!--
blog-meta
status: draft
date: 2026-08-20
slug: hud-stacking-in-webxr
description: DOM overlay in an immersive session is a different environment with the same API surface. What actually breaks, and the convention that prevents it.
tags: webxr, dom-overlay, ui
-->

# HUD stacking in WebXR

WebXR's DOM overlay feature keeps your interface in HTML during an immersive
session, with real buttons, real text rendering and real accessibility. One
rule matters most: **everything visible in AR must be a DOM descendant of the
overlay root you handed to the session.** A HUD element outside it looks fine
before AR starts and vanishes when the session begins.

## What DOM overlay is

During an `immersive-ar` session with DOM overlay, the browser composites one
designated DOM element and its subtree over the camera feed and your rendered
3D, and nothing else from the page. Inside that element it is still the DOM: CSS
applies, events fire, your framework renders normally.

The surrounding assumptions change:

- **There is one overlay root**, not one per component.
- **The compositor decides stacking between the overlay and the 3D content.**
  Your `z-index` orders elements *within* the overlay. It says nothing about
  the relationship between the overlay and the scene, and it cannot bring back
  an element outside the root.
- **The viewport is not the page.** Notches, system UI and browser chrome
  behave differently in an immersive session than in the page you tested at
  your desk.
- **Pointer events are contested.** The same tap can plausibly mean "press
  this button" and "place an object on that surface". Something has to
  arbitrate, and by default the DOM wins where the DOM is.

## The two failures

- **An element disappears.** It is a sibling of the overlay root instead of a
  descendant, so the browser stops drawing it the moment the session starts.
- **An element eats taps meant for the world.** Typically it is a control panel
  in the middle of the screen, or a transparent container that swallows taps
  across a large area. The AR interaction stops working, and with a transparent
  container nothing on the screen shows why.

Both come from something being in the wrong place in the DOM, and you find
either of them only by suspecting the overlay first.

## The convention that prevents them

- **Nest every HUD element inside the overlay root.** In this repository a
  repo-level test checks the nesting in the apps' HTML, because the mistake
  otherwise shows only on real AR hardware. The
  [framework README](https://github.com/cs-util-com/location-based-webxr/blob/main/GpsPlusSlamJs_AppFramework/README.md#dom-overlay--hud-stacking-convention)
  has a right and a wrong example.
- **State a stacking order within that root**, so components stop fighting
  over `z-index`.
- **Reserve the centre.** The middle of the screen belongs to the world. Put
  controls at the edges, where a hit-test tap is not going to land.
- **No tap-absorbing full-size containers.** Give a wrapper
  `pointer-events: none` and its interactive children an explicit
  `pointer-events: auto`.

## Testing it

A screenshot does not show a tap-eating element, because the element is
transparent. A test that asserts *where* interactive elements are does catch it.

A desktop browser with a fake session does not reproduce the notch, the system
bars or the thumb. So the only complete test for an outdoor AR interface is a
person with a phone, in a session, outdoors.

## Choosing HUD or 3D

- **DOM overlay** for anything text-heavy, interactive or accessible: buttons,
  status lines, sliders, error messages. Crisp text and real focus handling are
  worth a lot.
- **3D scene** for anything that must relate to the world: an arrow pointing
  at an off-screen target, a ring around a waypoint, a distance label that
  should feel attached to a thing rather than to the glass.

The [wayfinding HUD](https://github.com/cs-util-com/location-based-webxr/wiki/A-wayfinding-HUD-that-does-not-flicker)
in this project is the second kind on purpose: edge arrows and rings are
computed from the geometry of where targets are, so they belong in the scene
where that geometry lives, not in a DOM layer that would have to be told about
it.
