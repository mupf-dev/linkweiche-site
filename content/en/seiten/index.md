---
title: Home
summary: LinkWeiche – the small, open-source browser picker for macOS. Every link asks which browser and which profile to open in; rules handle the rest.
hero: ja
de: index
---
::: html
<section class="hero" aria-labelledby="hero-title">
  <div class="wrap hero-grid">
    <div>
      <p class="eyebrow">macOS 13+ · Open source · MIT</p>
      <h1 id="hero-title">Every link in the right browser.<br><span class="hl">And the right profile.</span></h1>
      <p class="lead"><strong>LinkWeiche</strong> (German for “link switch”) registers as your default browser and asks where each link should open – right at the mouse pointer, with a number key or a click. Profiles of Edge, Chrome, Brave and Vivaldi show up as separate entries, and rules send known addresses straight to the right browser.</p>
      <div class="buttons">
        <a class="btn primary" href="https://github.com/mupf-dev/linkweiche/releases/latest/download/LinkWeiche.zip" rel="noopener">Download LinkWeiche</a>
        <a class="btn" href="installation.html">Installation</a>
      </div>
      <ol class="flow" aria-label="Path of a link in brief">
        <li><b>Link</b></li><li>Clean</li><li>Rule?</li><li>Picker</li><li><b>Browser &amp; profile</b></li>
      </ol>
    </div>
    <div class="hero-art">
      <figure class="shot">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="../assets/img/auswahl-dunkel.png" width="860" height="426">
          <img src="../assets/img/auswahl-hell.png" width="860" height="426" decoding="async" alt="LinkWeiche picker for a GitHub link: three Microsoft Edge profiles “Arbeit”, “Privat” and “Kunde Nord” with coloured initials, plus Safari, numbered 1 to 4. Below, the checkbox to always open github.com with this browser and the key hints.">
        </picture>
        <figcaption>The picker appears at the mouse pointer (sample profiles; the app UI is German).</figcaption>
      </figure>
    </div>
  </div>
</section>

<div class="wrap stats-band">
  <ul class="stats" aria-label="Key facts">
    <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><rect x="4" y="5" width="16" height="14" rx="2"/><path d="M8 10h2M8 14h8"/></svg></span><div><b>1 key</b><span>is enough: 1–9 picks, ↩ takes the first browser</span></div></li>
    <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><circle cx="9" cy="9" r="3.5"/><path d="M3 20c0-3.5 2.7-6 6-6s6 2.5 6 6"/><circle cx="17" cy="8" r="2.5"/><path d="M16 14c2.8 0 5 2 5 5"/></svg></span><div><b>Profiles</b><span>of Edge, Chrome, Brave, Vivaldi and Chromium as separate entries</span></div></li>
    <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M4 7h10M4 12h16M4 17h7"/><path d="M17 4l3 3-3 3"/></svg></span><div><b>Rules</b><span>per domain, wildcard or path – learned with one checkbox</span></div></li>
    <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><rect x="5" y="11" width="14" height="10" rx="1"/><path d="M8 11V7a4 4 0 0 1 8 0v4"/></svg></span><div><b>0 network</b><span>LinkWeiche sends nothing; everything stays on your Mac</span></div></li>
  </ul>
</div>

