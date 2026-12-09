---
title: Start
summary: LinkWeiche – die kleine, quelloffene Browser-Auswahl für macOS. Jeder Link fragt kurz nach, in welchem Browser und welchem Profil er aufgehen soll; Regeln erledigen den Rest.
hero: ja
---
::: html
<section class="hero" aria-labelledby="hero-titel">
  <div class="wrap hero-grid">
    <div>
      <p class="eyebrow">macOS 13+ · Open Source · MIT</p>
      <h1 id="hero-titel">Jeder Link im richtigen Browser.<br><span class="hl">Und im richtigen Profil.</span></h1>
      <p class="lead"><strong>LinkWeiche</strong> wird als Standardbrowser eingetragen und fragt bei jedem Link kurz nach, wo er aufgehen soll – direkt am Mauszeiger, per Ziffer oder Klick. Profile von Edge, Chrome, Brave und Vivaldi erscheinen als eigene Einträge, und Regeln schicken bekannte Adressen ohne Rückfrage an den passenden Browser.</p>
      <div class="buttons">
        <a class="btn primary" href="https://github.com/mupf-dev/linkweiche/releases/latest/download/LinkWeiche.zip" rel="noopener">LinkWeiche herunterladen</a>
        <a class="btn" href="installation.html">Installation</a>
      </div>
      <ol class="flow" aria-label="Weg eines Links in Kurzform">
        <li><b>Link</b></li><li>Bereinigen</li><li>Regel?</li><li>Auswahl</li><li><b>Browser &amp; Profil</b></li>
      </ol>
    </div>
    <div class="hero-art">
      <figure class="shot">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/img/auswahl-dunkel.png" width="860" height="426">
          <img src="assets/img/auswahl-hell.png" width="860" height="426" decoding="async" alt="Auswahlfenster von LinkWeiche für einen GitHub-Link: drei Microsoft-Edge-Profile „Arbeit“, „Privat“ und „Kunde Nord“ mit farbigen Kürzeln sowie Safari, nummeriert von 1 bis 4. Darunter das Häkchen „github.com immer mit diesem Browser öffnen“ und die Kurzhilfe zu den Tasten.">
        </picture>
        <figcaption>Die Auswahl erscheint am Mauszeiger (Beispielprofile).</figcaption>
      </figure>
    </div>
  </div>
</section>

<div class="wrap stats-band">
  <ul class="stats" aria-label="Eckdaten">
    <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><rect x="4" y="5" width="16" height="14" rx="2"/><path d="M8 10h2M8 14h8"/></svg></span><div><b>1 Taste</b><span>genügt: 1–9 wählt, ↩ nimmt den ersten Browser</span></div></li>
    <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><circle cx="9" cy="9" r="3.5"/><path d="M3 20c0-3.5 2.7-6 6-6s6 2.5 6 6"/><circle cx="17" cy="8" r="2.5"/><path d="M16 14c2.8 0 5 2 5 5"/></svg></span><div><b>Profile</b><span>von Edge, Chrome, Brave, Vivaldi und Chromium als eigene Einträge</span></div></li>
    <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M4 7h10M4 12h16M4 17h7"/><path d="M17 4l3 3-3 3"/></svg></span><div><b>Regeln</b><span>je Domain, Platzhalter oder Pfad – gelernt mit einem Häkchen</span></div></li>
    <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><rect x="5" y="11" width="14" height="10" rx="1"/><path d="M8 11V7a4 4 0 0 1 8 0v4"/></svg></span><div><b>0 Netz</b><span>LinkWeiche sendet nichts; alles bleibt auf dem Mac</span></div></li>
  </ul>
</div>

<section class="section" aria-labelledby="warum">
  <div class="wrap">
    <div class="section-head">
      <p class="eyebrow">Warum LinkWeiche</p>
      <h2 id="warum">Ein Mac, mehrere Browser, mehrere Konten.</h2>
      <p>Wer beruflich mit Edge, privat mit Safari und für Kunden mit eigenen Profilen arbeitet, landet mit jedem Link aus Mail, Chat oder Terminal erst einmal im falschen Fenster. LinkWeiche setzt sich als Standardbrowser dazwischen und reicht jeden Link dorthin weiter, wo er hingehört.</p>
    </div>
    <ul class="features">
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M12 21v-8M12 13L6 6M12 13l6-7M5 10V5h5M14 5h5v5"/></svg></span><h3>Auswahl am Mauszeiger</h3><p>Ein schlankes Fenster mit allen installierten Browsern erscheint dort, wo geklickt wurde. Ziffer, Klick oder ↩ – und der Link ist unterwegs.</p></li>
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><circle cx="12" cy="8" r="4"/><path d="M4 21c0-4 3.6-7 8-7s8 3 8 7"/></svg></span><h3>Browser-Profile</h3><p>Jedes Profil von Edge, Chrome, Brave oder Vivaldi bekommt eine eigene Kachel mit Name, Profilbild oder farbigem Kürzel – und öffnet im richtigen Fenster.</p></li>
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M5 4h14v16H5z"/><path d="M8 8h8M8 12h8M8 16h5"/></svg></span><h3>Regeln</h3><p><code>github.com</code>, <code>*.atlassian.net</code> oder <code>intranet.example.com/wiki</code> gehen ohne Rückfrage an den festgelegten Browser. Die erste passende Regel gewinnt.</p></li>
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M4 12h12M12 6l6 6-6 6"/><path d="M20 4v16"/></svg></span><h3>Links bereinigen</h3><p>Entfernt <code>utm_*</code>, <code>fbclid</code>, <code>gclid</code> und Verwandte und löst Outlook-SafeLinks sowie Weiterleitungen von Google, Facebook, LinkedIn und anderen auf.</p></li>
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M3 12s3.5-6 9-6 9 6 9 6-3.5 6-9 6-9-6-9-6z"/><path d="M4 20L20 4"/></svg></span><h3>Privates Fenster</h3><p><kbd>⌥</kbd>-Klick oder <kbd>⌥</kbd> + Ziffer öffnet den Link privat – in Chrome, Edge, Firefox, Brave, Vivaldi, Opera und weiteren.</p></li>
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="4" rx="1"/><path d="M7 12h10M9 16h6"/></svg></span><h3>Leise in der Menüleiste</h3><p>Kein Dock-Symbol, Start bei der Anmeldung auf Wunsch, Link aus der Zwischenablage öffnen, auch lokale HTML-Dateien.</p></li>
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><rect x="4" y="4" width="12" height="9" rx="1"/><rect x="8" y="11" width="12" height="9" rx="1"/></svg></span><h3>Mehrere Links</h3><p>Kommen Links schnell hintereinander, reiht LinkWeiche sie ein und fragt nacheinander. Danach geht der Fokus an die vorherige App zurück.</p></li>
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M8 8l-4 4 4 4M16 8l4 4-4 4M14 5l-4 14"/></svg></span><h3>Klein und offen</h3><p>Rund 1100 Zeilen Swift ohne Abhängigkeiten, gebaut mit einem Skript, unter MIT-Lizenz. Kein Konto, keine Telemetrie.</p></li>
    </ul>
  </div>
