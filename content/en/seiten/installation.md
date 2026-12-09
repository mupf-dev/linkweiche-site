---
title: Installation
summary: Download and install LinkWeiche, set it as the default browser – or build it from source.
toc: ja
de: installation
---
## Requirements

- macOS 13 (Ventura) or later, Apple silicon or Intel
- at least one other browser – otherwise there is nothing to choose from

## Download and install {#install}

1. [Download LinkWeiche.zip](https://github.com/mupf-dev/linkweiche/releases/latest/download/LinkWeiche.zip)
   (all versions: [releases on GitHub](https://github.com/mupf-dev/linkweiche/releases)).
2. Double-click the ZIP file to unpack it and drag `LinkWeiche.app` into **Applications**.
3. Launch LinkWeiche. Its icon appears in the menu bar.
4. In the menu bar icon, choose **“Als Standardbrowser festlegen”** (set as default browser) and confirm the
   system dialog.
5. Optional: turn on “Bei Anmeldung starten” (launch at login) under *Einstellungen → Allgemein*.

## If macOS blocks the launch {#gatekeeper}

LinkWeiche is only ad-hoc signed and not notarized by Apple. On first launch, macOS therefore reports that the
app could not be verified. To open it anyway:

- **macOS 15 and later:** try to launch once, then open *System Settings → Privacy & Security* and click
  **Open Anyway** next to “LinkWeiche was blocked”.
- **macOS 13 and 14:** in Finder, `ctrl`-click `LinkWeiche.app`, choose **Open** and confirm.
- **Terminal:** remove the quarantine flag:

```sh
xattr -dr com.apple.quarantine /Applications/LinkWeiche.app
```

If you would rather not trust the downloaded file, simply build LinkWeiche yourself.

## Build it yourself {#build}

All you need are the Xcode Command Line Tools – not Xcode itself.

```sh
xcode-select --install
git clone https://github.com/mupf-dev/linkweiche.git
cd linkweiche
./build.sh --install   # builds, copies to /Applications and launches
```

Without `--install`, the result is in `build/LinkWeiche.app`. The script builds a universal app (Apple silicon
and Intel), creates the icon and signs ad hoc.

## Update {#update}

Quit LinkWeiche from the menu bar icon, replace `LinkWeiche.app` in **Applications** with the new one and
launch it. Rules and settings are kept.

## Uninstall {#uninstall}

1. Choose another browser as default (in that browser, or under *System Settings → Desktop & Dock → Default web
   browser*).
2. Quit LinkWeiche and move `LinkWeiche.app` to the Trash.
3. Optionally delete the settings:

```sh
defaults delete local.linkweiche
```
