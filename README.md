# Prüfbericht veryops.kintree.eu

[![Quality gate](https://github.com/balistrada/onlinedoctor-qa-portfolio/actions/workflows/quality-gate.yml/badge.svg)](https://github.com/balistrada/onlinedoctor-qa-portfolio/actions/workflows/quality-gate.yml)

Prüfbericht zur öffentlichen Website **[veryops](https://veryops.kintree.eu)**
(Website-Audit und Monitoring, Deutsch und Englisch, Angebotsformular,
Stripe-Link). Stand der Beobachtungen: 26. November 2026.

Der Bericht ist risikoorientiert. Anforderungen, Tests, Ergebnisse und
Defects bleiben aneinander gehängt. Lücken sind benannt. Die Freigabe ist
ein Satz mit Gründen, nicht nur eine Ampel.

## Überblick

Das Risiko bestimmt die Anforderung, die Anforderung die Stufe, die Stufe
den Lauf. Ein Teillauf meldet nur, ob etwas Unerwartetes fehlgeschlagen ist.
Die Freigabe entsteht aus dem vollen Lauf.

```mermaid
%%{init: {"flowchart": {"htmlLabels": true, "padding": 28, "nodeSpacing": 36, "rankSpacing": 48, "wrappingWidth": 420}, "themeVariables": {"fontSize": "18px"}}}%%
flowchart TD
  risiko["Risiko<br/>hoch · mittel · niedrig"]
  anforderung["Anforderung<br/>automatisiert · manuell<br/>oder nicht prüfbar"]
  stufe["Stufe<br/>API · Integration<br/>Browser · manuell"]
  lauf["Lauf<br/>veryops.kintree.eu<br/>nur lesend"]
  gate["Gate, jeder Pull Request<br/>hohes Risiko<br/>nur Chromium"]
  voll["Voller Lauf, manuell<br/>alle Tests<br/>weitere Browser nacheinander"]
  ergebnis["Ergebnis je Test<br/>bekannte Lücken als xfail"]
  kette["Anforderung · Test<br/>Ergebnis · Defect<br/>Evidenz"]
  urteil["Voller Lauf<br/>GO · CONDITIONAL · NO-GO"]

  risiko --> anforderung --> stufe --> lauf
  lauf --> gate --> ergebnis
  lauf --> voll --> ergebnis
  ergebnis --> kette --> urteil
```

Ein Pull-Request-Lauf bleibt `INCOMPLETE`. Er ist keine Freigabe.

## Empfehlung

**CONDITIONAL.** Die geprüften öffentlichen Flüsse bestehen. Vier mittlere
Befunde sind offen. Ein GO setzt voraus, dass diese Punkte geschlossen oder
ausdrücklich akzeptiert sind.

| | |
| --- | --- |
| Funktional | GO, solange ein Lauf keine unerwarteten Fehlschläge zeigt |
| Freigabe | CONDITIONAL wegen DEF-SEC-01, DEF-SEC-02, DEF-PRIV-01, DEF-A11Y-01 |
| Hohes offenes Defect | keines |
| Nicht prüfbar | Rollen und Rechte (kein Login), visuelle Baseline (keine) |

Bekannte Lücken sind als `xfail` markiert. Die Pipeline bleibt dann grün.
Die Freigabe steht davon unabhängig in `reports/release-readiness.html`
nach einem vollen Lauf und in [docs/befunde.md](docs/befunde.md). Ein
Teillauf, darunter der Pull-Request-Gate, liefert keine Freigabe
(`INCOMPLETE`).

## Inhalt

| Thema | Ort |
| --- | --- |
| Strategie, Abdeckung, Freigabe | [docs/01-teststrategie.md](docs/01-teststrategie.md) |
| Risiko | [docs/02-risikoanalyse.md](docs/02-risikoanalyse.md) |
| Stufen und Werkzeuge | [docs/03-testebenen-und-tools.md](docs/03-testebenen-und-tools.md) |
| Traceability | [docs/04-traceability.md](docs/04-traceability.md) |
| Umgebungen und Testdaten | [docs/05-testumgebungen-und-testdaten.md](docs/05-testumgebungen-und-testdaten.md) |
| Reporting | [docs/06-reporting-und-release-readiness.md](docs/06-reporting-und-release-readiness.md) |
| Explorative Session und offene Chartas | [docs/07-exploratives-testen.md](docs/07-exploratives-testen.md) |
| Manuelle Checkliste | [docs/08-manuelle-regression.md](docs/08-manuelle-regression.md) |
| Einsatz von KI, mit Grenzen | [docs/09-ki-im-testing.md](docs/09-ki-im-testing.md) |
| Verzeichnis des Berichts | [docs/10-inhaltsverzeichnis.md](docs/10-inhaltsverzeichnis.md) |
| Grenzen der Prüfung | [docs/11-grenzen.md](docs/11-grenzen.md) |
| Tests ausführen und auswerten | [docs/12-tests-ausfuehren-und-auswerten.md](docs/12-tests-ausfuehren-und-auswerten.md) |
| Befunde | [docs/befunde.md](docs/befunde.md) |

## Regeln für Läufe gegen die öffentliche Seite

Die Prüfung ist lesend.

- Kein Absenden, kein Öffnen von Stripe, kein Login, kein Scanner, keine Last.
- HTTP nur GET, HEAD, OPTIONS, mit Abstand, ein Prozess.
- Playwright bricht POST auf dem Host ab, dazu Stripe und das Analytics-Beacon.
- `robots.txt` erlaubt das Crawlen. Die Suite bleibt klein.
- Kein Zeitplan. Der Volllauf startet nur von Hand.

## Ausführung

Das Tutorial [docs/12-tests-ausfuehren-und-auswerten.md](docs/12-tests-ausfuehren-und-auswerten.md)
führt durch den ersten Lauf und durch die Lesart der Berichte. Die kurzen
Befehle:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.lock
python -m playwright install --with-deps chromium
bash scripts/quality_gate.sh
```

Voller Lauf auf Chromium, inklusive axe und Freigabe (`QA_RUN_SCOPE=full`):

```bash
QA_RUN_SCOPE=full pytest tests/unit tests/api tests/integration tests/e2e tests/a11y \
  -m "not quarantine" --browser chromium \
  --html=reports/pytest-full.html --self-contained-html
```

Weitere Browser, nacheinander und nur der Smoke:

```bash
pytest tests/e2e -m "e2e and smoke" --browser firefox
pytest tests/e2e -m "e2e and smoke" --browser webkit
pytest tests/e2e -m "e2e and smoke" --browser chromium --device "Pixel 7"
pytest tests/e2e -m "e2e and smoke" --browser webkit --device "iPhone 15"
```

Eine andere Basis-URL, sobald sie existiert:

```bash
BASE_URL=https://staging.example.test QA_RUN_SCOPE=full pytest
```

`TEST_ENV=staging` liest die Platzhalter-URL aus `config/environments.yml`.
Die Profile `staging` und `local` sind nicht provisioniert.

## CI

- **Quality gate** auf Pull Requests und auf `main`: ruff, das Jest-Beispiel,
  Unit-Tests, die Hochrisiko-Teilmenge auf Chromium. Berichte als Artifact.
- **Full run** nur über *Run workflow*: ein Chromium-Lauf mit API, E2E und
  axe, danach Firefox, WebKit, Pixel 7 und iPhone 15 nacheinander
  (`max-parallel: 1`). GitHub Pages nur, wenn `publish_pages` gesetzt ist.
- **CircleCI** (`.circleci/config.yml`) beschreibt denselben Gate. Der
  Volllauf dort hängt am Parameter `run_full` und startet nicht von selbst.

## Befunde, kurz

Ausführlich in [docs/befunde.md](docs/befunde.md).

- **DEF-SEC-01** (mittel). Die HTML-Seiten senden kein HSTS, kein CSP,
  kein `X-Content-Type-Options` und keine Referrer-Policy.
- **DEF-SEC-02** (mittel). `GET /api` leitet auf `http://…/api/` um und
  erst von dort zurück auf HTTPS. Der Körper ist ein JSON-404.
- **DEF-PRIV-01** (mittel). Ein Cloudflare-Web-Analytics-Beacon wird
  ausgeliefert. Die Datenschutzerklärung nennt keine Analysewerkzeuge.
  Das CDN selbst ist offengelegt.
- **DEF-A11Y-01** (mittel). Der Sprachschalter zeigt „EN“ oder „DE“. Der
  barrierefreie Name lautet „Switch to English“ oder „Auf Deutsch wechseln“.
  axe wertet das auf jeder geprüften Seite als serious.
- **DEF-LINK-01** (niedrig). Verschleierte E-Mail-Links antworten ohne
  Skript mit 404. `mailto:veryops@kintree.eu` steht daneben.

## Aufbau

```text
requirements/catalog.yml     Anforderungen
defects/register.yml         offene Befunde
tests/api                    HTTP, TLS, Negativprobe
tests/integration            Sitemap und interne Links
tests/e2e                    Browser, Formular ohne Absenden, Fehler
tests/a11y                   axe-core
tests/unit                   Urteil, Katalog, Heuristik, ohne Netz
qa_portfolio/reporting       Matrix und Freigabe
qa_portfolio/ai_review       Heuristik und Prompt-Vorlagen
frontend/report-summary      Anzeige einer bereits getroffenen Empfehlung
docs/                        Bericht auf Deutsch
```
