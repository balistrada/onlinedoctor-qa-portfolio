# Tests ausführen und auswerten

Dieses Tutorial startet die Suite und zeigt, wie ein Ergebnis zu lesen ist.
Die Strategie steht in [01-teststrategie.md](01-teststrategie.md), die
Urteilsregeln in [06-reporting-und-release-readiness.md](06-reporting-und-release-readiness.md).

Alle Befehle gelten im Wurzelverzeichnis des Repositorys. Die Läufe gegen
`https://veryops.kintree.eu` sind lesend: kein Absenden, kein Stripe, kein
Login, keine Last. Die Suite erzwingt das zusätzlich im HTTP-Client und in
den Browser-Routen.

## 1. Voraussetzungen

- Python 3.11 oder neuer
- Node.js 22, nur für das kleine Anzeige-Beispiel unter `frontend/report-summary/`
- Netz Zugang zur öffentlichen Seite, sobald Produkt-Tests laufen

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.lock
python -m playwright install --with-deps chromium
```

Unter Windows aktiviert `.venv\Scripts\activate` die Umgebung. Chromium
reicht für den Gate und für den ersten vollen Lauf. Firefox und WebKit
kommen erst im Abschnitt zu den weiteren Browsern dazu.

`reports/` ist nicht Teil des Repositorys. Jeder Lauf legt den Ordner neu an.

## 2. Erst ohne die Website

Die Unit-Tests prüfen Katalog, Urteilslogik und die Heuristik. Sie rufen
die Seite nicht auf.

```bash
pytest tests/unit -q
```

Am Ende steht eine Zeile wie `23 passed`. Eine andere Zahl ist kein Fehler,
solange nichts als `failed` erscheint. Dieser Lauf ist kein Urteil über
veryops. Die erzeugte Datei `reports/release-readiness.md` trägt dann den
Scope `adhoc` oder den gesetzten `QA_RUN_SCOPE` und lautet `INCOMPLETE`,
sofern kein unerwarteter Fehlschlag vorliegt.

## 3. Der Gate, wie ihn ein Pull Request ausführt

```bash
bash scripts/quality_gate.sh
```

Das Skript arbeitet in dieser Reihenfolge:

1. `ruff check .` prüft den Python-Code.
2. Jest prüft die Anzeige der Empfehlung. Das ist nicht die Website.
3. `pytest tests/unit` läuft ohne Browser.
4. Die Hochrisiko-Tests laufen auf Chromium:
   `risk_high and not quarantine and not a11y`.

`QA_RUN_SCOPE` steht dabei auf `quality-gate`. Die Freigabe dieses Laufs ist
`INCOMPLETE`. Der Gate meldet, ob in der Hochrisiko-Teilmenge etwas
Unerwartetes fehlt. Er entscheidet nicht, ob die Seite freigegeben ist.

Zwischen den HTTP-Aufrufen liegt ein Abstand, Voreinstellung 0,35 Sekunden.
Ein zweiter Prozess parallel dazu ist nicht vorgesehen.

## 4. Der Lauf, der die Freigabe erzeugt

```bash
QA_RUN_SCOPE=full pytest tests/unit tests/api tests/integration tests/e2e tests/a11y \
  -m "not quarantine" --browser chromium \
  --html=reports/pytest-full.html --self-contained-html \
  --junitxml=reports/junit-full.xml
