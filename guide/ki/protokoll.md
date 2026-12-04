[Guide](../README.md) › [KI](README.md) › KI-Protokoll

# KI-Protokoll

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/ki/protokoll-dunkel.png"><img src="../bilder/ki/protokoll.png" alt="Menü „KI“, Reiter „Protokoll“ mit einer Liste von Aufrufen (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Menü „KI“, Reiter „Protokoll“ mit einer Liste von Aufrufen (erfundene Daten einer Beispielfirma)*

Du willst wissen, was deine KI getan hat? Das Protokoll zeigt es dir. Jeder einzelne Aufruf der KI wird festgehalten, auch reine Lesezugriffe.

## Was im Protokoll steht

Im Menü **KI** findest du den Reiter **Protokoll**. Jede Zeile enthält:

- die Zeit des Aufrufs
- welche KI ihn gemacht hat
- welches Werkzeug sie benutzt hat
- das Ergebnis
- die Größe der Antwort

Die Spalten heißen Zeit, KI, Werkzeug, Ergebnis und Größe. Die Zeit steht bei heutigen und gestrigen Aufrufen als „heute“ oder „gestern“ mit Uhrzeit, bei älteren mit Datum und Uhrzeit. Die Größe zeigt dir in KB oder MB, wie viel Daten die Antwort hatte. Ist noch nichts aufgerufen worden, steht dort „Noch keine Aufrufe.“

## So nutzt du es

1. Öffne **KI** und dann **Protokoll**.
2. Suche die Zeit, zu der du etwas Auffälliges bemerkt hast.
3. Sieh nach, welches Werkzeug aufgerufen wurde und mit welchem Ergebnis.
4. Willst du wissen, was dabei geändert wurde, wechsle in den Reiter **Erledigt**. Dort stehen ausgeführte, zurückgenommene, abgelaufene und verworfene Vorschläge.

### Ein Beispiel aus dem Alltag

Beispiel: Dir fällt auf, dass bei einem Artikel gestern der Einkaufspreis anders war. Du öffnest das Protokoll und suchst die Zeilen von gestern. Dort siehst du, welche KI zu welcher Zeit ein Werkzeug für Preise aufgerufen hat. Dann wechselst du in den Reiter **Erledigt**. Du findest die Änderung mit Nummer, Feld, altem und neuem Wert. Ist der neue Wert falsch, nimmst du die Änderung mit **Zurücknehmen** zurück. Mehr dazu in [Änderungen](../ki/aenderungen.md).

## Protokoll und Änderungen gehören zusammen

Das Protokoll zeigt, was die KI aufgerufen hat. Die Änderungen zeigen, was sich dadurch verändert hat. Mit beiden zusammen kannst du jeden Schritt nachvollziehen. Das ist besonders nützlich, wenn mehrere Personen in einer Firma mit ihrer KI arbeiten. Jede Verbindung hat einen eigenen KI-Namen und einen Benutzer.

## Was du daraus ableiten kannst

- Du erkennst, welche Werkzeuge deine KI oft benutzt.
- Du siehst, ob eine Verbindung noch aktiv ist. Die Liste der Verbindungen zeigt dazu „zuletzt“.
- Hat etwas nicht geklappt, steht im Ergebnis, was passiert ist.

Willst du, dass die KI weniger darf, ändere die Stufe unter [KI-Rechte](../ki/rechte.md). Mit **Trennen** sperrst du sie sofort ganz.

## Grenzen

Jede Firma hat Grenzen für Aufrufe. Höchstens 30 Aufrufe je Minute sind möglich, und dein Abo hat ein Monatskontingent „KI-Anfragen“. Auch diese Aufrufe stehen im Protokoll. Wird die Grenze je Minute überschritten, nennt die KI als Grund „zu viele Aufrufe in kurzer Zeit“. Sie soll dann kurz warten und Abfragen zusammenfassen. Hat die Firma ihre Tagesgrenze erreicht, geht es am nächsten Tag weiter.

## Häufige Fragen

Steht auch drin, wenn die KI nur gelesen hat?
Ja. Jeder einzelne Aufruf wird festgehalten, auch reine Lesezugriffe.

Wo sehe ich, was die KI geändert hat?
Im Reiter **Erledigt**. Dort stehen ausgeführte, zurückgenommene, abgelaufene und verworfene Vorschläge.

Kann ich das Protokoll abschalten?
Nein. Jeder Aufruf wird festgehalten.

## So hilft dir die KI

Frag sie: „Was hast du heute in meiner Firma gemacht?“ Zu jeder Antwort gehört ein Link auf die passende Seite. Das ganze Protokoll findest du aber immer selbst im Menü **KI**.

## Weiterlesen

- [Änderungen der KI](../ki/aenderungen.md)
- [KI-Rechte](../ki/rechte.md)
- [KI verbinden](../ki/verbinden.md)

---

‹ [Eigene Anweisungen für die KI](anweisungen.md) · [Werkzeuge der KI](werkzeuge.md) ›
