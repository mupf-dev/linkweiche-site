---
title: Link-Bereinigung
summary: Welche Weiterleitungen LinkWeiche auflöst und welche Tracking-Parameter entfernt werden.
group: betrieb
order: 30
quelle: Quellcode (Link-Bereinigung)
---
Bevor LinkWeiche Regeln prüft oder die Auswahl zeigt, wird der Link in zwei Schritten bereinigt. Beide sind
unter *Einstellungen → Allgemein → Links bereinigen* einzeln abschaltbar und ab Werk eingeschaltet.

## Weiterleitungen auflösen

Viele Dienste verpacken Links in eine eigene Adresse, um Klicks zu zählen oder zu prüfen. LinkWeiche nimmt das
eigentliche Ziel aus dem passenden Parameter, wenn es eine `http`- oder `https`-Adresse ist:

| Dienst | Erkannt an | Parameter |
|---|---|---|
| Outlook / Microsoft Defender SafeLinks | `*.safelinks.protection.outlook.com` | `url` |
| Microsoft Teams | `statics.teams.cdn.office.net` | `url` |
| Google-Suche | `google.com/url` | `q` oder `url` |
| Facebook, Instagram | `l.facebook.com`, `lm.facebook.com`, `l.instagram.com` | `u` |
| LinkedIn | `linkedin.com/safety/go` | `url` |
| Reddit | `out.reddit.com` | `url` |
| YouTube | `youtube.com/redirect` | `q` |
| Slack | `slack-redir.net` | `url` |

Verschachtelte Weiterleitungen werden bis zu fünfmal hintereinander aufgelöst.

> **Hinweis zu SafeLinks:** Die Prüfung durch Microsoft Defender beim Klick entfällt damit. Wer in einer
> Organisation darauf angewiesen ist, schaltet „Weiterleitungen auflösen“ ab.

## Tracking-Parameter entfernen

Gestrichen werden alle Parameter, die mit `utm_` beginnen, sowie:

| Herkunft | Parameter |
|---|---|
| Werbenetzwerke | `gclid`, `dclid`, `gbraid`, `wbraid`, `msclkid`, `yclid`, `twclid`, `ttclid` |
| Soziale Netzwerke | `fbclid`, `igshid`, `ref_src` |
| Newsletter und Marketing | `mc_cid`, `mc_eid`, `_hsenc`, `_hsmi`, `mkt_tok`, `oly_anon_id`, `oly_enc_id`, `vero_id`, `vero_conv` |

Alle übrigen Parameter bleiben in ihrer Reihenfolge erhalten. Bleibt kein Parameter übrig, verschwindet auch
das `?`.

## Beispiel

```text
eingehend:  https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fexample.com%2Fartikel%3Futm_source%3Dmail%26id%3D7
aufgelöst:  https://example.com/artikel?utm_source=mail&id=7
bereinigt:  https://example.com/artikel?id=7
```

Die Auswahl zeigt bereits die bereinigte Adresse; `⌘C` kopiert ebenfalls die bereinigte Fassung.
