From time to time, there will be dev versions of Ultrawidify available on the release page, and are provided as an unpacked extension.

Releases in the releases section typically follow this format:

* `p.d.s` — regular release. These get pushed to addon stores for Firefox, Chrome, and Edge. No files are included in these releases.
* `p.d.s-devX`, `p.d.s-betaX` — work-in-progress versions. These may be in various states of broken, incomplete, or barely functional.
* `p.d.s-rcX` — release candidate versions. These have all the features the next regular release is going to have, but could contain bugs.

In browsers, `dev`, `beta`, and `rc` will display the version number of the last release version, with last version segment set to 9x (and at least one digit longer than the last stable release). 

It is ***not*** recommended to use these versions instead of AMO/Chrome Web Store versions, as they get little to no support. If you were told to use a _nightly_ or _testing_ version because Chrome Web Store review is taking nearly a month and you need the fix yesterday, consider checking whether the store version has received an update every once in a while.

# Installing nightly or testing version

1. **Disable AMO/Chrome Web Store version of Ultrawidify while a nightly/testing version of the extension is installed**
2. Download nightly/testing version from the releases section of this repository.

3. Install the nightly/testing version

**For Firefox:**

* open Firefox
* enter "[about:debugging](about:debugging)" in the URL bar
* click "This Firefox"
* click "Load Temporary Add-on"
* Go to where you extracted the extension and select any file inside the extension folder.

**For Chrome:**
* open Chrome
* enter "[chrome://extensions/](chrome://extensions/)" in the URL bar
* enable debugging mode by clicking the switch in the upper right corner of the page
* click "Load unpacked" button
* Go to where you extracted the extension and select `manifest.json` inside the extension folder.

# Compiling from source

If you're good enough to clone the repo, you probably know how modern javascript development works. No hand-holding here. 