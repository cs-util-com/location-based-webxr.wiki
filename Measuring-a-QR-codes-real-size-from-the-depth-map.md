<!--
blog-meta
status: draft
date: 2026-08-20
slug: measuring-a-qr-codes-real-size-from-the-depth-map
description: Marker pose from a single camera is scale-ambiguous. The usual answer is to type in the edge length. A phone with depth can measure it.
tags: qr, depth, computer-vision, webxr
-->

# Measuring a QR code's real size from the depth map

A small code close to the lens and a large code far away produce the **same image**. One camera picture therefore gives you the direction and the orientation of a printed code, but not its distance, unless you know its physical size.

The usual answer is to tell the system the edge length in advance. A phone that gives the web page depth data can measure it instead.

## Why a typed size goes wrong

- **The print scaled.** "Fit to page" shrinks a 200 mm code to 187 mm, and nobody measures. Every derived distance is now about 7 % too long.
- **The laminate has a border.** Is the size the code itself, the quiet zone around it, or the sticker?
- **Mixed deployments.** With big codes on building entrances and small ones on posts, the size becomes per-marker configuration that a human has to keep in sync with the physical world.
- **The failure is silent.** A wrong size does not throw. It produces a confident pose at the wrong distance, and the symptom appears far away, in the alignment, as an unexplained scale error.

## How the measurement works

A WebXR session with the depth feature exposes a depth buffer, and the detector already finds the four corners of the code in the image. With depth, these become four 3D points on a physical square, and the edge length is the distance between them.

The obvious version, reading the depth at the four corners, disappoints. Depth on phones has a lower resolution than the colour camera and is interpolated, and the corners sit at the edge of the print. Where the surface ends there, a sample can belong to the wall behind the sign rather than to the sign.

`createQrSizeMeasurer` therefore reads depth inside the code first:

1. **Sample the face.** It reads depth on a grid of up to 7 x 7 points inside the code and fits a plane to them. The fit tolerates a minority of readings that are far off.
2. **Recover the corners.** It intersects the viewing rays of the four corners with that plane, so no corner depth is needed. The size is the median of the four edge lengths (`estimateQrSizeFromDepthDense`).
3. **Fall back to the corners.** If the face gives too few readings, it uses the depth at or near the corners (`estimateQrSizeFromDepth`). An added sample at the centre strengthens a planarity check, which is what catches a corner sample taken from the background.
4. **Accumulate.** One measurement is not enough. `createQrSizeAccumulator` drops low-quality readings and takes the median of the rest. By default the size counts as measured after at least 8 readings that agree.

## Which size counts

An authored `physicalSizeM` on the marker descriptor **wins**; the depth measurement is used only when none is given. The measurement removes the obligation to supply a number. It does not override a number someone supplied wrongly.

- **If you leave the size out,** someone can reprint the code larger for a new location and nothing needs updating.
- **If you state it,** a measurement can still serve as a check. A measured size far from the stated one points to a print at another scale, a wrong marker, bad depth or a reflection.

## The limits

- **No depth, no measurement from depth.** Then a size has to be given; with neither, the pose solve waits and the code yields no pose. The framework can also estimate the size from several views taken from different spots (`estimateQrSizeFromParallax`), without depth. The tour viewer uses that to check the print size a creator typed in.
- **Distance.** Depth accuracy falls off with range, so a code across a plaza will not measure well. That is acceptable, because a code that far away is not a good pose source anyway.
- **Glass and gloss.** Reflective surfaces produce wrong depth. A shiny laminated code in sunlight is a hard case. [Depth on the web](https://github.com/cs-util-com/location-based-webxr/wiki/Depth-on-the-web) lists where depth fails in general.

## The general rule

**Prefer measuring the world to configuring it.** A constant that a human types about a physical object will eventually be wrong, and nothing will report it. When the device has a sensor that can determine the value, using it removes the configuration step and the errors that come with it.
