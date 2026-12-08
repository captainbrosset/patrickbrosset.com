---
layout: article.njk
title: What if your SVG could take arguments?
tags: article
date: 2026-12-07
excerpt: "Your SVG doesn't have to be a black box. CSS link parameters let you pass values into external SVG images. Let's use them for color themes, sprite sheets, and customizable weather icons."
thumbnail: "/assets/link-params.avif"
altText: "Collage of the various images shown in the blog post."
---

SVG is really cool and can be styled by using CSS. At least, up to a point. When you want to display your SVG by using it as the source of an `<img>` tag, or as the URL of a CSS `background-image` property, your styling options become severely limited. Suddenly, your SVG is a black box, a static image which you can't style anymore.

But what if that wasn't the case anymore? What if your SVG, no matter how it's being used, could accept arguments from the outside?

With [link parameters](https://web-platform-dx.github.io/web-features-explorer/features/link-parameters/), you can!

## What are link parameters?

Link parameters unlock something we've wanted to do for a long time. Imagine the following situation:

Your designer gives you a really nice image to display on your site. You have the image as an SVG file and, to display it, you have several options. The most obvious one is to just use an `<img>` tag with the SVG file as the source, so you do that and it works great.

Later, your designer asks you to change the main site color. So, you update the value of your `--main-color` CSS variable and, while the rest of the site reflects the change, you realize that the image doesn't. That's because the same main color is also hardcoded in the SVG file itself, and you now need to make the change in two places instead of one.

That might be fine as an isolated event, but what if your site can be customized by your users or by applying different themes? How do you ensure that the SVG image stays in sync with the rest of the site?

The solution depends on your use case:
* You could duplicate the image and hardcode each possible color in different image files.
* Or you could embed the entire SVG code in the HTML directly. No image tag anymore and the same `--main-color` variable can be used to style the SVG elements directly.

But what if you really wanted to use an `<img>` tag?

That's where link parameters come in. With link parameters, you don't need to change the way your SVG file is embedded on the site just because you want to style it. You can display it as an `<img>` tag or a `background-image`, and still customize it from CSS.

The link parameters feature consists of three mechanisms which allow you to pass any parameter you want to the CSS inside of an external SVG resource. The three mechanisms are:

1. The [`link-parameters`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/link-parameters) CSS property, which is the most obvious one.

   From outside of the SVG, you apply the `link-parameters` property to the SVG element, for example like this:

   ```css
   .my-svg-image {
     link-parameters:
       param(--color-1: red),
       param(--color-2: blue);
   }
   ```

   The parameters, `--color-1` and `--color-2`, become CSS environment variables inside the SVG.

1. There's also the [`param()` modifier](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/param#using_param_with_background-image_property) for the `url()` CSS function.

   The modifier passes parameters in the same way, but it is useful for when you're loading the SVG resource via a URL in CSS instead, such as:

   ```css
   .my-svg-image {
     background-image: url("sprite.svg" param(--icon-color: red));
   }
   ```

   One difference with the `link-parameters` property is when using multiple background images. The `param()` url modifier targets only one of the background images. For example:

   ```css
   .my-element {
     background-image:
       url("icon.svg" param(--icon-color: red)),
       url("other.svg");
   }
   ```

1. And finally, the `#:~:param(…)` URL fragment.

   The fragment allows you to pass parameters directly in the URL of the SVG resource, for example:

   ```html
   <img src="sprite.svg#:~:param(--icon-color: red)" alt="Icon">
   ```

## Browser support

Link parameters are coming to all major browser engines:

* Firefox has [early support](https://bugzilla.mozilla.org/show_bug.cgi?id=2022783) in Nightly. Nightly still uses an older syntax, with a comma instead of a colon: `param(--icon-color, red)`. The examples in this article use the new colon syntax, which Chromium Canary supports.
* WebKit is [working on it](https://github.com/WebKit/WebKit/pull/82432).
* For Chromium, my colleague Rahul Singh on the Edge team is [working on it too](https://chromium-review.googlesource.com/c/chromium/src/+/8281546). In fact, you can already use the feature locally for testing:
  1. Open a recent Chromium-based browser.
  1. Go to `about:flags`.
  1. Search for **Experimental Web Platform features**.
  1. Enable it and restart the browser.

Given the above, you might think it's a bit too early to start using link parameters in production, and you're right, but you can still experiment with them and prepare your code for when broader support becomes available. Also, some of the simple cases can already work today with workarounds:

* Check out Kizu's [Passing Data into SVG: Linked Parameters Workaround](https://kizu.dev/svg-linked-parameters-workaround/) article for a way to pass data into SVGs through its dimensions.
* For plain color changes, a CSS `mask` can work too and is pretty simple.

Now let's review a few use cases.

<style>
.support-warning {
  background: #dcdc58;
  color: black;
  padding: .5rem;
  font-weight: bold;
}
@supports (link-parameters:param(--test: red)) {
  .support-warning {
    display: none;
  }
}
</style>
<div class="support-warning">Before we do, note that your browser doesn't support link parameters, so the demos below won't work properly.</div>

## The most common use case: passing colors

In [What's missing from SVG](/articles/2026-06-22-whats-missing-from-svg/), styling and theming external SVG assets was the most common thing that developers wanted to do, especially to set theme colors or pass the value of the `currentColor` CSS keyword. So, let's see this in action first.

We'll use this SVG image:

![The letter P](/assets/themable-p.svg)

It's embedded in this article by using this HTML code:

```html
<img src="/assets/themable-p.svg" alt="The letter P">
```

And the SVG code itself looks like this:

```xml
<svg width="19mm" height="19mm" viewBox="-2 -2 23 23" xmlns="http://www.w3.org/2000/svg">
  <style>
    path {
      fill: env(--fill-color, #f06);
      stroke: env(--stroke-color, rgb(21, 115, 191));
      stroke-width: 1;
    }
  </style>
  <path d="... removed for brevity ..." />
</svg>
```

The SVG file contains a `<style>` block which defines the default fill and stroke colors for the path, but also allows these colors to be overridden by using a couple of environment variables: `--fill-color` and `--stroke-color`. The [`env()` CSS function](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/env) is not new. It was introduced several years ago to allow different devices to provide device-specific values for certain CSS properties.

Right now, these environment variables do nothing, and the default colors are used.

Now, let's actually use the new `link-parameters` CSS property from the HTML code:

```html
<style>
  .themed-img {
    link-parameters:
      param(--fill-color: peachpuff),
      param(--stroke-color: coral);
  }
</style>
<img class="themed-img" src="/assets/themable-p.svg" alt="The letter P">
```

And here is the result:

<style>
  .themed-img {
    link-parameters: param(--fill-color: peachpuff), param(--stroke-color: coral);
  }
</style>
<img class="themed-img" src="/assets/themable-p.svg" alt="The letter P">

One single SVG, infinite combinations. Each P below uses the exact same image file, with different fill and stroke parameters:

<style>
  .themed-p-gallery {
    display: flex;
    flex-wrap: wrap;
  }
  .themed-p-gallery img {
    inline-size: 4rem;
    block-size: auto;
    flex: none;
  }
</style>
<div class="themed-p-gallery">
  <img src="/assets/themable-p.svg" alt="P with a peach fill and coral stroke" style="link-parameters: param(--fill-color: peachpuff), param(--stroke-color: coral);">
  <img src="/assets/themable-p.svg" alt="P with a lavender fill and indigo stroke" style="link-parameters: param(--fill-color: lavender), param(--stroke-color: indigo);">
  <img src="/assets/themable-p.svg" alt="P with a mint fill and green stroke" style="link-parameters: param(--fill-color: mintcream), param(--stroke-color: seagreen);">
  <img src="/assets/themable-p.svg" alt="P with a gold fill and brown stroke" style="link-parameters: param(--fill-color: gold), param(--stroke-color: saddlebrown);">
  <img src="/assets/themable-p.svg" alt="P with a sky blue fill and navy stroke" style="link-parameters: param(--fill-color: lightskyblue), param(--stroke-color: navy);">
  <img src="/assets/themable-p.svg" alt="P with a pink fill and purple stroke" style="link-parameters: param(--fill-color: lightpink), param(--stroke-color: purple);">
  <img src="/assets/themable-p.svg" alt="P with a coral fill and dark red stroke" style="link-parameters: param(--fill-color: coral), param(--stroke-color: maroon);">
  <img src="/assets/themable-p.svg" alt="P with a silver fill and black stroke" style="link-parameters: param(--fill-color: silver), param(--stroke-color: black);">
  <img src="/assets/themable-p.svg" alt="P with a navy fill and sky blue stroke" style="link-parameters: param(--fill-color: navy), param(--stroke-color: lightskyblue);">
  <img src="/assets/themable-p.svg" alt="P with a dark green fill and mint stroke" style="link-parameters: param(--fill-color: darkgreen), param(--stroke-color: aquamarine);">
  <img src="/assets/themable-p.svg" alt="P with an indigo fill and plum stroke" style="link-parameters: param(--fill-color: indigo), param(--stroke-color: plum);">
  <img src="/assets/themable-p.svg" alt="P with a red fill and gold stroke" style="link-parameters: param(--fill-color: red), param(--stroke-color: gold);">
</div>

## Using link parameters for easy-to-use sprite sheets

Link parameters aren't limited to colors and you can pass any parameter down to the SVG, as long as you can use it in CSS.

With this in mind, let's take a look at another use case which [my colleague Kevin Babbit came up with](https://bsky.app/profile/kevinbcmu.bsky.social/post/3n3uhj5fqec2e). Here's [Kevin's full demo](https://microsoftedge.github.io/Demos/css-linked-parameters/sprite-sheet/) if you'd rather play with it directly.

Here's the use case: you create an SVG file which contains all the icons for your web app, like a sprite sheet would. These icons are aligned on a grid within the SVG, like this:

<img alt="Sprite sheet" src="https://microsoftedge.github.io/Demos/css-linked-parameters/sprite-sheet/sprite.svg" style="width: 100%; max-width: 25rem;">

But you give your SVG some special powers:

```xml
<svg xmlns="http://www.w3.org/2000/svg"
     width="240" height="144" viewBox="0 0 240 144">
  <view id="icon" viewBox="0 0 24 24"/>
  <style>
    :root {
      --icon-index: clamp(0, round(down, env(--icon-index, 0), 1), 53);
      --column: mod(var(--icon-index), 10);
      --row: round(down, calc(var(--icon-index) / 10), 1);
    }
    #icons {
      transform: translate(
        calc(var(--column) * -24px),
        calc(var(--row) * -24px)
      );
    }
  </style>
  <g id="icons">
    <path d="..."/>
    <path d="..."/>
    ...
  </g>
</svg>
```

There are a few things to understand about the code here, so let's take them one by one:

1. The full SVG image is 240px ⨉ 144px, which corresponds to its 10 ⨉ 6 grid of 24px ⨉ 24px icons:

   ```xml
   <svg width="240" height="144" viewBox="0 0 240 144">
   ```

1. The SVG contains a `<view>` element with an `id` of "icon" and a `viewBox` that corresponds to the size of a single icon:

   ```xml
   <view id="icon" viewBox="0 0 24 24"/>
   ```

1. The CSS code in the SVG expects a single environment variable, `--icon-index`, which determines which icon to display from the grid, from the top left corner, going down row by row. This index is then converted into a row and column offset using some math functions in CSS:

   ```css
   :root {
     /* This first step clamps the icon index to a valid range */
     --icon-index: clamp(0, round(down, env(--icon-index, 0), 1), 53);
     /* Compute the column and row of the icon in the grid */
     --column: mod(var(--icon-index), 10);
     --row: round(down, calc(var(--icon-index) / 10), 1);
   }
   ```

1. Then, the `<g id="icons">` element is translated so that the selected icon appears within the view, based on the computed row and column:

   ```css
   #icons {
     transform: translate(
       calc(var(--column) * -24px),
       calc(var(--row) * -24px)
     );
   }
   ```

1. And now the trick is to display only that view by passing its ID when using the SVG's URL: `/sprite.svg#icon`.

1. Finally, you can set the value of the `--icon-index` environment variable to control which icon is displayed:

   ```html
   <img src="sprite.svg#icon" style="link-parameters: param(--icon-index: 14);">
   ```

   Which gives us:

   <img alt="Icon 14 from sprite sheet" src="https://microsoftedge.github.io/Demos/css-linked-parameters/sprite-sheet/sprite.svg#icon" style="width: 5rem; height: 5rem; link-parameters: param(--icon-index: 14);">

And just for fun, let's turn the sprite sheet into a slot machine. Registering `--icon-index` as an integer with `@property` lets us animate it through all 54 icons. Each reel uses the same SVG, but with a different color, speed, and starting point. The middle reel runs backwards.

<style>
  @property --icon-index {
    syntax: "<integer>";
    inherits: false;
    initial-value: 0;
  }

  @keyframes sprite-reel-spin {
    from { --icon-index: 0; }
    to { --icon-index: 54; }
  }

  .sprite-reels {
    display: flex;
    gap: .5rem;
    margin-block-start: 1rem;
    inline-size: fit-content;
  }

  .sprite-reels img {
    inline-size: clamp(2.5rem, 12vw, 4rem);
    block-size: auto;
    aspect-ratio: 1;
    flex: none;
    padding: .5rem;
    border-radius: .5rem;
    background: #f8fafc;
    link-parameters:
      param(--icon-index: var(--icon-index)),
      param(--icon-color: var(--icon-color));
  }

  .sprite-reels img:nth-child(1) {
    --icon-color: #0f766e;
    --reel-duration: 4.32s;
    --reel-delay: -.8s;
  }

  .sprite-reels img:nth-child(2) {
    --icon-index: 18;
    --icon-color: #7e22ce;
    --reel-duration: 5.4s;
    --reel-delay: -2.4s;
    --reel-direction: reverse;
  }

  .sprite-reels img:nth-child(3) {
    --icon-index: 36;
    --icon-color: #1d4ed8;
    --reel-duration: 3.78s;
    --reel-delay: -2.8s;
  }

  .sprite-slot-machine:has(input:checked) .sprite-reels img {
    animation-play-state: paused;
  }

  @media (prefers-reduced-motion: no-preference) {
    .sprite-reels img {
      animation: sprite-reel-spin var(--reel-duration) steps(54, end) var(--reel-delay) infinite var(--reel-direction, normal);
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .sprite-slot-machine label {
      display: none;
    }
  }
</style>
<div class="sprite-slot-machine">
  <div class="sprite-reels" role="img" aria-label="Three slot machine reels cycling through the same 54 icons in teal, purple, and blue.">
    <img src="https://microsoftedge.github.io/Demos/css-linked-parameters/sprite-sheet/sprite.svg#icon" alt="" width="64" height="64">
    <img src="https://microsoftedge.github.io/Demos/css-linked-parameters/sprite-sheet/sprite.svg#icon" alt="" width="64" height="64">
    <img src="https://microsoftedge.github.io/Demos/css-linked-parameters/sprite-sheet/sprite.svg#icon" alt="" width="64" height="64">
  </div>
  <label><input type="checkbox"> Pause animation</label>
</div>

## Customizable weather forecast icons

Why stop at colors and positions? Link parameters let you pass anything to the CSS inside your SVG. So, here's an idea: a single image for a given weather condition, and a set of parameters to customize it for the forecast.

Here, for instance, you get to choose whether it rains or snows, and how hard:

<style>
  .weather-demo {
    display: grid;
    grid-template-columns: auto minmax(0, 10rem);
    justify-content: start;
    align-items: center;
    gap: 1rem;
  }
  .weather-demo img {
    inline-size: 6rem;
    block-size: auto;
    aspect-ratio: 1;
  }
  .weather-controls {
    display: grid;
    gap: .75rem;
    min-inline-size: 0;
  }
  .weather-controls label {
    display: grid;
    gap: .25rem;
  }
  .weather-controls input,
  .weather-controls select {
    inline-size: 100%;
    min-inline-size: 0;
    box-sizing: border-box;
  }
  .weather-controls input {
    margin: 0;
  }
  @media (max-width: 25rem) {
    .weather-demo {
      grid-template-columns: minmax(0, 1fr);
      justify-items: center;
    }
    .weather-controls {
      inline-size: min(100%, 10rem);
    }
  }
</style>
<div class="weather-demo">
  <img src="/assets/weather-precipitation.svg" alt="A cloud shows the selected amount of rain or snow" width="96" height="96" style="--intensity: 1; --snow: 0; link-parameters: param(--intensity: var(--intensity)), param(--snow: var(--snow));">
  <div class="weather-controls">
    <label for="weather-intensity">Intensity:
      <input id="weather-intensity" type="range" min="1" max="3" step="1" value="1" data-param="--intensity">
    </label>
    <label>Precipitation
      <select data-param="--snow">
        <option value="0">Rain</option>
        <option value="1">Snow</option>
      </select>
    </label>
  </div>
</div>

And with this one, you get to decide how cloudy the sky is:

<div class="weather-demo">
  <img src="/assets/weather-clouds.svg" alt="The sun is covered by the selected number of clouds" width="96" height="96" style="--cloud-cover: 0; link-parameters: param(--cloud-cover: var(--cloud-cover));">
  <div class="weather-controls">
    <label for="weather-cloud-cover">Cloud cover:
      <input id="weather-cloud-cover" type="range" min="0" max="3" step="1" value="0" data-param="--cloud-cover">
    </label>
  </div>
</div>
<script>
  for (const demo of document.querySelectorAll(".weather-demo")) {
    const image = demo.querySelector("img");
    for (const control of demo.querySelectorAll("[data-param]")) {
      function updateWeather() {
        const value = control.value;
        image.style.setProperty(control.dataset.param, value);
      }
      control.addEventListener("input", updateWeather);
      updateWeather();
    }
  }
</script>

## A variable illustration

Variable fonts let you customize weight, width, and other attributes with a single font file. Link parameters makes this possible for images too.

This landscape is one SVG file with four axes. The arguments are used to change things like how many trees grow, what shape they have, what time of day it is, and how much detail you get:

<style>
  .landscape-demo {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
    align-items: start;
    gap: 1rem;
  }
  .landscape-demo img {
    inline-size: 100%;
    block-size: auto;
    aspect-ratio: 8 / 5;
  }
  .landscape-controls {
    display: grid;
    gap: .75rem;
    min-inline-size: 0;
  }
  .landscape-controls label {
    display: grid;
    gap: .25rem;
  }
  .landscape-controls input {
    inline-size: 100%;
    min-inline-size: 0;
    box-sizing: border-box;
    margin: 0;
  }
</style>
<div class="landscape-demo">
  <img src="/assets/variable-illustration.svg" alt="A landscape with a cottage, trees, hills and mountains, shaped by the selected density, shape, mood and detail" width="480" height="300" style="--density: 8; --shape: .5; --mood: .1; --detail: .5; link-parameters: param(--density: var(--density)), param(--shape: var(--shape)), param(--mood: var(--mood)), param(--detail: var(--detail));">
  <div class="landscape-controls">
    <label for="landscape-density">Density (number of trees):
      <input id="landscape-density" type="range" min="0" max="14" step=".1" value="8" data-param="--density">
    </label>
    <label for="landscape-shape">Shape (sharp to soft):
      <input id="landscape-shape" type="range" min="0" max="1" step=".01" value=".5" data-param="--shape">
    </label>
    <label for="landscape-mood">Mood (day to night):
      <input id="landscape-mood" type="range" min="0" max="1" step=".01" value=".1" data-param="--mood">
    </label>
    <label for="landscape-detail">Detail (flat to rich):
      <input id="landscape-detail" type="range" min="0" max="1" step=".01" value=".5" data-param="--detail">
    </label>
  </div>
</div>
<script>
  for (const demo of document.querySelectorAll(".landscape-demo")) {
    const image = demo.querySelector("img");
    for (const control of demo.querySelectorAll("[data-param]")) {
      control.addEventListener("input", () => image.style.setProperty(control.dataset.param, control.value));
    }
  }
</script>

## A fun scroll progress indicator

I thought, what else can we pass from the CSS on the page down to the embedded SVG? Hover state came to mind, sibling-index, container query sizes, but then I thought: scroll position! CSS knows about your scroll position, that's how scroll-drive animations work.

So, I built a fun scroll progress indicator demo where the further down you scroll, the more the little guy on the side of the page falls towards the black hole:

![A tiny stick figure falling into a black hole with a trail of ever smaller letters A above it.](/assets/falling.avif)

This demo isn't embedded in this page, follow this link to see it in action:

[Falling down the page - A scrolling indicator](/lab/falling-scroll-progress/)

## Other use cases?

Link parameters are so cool, I can't wait to see what you unlock with this feature. You could make an SVG so customizable that it could literally display anything. Of course, going too far, as with any powerful feature, has its downsides. With SVG, one of them is file size. So, consider the trade-offs carefully when adding a lot of complexity to your SVGs.

That's it for today. Here are a few resources that will be helpful to you:

* [Feature description and browser support info](https://web-platform-dx.github.io/web-features-explorer/features/link-parameters/).
* MDN docs: [link-parameters](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/link-parameters) and [param()](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/param).
* [Specification](https://drafts.csswg.org/css-link-params-1/).
* [Passing Data into SVG: Linked Parameters Workaround](https://kizu.dev/svg-linked-parameters-workaround/), by Roman Komarov (kizu), about techniques that work today.

Thanks to Roman Komarov for [his feedback](https://front-end.social/@kizu/117750192579544030) on this article.
