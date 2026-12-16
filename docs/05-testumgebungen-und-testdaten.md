# Testumgebungen und Testdaten

## Profile

`config/environments.yml` enthält drei Namen. `TEST_ENV` wählt eines, wenn
`BASE_URL` nicht gesetzt ist. Voreinstellung ist `prod`.

| Profil | URL | Stand |
| --- | --- | --- |
| prod | `https://veryops.kintree.eu` | die öffentliche Seite, lesend |
| staging | `https://staging.veryops.kintree.eu` | Platzhalter, nicht provisioniert |
| local | `http://127.0.0.1:4321` | Platzhalter, es wird kein Server gestartet |

`BASE_URL` hat Vorrang. Eine URL mit Benutzer oder Passwort wird abgelehnt.
TLS- und HTTPS-Tests werden übersprungen, wenn das Schema nicht `https`
ist. Ein lokaler HTTP-Preview fällt dadurch nicht aus, nur weil kein
Zertifikat vorliegt.

## Produktion als Prüfziel

Der vorgesehene Ort für einen Gate ist ein Staging-System. Die
Konfiguration hält dafür einen Eintrag bereit. Ein solches System ist
nicht vorhanden. Die öffentliche Seite ist statisch genug, dass eine
kleine, serielle, lesende Suite vertretbar ist. Sie ersetzt keine Umgebung
mit eigenen Testdaten, Feature-Flags und einem Stand, der ohne Wirkung auf
Besucher verändert werden kann.

Daraus folgen die Regeln: kein POST, kein Checkout, kein Login, kein
Zeitplan, Abstand zwischen den Requests, Browser im Volllauf nacheinander.

## Testdaten

| Datei | Inhalt |
| --- | --- |
| `tests/data/site.yml` | Kernpfade, SEO-Stichprobe, Negativpfade, eine fehlende URL, die öffentliche Mailadresse, die Soll-Header |
| `requirements/catalog.yml` | Anforderungen, keine Personendaten |
| `defects/register.yml` | Befunde |

Im Angebotstest lautet die E-Mail `qa-portfolio@example.com`. `example.com`
ist reserviert und kein Postfach. Der Name im Feld lautet `QA Portfolio`.
Das Honeypot-Feld `company_fax` wird nicht gefüllt. Geprüft wird nur, dass
es existiert und `aria-hidden` trägt.

Kundendaten, Zugangsdaten und der Inhalt des Impressums über die öffentliche
Erreichbarkeit hinaus werden nicht ins Repository übernommen. Die Tests
verlangen einen Status und eine Überschrift, nicht die Anschrift.

## Ausgeschlossene Aktionen

- `POST /api/proposal`.
- Öffnen von Stripe. Die Route-Sperre bricht `buy.stripe.com` ab, falls ein
  Test die Navigation trotzdem auslöst.
- Lösen von Turnstile.
- Weitere Pfade außerhalb der festen Liste. Die Negativliste ist kurz und
  nicht erweiterbar durch Raten.

## Fixtures

`sut_url` und `http` gelten für die Session. Der HTTP-Client speichert
GET-Antworten mit Status 200 und wartet zwischen echten Requests. Ein
zweiter Test auf dieselbe URL ruft die Produktion nicht erneut auf.
Redirects werden nicht als Dokument gespeichert, damit ein 301 sichtbar
bleibt.
