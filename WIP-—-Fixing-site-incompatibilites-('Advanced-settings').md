# TL;DR

For people who want to contribute and know HTML/CSS:

1. Find id/class of the player `<div>`
2. Open popup, click 'Advanced settings', scroll down to 'Player detection settings'
3. Untick 'detect automatically'
4. Put appropriate query selector in the query selector box. You can specify multiple query selectors as well, separate them with commas. [More info](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelectorAll). 
5. Sharing is caring. Consider opening an issue and sharing the query selector and site's URL.

# User-friendlier version

In order to properly fit the video, the extension needs to know (the dimensions of) two things: 

* the element with the video (`<video>` tag)
* the player element

![We're finding these to squares](https://i.imgur.com/fNRQoX8.png)

Finding the element that contains the video is fairly easy. However, finding the player element is harder. Player obviously needs to one of the elements that "surround" the video — but which? Sometimes, the first element surrounding the video actually has a width or height of zero pixels, which is obviously a nonsense, so we can't rely on that. Instead, we have to guess which element is the player element according to its size. This is better, but not completely straight-forward because different sites have different quirks. Trying to automatically detect the player element doesn't always cut it — and if it picks the wrong player, the video will not crop or align properly.

This is why ultrawidify allows you to tell it the name (`id` or `class` for those familiar with basic HTML and CSS) of the player element. If you find Ultrawidify not working on your video streaming platform of your choice, you may want to do so. 

# How to manually define video and player elements

0. Ensure a video is playing.
1. Open browser console (right click -> inspect element) (alternatively: press F12). A window similar to the one on the screenshot below should open:
![Congrats, you're a l33t haxor now](https://i.imgur.com/cqFgAw5.png)
2. If you click in the bottom half of the window, you'll can type or paste things into it. Type/copy-paste this: `document.getElementsByTagName('video')` and press 'enter'
3. After pressing 'enter', you should get something like this: 
 ![](https://i.imgur.com/4PfP98K.png)
 Click the square marked in the screenshot. This will highlight a line of text.
4. Start moving your mouse over lines above the selected one (and with lesser indentation). When you do so, browser will highlight part of your screen. When you see that the highlighted area covers the entire player (including the controls) and nothing else. That's the ***player element***.
 ![](https://i.imgur.com/ploQCsI.png)

6. Once you find the player element, you can define player element by specifying the number of parent elements. This is easy, because you just count the number of indents between `<video>` and the player element, check the _'Specify player node parent index instead'_ checkbox and insert the number of indents in the box below it:

 ![How to count offsets.](https://imgur.com/VJRsFnZ.png) 

 Note: you are counting indents, not number of things between video and player element. To further clarify the difference: (white is how it's supposed to be counted. Red is wrong):

 ![](https://imgur.com/bCBuLhQ.png)

 This should be quick and easy and should work most of the time. **If it works, you're done.** If it doesn't, there's another, more specific way:

7. Look for `id="<something>"` and `class="<something>" (underlined with yellow and red):

 ![](https://i.imgur.com/7cBn8Xa.png)

8. Open the extension popup, click 'Advanced settings' tab. Scroll to 'Player detection settings'. It should look like this:

 ![](https://imgur.com/J4Tc1vV.jpg)

 Uncheck 'detect automatically' and put the classes you see into the 'query selectors box'. 

TODO: finish this later



