[Guide](../README.md) › [KI](README.md) › Änderungen der KI: Vorschau und Ja

# Änderungen der KI: Vorschau und Ja

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/ki/aenderungen-dunkel.png"><img src="../bilder/ki/aenderungen.png" alt="Menü „KI“, Reiter „Änderungen“ mit einer Vorschau von drei Listenpreisen, alt und neu (erfundene Daten)" width="100%"></picture>

*Menü „KI“, Reiter „Änderungen“ mit einer Vorschau von drei Listenpreisen, alt und neu (erfundene Daten)*

Wenn deine KI etwas ändern soll, läuft es immer gleich ab: erst die Vorschau, dann dein Ja. So bleibt jede Änderung nachvollziehbar.

## Der Ablauf in vier Schritten

1. **Vorbereiten:** Die KI legt eine Vorschau mit Nummer an. Je Zeile siehst du Ziel, Feld, alten und neuen Wert. In Odoo oder beim Marktplatz ist noch nichts passiert. Eine Vorschau gilt standardmäßig 24 Stunden und kann bis zu 2.000 Zeilen haben.
2. **Ausführen:** Das passiert erst nach deinem ausdrücklichen „ja“. Reicht die Stufe, macht es die KI. Sonst klickst du selbst auf **Ausführen**. teleint fragt vorher noch einmal nach.
3. **Zurücknehmen:** Mit **Zurücknehmen** setzt du die Änderung zurück.
4. **Verwerfen:** Gefällt dir eine Vorschau nicht, verwirfst du sie.

### Ein Beispiel Schritt für Schritt

Beispiel mit erfundenen Zahlen: Bei drei Artikeln fehlt das Gewicht in Odoo.

1. Du schreibst deiner KI: „Trag bei den Artikeln A, B und C das Gewicht 0,45 kg ein.“
2. Die KI antwortet mit einer Vorschau und einer Nummer. Du siehst je Artikel das Feld Gewicht, alt „leer“ und neu „0,45“. Sie nennt dir auch, bis wann die Vorschau gilt. Noch ist nichts geändert.
3. Du prüfst die Zeilen und schreibst „ja“.
4. Die KI führt die Änderung aus. Danach liest teleint gegen, ob alles in Odoo angekommen ist.
5. Hast du dich vertan, klickst du bei der Änderung auf **Zurücknehmen**. Die alten Werte kommen zurück.

### Wenn du lieber selbst klickst

Steht die Stufe auf „Lesen“, kann die KI nur Vorschläge ablegen. Sie sagt dir dann, dass du die Änderung im Menü **KI** unter **KI-Änderungsvorschläge** selbst mit **Ausführen** bestätigst. Bei der Stufe „Entwurf“ oder „Ändern“ kannst du es trotzdem selbst klicken. Bei manchen Änderungen darf die KI nie selbst ausführen, etwa beim Listenpreis, beim rückwirkenden Einkaufspreis, beim Senden an Amazon oder beim Auftrag nach Odoo. Dort steht „wartet auf deinen Klick“.

## Was beim Ausführen geschützt ist

teleint schreibt jede Zeile nur, wenn dort noch der alte Wert steht. Hat inzwischen jemand anderes etwas geändert, bleibt die Zeile unberührt und ist mit „geändert seit Vorschau“ markiert. Nach dem Schreiben liest teleint gegen, ob alles angekommen ist.

## Wie lange eine Vorschau gilt

Das legst du im Reiter **Einstellungen und Rechte** bei „Vorschläge gelten“ fest: 24 Stunden, 2, 3 oder 7 Tage. Danach ist die Nummer abgelaufen. Im Reiter steht dann **Neu vorbereiten**. Das legt den Vorschlag mit neuer Nummer und dem heutigen Stand wieder an. Zeilen, die sich seitdem geändert haben, sind orange markiert mit dem Hinweis „seitdem geändert“.

## Wo du das siehst

Im Menü **KI** gibt es diese Reiter:

