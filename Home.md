This wiki is there to provide somewhat detailed description of the features this extension offers, as well as how to use them.

The technology has been here for a while, but plenty of people don't know how to properly encode a video (despite the fact [youtube has an article that explains aspect ratios](https://support.google.com/youtube/answer/6375112)). Plenty of people surprisingly includes major Holywood studios, such as [Marvel](https://www.youtube.com/watch?v=Ke1Y3P9D0Bc), [Disney](https://www.youtube.com/watch?v=yCOPJi0Urq4), [Dreamworks](https://www.youtube.com/watch?v=oKiYuIsPxYk), [Warner Brothers](https://www.youtube.com/watch?v=VYZ3U1inHA4), [Sony](https://www.youtube.com/watch?v=7BWWWQzTpNU), et cetera. You'd think that this is the one thing Holywood studios and people who make [music videos for a living](https://www.youtube.com/watch?v=c6Mx2mxpaCY) would know how to do right, but they don't. This extension is here to fix that.

![Jesus Christ.](https://github.com/xternal7/ultrawidify/raw/master/img-demo/example-jasonbourne.png "This is indeed worse than Snowden.")

# Permissions

See [this article](https://github.com/xternal7/ultrawidify/wiki/Permissions:-Explained) for detailed explanation. The TL;DR version:

* **Access/modify data for all pages** — you need that to analyse the video
* **Access browser tabs** — needed to control extension from popup. Needed to [actually fix the video aspect ratio](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/tabs/insertCSS).
* **Access browser activity during navigation** — you need that to pause autodetection when switching to a different tab.
* The rest is optional.


# Supported browsers

Extension is being tested in Firefox and Chrome and is officially published in their respective addon stores.

However, you should be able to use it in any Chromium-based browser that allows installing extensions from Chrome Web Store (e.g. Opera and new Chromium-based Edge).