<section class="section" aria-labelledby="why">
  <div class="wrap">
    <div class="section-head">
      <p class="eyebrow">Why LinkWeiche</p>
      <h2 id="why">One Mac, several browsers, several accounts.</h2>
      <p>If you use Edge for work, Safari at home and separate profiles for clients, every link from mail, chat or the terminal first lands in the wrong window. LinkWeiche sits in between as the default browser and hands each link to where it belongs.</p>
    </div>
    <ul class="features">
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M12 21v-8M12 13L6 6M12 13l6-7M5 10V5h5M14 5h5v5"/></svg></span><h3>Picker at the pointer</h3><p>A slim window with all installed browsers appears where you clicked. A number, a click or ↩ – and the link is on its way.</p></li>
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><circle cx="12" cy="8" r="4"/><path d="M4 21c0-4 3.6-7 8-7s8 3 8 7"/></svg></span><h3>Browser profiles</h3><p>Every Edge, Chrome, Brave or Vivaldi profile gets its own tile with name, profile picture or coloured initials – and opens in the right window.</p></li>
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M5 4h14v16H5z"/><path d="M8 8h8M8 12h8M8 16h5"/></svg></span><h3>Rules</h3><p><code>github.com</code>, <code>*.atlassian.net</code> or <code>intranet.example.com/wiki</code> go straight to the chosen browser. The first matching rule wins.</p></li>
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M4 12h12M12 6l6 6-6 6"/><path d="M20 4v16"/></svg></span><h3>Clean links</h3><p>Removes <code>utm_*</code>, <code>fbclid</code>, <code>gclid</code> and friends, and unwraps Outlook SafeLinks and redirects from Google, Facebook, LinkedIn and others.</p></li>
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M3 12s3.5-6 9-6 9 6 9 6-3.5 6-9 6-9-6-9-6z"/><path d="M4 20L20 4"/></svg></span><h3>Private window</h3><p><kbd>⌥</kbd>-click or <kbd>⌥</kbd> + number opens the link privately – in Chrome, Edge, Firefox, Brave, Vivaldi, Opera and more.</p></li>
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="4" rx="1"/><path d="M7 12h10M9 16h6"/></svg></span><h3>Quiet in the menu bar</h3><p>No Dock icon, optional launch at login, open a link from the clipboard, local HTML files too.</p></li>
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><rect x="4" y="4" width="12" height="9" rx="1"/><rect x="8" y="11" width="12" height="9" rx="1"/></svg></span><h3>Several links</h3><p>When links arrive in quick succession, LinkWeiche queues them and asks one after another. Afterwards, focus returns to the previous app.</p></li>
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M8 8l-4 4 4 4M16 8l4 4-4 4M14 5l-4 14"/></svg></span><h3>Small and open</h3><p>About 1,100 lines of Swift without dependencies, built with one script, MIT licensed. No account, no telemetry.</p></li>
    </ul>
  </div>
</section>

<section class="section alt" aria-labelledby="flow">
  <div class="wrap">
    <div class="section-head">
      <p class="eyebrow">How it works</p>
      <h2 id="flow">From click to window.</h2>
    </div>
    <ol class="steps">
      <li><h3>A link arrives</h3><p>macOS hands every web link to the default browser – that is, to LinkWeiche, whether it comes from Mail, Slack, the terminal or any other app.</p></li>
      <li><h3>Clean</h3><p>Redirect wrappers are removed and tracking parameters dropped. Both can be turned off in the settings.</p></li>
      <li><h3>Rule or picker</h3><p>If a rule matches, the link goes straight on. Otherwise the picker appears – and with <kbd>⇧</kbd> held, even when a rule matches.</p></li>
      <li><h3>Open</h3><p>The browser starts with the chosen profile, privately if you like. A checkbox remembers your choice as a new rule.</p></li>
    </ol>
    <p class="note">Details: <a href="docs/rules.html">Rules</a> · <a href="docs/profiles.html">Browser profiles</a> · <a href="docs/link-cleaning.html">Link cleaning</a>.</p>
  </div>
</section>

<section class="section" aria-labelledby="keys">
  <div class="wrap split">
    <div>
      <p class="eyebrow">Keyboard first</p>
      <h2 id="keys" class="h2-plain">Without leaving the keyboard.</h2>
      <p class="muted-lead">The picker takes focus as soon as it appears. After that, a single key press is enough.</p>
      <ul class="checks">
        <li><strong><kbd>1</kbd>–<kbd>9</kbd></strong> picks the browser at that position</li>
        <li><strong><kbd>↩</kbd></strong> takes the first entry</li>
        <li><strong><kbd>⌥</kbd> + number</strong> opens a private window</li>
        <li><strong><kbd>⌘</kbd><kbd>C</kbd></strong> copies the (cleaned) link</li>
        <li><strong><kbd>esc</kbd></strong> cancels</li>
      </ul>
    </div>
    <div class="console" role="group" aria-label="Example: opening a link from the terminal">
      <div class="console-bar"><i></i><i></i><i></i><span>Terminal</span></div>
<pre><code><span class="p">$</span> open "https://example.com/?utm_source=newsletter"
<span class="c"># LinkWeiche shows the picker and opens</span>
<span class="c"># https://example.com/ – without utm_source</span></code></pre>
    </div>
  </div>
</section>

<section class="section cta" aria-labelledby="go-cta">
  <div class="wrap">
    <div>
      <p class="eyebrow">Version 1.0</p>
      <h2 id="go-cta">Set up in two minutes.</h2>
      <p>Download, drag to <code>Applications</code>, launch and choose “Als Standardbrowser festlegen” (set as default browser) in the menu bar icon. LinkWeiche is a single small app with no dependencies and no account.</p>
      <div class="buttons">
        <a class="btn primary" href="installation.html">Installation</a>
        <a class="btn" href="https://github.com/mupf-dev/linkweiche" rel="noopener">Source code on GitHub</a>
      </div>
    </div>
  </div>
</section>
:::
