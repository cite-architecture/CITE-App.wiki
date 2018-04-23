CITE-App can display both static and dynamic (“zooming”) images identified by a CEX dataset the implements the CiteBinaryImage Datamodel. However, actually getting this to work can be a challenge because of the security precautions built into every web-browser. There are two restrictions that can get in the way:

- **Local File Restrictions** For fairly obvious reasons, browsers prevent web-pages from reading from the browsing-computer’s file-system. So if you have set CITE-App to use local image files, your browser may prevent this.

- **Cross Domain Restrictions** For equally obvious reasons, browsers prevent one website from pulling in data from a completely unrelated website. If you have set CITE-App to use remote image files, your browser may prevent this.

Below are some notes on how to overcome these restrictions, for some browsers, on some operating systems.

**NOTE: These restrictions exist for good reasons. You are risking the security of your computer by overriding them. We think that overriding these restrictions for the sole and specific purpose of using CITE App locally is relatively safe, but DO THIS AT YOUR OWN RISK.**

## MacOS

### Google Chrome

You can open Chrome `Terminal.app` with special flags that turn off both restrictions. In a terminal window, type:

    open -a Google\ Chrome --args --disable-web-security --user-data-dir=""

(Chrome will open, with a warning bar at the top. You can click the `x` to dismiss that bar.)

### Safari

1. Open "Preferences…"
1. Click on the "Advanced" icon at the top of the Preferences window.
1. At the bottom, check "Show Develop menu in menu bar".
1. Close the Preferences window.
1. In the "Develop" menu, choose the following items, so both are checked:
	a. "Disable Local File Restrictions"
	a. "Disable Cross-Origin Restrictions"

Safari should now work with both remote and local images.

## Windows

### Google Chrome

**What follows is untested!**

Create a new shortcut to Chrome on your desktop, right click it, and set the "Target" field to the following:

    "C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --disable-web-security --allow-file-access-from-files --user-data-dir="c:/chromedev"


 