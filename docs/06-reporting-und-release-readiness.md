# Reporting und Release-Readiness

## Ergebnisse eines Laufs

| Artefakt | Werkzeug | Zweck |
| --- | --- | --- |
| `reports/junit-*.xml` | pytest | CI, CircleCI `store_test_results` |
| `reports/pytest-*.html` | pytest-html | eine Datei, im Browser lesbar, als Artifact |
| `reports/allure-results/` | allure-pytest | Rohdaten, falls später die Allure-CLI HTML erzeugt |
| `reports/results.json` | Session-Hook | Eingabe für Matrix und Freigabe |
| `reports/traceability.md` / `.html` | `qa_portfolio.reporting` | Anforderung bis Evidenz |
| `reports/release-readiness.md` / `.html` | dasselbe | Empfehlung und Gründe |
| `reports/playwright/` | pytest-playwright | Screenshot nur beim Fehlschlag |

Der Gate lädt `reports/` als Artifact hoch, auch wenn der Job fehlschlägt.

## Gewichtung

Hoch zählt 5, mittel 3, niedrig 1. Die gewichtete Pass-Rate ist das
Gewicht der bestandenen Tests, einschließlich xpass, geteilt durch das
Gewicht aller ausgeführten Tests, xfails eingeschlossen. Übersprungene und
nicht gelaufene Tests zählen nicht. Die Rate ist eine Kennzahl, nicht das
Urteil. Ein einzelner hoher Fehlschlag ist NO-GO, auch wenn die Rate hoch
bleibt.

## Urteil

Die Reihenfolge entspricht der Tabelle in der Teststrategie:

1. Unerwarteter Fehlschlag, hoher xfail, im vollen Lauf ein offenes hohes
   Defect oder eine ungedeckte Hochrisiko-Anforderung: **NO-GO**.
2. Sonst, im vollen Lauf, mittleres offenes Defect, mittlerer xfail,
   xfail ohne Defect-ID, xpass oder eine kleinere Deckungslücke:
   **CONDITIONAL**.
3. Voller Lauf ohne diese Punkte: **GO**. Niedrige offene Punkte werden
   genannt und blockieren nicht.
4. Jeder andere Scope ohne NO-GO: **INCOMPLETE**. Der Pull-Request-Gate
   ist ein Signal, keine Freigabe.

`functional_decision` ist NO-GO nur bei unerwarteten Fehlschlägen. Ein
Lauf kann funktional GO und insgesamt CONDITIONAL sein. Das ist der Stand
dieser Website, solange DEF-SEC-01, DEF-SEC-02, DEF-PRIV-01 und DEF-A11Y-01
offen sind.

## Lesart

Die HTML-Empfehlung ist die Fassung für ein Review. Die Gründe sind Sätze.
Screenshots entstehen, wenn ein Browser-Test fehlschlägt. Die Matrix zeigt,
welche Anforderung von welchem Test getragen wird und welcher Defect daran
hängt.

Ein xpass ist kein abgeschlossener Erfolg. Die Lücke ist geschlossen, das
xfail ist zu entfernen. Sonst bleibt der nächste Rückfall unsichtbar.

## Veröffentlichung

Der Volllauf kann die Berichte auf GitHub Pages legen, wenn bei
`workflow_dispatch` die Eingabe `publish_pages` gesetzt ist. Die
Voreinstellung ist aus. Eine Veröffentlichung entsteht nur durch einen
manuell gestarteten Lauf.
