---
title: Installation
summary: LinkWeiche herunterladen, installieren, als Standardbrowser festlegen – oder selbst aus dem Quellcode bauen.
toc: ja
---
## Voraussetzungen

- macOS 13 (Ventura) oder neuer, Apple Silicon oder Intel
- mindestens ein weiterer Browser – sonst gibt es nichts auszuwählen

## Herunterladen und installieren {#installieren}

1. [LinkWeiche.zip herunterladen](https://github.com/mupf-dev/linkweiche/releases/latest/download/LinkWeiche.zip)
   (alle Versionen: [Releases auf GitHub](https://github.com/mupf-dev/linkweiche/releases)).
2. Die ZIP-Datei mit einem Doppelklick entpacken und `LinkWeiche.app` in den Ordner **Programme** ziehen.
3. LinkWeiche starten. Das Symbol erscheint in der Menüleiste.
4. Im Menüleisten-Symbol **„Als Standardbrowser festlegen“** wählen und den Systemdialog bestätigen.
5. Optional: unter *Einstellungen → Allgemein* „Bei Anmeldung starten“ einschalten.

## Wenn macOS den Start blockiert {#gatekeeper}

LinkWeiche ist nur ad hoc signiert und nicht bei Apple notarisiert. macOS meldet beim ersten Start deshalb,
dass die App nicht geprüft werden konnte. So lässt sie sich trotzdem öffnen:

- **macOS 15 und neuer:** Start einmal versuchen, dann *Systemeinstellungen → Datenschutz & Sicherheit*
  öffnen und bei „LinkWeiche wurde blockiert“ auf **Dennoch öffnen** klicken.
- **macOS 13 und 14:** im Finder mit gedrückter `ctrl`-Taste auf `LinkWeiche.app` klicken, **Öffnen** wählen
  und bestätigen.
- **Terminal:** Quarantäne-Kennzeichen entfernen:

```sh
xattr -dr com.apple.quarantine /Applications/LinkWeiche.app
```

Wer der heruntergeladenen Datei nicht trauen möchte, baut LinkWeiche einfach selbst.

## Selbst bauen {#bauen}

Nötig sind nur die Xcode Command Line Tools – Xcode selbst nicht.

```sh
xcode-select --install
git clone https://github.com/mupf-dev/linkweiche.git
cd linkweiche
./build.sh --install   # baut, kopiert nach /Applications und startet
```

Ohne `--install` liegt das Ergebnis unter `build/LinkWeiche.app`. Das Skript baut eine Universal-App
(Apple Silicon und Intel), erzeugt das Icon und signiert ad hoc.

## Aktualisieren {#aktualisieren}

LinkWeiche über das Menüleisten-Symbol beenden, die neue `LinkWeiche.app` in **Programme** ersetzen und
starten. Regeln und Einstellungen bleiben erhalten.

## Deinstallieren {#deinstallieren}

1. In einem anderen Browser „Als Standardbrowser festlegen“ wählen (oder in *Systemeinstellungen →
   Schreibtisch & Dock → Standard-Webbrowser*).
2. LinkWeiche beenden und `LinkWeiche.app` in den Papierkorb legen.
3. Optional die Einstellungen löschen:

```sh
defaults delete local.linkweiche
```
