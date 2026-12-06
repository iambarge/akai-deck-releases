# AKAI Deck: turn an AKAI LPD8 into a Stream Deck for Windows

**AKAI Deck** is a free Windows app that turns the original **AKAI LPD8** pad controller
into a macro pad, like a Stream Deck: the 8 pads run hotkeys, macros, apps and sounds, the
8 knobs set the volume or send keys as you turn them, and the pad lights show what is on.

**[⬇ Download AKAI Deck for Windows](https://github.com/iambarge/akai-deck-releases/releases/latest)**
· [User manual](https://github.com/iambarge/akai-deck-releases/releases/download/v1.0.0/AKAI.Deck_1.0.0_manual.html)

## What it does

- **Pads**: keyboard shortcuts and key sequences, typed or pasted text, open a program, a
  file or a web link, bring a program to the front, run a PowerShell or cmd command, media
  keys (play/pause, next, previous), mute Windows or the microphone (push to talk), play a
  sound (soundboard), and macros that chain all of these.
- **Press, hold and release**: a pad can do one thing when pressed, another when held and
  another when let go, switch between two actions, or work only while it is held down.
- **Knobs**: master volume, the volume of one program (Spotify, a browser, a game), or keys
  sent step by step as you turn (zoom, scroll, undo and redo, timeline).
- **Four pages**: the four programs of the LPD8 are four pages of 8 pads and 8 knobs,
  in PAD, CC and PROG CHNG mode.
- **Per-program layouts**: the pads and knobs can change on their own with the program in
  front, so the same LPD8 serves Photoshop, VS Code, OBS or a video call.
- **Automations**: load a layout when a window opens, or from a script or a shortcut.
- **On-screen overlay** with the page, the volume and a legend of what every pad does.
- **Pad lights** show what is on: muted, playing, the second of two actions.
- Lives next to the clock, starts with Windows if you want, and updates itself.

No AKAI software and no driver are needed: the LPD8 is a plain USB MIDI device.

## Requirements

- An **original AKAI LPD8**. The **LPD8 mk2 is not supported**: it works in another way.
- Windows 10 or Windows 11, 64-bit.

## Install

1. Open the [latest release](https://github.com/iambarge/akai-deck-releases/releases/latest)
   and download `AKAI.Deck_<version>_x64-setup.exe` from its files.
2. Run it. It installs for your user only and does **not** need administrator rights.
3. Windows SmartScreen may say that it protected your PC, because the installer is not
   signed by a known publisher. Choose **More info**, then **Run anyway**.
4. Plug in the LPD8 and start **AKAI Deck** from the Start menu.

At the first connection the app **saves the four programs stored on your LPD8** and then
writes its own layout into them. Nothing is set up on the device by hand, and the saved
programs can be written back at any time from the settings.

The app starts with an example layout that has one of every kind of action. Click a pad or
a knob in the window to change what it does. Closing the window does not stop the app: it
stays next to the clock. To stop it, choose **Quit** in the menu of its icon.

## Updates

The app looks for a new version when it starts and asks before installing it. You can also
choose **Check for updates** in its settings.

## Uninstall

Windows Settings → **Apps** → **Installed apps** → **AKAI Deck** → **Uninstall**. Your
layout and the saved programs of the LPD8 stay in `%APPDATA%\AkaiDeck`; delete that folder
too if you do not want them.

## Help

- **"No LPD8 found"**: check the cable, then close any program that may be using the LPD8
  (a DAW such as Ableton Live or FL Studio, the AKAI LPD8 Editor, a second copy of AKAI
  Deck). Only one program at a time can use it.
- **The pads do something else**: look at **In use now** in the window. It shows what
  every pad and knob does at this moment and where it comes from.
- Everything else is in the
  [user manual](https://github.com/iambarge/akai-deck-releases/releases/download/v1.0.0/AKAI.Deck_1.0.0_manual.html)
  (download it and open it in a browser).

Problems and ideas are welcome as
[issues](https://github.com/iambarge/akai-deck-releases/issues).

---

This repository holds the installers and the update files of AKAI Deck. AKAI Deck is an
independent project, not made or endorsed by AKAI Professional or inMusic. AKAI and LPD8
are trademarks of their owners.
