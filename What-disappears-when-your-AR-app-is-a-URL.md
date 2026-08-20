<!--
blog-meta
status: draft
date: 2026-08-20
slug: what-disappears-when-your-ar-app-is-a-url
description: Not a feature list. A list of things that stop existing when the AR experience is a web page.
tags: webxr, pwa, distribution
-->

# What disappears when your AR app is a URL

Arguments for web-based AR usually list what you gain. The more persuasive
list is what stops existing.

## The install funnel

The conventional path from interest to experience: notice the thing, find the
store listing, read the permissions, wait for a download, open the app, dismiss
onboarding, grant permissions, reach the content. Every step loses people, and
the aggregate loss is the reason most location-based AR campaigns underperform
regardless of how good the AR is.

The web path: point the camera at a QR code, tap the notification, you are in
the experience.

This matters disproportionately for **location-based** work specifically,
because the user is *already at the place*. They are standing in the park, in
front of the building, at the trailhead. Asking them to install a 200 MB app
while standing outdoors on mobile data is asking them to leave.

## Store review

There is no review queue between a fix and a user. For an experience tied to a
physical event or place — a festival, an exhibition, a seasonal trail — the
schedule risk of a two-day review on the morning of opening simply does not
apply. You deploy, you refresh, it is live.

The same applies to iteration: you can change copy, adjust a threshold, or fix
a placement bug while standing in the field where the problem occurs.

## The per-platform build

One codebase, one deployment. No separate Android and iOS builds, no native
SDK version matrix, no waiting for a vendor to support the OS release that
shipped last week. The demos in this project are the same code the framework
consumers use, deployed as static files.

This also removes an entire category of support burden: "which version are you
running?" has one answer — the current one.

## The download

Nothing to store on the device, nothing to update, nothing to uninstall. For a
user who will use your experience exactly once — which describes most visitors
to most locations — the asymmetry between "install an app for this" and "open
a page" is the whole decision.

## The signup

There is no account to create before the AR starts. In this project even the
licensing follows that rule: a free community key is bundled with the
framework, so a developer evaluating it is not blocked on a request form, and
their users are not blocked on anything at all.

## The positioning server

There isn't one. Most location-based AR sends camera imagery to a service and
waits for a pose to come back; here the GPS↔AR alignment is computed on the
device, so there is no round trip, no per-lookup cost, and nobody to price it
up or sunset it. In a wood or a field, where a cloud service has nothing
mapped anyway, that is the difference between an experience and an error
message.

(The *page* still loads over the network on first visit — these apps have no
service worker yet. So "no signal needed" is currently true of the positioning
and not of the app.)

## What does not disappear

Honesty requires the other column.

**Device support is narrower.** WebXR `immersive-ar` means Android with
ARCore, in practice via Chrome. iOS does not expose WebXR AR, and no amount of
enthusiasm changes that today. If your audience is iPhone-majority and you
require AR, the web is not your answer yet.

**Some native capabilities are absent or later.** Anything the WebXR spec has
not standardised is unavailable, and the polish of a native ARKit app is
higher.

**Performance ceilings are lower.** Not usually the binding constraint for
outdoor AR, which is bounded by tracking rather than triangles — but real.

**Discovery works differently.** No store listing means no store search. Your
distribution is a link, which is either your biggest advantage or your biggest
problem depending on whether you have somewhere to put the link.

If you want to see how short the path really is: [open the
demo](https://gps.csutil.com/starter/) on an Android phone. That is the entire funnel.

## The honest framing

Web AR is not a cheaper native app. It is a different distribution model whose
economics invert the usual ones: nearly free to reach a user who is standing in
front of your content, and structurally unable to reach a user who is not
holding a supported device.

For location-based experiences — where the user is, by definition, already at
the place — that trade is unusually favourable.
