# KI im Testing

## Grundsatz

Ein Modell kann Entwürfe, Sortierung und Formulierungen liefern. Es erteilt
keine Freigabe und erklärt keine Anforderung für erfüllt, die nicht am
System beobachtet wurde. Für Software mit Nachweispflicht gilt das
unverändert: ein generierter Test ist ein ungeprüftes Dokument, bis ein
Review ihn gegen die Anforderung und gegen eine beobachtete Antwort hält.
Geschwindigkeit ist kein Beleg.

## Review, bevor ein generierter Test in den Gate kommt

1. Jede URL, jedes Feld und jeder Status wurde vorher gelesen oder im
   Browser gesehen. Steht die Aussage nur im Vorschlag, wird sie nicht
   übernommen.
2. Der Test kann nichts schreiben, kaufen, anmelden oder löschen. Im
   Zweifel sperrt die Route.
3. Die Erwartung ist der Soll-Zustand. Der beobachtete Fehlzustand steht
   als `xfail` mit `DEF-…`, nicht als `assert` auf den Fehler.
4. Risiko, Stufe und Anforderungs-ID hängen am Test.
5. Der Test darf ein ernstes Risiko nicht bestehen lassen, nur weil er den
   glücklichen Pfad anfasst.

Die Vorlagen liegen in `qa_portfolio/ai_review/prompts/`:

- `01-testfaelle-aus-anforderung.md`
- `02-review-ki-test.md`
- `03-fehler-triage.md`

## Heuristik ohne Modell

`python -m qa_portfolio.ai_review.heuristic "Text der Änderung"` zählt
Schlüsselwörter und schlägt hoch, mittel oder niedrig vor. „Stripe“ und
„Datenschutz“ ziehen nach oben, „Sitemap“ nach mittel. Ein leerer Text
bleibt niedrig, mit dem Hinweis, dass kein Signal vorliegt. Die Heuristik
schreibt nicht in den Katalog. Sie sortiert eine neue Zeile vor. Die
Tests stehen in `tests/unit/test_heuristic.py`.

Ein Sprachmodell wird dafür nicht aufgerufen. Ein Netzaufruf wäre eine
weitere Abhängigkeit im Gate, und die Antwort wäre nicht stabiler als die
Wortliste.

## Einsatz in dieser Suite

Ein Coding-Agent war an der Erstellung der Suite beteiligt. Übernommen
wurde, was gegen die beobachtete Antwort der Seite hält:

- Seiten, Sitemap, `robots.txt`, `llms.txt`, das Angebotsskript und die
  Header wurden gelesen, bevor eine Erwartung im Code stand.
- Pfade, die nicht existieren, sind N/A oder eine feste Negativprobe.
  Dashboards wurden nicht ergänzt.
- Bekannte Lücken sind Defects mit xfail, nicht als Soll festgeschrieben.
- Die Grenzen (kein POST, kein Stripe, kein Login) stehen im Client und
  in der Playwright-Route.
- Die automatisierten Tests sind gegen die öffentliche Seite gelaufen.
  Ein roter Test wurde korrigiert, wenn die Erwartung falsch war, oder als
  Defect belassen.

## Grenzen

- Ein Modell erzeugt Selektoren, die es nicht gesehen hat. Texte, die
  leicht brechen, hängen deshalb an Rollen oder an `#quote-strings`, das
  die Seite selbst ausliefert.
- Ein Modell erklärt einen Fehlschlag leicht zur Umgebung. Die
  Triage-Vorlage verlangt Indizien aus dem Auszug und einen nächsten
  Schritt, keine ergänzte Logzeile.
- Der Satz, ein Modell habe die Tests geschrieben, ist kein
  Verifikationsnachweis. Der Nachweis ist die Matrix: Anforderung, Test,
  Ergebnis, Defect, Evidenz, und eine Person, die das Urteil trägt.
- Die Heuristik sieht Risiken nicht, deren Wortlaut nicht in der Liste
  steht. Ein stiller Datenfluss mit unauffälligem Namen bleibt unsichtbar.
  Die Matrix in `docs/02-risikoanalyse.md` ist deshalb begründet und nicht
  aus der Wortliste erzeugt.
