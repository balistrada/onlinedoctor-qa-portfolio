# Grenzen der Prüfung

- Gegenstand ist die öffentliche Website veryops: Marketing, Angebot und
  Checkout-Link. Ein nicht öffentliches Produkt ist nicht geprüft.
- Ein Staging-System ist nicht vorhanden. Der Gate trifft die Produktion,
  lesend und klein. In einem laufenden Produkt wäre das die Ausnahme für
  einen dünnen Smoke, nicht der regelmäßige Gate.
- Ein Login ist nicht vorhanden. Authentifizierung und Rechte sind als
  Negativprobe und als N/A dokumentiert. Wo die Seite 404 antwortet, ist
  keine 401 ergänzt worden.
- Eine visuelle Regression fehlt, weil keine Baseline existiert. Ein
  Screenshot-Vergleich gegen Produktion wäre Rauschen.
- axe ist ein Smoke auf fünf Seiten und zwei Wirkstufen. Das ist kein
  WCAG-Audit und kein Ersatz für Tastatur und Zoom.
- Die bekannten mittleren Defects sind xfail. Die Pipeline bleibt grün,
  die Freigabe wird davon CONDITIONAL. Der grüne Haken der Pipeline ist
  nicht die Freigabe. Das Urteil steht im Bericht.
- Allure-HTML wird auf dem Runner nicht erzeugt. Die Rohdaten liegen bei.
  Die lesbare Fassung ist pytest-html zusammen mit den Berichten dieses
  Repositorys.
- CircleCI ist beschrieben und auf diesem Repository nicht angeschlossen.
  Ausgeführt wird GitHub Actions.
- Die React-Komponente prüft die Anzeige einer Empfehlung, die Python
  bereits getroffen hat. Sie prüft veryops nicht.
- Heuristik und Prompt-Vorlagen ersetzen kein Review. Ein Coding-Agent war
  an der Suite beteiligt. Aufgenommen wurde, was gegen die gelesene Seite
  hält.
- Die Seite wurde nicht unter Last gesetzt, nicht gescannt und kein
  Formular wurde abgeschickt. Was nur beim Absenden sichtbar würde — ob
  die Mail ankommt, ob das PDF stimmt, ob Stripe den Betrag annimmt — ist
  ungeprüft. Diese Punkte sind in der Strategie aus dem Scope genommen
  und gelten nicht als abgedeckt.
- Die Risikozahlen sind begründete Urteile, keine Messung. Wird R-PRIV
  auf hoch gesetzt, wird die Freigabe NO-GO. Die Begründung für mittel
  steht in der Risikoanalyse.
