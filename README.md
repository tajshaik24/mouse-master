<p align="center">
  <img src="icon.png" width="112" alt="Mouse Master icon">
</p>

<h1 align="center">Mouse Master</h1>

<p align="center">Configure your mouse from a native Mac app.</p>

<p align="center"><a href="https://tajshaik24.github.io/mouse-master/">Website</a> · <a href="https://github.com/tajshaik24/mouse-master/releases/latest">Download the latest release</a></p>

DPI, the scroll wheel, buttons and gestures for the mouse on your desk, in a small native app that stays out of the way.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="demo-dark.gif">
    <img src="demo-light.gif" width="828" alt="Mouse Master's window: picking a mouse in the sidebar, dragging the sensitivity slider to 4000 DPI, setting the scroll wheel to Free Spin and then turning on SmartShift, and remapping the Forward button to Mission Control on the Buttons tab.">
  </picture>
</p>

## What it does

Mouse Master asks each mouse what it can do and shows only those settings. There's no list of approved models.

- **Pointer and scroll.** DPI across the mouse's full range, pointer speed for mice without a DPI setting, the SmartShift ratchet and free-spin threshold, smooth scrolling and scroll direction.
- **Buttons and gestures.** Remap back, forward, middle and extra buttons to Mission Control, App Exposé, desktop switching and more. Hold a button and swipe to run a gesture, or swipe several times in one hold. A button or swipe can also press a keyboard shortcut, or run a macro of several shortcuts with a set wait between them.
- **Thumb wheel and haptics.** Read directly from recent Logitech mice for finer, steadier sideways scrolling, with its own speed. The wheel can also zoom, change the volume or brightness, switch tabs or desktops, swipe between pages, and do something else while you hold a key. Set how strong haptics are and choose from up to 16 vibrations.
- **Backup.** Save a mouse's settings to a file. Before you restore one, you see what it holds and any keys it would press, and you can undo it afterward.
- **Every connection.** Bluetooth, USB, and Logi Bolt or Unifying receivers. Each mouse keeps its own settings, even with several connected. Settings come back after your Mac wakes and after the mouse turns off and on.
- **Menu bar.** Stays in the menu bar when the window is closed. It lists each connected mouse with its connection and battery; choose one to open its settings.
- **Shortcuts and Spotlight.** Set, adjust or read DPI, pointer speed, the scroll wheel mode, the SmartShift threshold and haptics, and read the battery. Each action can name a mouse or use the one selected in Mouse Master.
- **AI agents.** Let Claude Code, Claude Desktop or another MCP app change your mouse settings. It's off until you turn it on, and any shortcut or macro an agent sets waits for you to allow it.

## Supported mice

Logitech mice get every setting they report. Any other mouse gets button remapping, gestures and pointer speed, and settings for its tilt or side wheel if it has one.

**Logitech mice.** Any HID++ 2.0 mouse, trackball or trackpad. DPI, SmartShift and haptics need HID++ 2.0. These models also get a labeled diagram of their buttons:

- MX Master 4
- MX Master 3S
- MX Master 3
- MX Anywhere 3S
- MX Anywhere 3

**Other mice.** Back, forward and middle button remapping, gestures and pointer speed. Settings for a tilt or side wheel appear after you first scroll sideways with it. A mouse appears in the list once it moves or clicks, so a wireless receiver with only a keyboard paired stays out of it.

## Updates

Mouse Master updates itself. Choose **Check for Updates…** in the menu-bar menu or the **MouseMaster** app menu. It also checks once a day and shows an update window when a new version is out.

Turn on "Automatically download and install updates in the future" in that window, and updates download in the background and install when you quit Mouse Master. Each update is checked against GitHub's checksum and must be signed by the same developer as your installed copy, so your permissions carry over.

## Download

<p align="center">
  <img src="icon.png" width="96" alt="">
</p>

<p align="center"><b><a href="https://github.com/tajshaik24/mouse-master/releases/latest/download/MouseMaster.zip">Download Mouse Master for macOS</a></b></p>

<p align="center">macOS 13 or later · Apple Silicon · Signed and notarized</p>

<p align="center">Unzip it and move Mouse Master to Applications. On first launch, allow <b>Accessibility</b> and <b>Input Monitoring</b> in System Settings › Privacy &amp; Security; button remapping and gestures need both. Coming from version 1.4.4 or earlier? Install this version by hand once, and macOS will ask for both permissions again.</p>

## About this repo

This repo holds Mouse Master's releases and its website (the `gh-pages` branch). The app reads the latest release here to update itself, so every release carries an asset named exactly `MouseMaster.zip`, tagged `vX.Y.Z` to match the app's version. The source code isn't public.

Mouse Master is an unofficial third-party app. It is not affiliated with or endorsed by Logitech.
