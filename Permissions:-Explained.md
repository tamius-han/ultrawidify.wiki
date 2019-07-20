This is a quick rundown of all permissions required for this extension. Permissions below are named the way Firefox names them. Names of the permissions may be different in other browsers.

# Necessary permissions

* **Access (and modify) your data for all websites** — in order to detect whether a page has video and whether said video needs to be corrected, this extension needs to inject a script into every webpage you visit. This — as well as fixing the video if incorrect aspect ratio is detected — counts as "modifying the page," which necessitates this permission.

* **Access browser tabs** — is needed for controlling the extension from the popup. This permission is also needed for injecting custom CSS into the webpage, which is sometimes necessary (e.g. on Vimeo, it's necessary to inject custom CSS that forces player to take all the available width)

* **Access browser activity during navigation** — this permission allows extension to detect when you switch tabs (and which tab you're currently using). When you change tabs, extension pauses automatic detection in the tab you left and enables it in the tab you switched to (assuming the tabs have videos in them). This is a good idea for obvious reasons.

# Optional permissions

You will be asked to grant these permission when there's a need.

* **Download files and read and modify the browser’s download history** — required for exporting settings and saving logs. 