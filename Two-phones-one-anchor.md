<!--
blog-meta
status: draft
date: 2026-12-22
slug: two-phones-one-anchor
description: One person places an AR object outside and sends a link; a second phone shows it at about the same place. What the link carries, and why the two views differ.
tags: webxr, ar, gps, sharing
-->

# Two phones, one anchor

You place a pin on the ground outside and send a link. A friend opens it on another phone and sees the pin at about the same place. The two phones never talk to each other: the link carries a coordinate, and each phone works out on its own where that coordinate is. So the pin is only as well placed as GPS allows on both phones, and the two views can be metres apart.

The [anchor demo](https://gps.csutil.com/starter/) does this today on Android phones with Chrome and ARCore, Google's AR support. It needs no account.

## The first phone: place and save

1. Tap "Start AR" and walk around. A meter shows how ready the alignment is, the fit between the phone's AR tracking and GPS.
2. Point the phone at the ground until a ring appears, then tap "Place anchor". A pin about one metre tall stands where the ring was.
3. The page takes seven samples of the pin's own position, one per second, and keeps the median of each coordinate. It writes the result into its own address, and "Copy link" appears.

## What the link contains

Decoded, the part after `?show=` looks like this:

```json
{ "a": [{ "lat": 47.37, "lon": 8.54, "alt": 12 }] }
```

That is latitude, longitude and height of the pin. The link holds no camera image and no map of the surroundings, so the second phone has nothing visual to recognise the spot by.

**The link gives away a place.** Anyone who has it can read where the pin stands, to the full precision of the numbers. Opening it also sends the whole address, position included, to the website, as with any page request. The link itself is the only record, so there is nothing you could delete to make a sent link stop working. Think twice before you place a pin at your home.

## The second phone: find it again

Your friend opens the link, taps "Start AR" and walks around too. The page keeps the pin hidden until the phone has its first alignment between AR tracking and GPS. Then it shows the pin where that alignment puts the coordinate.

That first position is early and can be clearly off: the pin can already be visible while the page still says "Move around to re-localise your saved anchor." As your friend walks, the alignment improves. A correction of the pin waits until it is more than about 2 m (more for a distant pin) and, as a rule, until the pin is out of view ([how that works](https://github.com/cs-util-com/location-based-webxr/wiki/Correcting-anchors-while-nobody-is-looking)). An arrow or a ring with the distance leads to a pin that is 3 m or more away and disappears within 1.5 m of it.

## Why the two pins do not match exactly

Two errors meet in the second view:

- **The first phone's error is frozen into the link.** The coordinate is what the first phone believed in the seconds after the tap. If its alignment improves later, the link does not change.
- **The second phone's error is its own.** Its receiver and its walk are different, and its alignment starts from nothing.

The two errors can partly cancel or add up. The repository has no measurement of how far apart two phones end up, so there is no number here. [Why outdoor WebXR drifts](https://gps.csutil.com/blog/why-outdoor-webxr-drifts/) has the one measurement there is, for how long a single phone's alignment takes to settle.

Height is usually the least reliable part of GPS, and the page does not pull the shared pin down to the ground. On the second phone it may float or stand too low.

What helps: both people walk first, above all the one who places the pin. The button works as soon as there is a first alignment, but the page itself says that moving until "Ready" makes the anchor more accurate.

## What it does not do

- It is not a live session. The second person sees the pin, not the first person, and the link is all that passes between the phones.
- One link shows one pin.
- An iPhone cannot show it in AR; the page says so and asks for an AR-capable phone.
- It cannot promise both people the same paving stone. Closer agreement needs something visual to go by, which this demo does not use: [a printed code at a measured position](https://github.com/cs-util-com/location-based-webxr/wiki/A-QR-code-as-a-survey-point) or a [visual positioning service](https://github.com/cs-util-com/location-based-webxr/wiki/What-you-give-up-by-not-using-a-VPS).

## Try it

Take a friend and two Android phones to a place with a clear view of the sky. Place a pin, send the link, and compare where each of you sees it. The [source](https://github.com/cs-util-com/location-based-webxr/tree/main/GpsPlusSlamJs_AnchorStarter) is small, and one file, `marker.ts`, decides what the pin looks like.

<!--
sources (all paths at main of cs-util-com/location-based-webxr, commit e856fdc18, read 2026-12-22; URLs probed with curl, 200; the article rests on code and docs, no field test with two phones was made for it)
- Link carries the anchor, opens on a second person's phone, place / copy / reopen flow: GpsPlusSlamJs_AnchorStarter/README.md:5-7,20-30
- "about the same place" and "metres apart" instead of the README's "same physical spot": GpsPlusSlamJs_AppFramework/README.md:126 (raw GPS jitters by meters), 137 (global placement is as accurate as GPS); README.md:96
- Android, Chrome, ARCore: README.md:9; GpsPlusSlamJs_AnchorStarter/README.md:40-42
- No accounts: GpsPlusSlamJs_Landing/legal/index.html:187. No server for positioning: README.md:5; GpsPlusSlamJs_AppFramework/README.md:147
- "Start AR", meter: GpsPlusSlamJs_AnchorStarter/index.html:85-112,127-133; ring, "Place anchor", placed at the ring: src/main.ts:449-484; needs a surface and an alignment: src/placement-decision.ts:50-60
- Pin about 1 m: GpsPlusSlamJs_AnchorStarter/src/marker.ts:70-85
- Seven samples at 1 Hz of the object's own pose, per-coordinate median: GpsPlusSlamJs_AppFramework/src/visualization/gps-anchor.ts.md:61,115-122; gps-anchor.ts:74,132,260-266,283; the starter sets no other count: GpsPlusSlamJs_AnchorStarter/src/main.ts:294-305
- Address written once, from the median; copy button after saving: src/main.ts:477-482,395-399; src/placement-view.ts:86
- Link content (example values from src/url-anchor-state.ts.md:62); defaults left out, starter writes only defaults: src/url-anchor-state.ts:92-103; src/main.ts:382-392. Numbers are not rounded: same lines. The session does not request camera images: src/main.ts:580-606
- Height is the pin's, carried through as sampled: GpsPlusSlamJs_AppFramework/src/visualization/frame-conversions.ts:82-88
- Anyone with the link sees the position; opening it sends the whole address to the website: GpsPlusSlamJs_Landing/legal/index.html:421-428
- The link is the only record: GpsPlusSlamJs_AnchorStarter/src/url-anchor-state.ts:4-7; in-memory storage only: src/main.ts:569-570
- Second phone: seeded from the link, hidden until the first alignment, then shown: src/main.ts:314-335,679-696; banner until tracking is ready: src/placement-view.ts:74-77; src/setup-state-machine.ts:80-95
- First moments weakest, walking improves the fit: GpsPlusSlamJs_AppFramework/README.md:138
- Correction threshold 2 m x (1 + 10 x distance / 100), held while in view, exceptions first placement, tracking frame switch and code lock: GpsPlusSlamJs_AppFramework/src/visualization/gps-anchor.ts:297,495-502; gps-anchor.ts.md:163-186
- Arrow or ring with distance, on from 3 m, off below 1.5 m: GpsPlusSlamJs_AnchorStarter/src/main.ts:117-124,337-350; GpsPlusSlamJs_AppFramework/src/visualization/wayfinding-hud.ts.md:5
- Link not updated later: the write runs only on a bootstrap median (gps-anchor.ts.md:140-147) and the starter never re-opens one (no markMovedExternally in src/main.ts). That the two errors can cancel or add up is reasoning, not a measurement
- Only measurement is one phone against its own final answer: GpsPlusSlamJs_AppFramework/README.md:140. No two-phone placement measurement found in the repository (searched 2026-12-22)
- Height hardest to trust: GpsPlusSlamJs_AppFramework/README.md:126; no floor correction: gps-anchor.ts.md:28; the surface test runs only when placing: GpsPlusSlamJs_AnchorStarter/src/main.ts:697-707
- Placing early allowed, "moving until Ready makes the anchor more accurate": src/placement-view.ts:65-69; src/guidance-view.ts:41
- One pin per link: src/main.ts:401-406; no networking between users: README.md:32
- iPhone: README.md:9; the message: GpsPlusSlamJs_AppFramework/src/ar/capability-checker.ts:44-61
- Printed code for more accuracy, as good as its survey: GpsPlusSlamJs_AppFramework/README.md:141,162
- Clear view of the sky: GpsPlusSlamJs_AnchorStarter/index.html:122-126; marker.ts is the one file to edit: GpsPlusSlamJs_AnchorStarter/README.md:49-51
- Paths starting with src/ are in GpsPlusSlamJs_AnchorStarter
-->
