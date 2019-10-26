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

## Browsers that won't be supported, ever

* Non-chromium-based Edge.

That browser is going away soon anyway and I'm not paying €15 for the privilege of publishing my extension for a browser that's completely broken anyway. If you gotta use Edge for 4K netflix, use Chromium-based version of Edge instead and install Ultrawidify from the Chrome store.

**Helpful links:**  
[_Installing Chromium-based Edge_](https://support.microsoft.com/en-us/help/4501095/download-microsoft-edge-based-on-chromium)  
[_How to install Chrome extensions in Chromium Edge_](https://pureinfotech.com/install-chrome-extension-chromium-edge/)  
[_Enabling support for HD/4K Netflix streams in Chromium Edge_](https://www.ghacks.net/2019/04/03/chromium-based-microsoft-edge-to-support-hd-and-4k-streams-netflix/)

# Supported sites

## Official support

Extension is generally tested for these sites:

* Youtube
* Netflix

## Testing 

These sites may end up getting bumped into 'official' category. However, not much testing has been done for them.

* vimeo
* twitch
* streamable
* reddit (sorta)

## Community blessing

Sites that were submitted by community.

None so far.

## Other sites

Extension will also run on just about any other site that contains HTML5 videos. However, it's not guaranteed that extension will work on these sites.

## Blacklist

By default, extension will _not_ run on the following sites:

* Gfycat
* Imgur

# Submitting bug reports

* [Open an issue](https://github.com/xternal7/ultrawidify/issues)
* Extension popup provides two additional ways to contact me
* While it's fine to mention your issues in your store review, AMO/Chrome Web Store/et. al. are ***not*** places for bug reports. If you're actually interested in seeing a fix, consider contacting me as well. 

# Out of date information

In true programmer spirit, this wiki (and documentation in general) is a bit neglected and may not reflect the current status of the extension. 

If you spot inaccuracies or outdated information, please consider opening an issue (or just mail me. Contact info is in extension popup).