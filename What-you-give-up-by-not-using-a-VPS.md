<!--
blog-meta
status: draft
date: 2026-08-20
slug: what-you-give-up-by-not-using-a-vps
description: Cloud visual positioning is more accurate than fusing GPS with AR tracking. It also requires that someone has already scanned the place your user is standing in.
tags: vps, ar, gps, webxr
-->

# What you give up by not using a VPS

You give up accuracy, instant convergence and a precise way to recover from drift. In exchange, positioning works in places nobody has scanned, without a network connection and without a provider.

A visual positioning service (VPS) localises a phone by matching what its camera sees against a pre-built 3D map of the place. Where such a map exists and is current, a VPS is far more precise than satellite positioning, answers almost instantly, and is not affected by the signal reflections that ruin GPS between tall buildings. This project does not use one: it fuses GPS with the phone's own AR tracking, on the device.

## What you give up

- **Accuracy.** A good VPS fix is accurate to decimetres or better. Without one, global placement is as accurate as GPS, and only local placement (an object staying on its spot while you walk around it) can reach sub-metre consistency, after some walking. That is the difference between content that aligns to a doorframe and content that aligns to a building. If you need the doorframe, no amount of GPS fusion gets you there, and you should use a VPS.
- **Instant convergence.** A VPS localises from a single good camera frame. The fusion needs the user to move before its estimate tightens ([why](https://gps.csutil.com/blog/why-outdoor-webxr-drifts/)), so it is weakest in the first moments of a session, which is when a sceptical user is judging you.
- **Recovery after failure.** If a session with a VPS drifts, another lookup re-anchors it against the map. The fusion has only more GPS to correct itself with, the same noisy signal it was already compensating for.

## What you get in exchange

- **Coverage that does not depend on a provider's map.** A VPS works where the provider has mapped. Those areas are large and growing (the major one tracks street-level imagery across many countries), but they thin out fast away from roads. Woods, farmland, mountain paths, a festival site in a field, a private industrial yard or the back half of a large park are unmapped, and they are often where a location-based experience is most interesting. Fusion on the device works the same way in all of them, because the only infrastructure it needs is a GPS signal.
- **No network connection for positioning.** A VPS lookup is a round trip: upload imagery, wait, receive a pose. Places without a VPS map often have poor reception too, so the two failures come together. GPS, AR tracking and the alignment all run on the phone. The page itself still has to load over the network ([Shipping AR as static files](https://github.com/cs-util-com/location-based-webxr/wiki/Shipping-AR-as-static-files)).
- **No preparation per place.** Someone must create and maintain a VPS map. If the place changes (scaffolding, seasonal foliage, a repaint), the map degrades and someone must scan again. The fusion has no map that can go stale.
- **No camera images sent to a provider.** A VPS lookup sends camera imagery of wherever your user is standing to a third party. For consumer apps that has to be disclosed; for industrial or government sites it is often a hard blocker. Here, the alignment sends nothing off the phone. The app around it can still make requests: [What is open and what is not](https://gps.csutil.com/blog/what-is-open-and-what-is-not/) says what the deployed apps send.
- **No positioning provider to depend on.** There is no cost per lookup, and no provider that can change coverage, prices or API terms, or end the service.

## How to decide

Ask which failure you can afford.

- **Content must align to a specific physical object, in a mapped city centre, with a connection:** use a VPS. This is what it is for.
- **Content must be roughly in the right place and visibly stable there, possibly somewhere unmapped or without a connection:** fusion on the device covers it. Many projects that seem to need a VPS need only this.
- **Content must be right before the user has walked, but the site is unmapped:** hang a printed QR code at a position you have measured. Reading it corrects the alignment, and ordinary GPS gradually takes over again afterwards. You trade the dependency on a map for the work of placing and measuring the code. The tour viewer on gps.csutil.com works this way: [Why outdoor WebXR drifts](https://gps.csutil.com/blog/why-outdoor-webxr-drifts/) describes how the code acts there, and [A QR code as a survey point](https://github.com/cs-util-com/location-based-webxr/wiki/A-QR-code-as-a-survey-point) what your own app needs for it.
