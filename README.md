# MouseMaster releases

Signed and notarized builds of MouseMaster, a macOS app for configuring Logitech mice.

**[Download the latest release](https://github.com/tajshaik24/mouse-master-releases/releases/latest)**: unzip `MouseMaster.zip` and move `MouseMaster.app` to Applications. It opens without a Gatekeeper warning. Grant Accessibility and Input Monitoring on first launch.

After that, MouseMaster updates itself. Choose **Check for Updates…** in the menu-bar menu or the **MouseMaster** app menu; it also checks once a day. It reads this repo's latest release, checks the download's SHA-256 against GitHub's digest and its code signature against the installed copy's team, then swaps it in and relaunches. Permissions carry over.

Coming from 1.4.4 or earlier? Those versions have no updater, so install the latest release by hand once and grant both permissions again.

This repo only holds releases. Every release must carry an asset named exactly `MouseMaster.zip`, tagged `vX.Y.Z` to match the app's version.
