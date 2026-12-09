---
title: Link cleaning
summary: Which redirects LinkWeiche unwraps and which tracking parameters it removes.
group: betrieb
order: 30
quelle: Source code (link cleaning)
de: link-bereinigung
---
Before LinkWeiche checks rules or shows the picker, it cleans the link in two steps. Both can be turned off
separately under *Einstellungen → Allgemein → Links bereinigen* (settings → general → clean links) and are on by
default.

## Unwrapping redirects

Many services wrap links in an address of their own to count or check clicks. LinkWeiche takes the actual target
from the matching parameter if it is an `http` or `https` address:

| Service | Recognised by | Parameter |
|---|---|---|
| Outlook / Microsoft Defender SafeLinks | `*.safelinks.protection.outlook.com` | `url` |
| Microsoft Teams | `statics.teams.cdn.office.net` | `url` |
| Google search | `google.com/url` | `q` or `url` |
| Facebook, Instagram | `l.facebook.com`, `lm.facebook.com`, `l.instagram.com` | `u` |
| LinkedIn | `linkedin.com/safety/go` | `url` |
| Reddit | `out.reddit.com` | `url` |
| YouTube | `youtube.com/redirect` | `q` |
| Slack | `slack-redir.net` | `url` |

Nested redirects are unwrapped up to five times in a row.

> **Note on SafeLinks:** this skips the check Microsoft Defender performs on click. If your organisation relies
> on it, turn off “Weiterleitungen auflösen” (unwrap redirects).

## Removing tracking parameters

All parameters starting with `utm_` are dropped, as well as:

| Origin | Parameters |
|---|---|
| Ad networks | `gclid`, `dclid`, `gbraid`, `wbraid`, `msclkid`, `yclid`, `twclid`, `ttclid` |
| Social networks | `fbclid`, `igshid`, `ref_src` |
| Newsletters and marketing | `mc_cid`, `mc_eid`, `_hsenc`, `_hsmi`, `mkt_tok`, `oly_anon_id`, `oly_enc_id`, `vero_id`, `vero_conv` |

All other parameters keep their order. If no parameter is left, the `?` disappears too.

## Example

```text
incoming:   https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fexample.com%2Farticle%3Futm_source%3Dmail%26id%3D7
unwrapped:  https://example.com/article?utm_source=mail&id=7
cleaned:    https://example.com/article?id=7
```

The picker already shows the cleaned address; `⌘C` copies the cleaned version as well.
