[Guide](../README.md) › [KI](README.md) › teleint Cockpit KI: deine KI arbeitet in deinem Shop

# teleint Cockpit KI: deine KI arbeitet in deinem Shop

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/ki/teleint-cockpit-ki-dunkel.png"><img src="../bilder/ki/teleint-cockpit-ki.png" alt="Menü „KI“, Reiter „Einstellungen und Rechte“ mit Stufen je Bereich (erfundene Daten)" width="100%"></picture>

*Menü „KI“, Reiter „Einstellungen und Rechte“ mit Stufen je Bereich (erfundene Daten)*

Mit teleint Cockpit KI verbindest du deine eigene KI, zum Beispiel dein Claude-Abo, mit deinem Shop. Die KI sieht dann deine Bestellungen, Bestände, Abrechnungen, Artikel und dein Odoo. Sie beantwortet deine Fragen und bereitet Arbeit vor. Was sie ändern darf, bestimmst du selbst, und sie darf nie mehr als du.

## Was die KI für dich erledigt

Du fragst so, wie du einen Mitarbeiter fragen würdest:

- „Was ist heute zu tun?“
- „Welche Fehler gibt es, und was muss ich machen?“
- „Zeig mir Bestellung 302-… mit allen Kosten und der Marge.“
- „Mach die Amazon-Abrechnung für Oktober.“
- „Was fehlt in meiner Buchhaltungs-Einrichtung?“
- „Leg für diesen Auftrag die Rechnung als Entwurf an.“
- „Ändere Preis und Text von Artikel X.“
- „Kopiere meine deutschen Amazon-Artikel nach Italien.“ Wie das genau läuft, steht in [Amazon-Artikel in andere Länder kopieren](../ki/amazon-artikel-kopieren-ki.md).
- „Lies in Odoo nach, warum dieser Auftrag nicht bestätigt ist.“
- „Melde das dem Support.“

Die KI antwortet in deiner Sprache und schickt bei jeder Antwort den direkten Link auf die passende Seite in Cockpit mit. Du musst also nichts suchen, um nachzusehen.

## Vier Stufen: du bestimmst, wie weit die KI geht

Für jeden Bereich, etwa Amazon, Buchhaltung, Artikel oder Versand, wählst du eine Stufe:

1. **Aus:** Die KI sieht diesen Bereich nicht.
2. **Lesen:** Die KI schaut nach und macht Vorschläge. Geändert wird nichts.
3. **Entwurf:** Die KI bereitet Änderungen vor. Du bestätigst sie mit einem Klick in Cockpit.
4. **Ändern:** Die KI führt eine Änderung selbst aus, aber erst nach deinem ausdrücklichen „ja“ im Gespräch.

Die Stufe kannst du jederzeit ändern. Du kannst die KI auch ganz trennen.

## Erst die Vorschau, dann die Änderung

Bevor die KI etwas ändert, legt sie eine Vorschau mit Nummer an. Darin steht Zeile für Zeile, was vorher war und was danach kommt. Erst wenn du zustimmst, wird ausgeführt.

Große Aufträge, zum Beispiel viele Artikel oder ein ganzer Monat, laufen im Hintergrund in einer Warteschlange. Du und die KI seht jederzeit, wie weit sie sind. Ausgeführte Änderungen stehen in einer Liste, und wo es technisch geht, nimmst du sie mit einem Klick zurück. Jeder Zugriff der KI wird protokolliert: wann, was und mit welchem Ergebnis.

## Sicher bei der Buchhaltung

- In Odoo legt die KI Rechnungen und Belege als Entwurf an. Gebucht wird nur, wenn du es erlaubt hast und ausdrücklich „buchen“ sagst.
- Gesperrte Zeiträume bleiben gesperrt. Die KI bucht nie in einen abgeschlossenen Monat.
- Löschen in Odoo gibt es für die KI nicht.
- Kundendaten sieht die KI nur gekürzt.

## Mehrere Firmen

Arbeitest du mit mehreren Firmen, nennt die KI vor jeder Änderung die Firma, in der sie gerade arbeitet. Jeder Aufruf sieht nur die Daten genau dieser einen Firma.

## So schließt du deine KI an

1. In Cockpit im Menü **KI** auf **Verbinden** klicken.
2. Die Verbindung in deinem KI-Programm bestätigen.
3. Für jeden Bereich die Stufe wählen: Aus, Lesen, Entwurf oder Ändern.

Danach fragst du deine KI am besten zuerst: „Was ist heute zu tun?“

## Häufige Fragen

**Brauche ich ein eigenes KI-Abo?**
Ja. Du verbindest deine eigene KI mit Cockpit. Am besten funktioniert heute Claude.

**Kann die KI ohne mich etwas ändern?**
Nein. Auf der Stufe „Lesen“ macht sie nur Vorschläge. Auf „Entwurf“ klickst du selbst in Cockpit. Auf „Ändern“ führt sie erst nach deinem ausdrücklichen „ja“ aus.

**Kann ich eine Änderung rückgängig machen?**
Ausgeführte Änderungen stehen in einer Liste. Wo es technisch möglich ist, nimmst du sie mit einem Klick zurück. Was schon an einen Marktplatz gesendet wurde, lässt sich nicht immer zurückholen. Das steht dann in der Vorschau.

**Bucht die KI in meiner Buchhaltung?**
Nur wenn du das für den Bereich erlaubt hast und ausdrücklich „buchen“ sagst. Sonst legt sie Entwürfe an. In gesperrte Zeiträume bucht sie nie, und löschen kann sie in Odoo nichts.

**Sieht die KI meine Kundendaten?**
Nur gekürzt. Für ihre Arbeit reichen Bestellung, Artikel und Beträge.

**Welche Sprache spricht die KI?**
Deine. Fragst du auf Deutsch, antwortet sie auf Deutsch, fragst du auf Englisch, auf Englisch.

---

‹ [Werkzeuge der KI](werkzeuge.md) · [Amazon-Artikel in andere Länder kopieren](amazon-artikel-kopieren-ki.md) ›
