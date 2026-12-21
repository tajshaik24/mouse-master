<p align="center">
  <img src="https://tajshaik24.github.io/mouse-master/icon.png" width="128" alt="Mouse Master icon">
</p>

<h1 align="center">Mouse Master</h1>

<p align="center">Configure your Logitech mouse from a native Mac app.</p>

<p align="center"><a href="https://tajshaik24.github.io/mouse-master/">Website</a> · <a href="https://github.com/tajshaik24/mouse-master/releases/latest">Download the latest release</a></p>

Mouse Master talks to your mouse directly over HID++ 2.0. Set DPI, SmartShift and buttons without Logi Options+. It uses under 50 MB of memory and launches in under a second.

## What it does

- **Shows what your mouse supports.** There is no model allowlist. Mouse Master reads each device's HID++ feature table and shows only the panels it reports: DPI, SmartShift, haptics, thumb wheel and extra buttons.
- **Pointer and scroll.** DPI with feedback from the device, SmartShift ratchet and free-spin threshold, HiRes smooth scrolling, and natural or standard scroll direction.
- **Button remapping and gestures.** Remap forward, back, middle, top, thumb and Mode Shift to Mission Control, App Exposé, desktop switching and more. Any remappable button can also run hold-and-swipe directional gestures.
- **Thumb wheel and haptics.** Nine thumb-wheel actions: horizontal scroll, zoom, volume, tabs, brightness and desktops. For haptics, set the intensity, choose from 16 waveforms, or turn on battery-saving mode.
- **Bluetooth, Logi Bolt, Unifying and USB.** Settings are applied again after your Mac wakes and after the mouse power-cycles. Non-Logitech HID mice still get basic remapping and gestures.
- **Menu bar.** Stays in the menu bar when the window is closed. It lists each connected mouse with its connection and battery; choose one to open its settings.
- **Shortcuts and Spotlight.** Actions to set, adjust or read DPI, pointer speed, the scroll wheel mode, the SmartShift threshold and haptics, and to read the battery. Run them from Spotlight or use them in your own shortcuts. Each one can name a mouse or use the one selected in Mouse Master.

## Supported devices

Any Logitech HID++ 2.0 mouse, trackball or trackpad. Keyboards, webcams and other non-pointing devices are ignored. These models also get their own labeled button diagram:

- MX Master 4
- MX Master 3S
- MX Master 3
- MX Anywhere 3S
- MX Anywhere 3

Other mice get a generic silhouette. A non-Logitech HID mouse gets forward, back and middle remapping and directional gestures. It appears in the list once it moves or clicks, so a wireless receiver with only a keyboard paired stays out of the list. DPI, haptics, SmartShift and the thumb wheel need HID++ 2.0.

## Install

1. Download `MouseMaster.zip` from the [latest release](https://github.com/tajshaik24/mouse-master/releases/latest). It needs macOS 13 or later on Apple Silicon.
2. Unzip it and drag `MouseMaster.app` to your Applications folder. The app is signed with Developer ID and notarized by Apple, so it opens without a Gatekeeper warning.
3. On first launch, allow **Accessibility** and **Input Monitoring** in System Settings › Privacy & Security. Button remapping and gestures need both.

Coming from version 1.4.4 or earlier? Those versions can't update themselves. Install the latest release as above. macOS asks for both permissions again because the signing changed.

## Updates

Mouse Master updates itself. Choose **Check for Updates…** in the menu-bar menu or the **MouseMaster** app menu. It also checks once a day and shows an update window when a new version is out.

Turn on "Automatically download and install updates in the future" in that window, and updates download in the background and install when you quit Mouse Master. Each update is checked against GitHub's checksum and must be signed by the same developer as your installed copy, so your permissions carry over.

## About this repo

This repo holds Mouse Master's releases and its website (the `gh-pages` branch). The app reads the latest release here to update itself, so every release carries an asset named exactly `MouseMaster.zip`, tagged `vX.Y.Z` to match the app's version. The source code isn't public.

Mouse Master is an unofficial third-party app. It is not affiliated with or endorsed by Logitech.
