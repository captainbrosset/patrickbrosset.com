---
layout: article.njk
title: Clearing up confusion about the Web Install API
tags: article
date: 2026-12-14
excerpt: "If you're concerned of confused about what the Web Install API might mean for the web, this article should clarify a few common misunderstandings."
thumbnail: /assets/install-questions.avif
altText: "The install button, with questions marks around it."
---

We just shipped the Web Install API (the `<install>` HTML element and the `navigator.install()` method) in Chromium, and [our blog post](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) received a lot of attention.

Part of the discussion happened [in a long thread on Hacker News](https://news.ycombinator.com/item?id=50871407) and, in that thread, I noticed a few points from people who were concerned or confused about the announcement, and I thought it would be useful to address them.

## 1. Fear of annoying install prompts

On the thread, several people worried that websites will start abusing installation prompts the same way that they've been abusing other types of notifications and permission requests.

Installing an app is always a user-initiated interaction, not an automatic prompt and the Web Install API includes safeguards against unwanted installations:

* A website can't trigger installation arbitrarily in the background. The flow requires a user gesture.
* When the site uses the API, it only causes the browser to present an installation dialog. The user must approve the installation and the site can't silently install.
* The `<install>` button is provided by the browser. The browser controls the button's appearance, making it harder for sites to spoof the installation UI.
* The `<install>` element inherits safeguards from other permission elements, including visibility checks, styling restrictions, and interaction blockers designed to prevent clickjacking.

## 2. Misunderstanding about why installing is better than bookmarking

Several people asked variations of _Why not just use a bookmark?_

Installing a PWA on a device is very different from bookmarking a site. Once installed, a PWA can behave more like a native app, with its own window, app icon, and integration with the operating system:

* Standalone windows without browser UI.
* Its own app icon in the taskbar and start menu (or equivalent on other platforms).
* Integration with file sharing and file handling.
* Offline capabilities through service workers.

See [What PWA Can Do Today](https://whatpwacando.today/).

## 3. Confusion about browser support and what's new

Someone commented that installing PWAs already worked in Firefox and that this had been available for a long time. Although that's partly true (Firefox Android does support it, but desktop installation was only added for Windows recently), that comment misses an important distinction.

The point is that with the Web Install API, websites can reliably leverage a dedicated, trusted, and user-initiated installation flow.

Without this API, the browsers that do support installing web apps have to rely on their own, browser-specific installation UIs, which are not standardized, cannot be triggered directly by websites, and that are sometimes hard to discover or use.

Now, some browsers also support the `beforeInstallPrompt` event, which is similar to what the Web Install API provides, but it has limitations compared to the dedicated installation flow offered by the Web Install API, and was never standardized.

## 4. Lack of clarity about standardization

Talking about standardization, other comments mentioned that the Web Install API is a Chromium-specific non-standard feature.

Standardization is very much the goal. I've seen multiple colleagues of mine engage and spend years trying to make this happen for the web platform, and I've been in some of these discussions myself. If you want an idea of the kind of time and energy it takes to standardize something like this, check out the links at the end of the article.

We've not reached consensus across browser engines yet. But that's precisely why these discussions matter, and why we continue to seek feedback and implementation interest. Standardization is an ongoing process and it can't happen in a room just talking about it.

---

* W3C Web Applications Working Group
  * [PR to add navigator.install() to the Web App Manifest spec](https://github.com/w3c/manifest/pull/1175)
  * [Web Install discussion at TPAC](https://github.com/w3c/manifest/issues/1178)
  * [`<install>` element and CSS media feature for declarative feature detection](https://github.com/w3c/manifest/issues/1254)
  * [Manifest-URL-only installation discussion](https://github.com/w3c/manifest/issues/1193)
  * [Testing web app installation with WPT](https://github.com/w3c/manifest/issues/1194)
  * [Historical proposal for `navigator.install()`](https://github.com/w3c/manifest/issues/627)
* W3C TAG reviews
  * [2026 review](https://github.com/w3ctag/design-reviews/issues/1245)
  * [2025 review](https://github.com/w3ctag/design-reviews/issues/1051)
  * [2024 review](https://github.com/w3ctag/design-reviews/issues/946)
  * [2023 review](https://github.com/w3ctag/design-reviews/issues/888)
* WICG and WHATWG
  * [`<install>` element incubation and specification at WICG](https://github.com/WICG/install-element)
  * [`<install>` element manifest-URL explainer](https://github.com/WICG/install-element/blob/main/explainer-manifest-url.md)
  * [Manifest versus document URL design discussion](https://github.com/WICG/install-element/issues/5)
  * [Integrating `<install>` into the HTML Standard, pending second implementer interest](https://github.com/whatwg/html/issues/13011)
* Browser vendor standards discussions
  * [Mozilla standards position request for `navigator.install()`](https://github.com/mozilla/standards-positions/issues/1387)
  * [WebKit standards position request for Web Install](https://github.com/WebKit/standards-positions/issues/463)
  * [WebKit standards position request for beforeInstallPrompt](https://github.com/WebKit/standards-positions/issues/619)
