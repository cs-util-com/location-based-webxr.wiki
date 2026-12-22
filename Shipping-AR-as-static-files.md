<!--
blog-meta
status: draft
date: 2026-08-20
slug: shipping-ar-as-static-files
description: One live version, no store review, and a deploy that is a git push: what a web AR release loop looks like, and what has to replace the store's checks.
tags: deployment, webxr, release, ci
-->

# Shipping AR as static files

Releasing a web AR experience is a `git push`. A native release has more steps: build per platform, sign, submit, wait for review, publish, wait for users to update. Without those steps a fix is live quickly, and so is a mistake. The project therefore needs its own checks, a quick way back, and its own way to reach users.

## What the deployment is

The site is a set of static files. A build script assembles one output tree, with a landing page at the root and each app under its own sub-path, and a CDN serves it. The only server code is a small worker that relays files, for example tour files from Google Drive. There is no per-user state on the server.

- **Rollback is redeploying the previous build.** No store and no review stand in the way.
- **Every app ships together:** one tree, one deploy, one version of everything.
- **Serving the files costs approximately nothing,** and the cost does not scale with users.
- **Positioning needs no server.** The alignment runs on the device, so there is no positioning service to operate or to lose contact with ([what that gives up](https://github.com/cs-util-com/location-based-webxr/wiki/What-you-give-up-by-not-using-a-VPS)).

## What replaces store review

Store review is a bad quality mechanism, but it is one, and something has to fill the gap.

- **Automated checks in two stages.** Each commit runs formatting, linting, type-checking and unit tests for the packages it touches and the packages that depend on them. The pull request adds browser tests and a dead-code check. These checks stand between a mistake and production, so a green run has to be trustworthy: a flaky test does more damage here than in a project with a human review step downstream.
- **A list of what the checks cannot see.** Some defects show only in the real app; [Testing a sensor-fusion app without going outside](https://github.com/cs-util-com/location-based-webxr/wiki/Testing-a-sensor-fusion-app-without-going-outside) has an example and says what still needs the outdoors.
- **Deploy previews.** Because deployment is cheap, a branch can have its own URL. Reviewing an AR change then means opening a link on a phone and walking outside, which is the only complete test there is.

## One live version

A native app has a version matrix; here one version is live. "Which version are you on?" has one answer, bug reports need no version field, and nobody is still on a build from four months ago.

The cost is that there is no staged rollout unless you build one: everyone gets a regression at the same moment. The quick rollback is what makes that acceptable.

## What is harder than native

- **Distribution is your job.** There is no store listing, no store search and no charts. A URL is only as good as the places it appears: for location-based work that means signs, QR codes at the place itself, and whatever web search surfaces. You pay for leaving the store in marketing effort, not in engineering.
- **Offline use is missing.** The page itself loads over the network, because the apps have no service worker. So "install it and use it with no signal" does not work today, although the positioning would. Adding a service worker brings its own risk: users can stay on last week's build, which hurts more with one live version and no staged rollout.
- **Fewer devices can run it.** WebXR `immersive-ar` needs an Android phone with ARCore today. [Capability gating that cannot hang](https://github.com/cs-util-com/location-based-webxr/wiki/Capability-gating-that-cannot-hang) covers what to show everyone else.
- **Permissions have no install step to attach to.** A web app has to ask a person who has only just arrived; [Permissions are where web AR loses people](https://github.com/cs-util-com/location-based-webxr/wiki/Permissions-are-where-web-AR-loses-people) covers when to ask for what.

## Which projects it suits

This release loop suits a project that iterates constantly, deploys small changes, trusts its checks, and opens the real app on a real phone as a fixed step. It suits a project less that would rather batch changes into a release and rely on someone else's review to catch what its own checks miss.
