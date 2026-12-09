---
title: Mitmachen
summary: Fehler melden, Ideen einbringen, mitentwickeln – plus Lizenz und das Melden von Sicherheitslücken.
toc: ja
---
## Mitmachen {#mitmachen}

LinkWeiche ist ein kleines Projekt mit offenem Quellcode. Fehler und Vorschläge sind als
[Issue im Repository](https://github.com/mupf-dev/linkweiche/issues) willkommen, Verbesserungen als Pull Request.

Hilfreich bei Fehlermeldungen: macOS-Version, betroffener Browser (mit Version) und – falls es um Profile
geht – wie viele Profile der Browser hat. Bitte keine echten Konto-Adressen oder Profilnamen posten.

Der Code ist bewusst überschaubar: rund 1100 Zeilen Swift (AppKit und SwiftUI), ohne Abhängigkeiten,
gebaut mit einem einzigen Shell-Skript. Ideen für weitere Ausbaustufen:

- Profile von Firefox und Arc
- Regeln nach Quell-App (z. B. „Links aus Teams immer in Edge“)
- Import und Export von Regeln
- englische Oberfläche

## Lizenz {#lizenz}

Der Code steht unter der [MIT-Lizenz](https://github.com/mupf-dev/linkweiche/blob/main/LICENSE), die Texte
dieser Website unter [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de).

Browser-Namen und -Symbole gehören ihren jeweiligen Herstellern. LinkWeiche steht in keiner Verbindung zu
Apple, Microsoft, Google, Mozilla, Brave, Vivaldi oder Opera.

## Sicherheitslücke melden {#sicherheit}

Bitte nicht öffentlich als Issue, sondern über die private Meldefunktion des Repositorys
([Security Advisories](https://github.com/mupf-dev/linkweiche/security/advisories/new)) oder an die im
[Impressum](impressum.html) genannte E-Mail-Adresse, Betreff „Sicherheit LinkWeiche“.
