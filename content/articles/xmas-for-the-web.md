---
layout: article.njk
title: "Wait! Is it Christmas already?"
tags: article
date: 2026-12-11
excerpt: "Christmas is early this year for the web platform! With new features like Web Install, CSS Mixins, and Link Parameters, we're getting absolute bangers now, and soon to come. But also, Anchor Positioning and Cross-document View Transitions are Baseline now!"
thumbnail: "/assets/web-xmas.avif"
altText: "Drawing of a present, 2 christmas trees, and the word Web."
---

Christmas is early this year for the web platform, with new and upcoming web platform features, recent Baseline milestones, and Interop on the horizon! ❄️🎄🎁🎅

## Web Install is here

My team at Microsoft has shipped an absolute banger: **Web Install is here!**

Drop in a simple `<install>` element or use the `navigator.install()` API, and make your app (and other apps) much easier to install.

Check out [Making the web a better place to discover and install apps](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/).

## Mixins and link parameters are coming soon

My team has also been hard at work on the next big features for the web platform:

* **CSS Mixins are coming very soon!**

  Define useful bits of CSS with `@mixin` and reuse them all over the place with `@apply`.

  Check out [The beauty of CSS mixins](/articles/2026-11-25-the-beauty-of-css-mixins/).

* **Link Parameters are next!**

  Theme your SVG files, directly from CSS, by using the `link-parameters` property, without having to inline the code.

  Check out [What if your SVG could take arguments?](/articles/2026-12-07-what-if-your-svg-could-take-arguments/).

## Anchor Positioning and View Transitions reach Baseline

Baseline has also felt very Christmas-y lately, especially since Firefox 162 became stable. Here are recent features that are now implemented across the major browser engines:

* **Anchor Positioning**

  Yes, I know, it feels like this has been around for a while already. But for it to reach Baseline, we've been tracking a lot of little (and not so little) details that prevented it from being considered fully supported across engines. Until now!

  So, go ahead and position UI elements like you always wanted, without JavaScript. Check out [Using CSS anchor positioning](https://developer.mozilla.org/docs/Web/CSS/Guides/Anchor_positioning/Using).

* **Cross-document View Transitions**

  Yes, you read that right! You can now smoothly transition between different **pages** of your site, and configure what the transition looks like too.

  Even if you usually wait longer before adopting features, you don't have to wait for this one! Just start using the [@view-transition CSS at-rule](https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@view-transition) as a progressive enhancement today.

* **Border-area background clipping**

  Restrict the area where an element's background is drawn to where the border is.

  Use the [background-clip CSS property](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/background-clip).

## Interop 2027 is on the horizon

And theres's more! I'm also helping to prepare for Interop 2027, which is always exciting because we get to discuss dozens of features that might make it to all browser engines next year.

While I can't reveal anything yet, rest assured that we're doing everything we can to include as many of the [proposals](https://github.com/web-platform-tests/interop/issues?q=is%3Aissue+state%3Aopen+label%3Afocus-area-proposal) you submitted as possible.

Stay tuned for more updates as we get closer to Interop 2027!

---

Happy holidays and remember, always bet on the web!
