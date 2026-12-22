<!--
blog-meta
status: draft
date: 2026-08-20
slug: the-blur-gate
description: We hand-labelled 156 frames to find out whether a blur filter is worth it. It is, but no threshold separates good from bad cleanly.
tags: computer-vision, performance, mobile, image-quality
-->

# The blur gate, and what 156 hand-labelled frames actually showed

A phone held by a walking person produces many frames that are worthless for computer vision: smeared by an arm swing, or near-black while the exposure catches up after stepping out of a doorway. Such a frame costs a detector as much as a good one and returns nothing. A blur gate drops it first. The open question is where to put the threshold.

Measuring it gave a usable default and a negative result: none of the blur metrics we tried separates good frames from bad ones cleanly.

## The measurement

We sorted every captured frame of one recorded indoor session, 156 in all, by hand:

- **blurry** (clearly blurred): 51 frames
- **blurry-a-bit** (usable but visibly degraded): 63 frames
- **sharp** (ideal): 42 frames

The labels are stored as a JSON file keyed by frame name, so they can be replayed against any later change. Four candidate blur metrics were scored against them. The frames were decoded the way the app does it at runtime, with the same downscale and the same grayscale conversion, and then replayed through the real gate at thresholds from 0.10 to 1.20.

## The metrics

**No metric separates cleanly.** Each of the four has blurry frames that score like sharp ones. In AUC terms (1.0 is perfect separation, 0.5 a coin flip), nothing exceeded 0.9 at either boundary. No threshold catches the bad frames and keeps the good ones; there is only a trade.

- **Variance of the Laplacian**, the default, is the best at spotting the clearly blurry frames: 0.761 at "clearly blurry against everything else".
- **A high-frequency energy ratio computed by FFT** is clearly better at "ideal against everything degraded": 0.838 against 0.750. It is the one to choose if the goal is to keep only pristine frames rather than to drop the unusable ones. A setting selects one of the two; they are not used together.
- **Tenengrad** was clearly worst (0.651) and is not offered.

## The threshold

The gate rejects a frame when its sharpness falls below `k` times the rolling median of recent sharpness:

- **k = 0.5** rejects 7 % of the frames and, on this scene, **no sharp frame at all**. But it catches only about a fifth of the clearly blurry ones.
- **k = 0.8** rejects about 30 %, still almost never a sharp frame (precision about 0.98), and catches 59 % of the clearly blurry ones.
- **Above k ≈ 0.85** precision decays fast.

**The default is k = 0.8, enabled.** 0.5 is the safer setting, but a gate that catches a fifth of the problem mainly makes you feel it is handled.

## What was not measured

- **Whether the retry helps.** A rejected frame triggers a retry. A replay of a recording sees only the frames that were captured, never the better frame a retry might have produced. So "30 % rejected" is a measured number, and "the replacement was sharper" is an assumption. The wait is bounded: after 4 seconds by default, a frame is saved anyway rather than starving the capture.
- **Outdoor behaviour.** The labelled session is indoors, and this framework is about outdoor AR. If outdoor frames score systematically differently, the reject rate moves, and nobody has checked that yet. A default tuned on one indoor scene ships anyway, because the alternative was to leave a measured improvement switched off.

## Two design notes

**Relative, not absolute.** The gate compares each frame with the scene's own recent sharpness. Walk from a detailed street into a plain grass field and the absolute sharpness of every frame drops; a fixed threshold would suddenly reject everything. Only the check for near-black frames uses a fixed limit, because black is black in any scene.

**Metrics and policy are separate.** The measurements are pure functions over pixels; the decision to drop or retry is a separate object that consumes their numbers. That split is why the thresholds could be swept offline: you can feed the policy synthetic scores without images, and look at the distribution of scores without the verdicts.

## Where it runs

The gate runs in the capture path of the [recorder](https://gps.csutil.com/recorder/), where it decides which frames are worth *storing*. It is not in front of the QR detector, so it saves no detection cost today. [Detection duty cycles](https://github.com/cs-util-com/location-based-webxr/wiki/Detection-duty-cycles) explains why that is the obvious next place for it.

## The general habit

Where a stage is expensive and the quality of its input varies, put a cheap test in front of it. Where you can, **label a few hundred examples by hand before you choose the threshold**. It replaces a guess with a number, and it shows you whether a clean threshold exists at all.
