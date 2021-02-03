In order for this extension to support arbitrary aspect ratios on any site, as well as things such as e.g. Theater mode on youtube, the extension needs to make some assumptions about the page. The problem with the assumptions is that not everything conforms to said assumptions, and some sites are indeed coded in ways that need additional workarounds for Ultrawidify to work.

Due to various reasons (geo-blocking, requiring paid subscriptions, there being too many of them), I am not being able to access all the sites in order to figure out why something doesn't work. In those cases, you may be asked to provide me the page in a `.html` file. Here's how you do it.

# Saving the webpage

1. Install _Save Page WE_ extension. [Firefox](https://addons.mozilla.org/en-US/firefox/addon/save-page-we/), [Chrome](https://chrome.google.com/webstore/detail/save-page-we/dhhpefjklgkmgeafimnjhojgjamoafof).
2. Visit the site you're having problems with. Pick a video (any video) and let it play for 30 seconds or so.
3. Using _Save Page WE_ extension, save the page. (Click extension icon -> save selected tabs -> standard items)
 ![image](https://user-images.githubusercontent.com/12505802/106777904-b4fa2100-6645-11eb-8855-c702eeef4126.png) 
NOTE: This produces the exact snapshot of the page at the time you clicked save. Clicking any button in the html file created by _Save Page WE_ will generally do nothing, and DRM-protected sites may be all black as well. This, however, is not a problem for me.
4. Open the HTML with Notepad and search for any personal data (name, surname, email). Feel free to redact those.
5. Zip the file. Right-click on the saved .html file and select 'send to → compressed (zipped) folder':
![image](https://user-images.githubusercontent.com/12505802/106778922-c2fc7180-6646-11eb-933b-f5697a0e5537.png)
(And if you know what a 7z is, you can use that, too. Just note that `.zip` is vastly preferred over `.7z`.)
6. Attach the `.zip` file to the github issue or your email.