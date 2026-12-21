<!--
blog-meta
status: draft
date: 2026-12-26
slug: what-is-open-and-what-is-not
description: The framework and apps are Apache-2.0. The alignment core is a closed npm package with a free 12-month key. The terms, quoted with their sources.
tags: licensing, open-source, webxr
-->

# What is open and what is not

The framework and every app in the public repository are licensed under the Apache License 2.0. The alignment core they all depend on, the npm package `gps-plus-slam-js`, is closed source under a proprietary End User License Agreement (EULA). It runs with a free community key that ships inside the package, needs no signup and has a rolling 12-month expiry, renewed when you update. Below are the terms with their sources, so you can check them yourself.

## The open part

- The repository [cs-util-com/location-based-webxr](https://github.com/cs-util-com/location-based-webxr) carries the Apache License 2.0 in its root [LICENSE](https://github.com/cs-util-com/location-based-webxr/blob/main/LICENSE) file. Every package in it that has a licence field in its `package.json` names Apache-2.0; one internal package, the design system, has no such field.
- It holds the app framework (on npm as `gps-plus-slam-app-framework`, version 1.32.0), the recorder app, the anchor starter, the minimal example, the QR, physics, wayfinding and OpenStreetMap demos, the tour viewer with its desktop editor, the 3D globe, the OpenStreetMap libraries, the editor kit, the landing page and the site's worker.
- The apps on gps.csutil.com are built from this repository by one build script.
- Under Apache 2.0 you may read, change, fork and ship all of it, commercially too, under the licence's notice conditions.
- Contributions need a signed [Contributor License Agreement](https://github.com/cs-util-com/location-based-webxr/blob/main/CLA.md). Its section 2 lets the "Project Owner" (the CLA's defined term) relicense your contribution "under any license, including but not limited to the Apache License 2.0, other open-source licenses approved by the Open Source Initiative, and proprietary or commercial licenses." Read it before you send a pull request.

## The closed part

`gps-plus-slam-js` estimates the transform between the phone's AR tracking and GPS coordinates: the alignment, its outlier rejection and the GPS math. Its `package.json` says `"license": "UNLICENSED"`. Its [LICENSE](https://unpkg.com/gps-plus-slam-js@1.31.0/LICENSE) file says: "This software is proprietary." Its README says that all computation runs on the device, with no network requests.

What the [EULA](https://unpkg.com/gps-plus-slam-js@1.31.0/EULA.md) allows (section 1): to "use the Software solely for the purpose of developing applications that integrate with it via its published API". The grant is "limited, non-exclusive, non-transferable, revocable".

What it forbids (section 2), quoted in part:

- "Reverse engineer, decompile, disassemble, or otherwise attempt to derive the source code of the Software", except where law permits it; the EULA names EU Directive 2009/24/EC for interoperability.
- "Modify, adapt, translate, or create derivative works based on the Software."
- Redistribution, "except as part of an application that uses the Software as an unmodified dependency". The EULA allows shipping the core inside your own app as an unmodified dependency.
- Using it "to design, develop, market, or offer a product or service that competes with the Software or is substantially similar to it".

The licence ends automatically if you break a term (section 9). Section 6 also states (capitals removed) that the licensor "is under no obligation to update, maintain, or patch the Software and may discontinue or abandon its development at any time".

## The key

Section 3 of the EULA: "The Software requires a valid license key to operate. A community license key is provided in the open-source companion repositories. The community key has a rolling expiration date of 12 months. Releases of the open-source packages include a renewed key to replace the old one when needed. Active users who regularly update their dependencies will automatically receive new valid license keys this way." Keys with a longer validity are available through support@csutil.com.

What that means in code:

- The key ships in the core package itself, as `COMMUNITY_LICENSE_KEY`; the framework re-exports it.
- The framework's store factory, `createSlamAppStore`, uses that key by default and validates it on every call. Its documentation says that validation "throws on invalid / expired / empty keys". An empty string is not an opt-out; a test pins that.
- The key is an Ed25519-signed token, and the core makes no network requests. No licence server takes part in the check.
- The key in the current core release, 1.31.0, carries the expiry timestamp 1828426239, which is 2027-12-10 (UTC). Anyone can read it: the first, base64url-encoded part of the token in `dist/licensing/community-license-key.js` decodes to `{"type":"community","exp":1828426239}`.

The consequence follows from those documented rules, though no test of an expired key exists in the public repository. An app built against 1.31.0 and never updated would fail when it creates its store after that date. Updating `gps-plus-slam-js` (directly, or by refreshing the lockfile) picks up a newer key once one is released; framework 1.32.0 on npm accepts any core from 1.26.2 on, so updating only the framework under an old lockfile can keep an old key. If releases stop, the last key still runs out.

A paid key replaces the community key through the `licenseKey` option of `createSlamAppStore`. Neither the repository nor the site publishes a price.

## Why the split exists

The public files name the model and what the closed part protects. CLA section 2 calls it "the Project's open-core licensing model, under which the open-source repository is licensed under the Apache License 2.0 while the Project Owner offers complementary closed-source components and commercial editions." The core's LICENSE calls its "algorithms, parameter tuning, and internal data structures" a trade secret, and EULA section 5 names "its alignment and sensor-fusion algorithms". The public files give no other reason.

## What a developer can change, and what not

- **Can:** everything in the framework and the apps. That covers the WebXR session handling, the sensor wiring, rendering, storage, record and replay, the QR code pose solving (plain JavaScript in the framework; detection uses the browser's `BarcodeDetector`), the tour format and every user interface.
- **Can:** what goes into the core and what you do with its result. The core is used through its published API: you decide which observations to feed it and how to apply the matrix it returns. The tour viewer, for example, feeds synthetic observations from a printed QR code through the same action as the phone's GPS fixes.
- **Can:** pass a different key.
- **Cannot:** see or change the alignment code inside the core package, or tune it beyond the switches its published API exposes (the tour viewer, for example, sets the core's softer outlier setting).
- **Cannot** swap the core out with a setting. The framework's store factory imports the core's reducers and its key check directly, so another alignment means a fork of the framework. Apache 2.0 permits forking the open code.

## What the deployed apps send

The core sends nothing. The apps on gps.csutil.com load map data and tour files from third parties, and the tour viewer with its editor and character maker, the map demo and the recorder send error reports to Sentry. The site's [legal page](https://gps.csutil.com/legal/) lists, per app, what each request carries and what is stripped from an error report before it leaves the device.

<!--
sources (paths at main of cs-util-com/location-based-webxr unless marked "core"; core = gps-plus-slam-js@1.31.0 as published, identical to https://unpkg.com/gps-plus-slam-js@1.31.0/ (diffed 2026-12-21); URLs probed with curl 2026-12-21, all 200)
- Root licence Apache 2.0: LICENSE:1-2; package.json:45 ("license": "Apache-2.0")
- Package licence fields: each GpsPlusSlamJs_*/package.json "license" (all Apache-2.0; GpsPlusSlamJs_DesignSystem/package.json has none). Checked by reading every package.json at main.
- Framework on npm, 1.32.0: GpsPlusSlamJs_AppFramework/package.json:3; `npm view gps-plus-slam-app-framework version license` = 1.32.0, Apache-2.0
- Package list: README.md:74-89 plus the folders GpsPlusSlamJs_Globe, GpsPlusSlamJs_Osm, GpsPlusSlamJs_OsmTiles, GpsPlusSlamJs_EditorKit, GpsPlusSlamJs_Landing, GpsPlusSlamJs_SiteWorker; tour editor: GpsPlusSlamJs_TourViewer/README.md:45
- Site built from this repo by one script: README.md:174-197
- CLA required; section 2 relicensing quote and open-core quote: CLA.md:24-26; CONTRIBUTING.md:79-87
- Core does alignment, outlier rejection, GPS math: README.md:67-69
- Core package.json "license": "UNLICENSED": core package.json:52; `npm view gps-plus-slam-js license`
- Core LICENSE "This software is proprietary", trade secret list: core LICENSE:1-9
- Core offline, no network requests: core README.md:10; README.md:102
- EULA sections 1, 2, 3, 5, 6, 9 quotes: core EULA.md:11, 15-21, 25-28, 36, 40, 52
- Key ships in core, framework re-exports: GpsPlusSlamJs_AppFramework/src/licensing/index.ts:1-5; core package.json:37 (./community-license-key export)
- createSlamAppStore default key and validation "throws on invalid / expired / empty keys": GpsPlusSlamJs_AppFramework/src/state/create-slam-app-store.ts:285-292,504,514
- Empty key throws (test): GpsPlusSlamJs_AppFramework/src/state/create-slam-app-store.license-key.test.ts:9,29
- No expired-key test in the public repo: create-slam-app-store.license-key.test.ts:9-10,22-38 cover default, empty and invalid keys only
- Ed25519-signed key: core README.md:139
- Expiry: core dist/licensing/community-license-key.js line 2, token part 1 base64url-decoded = {"type":"community","exp":1828426239}; node -e "console.log(new Date(1828426239e3).toISOString())" = 2027-12-10T08:10:39.000Z
- Core 1.31.0 is the current npm release: `npm view gps-plus-slam-js version` = 1.31.0 (2026-12-21); framework 1.32.0 on npm declares gps-plus-slam-js ^1.26.2: `npm view gps-plus-slam-app-framework@1.32.0 dependencies`
- Paid key via licenseKey option: GpsPlusSlamJs_AppFramework/README.md:124,186
- No price published: git grep for "pricing|price|EUR|per month" in *.md and *.html outside docs/ finds no price (2026-12-21)
- QR pose solving pure JS: GpsPlusSlamJs_AppFramework/README.md:24; detection native BarcodeDetector: GpsPlusSlamJs_AppFramework/src/ar/qr/qr-frontend.ts.md:3-5
- Tuning switches in the core API, set by the tour viewer: GpsPlusSlamJs_TourViewer/src/viewer-vote-sink.ts.md:20-24 (VIEWER_SOFT_TRIM keys)
- Tour viewer feeds QR votes via the same action as GPS fixes: GpsPlusSlamJs_AppFramework/src/ar/qr/qr-gps-vote.ts.md:3-9; GpsPlusSlamJs_TourViewer/src/qr-vote-keep-alive.ts:36-39,201
- Store factory imports core reducers and key check: GpsPlusSlamJs_AppFramework/src/state/create-slam-app-store.ts:31,42,514
- Sentry error reports, third-party map and tour loads, what is stripped: GpsPlusSlamJs_Landing/legal/index.html:261 (Tour Viewer section), 293-312 (its error reports), 379 and 398 (Recorder and its error reports); map demo section 471; error reporting started in GpsPlusSlamJs_TourViewer/src/main.ts, GpsPlusSlamJs_TourViewer/src/editor/edit-main.ts:349, GpsPlusSlamJs_TourViewer/src/characters/maker-main.ts:69, GpsPlusSlamJs_OsmDemo/src/main.ts:316, GpsPlusSlamJs_RecorderApp/src/main.ts:20-23
- Links: https://github.com/cs-util-com/location-based-webxr, .../blob/main/LICENSE, .../blob/main/CLA.md, https://unpkg.com/gps-plus-slam-js@1.31.0/LICENSE, https://unpkg.com/gps-plus-slam-js@1.31.0/EULA.md, https://gps.csutil.com/legal/ (all 200). npmjs.com package pages answer 403 to curl (bot check), so unpkg is linked instead.
-->
