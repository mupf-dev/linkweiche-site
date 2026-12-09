---
title: Features
summary: Everything LinkWeiche 1.0 does – picker, browser profiles, rules, private windows, link cleaning and settings.
toc: ja
de: funktionen
---
LinkWeiche is a menu bar app for macOS 13 and later. It registers as the default browser, receives every web
link and hands it on to the browser you want. The app's interface is in German; this page names the German
labels where it helps.

## The picker {#picker}

When a link arrives and no rule matches, a small window appears right at the mouse pointer. It shows the link
(with “+ n weitere” for several links) and a tile for each browser or profile below it.

::: html
<figure class="shot">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/img/auswahl-dunkel.png" width="860" height="426">
    <img src="../assets/img/auswahl-hell.png" width="860" height="426" loading="lazy" decoding="async" alt="Picker with three Edge profiles “Arbeit”, “Privat” and “Kunde Nord” and Safari, with the checkbox to remember the choice and the key hints below.">
  </picture>
  <figcaption>Picker with three Edge profiles and Safari (sample data). Light and dark follow the system setting.</figcaption>
</figure>
:::

| Input | Effect |
|---|---|
| `1`–`9` or click | open the link in the browser at that position |
| `↩` | take the first browser |
| `⌥`-click or `⌥` + number | private window |
| `⌘C` | copy the link without opening it |
| `esc` | cancel |
| checkbox “… immer mit diesem Browser öffnen” | creates a rule for the domain |

If several links arrive in quick succession, LinkWeiche queues them and asks one after another. After your
choice, focus returns to the previous app.

## Browser profiles {#profiles}

For Chromium browsers, LinkWeiche reads the existing profiles and shows each as its own tile – as soon as a
browser has at least two profiles. Supported: Microsoft Edge (also Beta, Dev, Canary), Google Chrome (also
Beta, Dev, Canary), Brave (also Beta, Nightly), Vivaldi and Chromium.

- **Name:** the profile name from the browser. If a profile only has a default name such as “Profile 1” and an
  account is signed in, the account address is shown instead.
- **Picture:** the browser's profile picture with a small app icon, otherwise the app icon with coloured
  initials (“My Team” → “MT”, “Profile 2” → “P2”).
- **Up to date:** profiles are read again for every link, so renames show up immediately.

More in [Browser profiles](docs/profiles.html).

## Rules {#rules}

Rules send matching links straight to a fixed browser or profile:

| Pattern | matches |
|---|---|
| `github.com` | `github.com` and all subdomains, e.g. `gist.github.com` |
| `*.atlassian.net` | any subdomain of `atlassian.net` |
| `intranet.example.com/wiki` | only paths starting with `/wiki` |

The first matching rule wins; the order can be changed in the settings. To choose anyway, hold `⇧` while
clicking the link. More in [Rules](docs/rules.html).

## Private window {#private}

With `⌥`, LinkWeiche opens the link in a private window. This works with Edge (InPrivate), Chrome, Brave,
Vivaldi and Chromium (incognito), Firefox, Zen, Waterfox, Tor Browser and Mullvad Browser, and Opera. Safari
has no launch parameter for this; it opens a normal window.

## Clean links {#cleaning}

Before opening, LinkWeiche can do two things (each can be turned off):

- **Unwrap redirects** – Outlook SafeLinks, Teams, Google search results, Facebook, Instagram, LinkedIn,
  Reddit, YouTube and Slack wrap links in their own addresses. LinkWeiche opens the target directly.
- **Remove tracking parameters** – `utm_*`, `fbclid`, `gclid`, `msclkid`, `mc_cid` and more are dropped from
  the address.

The full list is in [Link cleaning](docs/link-cleaning.html).

## Menu bar and settings {#settings}

LinkWeiche has no Dock icon. The menu bar icon (a switch) offers:

- **Link aus Zwischenablage öffnen …** – open a link from the clipboard (`⌘V` in the menu)
- **Als Standardbrowser festlegen** – set as default browser; macOS asks once with a system dialog
- **Einstellungen …** (settings) with three tabs:
  - *Allgemein* (general): default browser, link cleaning, launch at login, shortcuts
  - *Browser*: order by drag and drop, hide and show entries, rescan
  - *Regeln* (rules): edit pattern and target browser, add, delete

Besides web links, LinkWeiche also opens local HTML files if it is set as their default app.

## Privacy {#privacy}

LinkWeiche makes no network connections of its own, has no account, no telemetry and no online updates.
Settings and rules live in the macOS user defaults. The browsers' profile data is only read, never changed.
