---
title: Browser-Profile
summary: Welche Browser-Profile LinkWeiche erkennt, woher Namen und Bilder stammen und wie der Link im richtigen Profil landet.
group: konzept
order: 20
quelle: Quellcode (Profil-Erkennung)
---
Viele Browser trennen Arbeit, Privates und Kunden in **Profile** mit eigenen Konten, Cookies und Erweiterungen.
LinkWeiche zeigt jedes Profil als eigene Kachel und öffnet den Link genau dort.

## Unterstützte Browser

| Browser | Varianten |
|---|---|
| Microsoft Edge | Stable, Beta, Dev, Canary |
| Google Chrome | Stable, Beta, Dev, Canary |
| Brave | Stable, Beta, Nightly |
| Vivaldi | Stable |
| Chromium | – |

Alle anderen Browser (Safari, Firefox, Opera, Arc …) erscheinen als eine Kachel je App.

## Woher die Angaben stammen

Chromium-Browser führen eine Liste ihrer Profile in der Datei `Local State` in ihrem Datenordner unter
`~/Library/Application Support`. LinkWeiche liest daraus:

- die **Reihenfolge** der Profile, wie der Browser sie selbst anzeigt
- den **Anzeigenamen** – ist er nur ein Standardname („Profil 1“) und ein Konto angemeldet, die Konto-Adresse
- die **Konto-Adresse** für den Tooltip
- das **Profilbild** aus dem Profilordner, falls vorhanden

Temporäre Gastprofile werden übersprungen. Ein Browser mit nur einem Profil erscheint als normale Kachel ohne
Profilzusatz.

Die Datei wird **nur gelesen** und bei jedem Link neu ausgewertet. Wird ein Profil im Browser umbenannt,
hinzugefügt oder gelöscht, ist das beim nächsten Link sichtbar – ohne Neustart von LinkWeiche.

## Darstellung

- **Mit Profilbild:** rundes Profilbild, unten rechts das Symbol des Browsers.
- **Ohne Profilbild:** Symbol des Browsers mit einem farbigen Kürzel aus dem Profilnamen. Aus zwei Wörtern werden
  zwei Anfangsbuchstaben („Mein Team“ → „MT“), Ziffern am Ende bleiben erhalten („Profil 2“ → „P2“), bei
  Adressen zählt der Teil vor dem `@`.
- Unter der Kachel steht der Profilname, darunter klein der Browser. Der Tooltip zeigt Browser, Profil und
  Konto-Adresse.

In *Einstellungen → Browser* erscheinen die Profile mit vollem Namen („Microsoft Edge – Arbeit“) und lassen
sich einzeln ausblenden und sortieren.

## Öffnen im richtigen Profil

LinkWeiche startet den Browser mit dem Parameter `--profile-directory=<Profilordner>`. Läuft der Browser
bereits, gibt er den Link an die laufende Instanz weiter, die ihn im Fenster des richtigen Profils öffnet – oder
ein neues Fenster für dieses Profil anlegt. Zusammen mit `⌥` kommt zusätzlich der Parameter für ein privates
Fenster hinzu.

## Grenzen

- Profile von Firefox, Safari (Profile ab macOS 14) und Arc werden noch nicht erkannt.
- Browser, die ihren Datenordner an anderer Stelle ablegen (z. B. portable Installationen), erscheinen ohne Profile.
