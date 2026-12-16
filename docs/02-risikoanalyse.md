# Risikoanalyse

## Skala

Eintrittswahrscheinlichkeit (L) und Wirkung (I) jeweils 1 bis 5.
Score = L × I.

| Score | Klasse | Folge für die Freigabe |
| --- | --- | --- |
| 1–6 | niedrig | Notiz, blockiert GO nicht allein |
| 7–14 | mittel | CONDITIONAL, solange der Punkt offen ist |
| 15–25 | hoch | NO-GO |

Wirkung bezeichnet den Schaden für Besucher und für das Vertrauen in ein
öffentliches Prüfangebot. Auf dieser Oberfläche werden keine
Gesundheitsdaten verarbeitet. Liegt dieselbe Lücke auf einem System mit
Sitzung und sensiblen Daten, ist die Wirkung neu zu bewerten und in der
Regel höher. Die Klasse in der Tabelle gilt für die hier geprüfte Fläche.

## Matrix

| ID | Risiko | L | I | Score | Klasse | Begründung | Prüfung |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R-HTTPS | Klartext auf der Apex | 2 | 5 | 10 | mittel, Kontrolle als hoch geführt | Ein fehlender Sprung auf HTTPS wäre sofort sichtbar und für jedes folgende Formular schwerwiegend. Der Sprung funktioniert, deshalb ist L klein. Der Test bleibt `risk_high`, weil ein Rückfall große Wirkung hätte. | `REQ-HTTP-01` |
| R-TLS | Zertifikat oder Protokoll veraltet | 1 | 5 | 5 | Test hoch, Score niedrig | Google Trust Services, TLS 1.3, Name `*.kintree.eu`. L ist klein. Der Test ist hoch, weil ein ungültiges Zertifikat die Seite unerreichbar macht. | `REQ-SEC-03` |
| R-PAY | Stripe-Link falsch oder ein Lauf löst einen Kauf aus | 2 | 5 | 10 | mittel | Der Href ist eine öffentliche Checkout-URL. Ein Klick würde einen Kauf anstoßen. Der Test liest den Href und navigiert nicht. | `REQ-E2E-06` |
| R-PII | Angebotsformular sendet ungültige oder ungewollte Angaben | 2 | 4 | 8 | mittel, Test hoch | Das Formular sendet Name und E-Mail an `/api/proposal`, sobald Captcha und Einwilligung vorliegen. Ein Test, der das auslöst, erzeugt den Schaden selbst. | `REQ-E2E-07` |
| R-AUTH | Verwaltung oder API gibt Daten ohne Sitzung heraus | 2 | 5 | 10 | mittel, Test hoch | Ein Login ist nicht vorhanden. `/admin/`, `/dashboard/`, `/login/` und `/api/…` dürfen trotzdem keine Anwendung und keine Schlüssel zeigen. | `REQ-AUTH-01`, `REQ-AUTH-02` |
| R-SECRET | `.env` liegt im Webroot | 1 | 5 | 5 | Test hoch | Eine einzelne Negativprobe, kein Scan. Beobachtet: 404. | `REQ-SEC-05` |
| R-STORE | Eine öffentliche URL aus der Sitemap ist nicht erreichbar | 2 | 4 | 8 | mittel, Test hoch | Die Sitemap ist das Verzeichnis des Angebots. Eine tote URL ist ein Besucherfehler und ein SEO-Fehler für ein SEO-Angebot. | `REQ-INT-01` |
| R-HEADER | Fehlende Härtungs-Header | 5 | 2 | 10 | mittel | Beobachtet, DEF-SEC-01. L ist 5, weil der Zustand vorliegt. I ist 2: keine Sitzung, keine Cookies, statische Seiten. Clickjacking und fehlendes HSTS bleiben ein Widerspruch zum eigenen Prüfangebot, aber kein nachgewiesener Datenabfluss. | `REQ-SEC-01`, DEF-SEC-01 |
| R-DOWN | `/api` leitet auf HTTP um | 4 | 3 | 12 | mittel | Beobachtet, DEF-SEC-02. Der Hop kehrt zu HTTPS zurück, der Körper ist `{"error":"not found"}`. I steigt auf 5, sobald unter `/api` authentifizierte Inhalte liegen. | `REQ-SEC-02`, DEF-SEC-02 |
| R-PRIV | Analytics-Beacon gegen den Text der Datenschutzerklärung | 5 | 3 | 15 | mittel, an der Klassengrenze | Beobachtet, DEF-PRIV-01. L ist 5. I ist 3 und nicht 5: das CDN ist offengelegt, das Beacon arbeitet nach dem üblichen Muster ohne Cookie, auf dieser Seite liegen keine Gesundheitsdaten. Dieselbe Lücke auf einem System mit Sitzung und sensiblen Daten wäre hoch. Die Klasse bleibt mittel, weil die Wirkung auf dieser Fläche begrenzt ist. Die Begründung steht hier, damit die Tabelle die Zahl nicht still überschreibt. | `REQ-PRIV-01`, DEF-PRIV-01 |
| R-A11Y | Seiten bestehen axe critical/serious nicht | 5 | 2 | 10 | mittel | Beobachtet: DEF-A11Y-01, der Sprachschalter. L ist 5, weil der Verstoß auf jeder geprüften Seite liegt. I ist 2, weil der barrierefreie Name den Wechsel beschreibt und nur die sichtbare Abkürzung fehlt. Weitere serious-Funde wären neu zu bewerten. | `REQ-A11Y-01`, DEF-A11Y-01 |
| R-I18N | Sprachwechsel landet auf der falschen Sprache | 2 | 3 | 6 | niedrig bis mittel | Zweisprachiges Angebot. Der Test ist mittel, weil ein stiller Wechsel auf die falsche Sprache den Kaufkontext verwechselt. | `REQ-I18N-01` |
| R-404 | Unbekannte URL ohne Orientierung | 2 | 2 | 4 | niedrig, Test mittel | Die markierte 404-Seite ist vorhanden. Der Test sichert, dass sie nicht durch eine nackte Proxy-Seite ersetzt wird. | `REQ-HTTP-06`, `REQ-ERR-01` |
| R-LINK | Verschleierte E-Mail-Links antworten ohne Skript mit 404 | 3 | 1 | 3 | niedrig | DEF-LINK-01. Daneben steht ein funktionierendes `mailto:`. | `REQ-INT-02` |
| R-OFF | Offline oder Captcha-Ausfall erscheint als Erfolg | 2 | 3 | 6 | niedrig | Die Seite ist keine PWA. Der Test erwartet, dass Offline scheitert und ein blockiertes Captcha einen Fehler zeigt, ohne zu senden. | `REQ-ERR-02`, `REQ-ERR-03` |

