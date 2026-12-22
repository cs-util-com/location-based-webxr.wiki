<!--
blog-meta
status: draft
date: 2026-08-20
slug: what-disappears-when-your-ar-app-is-a-url
description: What stops existing when the AR experience is a web page (install, store review, per-platform build, positioning server), and which limits stay.
tags: webxr, pwa, distribution
-->

# What disappears when your AR app is a URL

When an AR experience is a web page, the install, the store review, the build per platform and the positioning server stop existing. Limits on devices, native capabilities and performance stay; the last chapter lists them.

## The install

The conventional path to an AR experience has many steps: notice the thing, find the store listing, read the permissions, wait for a download, open the app, dismiss onboarding, grant permissions, reach the content. Every step loses people, however good the AR is.

On the web you point the camera at a QR code, tap the notification, grant the permissions and are in the experience. Nothing is installed on the device, so there is nothing to update and nothing to uninstall.

This matters most for location-based work:

- The user is already at the place: in the park, in front of the building, at the trailhead. Asking them to install a 200 MB app there, on mobile data, is asking them to leave.
- Most visitors to most locations will use the experience exactly once. For them, the difference between installing an app and opening a page is the whole decision.

To see how short the path is, open the [anchor demo](https://gps.csutil.com/starter/) on an Android phone with Chrome.

## Store review

No review queue stands between a fix and a user. For an experience tied to an event or a season (a festival, an exhibition, a seasonal trail), a two-day review on the morning of opening is a schedule risk that no longer exists.

The same applies while you build: you can change copy, adjust a threshold or fix a placement bug while standing at the spot where the problem occurs. [Shipping AR as static files](https://github.com/cs-util-com/location-based-webxr/wiki/Shipping-AR-as-static-files) describes the release process and what has to replace the review.

## The per-platform build

There is one codebase and one deployment: no separate Android and iOS builds, no native SDK version matrix, no waiting for a vendor to support the OS release that shipped last week. The demos in this project are built this way, on the same framework that other apps use, and deployed as static files. Every user gets the current version.

## The signup

A web page needs no account before the AR starts; whether yours asks for one is
your decision. The licensing does not get in the way either: a free community
key is built in, so a developer building on top of the framework is not blocked
on a request form.

## The positioning server

The alignment between GPS and the phone's AR tracking is computed on the device, so no camera image has to be sent to a positioning service, and a wood or a field that no such service has mapped works too. [What you give up by not using a VPS](https://github.com/cs-util-com/location-based-webxr/wiki/What-you-give-up-by-not-using-a-VPS) compares the two. The page itself still needs a network connection to load.

## What does not disappear

- **Device support is narrower.** WebXR `immersive-ar` means Android with ARCore, in practice in Chrome; iOS does not offer it. If most of your audience uses iPhones and you require AR, the web is not your answer yet. [Capability gating that cannot hang](https://github.com/cs-util-com/location-based-webxr/wiki/Capability-gating-that-cannot-hang) covers what to show those visitors.
- **Some native capabilities are absent or arrive later.** Anything the WebXR specification has not standardised is unavailable, and a native ARKit app is more polished.
- **Performance ceilings are lower.** Outdoor AR is usually limited by tracking and not by triangle count, so this is rarely the deciding limit, but it is real.
- **Nobody finds you in a store.** Your distribution is a link. That is an advantage if you have somewhere to put it, such as a sign at the place, and a problem if you do not.
