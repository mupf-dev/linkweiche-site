---
title: Rules
summary: How rules are built, in which order they apply, and how to create, order and bypass them.
group: konzept
order: 10
quelle: Source code (rule matching)
de: regeln
---
A rule consists of a **pattern** and a **target** – a browser or a browser profile. If an incoming link matches
the pattern, LinkWeiche opens it in the target right away without showing the picker.

## Creating rules

There are two ways:

1. **From the picker:** tick “*domain* immer mit diesem Browser öffnen” (always open with this browser), then pick
   the browser. LinkWeiche creates a rule for the domain without `www.`. The new rule goes to the end of the
   list. The checkbox only appears when exactly one web link arrives.
2. **In the settings:** *Einstellungen → Regeln → Regel hinzufügen* (settings → rules → add rule), enter the
   pattern and pick the target from the list. Rules can also be changed there and deleted with the red minus.

## Patterns

Case does not matter. A leading `https://` or `http://` is ignored.

| Kind | Example | matches | does not match |
|---|---|---|---|
| Domain | `example.com` | `example.com`, `www.example.com`, `docs.example.com` | `notexample.com` |
| Wildcard | `*.example.com` | `a.example.com`, `a.b.example.com` | `example.com` |
| Wildcard in the middle | `jira*.example.com` | `jira.example.com`, `jira-test.example.com` | `wiki.example.com` |
| Domain with path | `example.com/wiki` | `example.com/wiki`, `example.com/wiki/Start` | `example.com/blog`, `docs.example.com/wiki` |
| Path with wildcard | `*.example.com/*/admin` | `a.example.com/team/admin` | `a.example.com/admin` |

In detail:

- **Without `/` and without `*`**, only the host name is compared: equal, or a subdomain of it.
- **With `*`**, the star stands for any number of characters (dots included). `?` stands for exactly one
  character.
- **With `/`**, host name plus path are compared. Without a star this is a prefix match; with a star the whole
  pattern must match – so for “everything below” end with `*`: `example.com/wiki*`.
- Query parameters and fragments (`?…`, `#…`) are not considered.

## Order

Rules are checked from top to bottom; **the first match wins**. Put specific rules above general ones:

| Position | Pattern | Target |
|---|---|---|
| 1 | `example.com/client-north` | Edge – Client North |
| 2 | `example.com` | Edge – Work |
| 3 | `*.example.org` | Safari |

In the settings, rules can be reordered by drag and drop.

## Bypassing a rule

Hold **`⇧`** while clicking a link to get the picker even if a rule matches. “Link aus Zwischenablage öffnen …”
(open link from clipboard) in the menu bar icon also always shows the picker.

## What if the target is missing?

If a rule's browser is no longer installed, the rule list shows “(nicht installiert)” (not installed). Matching
links then go to the picker again. Rules created before profile support (browser only, no profile)
automatically open the browser's first profile.

## Processing order

1. Clean the link (see [Link cleaning](link-cleaning.html)) – so rules see the actual target, not the Outlook
   SafeLinks address.
2. Check rules unless `⇧` is held.
3. If only one browser is visible, open it without the picker.
4. Otherwise show the picker.
