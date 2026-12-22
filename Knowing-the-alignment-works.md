<!--
blog-meta
status: draft
date: 2026-08-20
slug: knowing-the-alignment-works
description: "It felt more stable" is not a measurement. What can actually be measured about a GPS-to-AR alignment, and what cannot.
tags: evaluation, measurement, sensor-fusion, testing
-->

# Knowing the alignment works

Every change to a sensor-fusion pipeline comes with the claim that it is better.
The default evidence is a walk: someone changes a parameter, goes outside, comes
back and reports that it felt more stable. That is a real observation with an
enormous error bar and a strong bias. It was taken once, on one route, in one set
of conditions, by the person who wanted it to be better.

## What makes this hard

- **There is no ground truth.** To know exactly how wrong the alignment is, you
  would need to know exactly where the phone was, which is the problem you were
  trying to solve. Survey equipment gives you that for a few metres of a prepared
  course, not for a walk through a park.
- **The system is stochastic.** Two walks along the same path produce different
  GPS noise, different tracking quality and different results from the identical
  code.
- **What users care about is perceptual.** Whether content *looks* like it is
  sitting on a spot is non-linear, and not obviously any of the numbers you can
  compute.

## What can be measured

**Internal consistency.** The fused trajectory should agree with the odometry
about the *shape* of the path even where it disagrees with GPS about its absolute
position. Divergence between the two is a signal that needs no ground truth to
interpret.

**Residuals against held-out observations.** Fit the alignment while withholding
some GPS readings, then ask how well it predicts them: cross-validation, applied
to a trajectory.

**Convergence behaviour.** How long, and how much movement, before the estimate
stops changing materially. The next chapter has the numbers.

**Stability under replay.** Run the same recording twice and the result must be
identical. This sounds trivial and catches real bugs where uninitialised state or
ordering leaks into the estimate.

**Regression across a corpus.** The most valuable one. With a set of recorded
sessions, a change can be evaluated against all of them at once, and the question
becomes "better on how many, worse on how many, by how much" instead of "better
on the one walk I took after making it".

**Independent contradiction.** Where a second sensing path exists (depth geometry
against a solved marker pose, a reconstruction-derived trajectory against the
fused one), disagreement is an error signal that costs nothing extra.

## How long convergence takes

The usual public claim about systems like this is "give it fifteen seconds of
walking". Measured across 51 recordings, it looks less comfortable:

- **Time for an anchor to come within a metre of the estimate's own final
  answer:** about two minutes in the median, beyond four in the ninetieth
  percentile.
- **Median remaining error at intermediate checkpoints:** about 15 m after twenty
  observations and about 7 m after forty. The checkpoints count observations, at
  roughly one every half-second.

This measures "distance to where this configuration eventually settles". That is
neither "visible drift versus raw GPS" nor distance to surveyed ground truth, and
it rests on this one corpus. It is the number we have, and it is worth publishing
because a convergence claim is the first thing a sceptical reader will test.

## What cannot be measured this way

- **Perceived stability.** No metric captures the difference between content that
  drifts slowly and content that jumps occasionally, though users react to them
  very differently. The metric may prefer the one people hate.
- **Behaviour in conditions not in the corpus.** A corpus records where
  developers walked, which is a biased sample of the world in a way that is
  invisible from inside it.
- **Interaction with the device's own tracking.** The phone's tracking differs by
  model and by conditions, and every measurement here is entangled with it.

## What follows for your own work

- **Keep a corpus and grow it deliberately**, toward conditions you suspect are
  weak and not toward more of what you already have.
- **Report the distribution over the whole corpus**, not the best case, and
  measure convergence again after changes.
- **Keep going outside.** A real walk is the only sample of everything the corpus
  does not cover, and
  [recordings](https://github.com/cs-util-com/location-based-webxr/wiki/Record-once-debug-forever)
  turn that walk into something you can run again.
- **Say "unverified" when it is unverified.** The most damaging failure in this
  area is a number quoted with more confidence than its evidence supports, which
  then gets repeated until nobody remembers where it came from. The rest of the
  measurements are only worth taking if this rule holds.
