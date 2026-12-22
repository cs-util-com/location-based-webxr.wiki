# The location-based-webxr wiki

Each page is an article about one problem in outdoor browser AR: why it is hard and what the code does today. The text is edited here; articles with the status `published` also appear at **[gps.csutil.com/blog](https://gps.csutil.com/blog/)**.

Published so far:

- [Why outdoor WebXR drifts, and which layer is to blame](Why-outdoor-webxr-drifts)
- [What is open and what is not](What-is-open-and-what-is-not)
- [Make a location-based AR tour in your browser](Make-a-location-based-AR-tour-in-your-browser)

> **All other pages are drafts.** They were checked against the code, but the prose is unfinished.

## Where to start

- **Does this actually work outdoors?** [Why outdoor WebXR drifts](Why-outdoor-webxr-drifts) separates the layer that drifts from the layer that corrects it.
- **What is the smallest thing that runs?** [From zero to a GPS-anchored cube](From-zero-to-a-GPS-anchored-cube) goes from an empty page to an object that stays where you put it.
- **How do I build on this correctly?** [The scene-graph convention](The-scene-graph-convention) explains the decision that everything else depends on. [Session-local or GPS-anchored?](Session-local-or-GPS-anchored) helps to choose per object.
- **How do I test outdoor AR without going outdoors?** [Testing a sensor-fusion app without going outside](Testing-a-sensor-fusion-app-without-going-outside): record a real walk once, then replay it on a desktop.

The sidebar lists every page by theme.

## The project itself

- **[gps.csutil.com](https://gps.csutil.com/)**: the live demos. Bring an AR-capable phone; most of them work best outdoors.
- **[github.com/cs-util-com/location-based-webxr](https://github.com/cs-util-com/location-based-webxr)**: the source, an Apache-2.0 framework and the apps behind the link above. One of them is the session recorder that makes outdoor behaviour testable indoors.

## Editing this wiki

Only collaborators can edit, because the blog is built from these pages: an edit to a published article changes the blog at its next build. **Corrections are welcome**: [open an issue](https://github.com/cs-util-com/location-based-webxr/issues) and quote the sentence.

Each article carries a comment block at the top with its slug, description, tags and publication status. The site reads that block; it is invisible when the page is rendered.
