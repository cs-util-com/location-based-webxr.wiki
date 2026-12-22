<!--
blog-meta
status: draft
date: 2026-08-20
slug: capability-gating-that-cannot-hang
description: Asking a browser whether it supports immersive AR is a promise that sometimes never settles. How to guard the check, and what to tell the user in each case.
tags: webxr, robustness, browser
-->

# Capability gating that cannot hang

A WebXR app starts by asking whether the device can do AR:

```js
const supported = await navigator.xr?.isSessionSupported('immersive-ar');
```

That promise sometimes never settles, so the check needs a timeout, and the user needs a different sentence for each way it can end.

## Why it hangs

`isSessionSupported` is not a lookup table. Depending on the platform it may talk to a system AR service, wait for a component to initialise, or probe hardware. Most of the time that is fast. Sometimes it takes a very long time or never answers: on a device where the AR service is mid-update, in an emulator, on an unusual OEM build, or in a browser with a partial implementation. This project has seen it on Windows with a stuck system XR runtime: the question for `'inline'` was answered at once, the one for `'immersive-ar'` never.

A promise that never settles is worse than a rejection. There is no error to catch and no event to handle, and the `await` waits forever. Users see a spinner where a button should be, and your error reporting shows nothing, because nothing failed.

## Guard the probe with a timeout

Race the probe against a timer and treat a timeout as its own outcome. The framework does this in one function, with a limit of 3 seconds:

```js
const outcome = await probeImmersiveArSupportOutcome();
// 'supported' | 'unsupported' | 'timeout' | 'error'
```

`probeImmersiveArSupport()` is the same check reduced to a boolean, for callers that only choose between AR and a fallback. Use one of the two in every app: a missing timeout is easy to overlook, because the hang rarely reproduces on the developer's own phone.

The outcome has four values because "we asked and it said no" and "we asked and never heard back" deserve different words. Collapsing them into `false` throws the distinction away at the only place you have it.

## What to tell the user

- **No WebXR at all** (Safari on an iPhone today): say that the experience needs a supported Android browser. Do not imply that the user has done something wrong.
- **WebXR present, `immersive-ar` unsupported:** likely a desktop browser or a device without ARCore. Offer the desktop path if you have one.
- **The check timed out or failed:** say that it did not come back, and offer a retry. The answer is unknown, not a confirmed no. The retry is cheap, but it may not help: the usual cause is a stuck system AR runtime, which sometimes recovers between attempts and sometimes does not.
- **Geolocation blocked:** a permission problem, and recoverable. Say how.

A single sentence for all of these ("AR is not supported on this device") generates support email.

The probe reports the first two cases both as `'unsupported'`, so check for `navigator.xr` first to tell them apart. The framework's `checkWebXRSupport()` does that and has three sentences: no WebXR API, AR mode unsupported, and "Failed to check AR support. Please refresh and try again."

The framework also has a simpler helper, `capabilityMessage()`, which takes only which capabilities are missing (AR, geolocation) and never sees the probe's outcome. An app that builds its message with that helper tells a user whose check timed out that the device does not provide AR.

## Errors when a session starts, and browser bugs

`getXrErrorMessage()` turns the exceptions of a failed session start into sentences for the user. No message fixes a browser bug, though.

The framework carries a workaround for a Chromium crash that involves projection layers and camera access. Its two halves have different scopes:

- **On every build** it removes the projection-layer hooks, which forces the older layer type. Tests on phones showed that Chrome versions after the supposed fix still need this, so a version test would have left their users with the crash. An app can switch the workaround off, because the older layer type may break WebXR on unaffected devices such as Quest headsets.
- **Only in the affected version range** it adds a second, more invasive patch.

Both halves are named for the bug they work around, so they can be found and removed later.

## Plan for devices that cannot run it

A large share of the people who open a link to a WebXR experience cannot run it; on iOS, none of them can. The exact share depends on your audience's devices, so measure it if you have analytics. Decide early what those visitors get:

- **A desktop path.** Several demos here run without WebXR, with a walk simulator or the replay of a recorded session. The visitor sees the thing working even without a phone that can run it.
- **A clear statement of what is needed,** so that someone on an iPhone knows to come back with an Android device and does not conclude that the project is broken.
