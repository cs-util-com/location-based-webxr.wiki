<!--
blog-meta
status: published
date: 2026-12-21
slug: make-a-location-based-ar-tour-in-your-browser
description: Build an AR walking tour on a computer, share it as one file, and let visitors start it from a printed code. What works today, and on which phones.
tags: ar, tours, museums, education
-->

# Make a location-based AR tour in your browser

You can build an AR walking tour on a computer at [gps.csutil.com/tour/edit](https://gps.csutil.com/tour/edit), keep it as one file on a storage service you already use, and let visitors start it by scanning a printed QR code. There is no app to install. Visitors need an Android phone with Chrome and ARCore, Google's AR support for Android. iPhones cannot play the tour: Safari and the other mainstream iOS browsers do not offer the WebXR AR mode it needs.

## What a tour is

- A tour is one zip file. It holds stations (places on the map) and the content at each station.
- Content can be short texts (shown as pins, signs or labels in the world), long texts, pictures, sounds, videos and 3D models (`.glb` files). Characters, figures with a picture and a voice, can tell a station's story.
- A station's content can run as a story, step by step, and a story can offer the visitor a choice that decides what comes next.
- The tour file contains a quiz type, but the visitor's player skips quizzes today. Plan a scavenger hunt around stations and stories, not around questions and answers.
- The file lives wherever you put it: Google Drive, Dropbox, OneDrive, GitHub or your own web server (it must allow downloads from other sites, known as CORS). Its share link is the tour's identity.

## Step 1: build it on a computer

Open [the editor](https://gps.csutil.com/tour/edit) in a desktop browser. The start card asks what you start from: a tour you made (a zip file or its link), a new empty tour, or "The example tour - just look around".

The editor is a 3D view of the globe, with terrain heights from Mapterhorn and map data from OpenStreetMap. It has no flat 2D map. If the 3D view cannot open on your computer, the page says so and still lets you save.

- **Stations:** the "+" in the station list adds a station at the centre of the view; the ground's menu offers "New station here". Handles in the view move and turn the selected station or item.
- **Content:** "Add..." (or Ctrl+K) lists what you can add and where. Typing "long 2" picks a long text for station 2, for example. Pictures, sounds, videos and models come from a file picker or by dropping the file onto the page.
- **Tour details:** the name (up to 80 characters), a description, a cover picture and a contact.
- **Photos:** a picture loses its metadata (where and when it was taken, camera notes) as it comes into the tour. Removing it does not touch the image data, though the editor may make a large picture smaller and store it as WebP. Video and audio files are kept as they come.
- **A scan of the place (optional):** a recording made with the site's Recorder app can be shown beside the tour while you edit. It is never saved into the tour.
- **Saving:** in Chrome or Edge, Save can write back into the file you opened. Other browsers download the file.

## Step 2: put the file online and print the code

The setup at [gps.csutil.com/tour/](https://gps.csutil.com/tour/) first asks how you want to start, then leads through the next steps one at a time:

1. Choose where the tour lives. The page shows how to upload a tour zip to that service and share it, then you paste the share link.
2. Print the poster. The print panel is filled in with the link. Print it at true size: when a phone measures the code in AR, it uses the printed size to work out the distance.
3. Hang it where the tour starts, flat, at about chest height.

Before you upload:

- A file at a shared link is public as soon as it is uploaded. The editor's "Share and publish..." dialog says so and shows how to update the file for your storage service.
- When you change the tour later, replace the file at the same link. The printed code stays valid.

Google Drive files reach the visitor through the site's own small file service; a public Drive file needs no setup.

## Step 3 (optional): measure the code on site

A tour built only on a computer works, but the visitor's phone places it by GPS alone, which is less exact, and says so.

For a more exact start, bring an Android phone to the hung code and use the setup's step "Create it on site, in AR":

- Keep the code in view until the panel says it is measured.
- "Place a pin" puts a text label on the surface in front of you. "Take a photo" places the camera picture where you stood. Each new pin or photo joins the nearest station within 25 m, or starts a new one.
- "Done" ends the session. The page saves the rebuilt tour file to the phone and shows how to replace the hosted file. The printed code does not change.

In AR you can add only pins and photos. Long texts, sounds, videos, models and characters come from the editor.

## What your visitors see

1. They scan the code with the phone camera. A start page shows the tour's name and one round button, "Start the tour". If the browser has not yet been allowed to use the location, it asks first.
2. "What happens?" explains that the tour uses the camera and the location, and that no sign-up or account is needed.
3. AR starts. A card asks them to point the phone at the printed code and closes by itself once the code is read. If no code is recognised within 10 s, they can choose "Continue with GPS only (less accurate)".
4. The tour's content appears in place. A guide on the screen points to the stations, and a station's story plays when the visitor reaches it. "Can't get there?" lets them skip a station they cannot reach.

A phone that cannot run AR gets a "Copy link" button instead; a computer shows the link as a code with "Scan with your phone".

## Limits to plan around

- **Phones:** plan another way for iPhone visitors to see the content.
- **Accuracy:** GPS-only placement is weakest at first and improves as the visitor walks ([why](https://gps.csutil.com/blog/why-outdoor-webxr-drifts/)).
- **Connection:** the page needs one to open; the phone keeps up to five opened tours.
- **Privacy:** the page sends no camera image and no GPS position. The service that hosts your file (and, for Google Drive, the site's file service) sees each visitor's IP address. When the page runs into an error, it sends a report to an error-tracking service (Sentry) with coordinates and quoted names removed first. The [legal page](https://gps.csutil.com/legal/) lists what such a report holds.

The tour maker's code is open source under the Apache License 2.0, in the [project repository](https://github.com/cs-util-com/location-based-webxr) on GitHub. It runs on a closed-source alignment core; [What is open and what is not](https://gps.csutil.com/blog/what-is-open-and-what-is-not/) explains the terms.

<!--
sources (paths at main of cs-util-com/location-based-webxr, read 2026-12-21; URLs probed with curl 2026-12-21, all 200)
- Editor at /tour/edit for a computer; 3D view on the globe; no 2D map; cannot-open page with Save: GpsPlusSlamJs_TourViewer/edit.html.md:5-9,20-24; GpsPlusSlamJs_TourViewer/README.md:45
- Start card three choices incl. "The example tour - just look around": GpsPlusSlamJs_TourViewer/edit.html.md:127-144; GpsPlusSlamJs_TourViewer/README.md:47-51
- Mapterhorn elevation and OpenStreetMap data in the 3D view: GpsPlusSlamJs_TourViewer/edit.html.md:62-65 (credits); GpsPlusSlamJs_Landing/legal/index.html:274-278
- No app: README.md:30; the page's own words that no sign-up or account is needed: GpsPlusSlamJs_TourViewer/index.html:8228
- Android + Chrome; iOS has no immersive-ar: GpsPlusSlamJs_TourViewer/README.md:13-14; GpsPlusSlamJs_RecorderApp/README.md:304-306
- Tour is one zip; stations; content kinds short text/long text/picture/video/audio/model/character: GpsPlusSlamJs_AppFramework/src/ar/tour-kinds.ts:85-143; short text views pin, sign, edge hint, ground; labels: GpsPlusSlamJs_TourViewer/src/kinds/edit-kinds.ts:58-76
- Characters with voice in stories: GpsPlusSlamJs_TourViewer/src/scene-view.ts.md (Invariants, "a character's caption with its voice"); Characters menu: GpsPlusSlamJs_TourViewer/edit.html.md:215-231
- Stories step by step with choices; quiz skipped: GpsPlusSlamJs_TourViewer/src/scene-player.ts:1-19
- Hosts Google Drive, Dropbox, OneDrive, GitHub, own server; cross-origin range fetch from the site: GpsPlusSlamJs_TourViewer/README.md:178-181,191-200; link is identity; replacing file keeps code valid: GpsPlusSlamJs_TourViewer/README.md:74-80,128-130
- "+" adds station at view centre; ground menu "New station here": GpsPlusSlamJs_TourViewer/edit.html.md:34-35,47-48
- Move and turn handles: GpsPlusSlamJs_TourViewer/src/editor3d/editor3d-gizmo.ts.md:5-8
- Add... / Ctrl+K palette, "long gate", "pin 3" style queries: GpsPlusSlamJs_TourViewer/edit.html.md:104-105,120-124; GpsPlusSlamJs_TourViewer/src/editor/editor-shell/add-palette-model.ts.md:5-7
- Picture, sound, video, model from file picker or drop: GpsPlusSlamJs_TourViewer/src/editor/add-file-item.ts.md:5-7; add-palette-model.ts.md:44-46
- Tour details: name 80, description, cover, contact: GpsPlusSlamJs_TourViewer/edit.html.md:152-158
- Picture metadata stripped, image data untouched by that step, video/audio kept: GpsPlusSlamJs_TourViewer/README.md:58-67; shrink and WebP: GpsPlusSlamJs_TourViewer/src/editor/asset-shelf/picture-step.ts.md:3; GpsPlusSlamJs_Landing/legal/index.html:362-367
- Optional scan (Recorder recording) beside the tour, never saved: GpsPlusSlamJs_TourViewer/README.md:47-56
- Save in place where the file picker exists (Chromium), else download: GpsPlusSlamJs_TourViewer/README.md:52; GpsPlusSlamJs_TourViewer/edit.html.md:145-146,202-205
- Setup starts with "How do you want to start?": GpsPlusSlamJs_TourViewer/README.md:71-73
- Setup steps: host, link, print at true size (measurement solves against declared size), hang flat at chest height: GpsPlusSlamJs_TourViewer/README.md:22-26,71-90
- Shared file public as soon as uploaded; Share and publish per-host steps: GpsPlusSlamJs_TourViewer/src/editor/done-dialog.ts.md:5-12; edit.html.md:166-175
- Google Drive through the site worker's proxy, public files, no key: GpsPlusSlamJs_TourViewer/README.md:197-200
- No measured code = placed by GPS at once and says so: GpsPlusSlamJs_TourViewer/README.md:161-162
- On-site AR step: measure, walk a few metres, accuracy shown, Place a pin, Take a photo, 25 m join, Done, rebuilt zip saved, replace hosted file, code unchanged: GpsPlusSlamJs_TourViewer/README.md:91-130
- AR adds only pins and photos: same lines (only "Place a pin" and "Take a photo" are listed as placing actions)
- Visitor: start page, "Start the tour", location asked first, "What happens?" (camera, location, no sign-up, no account), card for the code, 10 s GPS-only offer: GpsPlusSlamJs_TourViewer/README.md:29-34,136-160; GpsPlusSlamJs_TourViewer/index.html:8203-8218
- Guide points to stations; story plays at the station's radius; "Can't get there?": GpsPlusSlamJs_TourViewer/src/station-guide.ts.md:5-8; GpsPlusSlamJs_TourViewer/src/station-bands.ts.md:6-7 (reached by its radius alone); GpsPlusSlamJs_TourViewer/src/station-guide.ts:1483
- Copy link on a phone without AR; code "Scan with your phone" on a computer: GpsPlusSlamJs_TourViewer/README.md:145-149
- Alignment improves with walking, weakest at start: GpsPlusSlamJs_AppFramework/README.md:58,64
- Page needs a connection; up to five tours kept: GpsPlusSlamJs_Landing/legal/index.html:315-320; GpsPlusSlamJs_TourViewer/README.md:132-134
- Privacy: host and, for Drive, the site's file service see the IP; Sentry error reports with coordinates and quoted text removed: GpsPlusSlamJs_Landing/legal/index.html:261-312
- Apache 2.0: GpsPlusSlamJs_TourViewer/package.json (license Apache-2.0); LICENSE; closed core: README.md:11
- Links: https://gps.csutil.com/tour/edit, https://gps.csutil.com/tour/, https://gps.csutil.com/legal/, https://github.com/cs-util-com/location-based-webxr (all 200)
-->
