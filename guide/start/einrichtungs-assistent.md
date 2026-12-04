[Guide](../README.md) › [Erste Schritte](README.md) › Einrichtungs-Assistent: fünf Fragen, dann die Aufgabenliste

# Einrichtungs-Assistent: fünf Fragen, dann die Aufgabenliste

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/start/einrichtungs-assistent-dunkel.png"><img src="../bilder/start/einrichtungs-assistent.png" alt="Das Fenster „Teleint einrichten“ im Cockpit mit der Frage zum Sitzland, erfundene Daten einer Beispielfirma" width="100%"></picture>

*Das Fenster „Teleint einrichten“ im Cockpit mit der Frage zum Sitzland, erfundene Daten einer Beispielfirma*

Wenn du teleint zum ersten Mal öffnest, musst du nicht wissen, wo du anfangen sollst. Im Cockpit erscheint das Fenster **Teleint einrichten**. Es stellt dir fünf Fragen. Aus deinen Antworten baut teleint eine Liste mit den Schritten, die für dich nötig sind.

## Die fünf Fragen

1. **Nutzt du Odoo für Warenwirtschaft und Buchhaltung?** Du kannst Ja, Nein oder Später wählen.
2. **Wo sitzt dein Unternehmen?** Hier wählst du das Land.
3. **Hast du Lager in anderen Ländern, für die du dort Steuern zahlst?**
4. Diese Frage kommt nur, wenn du bei Frage 3 mit Ja geantwortet hast. Bei Ja fragt teleint, in welchen Ländern.
5. **Wo verkaufst du?** Zur Auswahl stehen Amazon, TikTok, Etsy, eBay und Shopify.

Antworte so, wie es heute bei dir ist. Du musst nichts nachrechnen. Wenn du dir bei Odoo noch nicht sicher bist, wähle **Später**.

### Was die Fragen bedeuten

Zu jeder Frage steht im Fenster ein kurzer Hilfetext. Hier die Erklärung dazu:

- Frage 1: Bei **Nein** oder **Später** fallen die Odoo-Schritte weg. Du kannst das jederzeit ändern.
- Frage 2: Gemeint ist das Land, in dem deine Firma eingetragen ist.
- Frage 3: Ein Beispiel dafür ist ein Amazon-Lager in Deutschland mit eigener deutscher Steuernummer (USt-IdNr.). Mehrere Länder sind möglich. Du wählst sie über Knöpfe wie DE, PL, CZ, IT, FR und ES. Mit **＋ anderes Land** holst du dir ein weiteres Land.
- Frage 4: Hier sagst du, welche Artikel in diesem Lager liegen. Du wählst zwischen „Alle Artikel, die Amazon für mich versendet“, „Nur bestimmte Artikel – ich wähle sie aus“ und „Weiß ich noch nicht“. Nur diese Artikel zahlen im Lagerland Steuer. Alle anderen Verkäufe ins Ausland laufen über OSS. Dabei gilt die Steuer des Käuferlandes, gemeldet im Land deiner Firma.
- Frage 5: Für jeden Marktplatz, den du anhakst, kommt ein eigener Schritt in die Liste.

Unten im Fenster steht der Hinweis, dass Frage 4 nur bei Ja zu Frage 3 erscheint und dass du die Antworten später ändern kannst.

## Was bei Frage 5 wichtig ist

Wähle die Marktplätze, auf denen du verkaufst. Deine Antworten bestimmen, welche Schritte in der Liste stehen. Shopify ist im Assistenten wählbar. eBay wird von teleint gelesen.

## Nach den Fragen: Weiter zu den Aufgaben

Am Ende klickst du auf **Weiter zu den Aufgaben**. Du bekommst eine Liste. Jeder Schritt hat einen Link. Ein Klick bringt dich direkt auf die Seite, auf der du ihn erledigst.

Fehlt eine Antwort, bleibst du bei den Fragen. Dann steht dort „Bitte zuerst Frage … beantworten.“

### Die Schritte in der Liste

Je nach Antworten stehen diese Schritte in der Liste:

