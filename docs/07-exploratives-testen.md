# Exploratives Testen

## Charta-Vorlage

| Feld | Inhalt |
| --- | --- |
| Charta | Ein Satz: Ziel der Session und ausgenommene Aktionen |
| Zeit | Begrenzt, typisch 45–60 Minuten |
| Setup | URL, Viewport, Browser, Sprache. Keine Zugangsdaten |
| Daten | Zulässige Eingaben. Auf Produktion: nichts absenden |
| Notizen | Zeit, Beobachtung, Erwartung, offene Frage |
| Befunde | DEF-ID oder der Vermerk, dass kein Defect vorliegt |
| Abdeckung | Berührte REQ-IDs |

Session-Notizen bleiben im Bericht, wenn sie eine Aussage tragen. Lose
Klickprotokolle nicht.

## Session 2026-11-26 — Vertrauensflächen der öffentlichen Seite

**Charta.** In 60 Minuten die öffentliche Informationsarchitektur und die
Punkte, an denen die Seite Vertrauen behauptet: HTTPS, Datenschutz,
Kontakt, Kauf, Angebot. Ausgenommen: Absenden, Stripe, Login-Versuche,
Scanner.

**Setup.** `https://veryops.kintree.eu`, curl und ein HTML-Parser, Desktop.
Die Browserflüsse sind danach als Automatisierung entstanden, nicht in
dieser Session.

**Beobachtungen.**

- Die Sitemap nennt 14 URLs: Startseite und Englisch, Audit, FAQ, Angebot
  und Quote, Impressum und Imprint, Datenschutz und Privacy, AGB und die
  englischen AGB. Dazu Anker auf der Startseite (`#pricing`, `#team`).
- `robots.txt` erlaubt alles und verweist auf `sitemap-index.xml`.
  `sitemap.xml` leitet dorthin. `llms.txt` ist vorhanden und beschreibt
  das Angebot.
- JSON-LD: Organization und WebSite auf den Seiten, FAQPage auf der FAQ,
  Service oder Offer auf dem Audit.
- Das Angebotsformular hat `novalidate`, die Pflichtfelder Name und E-Mail,
  ein Honeypot `company_fax`, eine Einwilligung und Turnstile. Der
  Senden-Button startet deaktiviert. Der Handler prüft E-Mail, Einwilligung
  und Captcha und sendet erst danach an `/api/proposal`.
- Kauf-Links zeigen auf `https://buy.stripe.com/…`. Sie wurden nicht
  geöffnet.
- `/admin/`, `/dashboard/`, `/login/` und `/wp-admin/` liefern die
  markierte 404-Seite. `/api/` und `/api/proposal` liefern JSON
  `{"error":"not found"}`. Ein Login ist nicht vorhanden. `REQ-AUTH-03`
  ist deshalb N/A.
- Unbekannte Pfade ohne Slash antworten mit 301 auf die Slash-Variante
  über HTTPS. Mit Slash erscheint die zweisprachige 404 mit „Zur Startseite“.
- HTTP auf der Apex springt auf HTTPS. TLS 1.3, Zertifikat `*.kintree.eu`.

**Befunde aus der Session.**

- DEF-SEC-01: die HTML-Dokumente senden die üblichen Härtungs-Header nicht.
  Ein Cloudflare-Sonderpfad unter `/cdn-cgi/` setzt einzelne Header. Die
  Dokumente tun das nicht.
- DEF-SEC-02: `GET /api` leitet auf `http://veryops.kintree.eu/api/` um,
  von dort zurück auf HTTPS. `/faq` bleibt auf HTTPS. Ein Nutzdatenkörper
  über den JSON-404 hinaus wurde nicht beobachtet.
- DEF-PRIV-01: das HTML lädt `static.cloudflareinsights.com/beacon.min.js`.
  Abschnitt 8 der Datenschutzerklärung sagt, es würden keine
  Analysewerkzeuge eingesetzt. Cloudflare als CDN ist in Abschnitt 2
  genannt, das Beacon nicht.
- DEF-LINK-01: `/cdn-cgi/l/email-protection#…` antwortet 404. Daneben steht
  `mailto:veryops@kintree.eu`.

**Nicht weiterverfolgt.** Ob der Jahrespreis rechnerisch 20 % unter zwölf
Monatspreisen liegt. Ob der Skip-Link bei Tastaturbedienung sichtbar wird.
Beides steht in der Checkliste und in der nächsten Charta, nicht als
Defect.

**Abdeckung.** Die Session hat die Anforderungen vorbereitet, die danach
automatisiert wurden. Sie ersetzt den Gate nicht.

## Offene Chartas

| Charta | Grund, offen zu bleiben | Grenze |
| --- | --- | --- |
| Tastatur, Zoom 200 %, Skip-Link (`REQ-A11Y-02`) | axe sieht den Fokus nicht | 45 Minuten, ein Browser, kein Formular absenden |
| Preislogik Monat gegen Jahr | Rechnen, nicht einen Kauf auslösen | nur die sichtbaren Werte `data-monthly` und `data-annual` |
| Englische Angebotsseite gegen die deutsche | dieselben drei Fehlertexte, andere Sprache | kein Absenden |
| Rechtstexte auf innere Widersprüche | Lesen, nicht übernehmen | Impressum nicht ins Repository kopieren |