</section>

<section class="section alt" aria-labelledby="ablauf">
  <div class="wrap">
    <div class="section-head">
      <p class="eyebrow">So arbeitet LinkWeiche</p>
      <h2 id="ablauf">Vom Klick bis zum Fenster.</h2>
    </div>
    <ol class="steps">
      <li><h3>Link kommt an</h3><p>macOS reicht jeden Web-Link an den Standardbrowser – also an LinkWeiche, egal ob aus Mail, Slack, Terminal oder einer anderen App.</p></li>
      <li><h3>Bereinigen</h3><p>Weiterleitungs-Hüllen werden entfernt, Tracking-Parameter gestrichen. Beides lässt sich in den Einstellungen abschalten.</p></li>
      <li><h3>Regel oder Auswahl</h3><p>Passt eine Regel, geht der Link sofort weiter. Sonst erscheint die Auswahl; mit gedrückter <kbd>⇧</kbd>-Taste auch dann, wenn eine Regel greift.</p></li>
      <li><h3>Öffnen</h3><p>Der Browser startet mit dem gewählten Profil, auf Wunsch privat. Ein Häkchen merkt sich die Wahl als neue Regel.</p></li>
    </ol>
    <p class="note">Details: <a href="doku/regeln.html">Regeln</a> · <a href="doku/profile.html">Browser-Profile</a> · <a href="doku/link-bereinigung.html">Link-Bereinigung</a>.</p>
  </div>
</section>

<section class="section" aria-labelledby="tasten">
  <div class="wrap split">
    <div>
      <p class="eyebrow">Tastatur zuerst</p>
      <h2 id="tasten" class="h2-plain">Ohne die Hand von der Tastatur zu nehmen.</h2>
      <p class="muted-lead">Die Auswahl übernimmt den Fokus, sobald sie erscheint. Danach reicht ein einziger Tastendruck.</p>
      <ul class="checks">
        <li><strong><kbd>1</kbd>–<kbd>9</kbd></strong> wählt den Browser an dieser Stelle</li>
        <li><strong><kbd>↩</kbd></strong> nimmt den ersten Eintrag</li>
        <li><strong><kbd>⌥</kbd> + Ziffer</strong> öffnet ein privates Fenster</li>
        <li><strong><kbd>⌘</kbd><kbd>C</kbd></strong> kopiert den (bereinigten) Link</li>
        <li><strong><kbd>esc</kbd></strong> bricht ab</li>
      </ul>
    </div>
    <div class="console" role="group" aria-label="Beispiel: Link aus dem Terminal öffnen">
      <div class="console-bar"><i></i><i></i><i></i><span>Terminal</span></div>
<pre><code><span class="p">$</span> open "https://example.com/?utm_source=newsletter"
<span class="c"># LinkWeiche zeigt die Auswahl und öffnet</span>
<span class="c"># https://example.com/ – ohne utm_source</span></code></pre>
    </div>
  </div>
</section>

<section class="section cta" aria-labelledby="los-cta">
  <div class="wrap">
    <div>
      <p class="eyebrow">Version 1.0</p>
      <h2 id="los-cta">In zwei Minuten eingerichtet.</h2>
      <p>Herunterladen, nach <code>Programme</code> ziehen, starten und im Menüleisten-Symbol „Als Standardbrowser festlegen“ wählen. LinkWeiche ist eine einzelne, kleine App ohne Abhängigkeiten und ohne Konto.</p>
      <div class="buttons">
        <a class="btn primary" href="installation.html">Zur Installation</a>
        <a class="btn" href="https://github.com/mupf-dev/linkweiche" rel="noopener">Quellcode auf GitHub</a>
      </div>
    </div>
  </div>
</section>
:::
