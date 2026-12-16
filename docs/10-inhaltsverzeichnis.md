# Verzeichnis des Berichts

| Thema | Ort | Was dort steht |
| --- | --- | --- |
| Risiko, Abdeckungsziele, Lücken, Freigabe | `docs/01-teststrategie.md`, `docs/02-risikoanalyse.md`, `docs/06-reporting-und-release-readiness.md` | Katalog und `decide()`. Ein voller Lauf liefert GO, CONDITIONAL oder NO-GO |
| Exploratives Testen und manuelle Regression | `docs/07-exploratives-testen.md`, `docs/08-manuelle-regression.md` | Session vom 26. November 2026, Checkliste, offene Chartas |
| API, Integration und E2E in der Pipeline | `tests/api`, `tests/integration`, `tests/e2e`, `.github/workflows/quality-gate.yml` | Pull-Request-Gate: ruff, Jest, Hochrisiko-Teilmenge auf Chromium. Volllauf manuell |
| Umgebungen, Testdaten, Reporting | `docs/05-testumgebungen-und-testdaten.md`, `config/environments.yml`, `tests/data/site.yml` | `BASE_URL` und `TEST_ENV`. Staging ist ein Platzhalter, keine erfundene Umgebung. Berichte: pytest-html, JUnit, Allure-Rohdaten |
| Anforderung, Test, Ergebnis, Defect, Evidenz | `docs/04-traceability.md`, `requirements/catalog.yml`, `defects/register.yml`, `.github/ISSUE_TEMPLATE/defect.md` | Matrix als Markdown und HTML, aus Markern und Laufergebnissen |
| Desktop, Mobil, Berechtigungen, Fehler | `tests/e2e`, `tests/a11y`, `tests/api/test_auth_surface.py`, `tests/e2e/test_error_paths.py` | Chromium, Firefox, WebKit, Pixel 7, iPhone 15. Kein Login: Negativprobe und N/A, kein ergänzter Rollenpfad |
| Python, pytest, Playwright | die Suite | eine Sprache, drei Browser |
| CircleCI | `.circleci/config.yml` | Gate bei jedem Lauf, Volllauf nur mit Parameter `run_full` |
| Anzeige der Empfehlung | `frontend/report-summary/` | lokale Oberfläche, nicht das System under Test |
| KI, mit Grenzen | `docs/09-ki-im-testing.md`, `qa_portfolio/ai_review/` | Review-Liste, Prompt-Vorlagen, Heuristik ohne Modell |
| Infrastruktur hinter der Website | — | nicht im Umfang. Begründung in der Werkzeugwahl |
| Zeitgesteuerte Läufe | beide Workflows, CircleCI | nicht vorgesehen. `tests/unit/test_catalog.py` prüft, dass kein Cron in den Workflow-Dateien steht |
| Tests ausführen und auswerten | `docs/12-tests-ausfuehren-und-auswerten.md` | Tutorial: erster Lauf, Gate, voller Lauf, Lesart von pytest und der Freigabe |

Nicht Bestandteil dieses Berichts sind Abstimmungen mit Produktverantwortung
während der Entwicklung und Prüfungen an einem nicht öffentlichen System.
Der Bericht beschränkt sich auf die öffentliche Fläche von veryops und auf
die Evidenz, die dazu vorliegt: begründetes Risiko, benannte Lücken, Tests
an Anforderungen, Freigabe als Satz.
