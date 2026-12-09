---
title: Funktionen
summary: Alles, was LinkWeiche 1.0 kann – Auswahl, Browser-Profile, Regeln, privates Fenster, Link-Bereinigung und Einstellungen.
toc: ja
---
LinkWeiche ist eine Menüleisten-App für macOS 13 und neuer. Sie wird als Standardbrowser eingetragen,
nimmt jeden Web-Link entgegen und reicht ihn an den gewünschten Browser weiter.

## Die Auswahl {#auswahl}

Kommt ein Link an und greift keine Regel, erscheint ein kleines Fenster direkt am Mauszeiger. Es zeigt
den Link (bei mehreren Links mit dem Zusatz „+ n weitere“) und darunter eine Kachel je Browser oder Profil.

::: html
<figure class="shot">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/img/auswahl-dunkel.png" width="860" height="426">
    <img src="assets/img/auswahl-hell.png" width="860" height="426" loading="lazy" decoding="async" alt="Auswahlfenster mit drei Edge-Profilen „Arbeit“, „Privat“ und „Kunde Nord“ sowie Safari, darunter das Häkchen zum Merken der Wahl und die Tastenhilfe.">
  </picture>
  <figcaption>Auswahl mit drei Edge-Profilen und Safari (Beispieldaten). Hell und dunkel folgen der Systemeinstellung.</figcaption>
</figure>
:::

| Eingabe | Wirkung |
|---|---|
| `1`–`9` oder Klick | Link im Browser an dieser Stelle öffnen |
| `↩` | ersten Browser nehmen |
| `⌥`-Klick oder `⌥` + Ziffer | privates Fenster |
| `⌘C` | Link kopieren, ohne ihn zu öffnen |
| `esc` | abbrechen |
| Häkchen „… immer mit diesem Browser öffnen“ | legt für die Domain eine Regel an |

Kommen mehrere Links schnell hintereinander, stellt LinkWeiche sie in eine Warteschlange und fragt nacheinander.
Nach der Wahl geht der Fokus an die vorherige App zurück.

## Browser-Profile {#profile}

Für Chromium-Browser liest LinkWeiche die angelegten Profile aus und zeigt jedes als eigene Kachel – sobald
ein Browser mindestens zwei Profile hat. Unterstützt werden Microsoft Edge (auch Beta, Dev, Canary),
Google Chrome (auch Beta, Dev, Canary), Brave (auch Beta, Nightly), Vivaldi und Chromium.

- **Name:** der Profilname aus dem Browser. Hat ein Profil nur einen Standardnamen wie „Profil 1“ und ist
  ein Konto angemeldet, steht stattdessen die Konto-Adresse da.
- **Bild:** das Profilbild des Browsers mit kleinem App-Symbol, sonst das App-Symbol mit farbigem Kürzel
  („Mein Team“ → „MT“, „Profil 2“ → „P2“).
- **Aktuell:** Die Profile werden bei jedem Link neu gelesen. Umbenennungen sind sofort sichtbar.

Mehr dazu in [Browser-Profile](doku/profile.html).

## Regeln {#regeln}

Regeln schicken passende Links ohne Rückfrage an einen festen Browser oder ein festes Profil:

| Muster | passt auf |
|---|---|
| `github.com` | `github.com` und alle Subdomains, z. B. `gist.github.com` |
| `*.atlassian.net` | jede Subdomain von `atlassian.net` |
| `intranet.example.com/wiki` | nur Pfade, die mit `/wiki` beginnen |

Die erste passende Regel gewinnt; die Reihenfolge lässt sich in den Einstellungen ändern. Wer trotz Regel
wählen möchte, hält beim Klick auf den Link `⇧` gedrückt. Mehr dazu in [Regeln](doku/regeln.html).

## Privates Fenster {#privat}

Mit `⌥` öffnet LinkWeiche den Link in einem privaten Fenster. Das funktioniert mit Edge (InPrivate),
Chrome, Brave, Vivaldi und Chromium (Inkognito), Firefox, Zen, Waterfox, Tor- und Mullvad-Browser sowie Opera.
Safari bietet dafür keinen Startparameter; dort öffnet sich ein normales Fenster.

## Links bereinigen {#bereinigen}

Vor dem Öffnen kann LinkWeiche zwei Dinge erledigen (beides einzeln abschaltbar):

- **Weiterleitungen auflösen** – Outlook-SafeLinks, Teams, Google-Suchergebnisse, Facebook, Instagram,
  LinkedIn, Reddit, YouTube und Slack verpacken Links in eigene Adressen. LinkWeiche öffnet direkt das Ziel.
- **Tracking-Parameter entfernen** – `utm_*`, `fbclid`, `gclid`, `msclkid`, `mc_cid` und weitere werden
  aus der Adresse gestrichen.

Die vollständige Liste steht in [Link-Bereinigung](doku/link-bereinigung.html).

## Menüleiste und Einstellungen {#einstellungen}

LinkWeiche hat kein Dock-Symbol. Das Menüleisten-Symbol (eine Weiche) bietet:

- **Link aus Zwischenablage öffnen …** (`⌘V` im Menü)
- **Als Standardbrowser festlegen** – macOS fragt einmal per Systemdialog nach
- **Einstellungen …** mit drei Bereichen:
  - *Allgemein:* Standardbrowser, Link-Bereinigung, Start bei Anmeldung, Tastenkürzel
  - *Browser:* Reihenfolge per Drag & Drop, Einträge aus- und einblenden, neu einlesen
  - *Regeln:* Muster und Ziel-Browser bearbeiten, hinzufügen, löschen

Neben Web-Links öffnet LinkWeiche auch lokale HTML-Dateien, wenn sie als Standard-App dafür eingetragen ist.

## Datenschutz {#datenschutz}

LinkWeiche baut selbst keine Netzverbindungen auf, hat kein Konto, keine Telemetrie und keine Updates aus
dem Netz. Einstellungen und Regeln liegen in den Benutzereinstellungen von macOS. Die Profil-Angaben der
Browser werden nur gelesen, nie geändert.
