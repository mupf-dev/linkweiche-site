---
title: Regeln
summary: Wie Regeln aufgebaut sind, in welcher Reihenfolge sie greifen und wie man sie anlegt, ordnet und umgeht.
group: konzept
order: 10
quelle: Quellcode (Regel-Abgleich)
---
Eine Regel besteht aus einem **Muster** und einem **Ziel** – einem Browser oder einem Browser-Profil. Passt ein
eingehender Link auf das Muster, öffnet LinkWeiche ihn sofort im Ziel, ohne die Auswahl zu zeigen.

## Regeln anlegen

Es gibt zwei Wege:

1. **Aus der Auswahl:** Das Häkchen „*domain* immer mit diesem Browser öffnen“ setzen und dann den Browser
   wählen. LinkWeiche legt eine Regel für die Domain ohne `www.` an. Die neue Regel kommt ans Ende der Liste. Das Häkchen erscheint nur, wenn genau ein
   Web-Link ankommt.
2. **In den Einstellungen:** *Einstellungen → Regeln → Regel hinzufügen*, Muster eintragen und das Ziel aus der
   Liste wählen. Dort lassen sich Regeln auch ändern und mit dem roten Minus löschen.

## Muster

Groß- und Kleinschreibung spielt keine Rolle. Ein vorangestelltes `https://` oder `http://` wird ignoriert.

| Art | Beispiel | passt auf | passt nicht auf |
|---|---|---|---|
| Domain | `example.com` | `example.com`, `www.example.com`, `docs.example.com` | `notexample.com` |
| Platzhalter | `*.example.com` | `a.example.com`, `a.b.example.com` | `example.com` |
| Platzhalter in der Mitte | `jira*.example.com` | `jira.example.com`, `jira-test.example.com` | `wiki.example.com` |
| Domain mit Pfad | `example.com/wiki` | `example.com/wiki`, `example.com/wiki/Start` | `example.com/blog`, `docs.example.com/wiki` |
| Pfad mit Platzhalter | `*.example.com/*/admin` | `a.example.com/team/admin` | `a.example.com/admin` |

Im Detail:

- **Ohne `/` und ohne `*`** wird nur der Hostname verglichen: genau gleich oder eine Subdomain davon.
- **Mit `*`** steht der Stern für beliebig viele Zeichen (auch Punkte). `?` steht für genau ein Zeichen.
- **Mit `/`** wird Hostname plus Pfad verglichen. Ohne Stern ist das ein Präfix-Vergleich, mit Stern muss das
  ganze Muster passen – für „alles darunter“ also mit `*` enden: `example.com/wiki*`.
- Query-Parameter und Anker (`?…`, `#…`) werden nicht berücksichtigt.

## Reihenfolge

Die Regeln werden von oben nach unten geprüft, **die erste passende gewinnt**. Spezielle Regeln gehören
deshalb über allgemeine:

| Position | Muster | Ziel |
|---|---|---|
| 1 | `example.com/kunde-nord` | Edge – Kunde Nord |
| 2 | `example.com` | Edge – Arbeit |
| 3 | `*.example.org` | Safari |

In den Einstellungen lassen sich die Regeln per Drag & Drop umsortieren.

## Regel umgehen

Mit gedrückter **`⇧`-Taste** beim Klick auf einen Link erscheint die Auswahl auch dann, wenn eine Regel passt.
Auch „Link aus Zwischenablage öffnen …“ im Menüleisten-Symbol zeigt immer die Auswahl.

## Was passiert, wenn das Ziel fehlt?

Ist der Browser einer Regel nicht mehr installiert, zeigt die Regelliste „(nicht installiert)“. Passende Links
landen dann wieder in der Auswahl. Regeln, die noch vor der Profil-Unterstützung angelegt wurden (nur Browser,
kein Profil), öffnen automatisch das erste Profil des Browsers.

## Reihenfolge der Verarbeitung

1. Link bereinigen (siehe [Link-Bereinigung](link-bereinigung.html)) – Regeln sehen also das eigentliche Ziel,
   nicht die Outlook-SafeLinks-Adresse.
2. Regeln prüfen, sofern `⇧` nicht gedrückt ist.
3. Ist nur ein Browser sichtbar, diesen ohne Auswahl öffnen.
4. Sonst die Auswahl zeigen.
