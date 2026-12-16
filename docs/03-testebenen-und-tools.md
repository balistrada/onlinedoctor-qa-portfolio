# Testebenen und Werkzeuge

## Pyramide

```text
        explorativ / manuelle Checkliste
      wenige Browserflüsse (Chromium voll, andere Browser nur Smoke)
    Integrationsprüfungen (Sitemap, interne Links)
  viele API- und Vertragsprüfungen (Status, Header, TLS, JSON-LD)
```

Ein toter Status, ein falscher Redirect oder ein JSON-Körper ohne Secrets
braucht keinen Browser. Der Browser kommt dazu, wo Sichtbarkeit, Klick und
clientseitige Validierung die Aussage sind. Explorativ bleibt, was ein
Skript schlecht entscheidet: ob ein Satz in der Datenschutzerklärung zur
Technik passt, ob der Fokus sinnvoll wandert, ob ein Preis verständlich ist.

## pytest

Die Suite ist in pytest geschrieben. Marker tragen die Traceability:
Risiko, Stufe und `REQ-…` hängen am Test, nicht in einer zweiten Tabelle,
die beim nächsten Lauf veraltet. `pytest-rerunfailures` wiederholt einen
Fehlschlag einmal. Bleibt er rot, gilt er bis zum Beleg nicht als
Umgebung. Bekannter Umgebungslärm erhält `quarantine` und ist aus dem Gate
ausgenommen. Der Marker ist vorgesehen. In diesem Stand ist kein Test
darunter eingeordnet.

## Playwright für Python

Dieselben Tests laufen auf Chromium, Firefox und WebKit.
`--device "Pixel 7"` und `--device "iPhone 15"` sind die mobilen Profile,
keine kopierten Tests.

Der Volllauf setzt `max-parallel: 1`. Parallele Browser gegen die
Produktion würden die Seite unnötig belasten und Fehler erzeugen, die wie
Produktfehler aussehen.

## axe-core

`axe-playwright-python` führt axe auf der geladenen Seite aus. Critical
und serious sind die automatische Schwelle. Moderate Funde sind ein Hinweis
für die Charta und kein roter Build: sie betreffen oft Kontrast in
dekorativen Flächen und sind ohne Kontext leicht falsch positiv. Tastatur
und Zoom bleiben manuell (`REQ-A11Y-02`).

## CircleCI neben GitHub Actions

`.circleci/config.yml` beschreibt denselben Gate und, nur wenn der
Pipeline-Parameter `run_full` wahr ist, den seriellen Volllauf. Ein Cron
ist nicht vorgesehen. GitHub Actions ist der Workflow, der auf diesem
Repository ausgeführt wird. Die CircleCI-Datei ist die zweite Beschreibung
derselben Stufen.

## Anzeige der Empfehlung (React, Jest)

`frontend/report-summary/` rendert eine bereits getroffene Empfehlung. Die
Komponente ist nicht Teil der Website und trifft keine Entscheidung. Die
Entscheidung fällt in Python. Die Oberfläche ist klein gehalten und nur
geprüft, soweit sie die Empfehlung anzeigt.

## Nicht verwendet

- Kein zweites Browser-Werkzeug neben Playwright.
- Keine Cloud-Konten und keine Gerätefarm. Eine Farm würde die Produktion
  von vielen Adressen gleichzeitig treffen.
- Keine Allure-CLI im Gate. `allure-pytest` schreibt Rohdaten nach
  `reports/allure-results`. Die HTML-Anzeige setzt die Allure-CLI voraus,
  die auf dem Runner nicht installiert ist. pytest-html und JUnit sind
  ohne Zusatzwerkzeug lesbar.
- Kein visuelles Regressionstool, solange keine Baseline existiert.

## Fehlschlag: Produkt oder Umgebung

| Zeichen | Eher | Reaktion |
| --- | --- | --- |
| Timeout, DNS, TLS-Handshake, einmaliges 502 oder 503 am Rand | Umgebung | ein Wiederholversuch, danach rot lassen |
| Dieselbe Assertion, zweimal, auf einem Status oder einem Text, den die Seite selbst liefert | Produkt oder Test | nicht wiederholen, Defect oder Test nachziehen |
| Text geändert, Selektor hängt am Satz | brüchiger Test | Selektor an die Rolle oder an die JSON-Texte der Seite hängen |
| xfail wird xpass | die Lücke ist geschlossen | xfail entfernen |

Der Angebotstest liest die Fehlermeldungen aus `#quote-strings` auf der
Seite. Ändert sich der Satz, bleibt der Test bestanden, solange der Handler
denselben Satz zeigt.
