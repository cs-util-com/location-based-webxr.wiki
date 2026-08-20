<!--
blog-meta
status: draft
date: 2026-08-20
slug: what-you-give-up-by-not-using-a-vps
description: Cloud visual positioning is more accurate than we are. It also requires that someone has already scanned the place your user is standing.
tags: vps, ar, gps, webxr
-->

# What you give up by not using a VPS

A visual positioning service localises a phone by matching what its camera
sees against a pre-built 3D map of a place. Where one exists and is current,
it is excellent — far more precise than GNSS, near-instant, and unbothered by
the multipath that ruins satellite positioning between tall buildings.

This project does not use one. That is a trade, not an oversight, and the
trade is worth stating from the losing side first.

## What you actually give up

**Accuracy.** A good VPS fix is decimetre-class or better; GPS↔AR fusion is
sub-metre. That is a real gap, and it is the difference between content that
can align to a doorframe and content that can align to a building. If you need
the former, no amount of sensor fusion gets you there, and you should use a
VPS.

**Instant convergence.** A VPS localises from a single good camera frame. A
fusion approach needs the user to move before the estimate tightens, so the
first moments of a session are its weakest — which is exactly when a sceptical
user is judging you.

**Recovery after failure.** If a VPS-localised session drifts, another
lookup re-anchors it against ground truth. Fusion has no external truth to
re-anchor against — it has more GPS, which is the noisy thing it was already
compensating for.

Those are real. Anyone telling you the device-only approach dominates is
selling something.

## What you get in exchange

**Coverage that is not somebody else's product decision.** A VPS works where
the provider has mapped. Those footprints are large and growing — the major one
tracks street-level imagery across many countries — but they are still a map
someone else chose to make, and they thin out fast away from roads. Woods, farmland, mountain paths, a festival site
in a field, a private industrial yard, the back half of a large park — these
are unmapped, and they are precisely where "location-based experience" is
often most interesting. Device-only localisation works identically in all of
them, because the only infrastructure it needs is the sky.

**No network dependency.** VPS localisation is a round trip: upload imagery,
wait, receive a pose. Rural connectivity is exactly correlated with the places
a VPS has not mapped, so the failure modes stack. GPS and AR odometry are both
on-device, and the whole alignment computation is local: no positioning service,
no round trip, nothing to be offline *from*. (The page itself is a different
matter — these apps are not currently offline-capable in the
service-worker sense, so "loaded once, then no network" is a property of the
positioning, not yet of the app.)

**No per-place preparation.** A VPS map is an asset someone must create and
maintain. If the place changes — scaffolding, seasonal foliage, a repaint —
the map degrades and someone must re-scan. A device-only approach has nothing
to go stale.

**No third-party in the privacy story.** VPS localisation means sending camera
imagery of wherever your user is standing to a provider. For consumer apps
that is a disclosure problem; for industrial or government sites it is often a
hard blocker. Nothing leaves the phone here.

**No commercial dependency.** Coverage, pricing and API terms are the
provider's to change.

## How to decide

The question is not which approach is better. It is which failure you can
afford:

- **Content must align to a specific physical object, in a mapped city
  centre, with connectivity?** Use a VPS. This is what it is for.
- **Content must be roughly in the right place and visibly stable there,
  possibly somewhere nobody has mapped, possibly offline?** Device-only fusion
  covers it, and covers it everywhere.
- **You need first-frame precision but your site is unmapped?** There is a
  third option that is easy to overlook: put a printed marker at a surveyed
  spot. A QR code whose real-world pose you know can seed the alignment
  immediately, and ordinary GPS keeps refining it as the user walks away from
  the marker. That trades the coverage dependency for the cost of physically
  placing and surveying something. One caveat before you plan around it: here
  the marker-seeding components are implemented and tested, but no shipping app
  wires them together yet.

## The honest summary

Device-only fusion is the approach that works *everywhere*, at a precision
that is good but not exceptional. VPS is the approach that works
*exceptionally*, in the places someone has decided to map. Marker seeding is
the escape hatch when you need the second thing in a place that only supports
the first.

Most projects that think they need a VPS need sub-metre placement plus visible
stability, which is a different requirement wearing the same coat.
