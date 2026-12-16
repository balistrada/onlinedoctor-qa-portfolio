# Teststrategie

## Gegenstand

Geprüft wird die öffentliche Website [veryops](https://veryops.kintree.eu):
Website-Audit und Monitoring, zweisprachig, mit Angebotsformular und
Stripe-Checkout. Stand der Seitenstruktur: 26. November 2026.

Der Maßstab ist der einer Freigabe, bei der Vertrauen, Datenschutz und
nachvollziehbare Evidenz mitzählen, nicht nur ein grüner Smoke der
Marketing-Seiten. Die Grenzen dieser Prüfung stehen in
[11-grenzen.md](11-grenzen.md).

## Qualitätsziele

1. Ein Besucher findet das Angebot, wechselt die Sprache und erreicht die
   rechtlichen Seiten.
2. Über die öffentlichen Pfade ist keine Verwaltung, keine Sitzung und
   kein Kundendatensatz erreichbar.
3. Kauf-Link und Angebotsformular sind sichtbar und im Vertrag korrekt,
   ohne dass ein Test sie auslöst.
4. Was die Seite über sich selbst sagt (robots, Sitemap, llms.txt, JSON-LD,
   Datenschutzerklärung), stimmt mit dem ausgelieferten HTML überein oder
   ist als Defect mit Risiko geführt.
5. Eine Freigabe nennt GO, CONDITIONAL oder NO-GO und die Gründe. Ein
   Teillauf ist keine Freigabe.

## Im Scope

- Die öffentlichen Dokumente aus der Sitemap, Stand 26. November 2026.
- HTTP-Vertrag, TLS, Header, Cookies und eine feste Negativprobe auf
  `/admin/`, `/dashboard/`, `/login/`, `/wp-admin/`, `/api/…`, `/.env`.
- Browserflüsse auf Chromium, dazu ein Smoke auf Firefox, WebKit, Pixel 7
  und iPhone 15.
- axe-core auf fünf Kernseiten, Stufen critical und serious.
- Fehlerbilder: echte 404, Offline, blockiertes Captcha, per Route
  simuliertes HTTP 500.

## Nicht im Scope

- Absenden des Angebots, Lösen von Turnstile, Öffnen von Stripe.
- Login-Versuche, Fuzzing, Scanner, Last, Exploit-PoCs.
- Visuelle Pixel-Baselines (`REQ-VIS-01`, N/A).
- Rollen und Rechte (`REQ-AUTH-03`, N/A): ein Login ist auf der Fläche
  nicht vorhanden.
- Infrastruktur hinter der öffentlichen HTTP-Schnittstelle, einschließlich
  Cloud-Konten. Geprüft wird die ausgelieferte Website, nicht das
  Hosting-Konto.

## Risiko zuerst

Jeder automatisierte Produkttest trägt genau ein Risiko
(`risk_high`, `risk_medium`, `risk_low`), mindestens eine Stufe und
mindestens eine Anforderungs-ID. Die Matrix steht in
[02-risikoanalyse.md](02-risikoanalyse.md), der Katalog in
`requirements/catalog.yml`.

Hoch bedeutet: ein unerwarteter Fehlschlag oder ein bekanntes, noch offenes
Hochrisiko ist NO-GO. Mittel hält die Freigabe auf CONDITIONAL. Niedrig
bleibt eine Notiz und blockiert GO nicht für sich allein.

## Abdeckungsziele

| Ziel | Soll | Nachweis |
| --- | --- | --- |
| Jede Anforderung ist automatisiert, manuell mit Evidenz, oder N/A mit Begründung | 100 % | `tests/unit/test_catalog.py` |
| Jede Hochrisiko-Anforderung hat einen automatisierten Test oder ein N/A | 100 % | derselbe Test |
| Jede Sitemap-URL antwortet HTTPS 200 | 100 % der `loc`-Einträge | `REQ-INT-01` |
| Kernseiten haben Sprache, Titel, Canonical, hreflang | die Liste in `tests/data/site.yml` | `REQ-SEO-01` |
| Hochrisiko-Teilmenge läuft auf jedem Pull Request | API plus zwei Browserflüsse auf Chromium | `.github/workflows/quality-gate.yml` |
| Cross-Browser und axe | manueller Volllauf, Browser nacheinander | `.github/workflows/full-run.yml` |

Eine Lücke ist zulässig, wenn sie als N/A mit Grund im Katalog steht. Eine
stille Lücke bei hohem Risiko ist NO-GO.

## Stufen

Viele lesende API- und Integrationsprüfungen, wenige Browserläufe, darüber
explorative Chartas und eine manuelle Checkliste. Begründung und Pyramide:
[03-testebenen-und-tools.md](03-testebenen-und-tools.md).

## Läufe gegen Produktion

Ein Staging-System ist nicht vorhanden. Der Gate läuft deshalb gegen die
öffentliche Seite, ausschließlich lesend:

- Methoden im HTTP-Client: GET, HEAD, OPTIONS.
- Abstand zwischen Requests, Voreinstellung 0,35 s, ein Prozess, kein xdist.
- Playwright bricht POST, PUT, PATCH und DELETE auf dem Host ab, dazu Stripe
  und das Analytics-Beacon.
- Das Angebotsformular wird im Browser geprüft. Turnstile wird nicht gelöst.
  `/api/proposal` wird zusätzlich abgefangen.
- `robots.txt` erlaubt das Crawlen. Die Suite bleibt klein und seriell.
- Ein Zeitplan ist nicht eingerichtet. Der Volllauf startet nur per
  `workflow_dispatch`.

## Freigabe

| Urteil | Bedingung |
| --- | --- |
| NO-GO | Unerwarteter Fehlschlag, xfail mit hohem Risiko, offenes hohes Defect, oder eine Hochrisiko-Anforderung ohne Test und ohne N/A |
| CONDITIONAL | Kein NO-GO, aber offenes oder nicht verankertes mittleres Restrisiko |
| GO | Voller Lauf, nichts davon |
| INCOMPLETE | Teillauf ohne NO-GO. Keine Freigabe |

`functional_decision` ignoriert akzeptierte xfails und hält fest, ob der
Lauf etwas Unerwartetes gezeigt hat. Die Empfehlung daneben sagt, ob der
Stand freigabefähig ist. Details:
[06-reporting-und-release-readiness.md](06-reporting-und-release-readiness.md).

## Annahmen

- Die Sitemap ist die Liste der öffentlichen Seiten. Was dort nicht steht
  und nicht in der festen Negativprobe liegt, wird nicht erschlossen.
- Kopietexte können sich ändern. Hochrisiko-Tests hängen an Rollen, Href
  und Status, nicht am Slogan.
- Ein xfail ohne `DEF-…` im Grund ist ein nicht geführtes Restrisiko und
  setzt den vollen Lauf auf CONDITIONAL.