| Schritt | Was du tust | Wo du ihn erledigst |
| --- | --- | --- |
| Odoo verbinden | Adresse, Datenbank und API-Schlüssel aus Odoo eintragen | Verbindungen |
| Firma und Journale | Firma und Journale aus Odoo laden und auswählen | Buchhaltung, Schritte |
| Konten und Steuern | Für jeden Fall ein Konto und eine Steuer wählen | Buchhaltung, Schritte |
| Marktplätze verbinden | Wo du verkaufst, einmal verbinden | Verbindungen |
| Gebühren zuordnen | Jeder Gebühr der Marktplätze ein Konto geben | Buchhaltung, Schritte |
| Lager & Steuer | Steuer des Lagerlands für die Artikel dort wählen | Odoo-Verbindung, Lager & Steuer |
| Probe | Eine Abrechnung zur Probe ansehen, bevor etwas übergeben wird | Buchhaltung, Schritte |
| Abschluss | Übergabe einschalten, das machst du selbst mit einem Klick | Buchhaltung, Schritte |

Den Schritt **Lager & Steuer** siehst du nur, wenn du bei Frage 3 mit Ja geantwortet hast. Nutzt du kein Odoo, bleibt nur der Schritt **Marktplätze verbinden** übrig. Die anderen entfallen. Die Liste zeigt dann eine Zeile wie „7 Schritte entfallen“. Änderst du Frage 1, kommen sie zurück.

### Wie du den Fortschritt erkennst

Ein Balken zeigt „3 von 7 erledigt“, als Beispiel. Erledigte Schritte haben einen Haken. Der nächste offene Schritt ist grün und hat den Knopf **Jetzt erledigen**. Sind alle Schritte fertig, erscheint „Fertig eingerichtet.“ und ein Knopf **Ausblenden**.

So arbeitest du die Liste ab:

1. Öffne den ersten Schritt über seinen Link.
2. Erledige ihn auf der Seite.
3. Gehe zurück zur Liste und nimm den nächsten.

## Antworten später ändern

In der Liste gibt es den Knopf **Antworten ändern**. Mit **Zuklappen** machst du das Fenster klein, mit **Aufklappen** holst du es wieder. Im zugeklappten Zustand siehst du den Balken und den nächsten Schritt.

## Später nachsehen

Den Stand deiner Einrichtung zeigt dir auch das Cockpit. Im Bereich „Was ist zu tun? (Handlungsbedarf)“ erscheint zum Beispiel eine Karte, solange die Buchhaltung noch nicht eingerichtet ist. Dort gibt es den Knopf **Buchhaltung einrichten**.

## Ein Beispiel

Eine Beispielfirma sitzt in Österreich, nutzt Odoo und verkauft auf Amazon und Etsy. Sie hat ein Amazon-Lager in Deutschland. Sie antwortet: Frage 1 Ja, Frage 2 Österreich, Frage 3 Ja mit Deutschland, Frage 4 „Alle Artikel, die Amazon für mich versendet“, Frage 5 Amazon und Etsy. Die Liste enthält jetzt alle acht Schritte, auch **Lager & Steuer**. Hätte sie bei Frage 3 mit Nein geantwortet, gäbe es nur sieben Schritte.

## Häufige Fragen

**Muss ich alle Fragen auf einmal beantworten?**
Du kannst das Fenster zuklappen und später weitermachen. Zum Weitergehen brauchst du aber alle nötigen Antworten.

**Was, wenn ich Odoo erst später einführe?**
Wähle **Später**. Danach ändern sich die Schritte, wenn du die Antwort auf Ja stellst.

**Brauche ich die KI für die Einrichtung?**
Nein. Die Liste funktioniert ohne sie. Die KI hilft, wenn du sie verbunden hast.

**Wer darf den Assistenten ändern?**
Die Antworten speichert nur, wer Marktplätze anlegen darf. Sonst bekommst du eine Fehlermeldung.

## So hilft dir die KI

Deine KI kann den Stand der Einrichtung lesen, Schritt für Schritt, mit Hinweis auf das, was fehlt. Schreib ihr: „Wie weit ist meine Einrichtung?“ Sie nennt dir fertige und offene Schritte und den nächsten Schritt. Vorschläge für Firma, Konten und Steuern legt sie als Vorschau an. Du bestätigst sie einzeln oder alle auf einmal.

## Weiterlesen

- [teleint in 5 Minuten](../start/teleint-in-5-minuten.md)
- [Firma einrichten](../einstellungen/firma.md)
- [Odoo verbinden](../warenwirtschaft/odoo-verbinden.md)

---

‹ [teleint in 5 Minuten](teleint-in-5-minuten.md) · [Benutzer und Rollen](benutzer-und-rollen.md) ›
