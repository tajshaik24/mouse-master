# MouseMaster releases

Signed and notarized builds of MouseMaster, a macOS app for configuring Logitech mice.

**[Download the latest release](https://github.com/tajshaik24/mouse-master-releases/releases/latest)**: unzip `MouseMaster.zip` and move `MouseMaster.app` to Applications.

After that, MouseMaster updates itself: **Check for Updates…** in the menu-bar menu, or **Settings → Updates**. It reads this repo's latest release, checks the download's SHA-256 against GitHub's digest and its code signature against the installed copy's team, then swaps it in and restarts.

This repo only holds releases. Every release must carry an asset named exactly `MouseMaster.zip`, tagged `vX.Y.Z` to match the app's version.