```

`QA_RUN_SCOPE=full` ist erforderlich. Ohne diese Variable bleibt das Urteil
`INCOMPLETE`, auch wenn alle Tests gelaufen sind.

Dieser Lauf dauert länger, weil er die öffentliche Seite seriell liest und
Seiten im Browser öffnet. Er ist der Lauf, dessen
`reports/release-readiness.md` die Empfehlung des Berichts trägt.

Weitere Browser prüfen nur den Smoke, nacheinander und nicht parallel:

```bash
python -m playwright install --with-deps firefox webkit
QA_RUN_SCOPE=cross-browser pytest tests/e2e -m "e2e and smoke" --browser firefox
QA_RUN_SCOPE=cross-browser pytest tests/e2e -m "e2e and smoke" --browser webkit
QA_RUN_SCOPE=cross-browser pytest tests/e2e -m "e2e and smoke" --browser chromium --device "Pixel 7"
QA_RUN_SCOPE=cross-browser pytest tests/e2e -m "e2e and smoke" --browser webkit --device "iPhone 15"
```

Diese Läufe ersetzen den vollen Chromium-Lauf nicht. Ihr Scope ist
`cross-browser`, das Urteil dazu bleibt `INCOMPLETE`. Ein Fehlschlag darin
ist trotzdem ein Produkt- oder Testbefund und gehört in die Auswertung.

## 5. Einen einzelnen Test auswählen

Die Sammlung zeigt, was laufen würde, ohne es auszuführen:

```bash
pytest tests/api tests/e2e --collect-only -q
```

Ein Test über den Knotennamen:

```bash
pytest "tests/api/test_transport.py::test_homepage_is_html" -q
```

Ein Ausschnitt über Marker:

```bash
pytest -m "risk_high and api" -q --browser chromium
pytest -m "e2e and smoke" -q --browser chromium
```

Die Anführungszeichen um den Marker-Ausdruck schützen Klammern in der Shell.
`and`, `or` und `not` sind erlaubt. `quarantine` ist vorgesehen und derzeit
leer. Ein Test mit diesem Marker fällt aus dem Gate.

## 6. Die pytest-Zeile lesen

Am Schluss eines Laufs steht eine Zusammenfassung. Die Wörter haben eine
feste Bedeutung:

| Ergebnis | Bedeutung für die Auswertung |
| --- | --- |
| `passed` | Die Erwartung hat gehalten. |
| `failed` | Unerwarteter Fehlschlag. Bis zur Klärung ein Befund oder ein fehlerhafter Test. Kein stilles Wiederholen über den einen automatischen Versuch hinaus. |
| `xfailed` | Bekannte, im Defect-Register geführte Lücke. Der Test ist rot gegenüber dem Soll und grün gegenüber der Pipeline. |
| `xpassed` | Ein erwarteter Fehlschlag ist verschwunden. Das `xfail` ist zu entfernen, sonst verdeckt es den nächsten Rückfall. |
| `skipped` | Nicht ausgeführt, mit Grund. Zählt nicht als Bestehen und nicht als Fehlschlag. |

`pytest` wiederholt einen Fehlschlag einmal (`--reruns 1`). Bleibt er rot,
ist er nicht als Umgebung abzutun. Bekannte Lücken tragen
`@pytest.mark.flaky(reruns=0)`, damit sie die Seite nicht doppelt treffen.

Ein Beispiel, das zum aktuellen Stand passt:

```text
58 passed, 9 xfailed
```

Das ist funktional unauffällig und enthält neun erwartete Lücken. Die
Pipeline ist damit grün. Die Freigabe ist es nicht, solange die zugehörigen
mittleren Defects offen sind.

Ein `failed` in derselben Zeile ist etwas anderes. Dann ist das Urteil
NO-GO, unabhängig von der Pass-Rate.

## 7. Die Berichte öffnen

Nach einem Lauf mit Produkttests liegen diese Dateien unter `reports/`:

| Datei | Wozu sie da ist |
| --- | --- |
| `release-readiness.html` | Empfehlung und Gründe. Das ist die erste Datei im Review. |
| `traceability.html` | Eine Zeile je Anforderung: Tests, Ergebnis, Defect, Evidenz. |
| `pytest-full.html` oder `pytest-gate.html` | Einzelne Tests, Fehlertext, Dauer. |
| `results.json` | Dieselbe Information als Daten. Daraus lassen sich die Berichte neu bauen. |
| `junit-*.xml` | Für CI. |
| `playwright/` | Screenshot nur, wenn ein Browser-Test fehlschlägt. |
| `allure-results/` | Rohdaten. Die HTML-Ansicht braucht die Allure-CLI und entsteht im Gate nicht. |

Neu bauen, ohne die Seite erneut aufzurufen:

```bash
python -m qa_portfolio.reporting.build --results reports/results.json
```

In `release-readiness.md` stehen nacheinander:

- **Empfehlung.** `GO`, `CONDITIONAL`, `NO-GO` oder `INCOMPLETE`.
- **Funktional.** `GO`, wenn kein unerwarteter Fehlschlag vorliegt. `xfail` zählt hier nicht als Fehlschlag.
- **Gewichtete Pass-Rate.** Hoch zählt 5, mittel 3, niedrig 1. Die Rate ist eine Kennzahl. Ein hoher Fehlschlag bleibt NO-GO, auch wenn die Rate hoch ist.
- **Scope.** `full` darf freigeben. `quality-gate`, `cross-browser` und `adhoc` bleiben `INCOMPLETE`, außer ein unerwarteter Fehlschlag setzt NO-GO.
- **Begründung.** Sätze, keine Ampel ohne Text.
- **Offene Defects.** Verweis auf `defects/register.yml` und [befunde.md](befunde.md).

Der erwartete volle Lauf auf dem Stand dieses Berichts ist funktional GO
und insgesamt CONDITIONAL, wegen DEF-SEC-01, DEF-SEC-02, DEF-PRIV-01 und
DEF-A11Y-01. DEF-LINK-01 ist niedrig und blockiert ein GO nicht allein.
Zusammen mit den mittleren Punkten bleibt die Empfehlung CONDITIONAL.

## 8. Eine Anforderung bis zum Defect verfolgen

Beispiel HTTPS-Sprung der Startseite.

1. `requirements/catalog.yml` enthält `REQ-HTTP-01`, Risiko hoch, Art automatisiert.
2. `tests/api/test_transport.py` trägt `@pytest.mark.req("REQ-HTTP-01")` und `@pytest.mark.risk_high`.
3. Nach dem Lauf zeigt `reports/traceability.md` in der Zeile `REQ-HTTP-01` das Ergebnis `passed` oder `failed`.
4. Ein Defect hängt nur dann an der Zeile, wenn `defects/register.yml` diese ID nennt.

Beispiel fehlende Härtungs-Header.

1. `REQ-SEC-01` beschreibt den Soll: HSTS, CSP, `X-Content-Type-Options`, Referrer-Policy.
2. Der Test ist `xfail` mit Grund `DEF-SEC-01`.
3. `defects/register.yml` führt DEF-SEC-01 als offen, Risiko mittel.
4. [befunde.md](befunde.md) enthält die beobachtete Antwort.
5. Die Matrix zeigt die Abdeckung `bekannt-offen`. Das ist kein bestandener Soll.

Dieselbe Kette gilt für jede andere ID. Die statische Prüfung
`tests/unit/test_catalog.py` stellt sicher, dass jede automatisierte ID im
Testbaum vorkommt, auch ohne die Website aufzurufen.

## 9. Eine andere Umgebung

`BASE_URL` hat Vorrang vor `TEST_ENV`.

```bash
BASE_URL=https://staging.example.test QA_RUN_SCOPE=full pytest -m "not quarantine" --browser chromium
```

`TEST_ENV=staging` und `TEST_ENV=local` zeigen auf Platzhalter in
`config/environments.yml`. Diese Hosts sind nicht provisioniert. TLS-Prüfungen
überspringen sich, wenn die URL nicht mit `https` beginnt.

Eine URL mit Benutzer oder Passwort wird abgelehnt.

## 10. Dieselben Läufe in GitHub Actions

- **Quality gate** startet auf Pull Requests und auf `main`. Er entspricht
  `scripts/quality_gate.sh`. Die Berichte liegen als Artifact am Lauf.
- **Full run** startet nur über *Run workflow* in der Aktion `Full run`.
  `base_url` bleibt leer oder nennt eine lesbare HTTPS-URL.
  `publish_pages` bleibt aus, solange die Berichte nicht auf GitHub Pages
  sollen. Die Browser-Jobs laufen nacheinander (`max-parallel: 1`).
- Ein Zeitplan ist nicht eingerichtet. Niemand startet den Volllauf außer
  einer Person über *Run workflow*.

`.circleci/config.yml` beschreibt dieselben Stufen. Auf diesem Repository
führt GitHub Actions sie aus.

## 11. Was die Auswertung nicht ist

- Ein grüner Gate ist keine Freigabe.
- Ein `xfail` ist keine erledigte Lücke.
- Die gewichtete Pass-Rate ersetzt die Begründung nicht.
- Unit-Tests und der React-Jest-Lauf sagen nichts über veryops.
- Ein Lauf ohne `QA_RUN_SCOPE=full` erzeugt kein GO und kein CONDITIONAL.
- Was nur beim Absenden sichtbar würde, Mail, PDF und Zahlung, ist nicht
  gelaufen und gilt nicht als geprüft. Die manuelle Liste steht in
  [08-manuelle-regression.md](08-manuelle-regression.md).
