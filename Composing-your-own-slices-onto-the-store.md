<!--
blog-meta
status: draft
date: 2026-08-20
slug: composing-your-own-slices-onto-the-store
description: A framework that owns your state is a framework you will fight. createSlamAppStore takes your reducers instead.
tags: redux, architecture, framework
-->

# Composing your own slices onto the store

Most AR frameworks own the application. You write callbacks into their
lifecycle, store your state somewhere beside theirs, and eventually discover
that the thing you need to change is on the wrong side of the boundary.

This one inverts that: it hands you a store factory, you extend it, and your
app's state and the framework's state live in the same tree.

## The factory

```ts
import { createSlamAppStore } from 'gps-plus-slam-app-framework/state';

const store = createSlamAppStore({
  extraReducers: { quest: questReducer, ui: uiReducer },
  extraMiddleware: [analyticsMiddleware],
  storageBackend: myBackend,
});
```

Three extension points, and they cover most of what an app needs:

- **`extraReducers`** — your slices, mounted alongside the framework's
  (recording lifecycle, tracking, alignment state). One `useSelector`, one
  devtools timeline, one snapshot.
- **`extraMiddleware`** — your side effects, in the same pipeline as the
  framework's persistence middleware, so ordering is explicit rather than
  accidental.
- **`storageBackend`** — where recordings and persisted state actually go.
  `NullStorageBackend` while you are learning; an OPFS-backed one in the
  recorder app; your own if you have somewhere else in mind.

## Why one store and not two

Two stores is the tempting alternative and it costs more than it looks.

The moment your app's state depends on the framework's — "enable this button
once GPS accuracy is good enough", "show that hint only while a recording is
running" — two stores means a subscription bridge, and bridges mean a frame of
lag, duplicated state, and a class of bug where the two disagree during a
transition.

With one store it is a selector. Nothing to synchronise, because there is only
one thing.

It also means your app's actions and the framework's appear in one ordered
timeline. When something goes wrong at the seam — a permission denied halfway
through a session start — the sequence is right there in devtools rather than
interleaved across two timelines by hand.

## Where the boundary actually is

The rule the codebase holds itself to is worth stating, because it is what
keeps the arrangement from rotting:

**The framework never imports from your app. Your app imports from the
framework. The core library never imports from the framework.**

A strict one-way dependency. It is why the framework can offer extension
points without becoming a plugin system: it does not need to know what your
slices are, only that reducers were handed to it.

The same rule explains the UI stance. The framework provides a *headless*
controller for entering AR — support check, permission bundling, sensor
watches, session start, with observable state — and no button. If it shipped a
button, it would have opinions about your design system, your copy, your
loading states and your error presentation, and you would be overriding all
four within a week.

## What this looks like in practice

The example apps are the argument. The minimal example, the anchor starter,
the recorder, the physics demo and the wayfinding demo are all consumers of
the same framework with radically different UIs, state shapes and interaction
models. None of them subclass anything. Each composes.

If you are evaluating the framework, that is the property to test: take
[the minimal example](https://github.com/cs-util-com/location-based-webxr/tree/main/GpsPlusSlamJs_MinimalExample), add a
slice of your own that depends on framework state, and see whether anything
resists. It should not.

The framework is on npm as
[`gps-plus-slam-app-framework`](https://www.npmjs.com/package/gps-plus-slam-app-framework),
and every app named above is in [the repository](https://github.com/cs-util-com/location-based-webxr).