Der Score 15 von R-PRIV läge nach der reinen Tabelle in der Klasse hoch.
Maßgeblich ist die beschriebene Wirkung auf dieser Oberfläche, nicht die
rundere Zahl. Auf einem Portal mit Sitzung und sensiblen Daten wäre
dieselbe Lücke hoch und die Freigabe NO-GO.

## Nicht als Risiko geprüft

- Last und Verfügbarkeit unter Druck. Das wäre eine Belastung der
  Produktion, keine Prüfung.
- Injection, Fuzzing, Versuche gegen eine Anmeldung. Die Negativprobe ist
  eine feste, kurze Liste.
- Ob Turnstile Menschen von automatisierten Aufrufen trennt. Das setzt
  voraus, die Prüfung zu lösen oder zu umgehen. Beides liegt außerhalb
  des Umfangs.

## Restrisiko, Stand 26. November 2026

Die öffentlichen Flüsse sind in der Automatisierung ohne unerwarteten
Fehlschlag. Offen und mittel: DEF-SEC-01, DEF-SEC-02, DEF-PRIV-01,
DEF-A11Y-01. Offen und niedrig: DEF-LINK-01. Zusätzlich die N/A-Lücken
zum Berechtigungsmodell und zur visuellen Baseline.

Die Empfehlung des vollen Laufs ist deshalb **CONDITIONAL**, nicht GO.
Eine Freigabe setzt voraus, dass die vier mittleren Punkte geschlossen
oder ausdrücklich akzeptiert sind. Die funktionale Entscheidung bleibt
GO: die geprüften Seiten sind erreichbar, die geprüften Links stimmen,
das Formular sendet im Test nicht.
