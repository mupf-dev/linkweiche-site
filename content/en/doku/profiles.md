---
title: Browser profiles
summary: Which browser profiles LinkWeiche detects, where names and pictures come from, and how the link reaches the right profile.
group: konzept
order: 20
quelle: Source code (profile detection)
de: profile
---
Many browsers separate work, personal use and clients into **profiles** with their own accounts, cookies and
extensions. LinkWeiche shows every profile as its own tile and opens the link exactly there.

## Supported browsers

| Browser | Channels |
|---|---|
| Microsoft Edge | Stable, Beta, Dev, Canary |
| Google Chrome | Stable, Beta, Dev, Canary |
| Brave | Stable, Beta, Nightly |
| Vivaldi | Stable |
| Chromium | – |

All other browsers (Safari, Firefox, Opera, Arc …) appear as one tile per app.

## Where the data comes from

Chromium browsers keep a list of their profiles in the file `Local State` in their data folder under
`~/Library/Application Support`. LinkWeiche reads:

- the **order** of the profiles, as the browser shows them itself
- the **display name** – if it is only a default name (“Profile 1”) and an account is signed in, the account
  address
- the **account address** for the tooltip
- the **profile picture** from the profile folder, if there is one

Temporary guest profiles are skipped. A browser with only one profile appears as a normal tile without a
profile label.

The file is **only read**, and it is evaluated again for every link. If a profile is renamed, added or deleted
in the browser, this is visible with the next link – without restarting LinkWeiche.

## Appearance

- **With a profile picture:** round profile picture, the browser icon at the bottom right.
- **Without a profile picture:** the browser icon with coloured initials from the profile name. Two words give
  two initials (“My Team” → “MT”), trailing digits are kept (“Profile 2” → “P2”), and for addresses the part
  before the `@` counts.
- Below the tile: the profile name, and the browser in small print. The tooltip shows browser, profile and
  account address.

Under *Einstellungen → Browser* (settings → browsers), profiles appear with their full name (“Microsoft Edge –
Work”) and can be hidden and sorted individually.

## Opening in the right profile

LinkWeiche launches the browser with the parameter `--profile-directory=<profile folder>`. If the browser is
already running, it passes the link to the running instance, which opens it in that profile's window – or
creates a new window for the profile. Together with `⌥`, the parameter for a private window is added as well.

## Limits

- Profiles of Firefox, Safari (profiles since macOS 14) and Arc are not detected yet.
- Browsers that keep their data folder elsewhere (e.g. portable installations) appear without profiles.
