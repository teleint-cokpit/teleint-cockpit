[Guide](../README.md) › [Artikel](README.md) › Zuordnung

# Zuordnung

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/artikel/zuordnung-dunkel.png"><img src="../bilder/artikel/zuordnung.png" alt="Menü „Artikel“, Seite „Artikel-Zuordnung“ mit Statusfilter (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Menü „Artikel“, Seite „Artikel-Zuordnung“ mit Statusfilter (erfundene Daten einer Beispielfirma)*

Die Seite **Zuordnung** (Titel „Artikel-Zuordnung“) beantwortet eine Frage: Welcher Artikel auf dem Marktplatz ist welcher Artikel deiner Warenwirtschaft? teleint sucht zuerst über die EAN, sonst über die SKU. Die SKU auf dem Marktplatz muss dazu dem Code in der Warenwirtschaft gleichen. Was so nicht passt, ordnest du hier zu. In der Warenwirtschaft ändert sich dabei nichts.

Fehlt eine Zuordnung, weist dich teleint darauf hin. Im Wasserfall im Cockpit steht dann bei „Artikel nicht zugeordnet“ der Link **Zuordnung ›**.

## Die Tabelle

Du wählst den Amazon-Kanal oder den Etsy-Kanal. Der Zähler zeigt „x von y passen“, dazu offene, mehrdeutige und Eltern-Artikel. Darunter steht, wann Amazon und die Warenwirtschaft zuletzt geladen wurden. Sind alle Zeilen in Ordnung, steht dort „Alle n passen“. Neue Artikel prüft teleint bei jedem **⟳ Aktualisieren**.

- **Reiter:** Alle, und „Geändert, nicht gesendet“ für gespeicherte Änderungen, die noch nicht bei Amazon sind.
- **Filter Status:** Alle, passt, offen, mehrdeutig, nicht passend, Vaterartikel.
- **Suche:** Name, SKU oder EAN.
- **Spalten:** Bild, Artikel auf dem Marktplatz, Artikel der Warenwirtschaft, Status und Bestand.

Der Status zeigt, wie der Treffer entstand: „über EAN“, „über SKU = Code“ oder „von Hand“. Bei Etsy siehst du die Etsy-Menge neben dem Odoo-Lagerbestand.

## Was die Status bedeuten

- **passt:** Für die Zeile gibt es einen Artikel in der Warenwirtschaft.
- **offen:** Es wurde nichts gefunden. In der Zeile steht „nichts gefunden“.
- **mehrdeutig:** Die EAN oder der Code steht bei mehreren Artikeln. Es steht zum Beispiel „2 Artikel mit dieser EAN“. Du wählst von Hand einen davon.
- **nicht passend:** Sammelfilter für alles, was nicht passt und kein Vaterartikel ist.
- **Vaterartikel:** Ein Hauptartikel mit Varianten. Er selbst wird nicht verkauft und braucht keine Zuordnung. Zugeordnet werden die Varianten darunter.

Hat ein Hauptartikel eine Variante, die nicht passt, klappt seine Gruppe von selbst auf. Hinter dem Hauptartikel steht dann zum Beispiel „1 offen“ oder „2 von 3 passen“.

Zur Spalte Bestand: FBA sind die Stück im Amazon-Lager, Odoo die Stück in deiner Warenwirtschaft. Beim Hauptartikel steht grau die Summe der Varianten. Ein „–“ heißt: nicht bei FBA oder noch nicht zugeordnet.

## Von Hand zuordnen

1. Klicke in der Zeile auf **Zuordnen** oder **Ändern**.
2. Suche den Artikel mit „Artikel suchen (Name oder Code)“.
3. Trage bei „Menge je Verkauf“ ein, wie viele Stück in einer Packung stecken, zum Beispiel 2 beim Doppelpack.
4. Klicke auf **Speichern**.

Hat teleint einen Vorschlag, reicht ein Klick auf **Zuordnen**. Bei mehrdeutiger EAN oder mehrdeutigem Code stehen nur die passenden Kandidaten zur Wahl. Bei einem mehrdeutigen Code erklärt teleint, dass er in der Warenwirtschaft bei mehreren Artikeln steht, zum Beispiel weil Groß- und Kleinschreibung oder Leerzeichen am Rand verschieden sind. Auch eine automatisch gefundene Zuordnung kannst du korrigieren. Das gilt für jede zugeordnete Zeile.

Ist ein Artikel schon einer anderen Zeile zugeordnet, steht in der Auswahl „Schon zugeordnet“ mit dem Namen der Zeile. So siehst du, bevor du speicherst, ob du ihn doppelt vergibst.

## SKUs ohne Artikel

Der Block „n SKUs ohne zugeordneten Artikel“ sammelt alle SKUs aus Abrechnungen und Bestellungen ohne Treffer. Jede Zeile zeigt, woher sie kommt: „aus Abrechnung“ oder „aus Bestellung“. Dazu gibt es einen Vorschlag:

- „SKU = Code“: Die SKU gleicht einem Code in der Warenwirtschaft.
- „ähnlicher Code – bitte prüfen“: Der Code ist ähnlich, aber nicht gleich. Sieh genau hin.
- „Passt zu mehreren Artikeln – von Hand wählen“.
- „Kein Vorschlag – von Hand zuordnen“.

Du nimmst den Vorschlag mit **Übernehmen**, wählst **Von Hand** oder klickst **Alle sicheren Vorschläge übernehmen (n)**. Vorher fragt teleint nach, denn es werden n Zuordnungen bei uns gespeichert. Nichts geht an Amazon oder die Warenwirtschaft. Ist ein Vorschlag inzwischen nicht mehr sicher, steht dort „Kein sicherer Vorschlag mehr, nichts gespeichert“. Dann ordnest du von Hand zu. Ab 20 Zeilen zeigt der Block erst einen Teil. Mit **Alle n zeigen** siehst du den Rest. Aus Abrechnungen und Bestellungen führt der Link **Zur Zuordnung ›** direkt hierher.

Bei Etsy holst du die Artikel vorher mit **Artikel von Etsy holen**. Das liest nur. Bei Etsy ändert sich nichts. **⟳ Aktualisieren** rechnet die Tabelle neu.

## Ein Beispiel aus dem Alltag

Das ist ein erfundenes Beispiel. Eine Beispielfirma verkauft Tee im Doppelpack auf Amazon. Die Marktplatz-SKU lautet „TEE-2ER“, in der Warenwirtschaft gibt es nur den Einzelartikel „TEE-1“ mit einer anderen EAN. teleint findet keinen Treffer, die Zeile steht auf „offen“.

Die Händlerin klickt auf **Zuordnen**, sucht „TEE“ und wählt den Einzelartikel. Bei „Menge je Verkauf“ trägt sie 2 ein, denn im Doppelpack stecken zwei Stück. Nach **Speichern** steht in der Zeile „von Hand“.

## Das kann schiefgehen

- Du findest den Artikel nicht. Die Suche arbeitet mit Name oder Code. Probiere einen kürzeren Suchbegriff. Erscheint „Kein passender Artikel gefunden“, suche nach Name oder Code.
- Du bekommst „Diesen Artikel gibt es in der Warenwirtschaft nicht“. Such den Artikel noch einmal und wähle ihn neu aus.
- Du bekommst „Bitte einen der Artikel mit dieser EAN wählen“. Bei einer mehrdeutigen EAN darfst du nur unter den genannten Artikeln wählen.
- Die Menge je Verkauf ist falsch. Klicke auf **Ändern** und korrigiere sie.

## Häufige Fragen

**Schreibt die Zuordnung etwas nach Amazon oder in Odoo?**
Nein. teleint merkt sie sich nur bei sich.

**Warum gibt es noch eine alte Seite „SKU-Zuordnung“?**
Sie bleibt über den Link „Alte Seite SKU-Zuordnung ansehen“ erreichbar.

**Muss ich Hauptartikel zuordnen?**
Nein. Zugeordnet werden die Varianten darunter.

**Wie viele Zeilen zeigt die Tabelle?**
Ab 100 Zeilen blätterst du mit **Weiter** und **Zurück**.

## So hilft dir die KI

Schreib in den Chat: „Welche SKUs haben noch keinen Artikel?“ Die KI zeigt dir SKUs von Amazon und Etsy mit Artikel, Menge und Vorschlägen. Änderungen legt sie als Vorschau ab.

## Weiterlesen

- [Artikel-Übersicht](../artikel/uebersicht.md)
- [Liste und Filter](../bestellungen/liste-und-filter.md)
- [Werkzeuge der KI](../ki/werkzeuge.md)

---

‹ [Artikel-Übersicht](uebersicht.md) · [Amazon-Angebote](amazon-angebote.md) ›