- **Änderungen:** offene Vorschläge mit Nummer, Bereich, Was, Zeilen und Stand. Aufgeklappt siehst du alt und neu je Zeile, dazu einen Link nach Odoo. Bei Einrichtungs-Vorschlägen gibt es **alle übernehmen**.
- **Erledigt:** ausgeführte, zurückgenommene, abgelaufene und verworfene Vorschläge.
- **Warteschlange:** große Aufträge im Hintergrund, mit Platz und Restzeit. Das gilt ab 30 Artikeln. In der Liste steht auch, was abgebrochen wurde, mit Grund.

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/ki/aenderungen-2-dunkel.png"><img src="../bilder/ki/aenderungen-2.png" alt="Reiter „KI-Änderungsvorschläge“: jede Änderung mit Feld, Alt und Neu, dazu Ausführen und Verwerfen (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Reiter „KI-Änderungsvorschläge“: jede Änderung mit Feld, Alt und Neu, dazu Ausführen und Verwerfen (erfundene Daten einer Beispielfirma)*

### Die Stände einer Änderung

Eine Änderung hat einen dieser Stände: vorbereitet, läuft, ausgeführt, teilweise ausgeführt, Fehler, abgelaufen, zurückgenommen oder verworfen. Bei „Teilweise ausgeführt“ sind einzelne Zeilen nicht geschrieben worden, zum Beispiel weil sie sich seit der Vorschau geändert haben. Bei großen Aufträgen steht in der Warteschlange zum Beispiel „läuft 12/40“ mit der Restzeit.

## Was sich zurücknehmen lässt

Zurücknehmen kannst du zum Beispiel:

- Versandsätze
- Amazon-Texte, Preise und Felder
- Etsy-Texte und -Preise
- Preise und Artikeldaten in Odoo
- Zuordnungen von SKUs
- Regeln und die Einrichtung
- eine angelegte Kopie, solange sie nicht gesendet ist

Zurückgesetzt werden nur Zeilen, die noch den neuen Wert haben.

Nicht zurücknehmen lassen sich zum Beispiel ein Auftrag in Odoo, Rechnungsentwürfe, Buchungen, Sendungsnummern und alles, was schon an Amazon gesendet wurde. Korrigiere solche Dinge in Odoo oder beim Marktplatz. Das steht auch in der Vorschau.

## Typische Fehler und was du tust

- „Diese Änderungsnummer gibt es nicht“: Prüfe die Nummer. Die KI zeigt dir die letzten Änderungen der Verbindung.
- „Die Nummer ist abgelaufen. Bitte neu vorbereiten.“: Nimm **Neu vorbereiten** oder bitte die KI, die Vorschau neu anzulegen.
- „Zu viele Zeilen“: Teile die Änderung in kleinere Vorschläge auf.
- „Wert nach dem Schreiben nicht übernommen“: Die Zeile wurde geschrieben, der Wert ist danach aber nicht übernommen worden. Prüfe sie in Odoo oder beim Marktplatz.

## Häufige Fragen

Ändert die KI etwas, wenn ich nur „Vorschau“ sage?
Nein. Eine Vorschau ändert nichts. Geschrieben wird erst nach deinem „ja“ oder deinem Klick.

Kann ich eine Vorschau später noch ausführen?
Ja, solange sie gültig ist. Danach legst du sie mit **Neu vorbereiten** neu an.

Was ist, wenn jemand dieselbe Zeile inzwischen geändert hat?
Dann bleibt die Zeile unberührt und ist mit „geändert seit Vorschau“ markiert.

Wo sehe ich, was die KI geändert hat?
Im Reiter **Erledigt** und im [Protokoll](../ki/protokoll.md).

## So hilft dir die KI

Sag ihr: „Ändere die Listenpreise der Artikel A, B und C um 5 Prozent.“ Die KI legt die Vorschau an und nennt dir die Nummer. Du prüfst alt und neu und antwortest „ja“ oder klickst in teleint auf **Ausführen**.

## Weiterlesen

- [KI-Rechte](../ki/rechte.md)
- [Protokoll](../ki/protokoll.md)
- [Werkzeuge der KI](../ki/werkzeuge.md)

---

‹ [KI-Rechte](rechte.md) · [Der Knopf „✦ KI fragen“](ki-fragen.md) ›
