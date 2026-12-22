<!--
blog-meta
status: draft
date: 2026-08-20
slug: composing-your-own-slices-onto-the-store
description: A framework that owns your state is a framework you will fight. createSlamAppStore takes your reducers instead.
tags: redux, architecture, framework
-->

# Composing your own slices onto the store

The framework hands you a store factory and you extend it, so your app's state
and the framework's state live in the same Redux tree. Most AR frameworks work
the other way round: they own the application, you write callbacks into their
lifecycle and store your state somewhere beside theirs, until the thing you need
to change turns out to be on the wrong side of the boundary.

## The factory

```ts
import { createSlamAppStore } from 'gps-plus-slam-app-framework/state';

const store = createSlamAppStore({
  extraReducers: { quest: questReducer, ui: uiReducer },
  extraMiddleware: [analyticsMiddleware],
  storageBackend: myBackend,
});
```

These three options cover most of what an app needs:

- **`extraReducers`**: your slices, mounted alongside the framework's
  (recording lifecycle, tracking, alignment state). One `useSelector`, one
  devtools timeline, one snapshot.
- **`extraMiddleware`**: your side effects, in the same pipeline as the
  framework's persistence middleware and after it, so ordering is explicit
  rather than accidental.
- **`storageBackend`** (required): where recordings and persisted state go.
  `NullStorageBackend` while you are learning, a backend on the browser's
  private file system (OPFS) in the recorder app, or your own.

The [framework README](https://github.com/cs-util-com/location-based-webxr/blob/main/GpsPlusSlamJs_AppFramework/README.md#composing-with-your-own-slices)
lists the remaining options.

## Why one store and not two

Two stores is the tempting alternative and it costs more than it looks.

The moment your app's state depends on the framework's ("enable this button
once GPS accuracy is good enough", "show that hint only while a recording is
running"), two stores need a subscription bridge. A bridge means a frame of
lag, duplicated state, and a class of bug where the two disagree during a
transition. With one store it is a selector, and there is nothing to
synchronise.

Your app's actions and the framework's also appear in one ordered timeline.
When something goes wrong between the two, such as a permission denied halfway
through a session start, devtools shows the sequence, and you do not have to
interleave two timelines by hand.

## Where the boundary is

**The framework never imports from your app. Your app imports from the
framework. The core library never imports from the framework.**

This strict one-way dependency is why the framework can offer extension
points without becoming a plugin system: it does not need to know what your
slices are, only that reducers were handed to it.

The same rule explains why the framework brings no button. It provides a
*headless* controller for entering AR (support check, permission bundling,
sensor watches, session start, with observable state), and your app renders the
button. A built-in button would have opinions about your design system, your
copy, your loading states and your error presentation, and you would soon be
overriding all four.

## What this looks like in practice

The minimal example, the anchor starter, the recorder, the physics demo and the
wayfinding demo are all consumers of the same framework, with very different
UIs, state shapes and interaction models. None of them subclass anything. All of
them are in [the repository](https://github.com/cs-util-com/location-based-webxr).

If you are evaluating the framework, test this property: take
[the minimal example](https://github.com/cs-util-com/location-based-webxr/tree/main/GpsPlusSlamJs_MinimalExample),
add a slice of your own that depends on framework state, and see whether
anything resists. It should not. The framework is on npm as
[`gps-plus-slam-app-framework`](https://www.npmjs.com/package/gps-plus-slam-app-framework).
