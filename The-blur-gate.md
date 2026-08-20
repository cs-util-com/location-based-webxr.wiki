<!--
blog-meta
status: draft
date: 2026-08-20
slug: the-blur-gate
description: The cheapest computer vision is the frame you decide not to process. Two small metrics, one verdict, real savings.
tags: computer-vision, performance, mobile, image-quality
-->

# The blur gate

A phone held by a walking person produces a lot of frames that are worthless
for computer vision: motion-blurred during a swing of the arm, near-black
while the exposure catches up after stepping out of a doorway, washed out
pointing at the sun.

Feeding those to a detector costs the same as feeding it a good frame and
returns nothing. The cheapest optimisation available in any vision pipeline is
deciding not to process.

## Two metrics that are enough

**Sharpness.** A blurred image has lost its high frequencies — that is what
blur *is*. So a measure of high-frequency energy relative to overall energy
distinguishes a crisp frame from a smeared one. `sharpnessScore` and
`highFrequencyEnergyRatio` are this, computed on a grayscale conversion of the
frame rather than in colour, because chroma adds cost and nothing else.

**Luminance.** `meanLuminance` catches the other common junk frame: too dark
to contain information, or blown out. Both are cheap and both are decisive.

Neither is a sophisticated image-quality model. They do not need to be. The
frames being rejected are not marginal — they are obviously bad, and a crude
metric separates obviously-bad from plausibly-good perfectly well.

## The verdict is the interesting part

Metrics produce numbers; the pipeline needs a decision. `ImageQualityGate`
turns the numbers into a drop-or-retry verdict, and separating those two
concerns matters more than it appears:

- The **metrics** are pure functions over pixels — trivially unit-testable,
  and testable on synthetic images with known properties.
- The **policy** is a separate decision about thresholds and what to do next,
  testable by feeding it metric values without any pixels at all.

Fusing them into one "is this frame ok" function would make both harder to
test and the thresholds harder to tune, since you could no longer see the
distribution of scores independently of the verdict.

## Where the savings actually land

- **Detection cost avoided.** A dropped frame never reaches the detector.
- **Storage avoided.** In a recording session, blurred frames are bytes in a
  ZIP that will be emailed. Dropping them makes the recording smaller *and*
  better, because a downstream reconstruction pipeline would have discarded
  them anyway — after paying to store and transfer them.
- **Downstream quality.** Bad frames do not just cost time; they produce bad
  detections with plausible confidence. Not processing them removes a source
  of wrong answers, not merely slow ones.

That last point is the one worth remembering. A quality gate is usually
presented as a performance optimisation. It is at least as much a
**correctness** measure: the wrong answer produced from a blurred frame is
indistinguishable, at the output, from a wrong answer produced by a bug.

## Failure handling belongs next to it

Related, and easy to omit: capture itself can fail — a texture unavailable, a
readback error, a session state change mid-frame. One failure is noise; a
sustained pattern of them means something is actually wrong.

`createCaptureFailureTracker` exists to distinguish those, warning only when
failures cross a threshold. The alternative designs are both bad: log every
failure and drown the console during a normal session, or log none and have no
signal when capture has quietly stopped working for the whole walk.

## The transferable habit

In any pipeline where a stage is expensive and its input quality varies, put a
cheap gate in front of it — and let the gate be crude. A rejection test that
costs one percent of the work it avoids does not need to be clever; it needs to
be right about the obvious cases and fast.
