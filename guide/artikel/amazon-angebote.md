[Guide](../README.md) › [Artikel](README.md) › Amazon-Angebote

# Amazon-Angebote

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/artikel/amazon-angebote-dunkel.png"><img src="../bilder/artikel/amazon-angebote.png" alt="Reiter „Entwürfe“ mit einem Amazon-Entwurf und dem Zähler der Pflichtfelder (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Reiter „Entwürfe“ mit einem Amazon-Entwurf und dem Zähler der Pflichtfelder (erfundene Daten einer Beispielfirma)*

Auf der Seite **Artikel** hat jedes Amazon-Angebot einen Reiter je Land. Dort siehst du Produktinfo, Angebot, Preis, Bestand (FBA und Odoo), Bilder, Beschreibung, Stichpunkte, Maße, Gewicht und die Zuordnung zu Odoo. Mit **Alle Felder neu holen** und **<Land> von Amazon holen** liest teleint die Felder frisch. Das ist nur lesen.

## Was du im Angebot siehst

Die Länder des Kanals stehen als Reiter. Ein gestrichelter Reiter heißt: Das Land ist noch nicht abgeholt. teleint holt es beim nächsten „Artikel laden“ unter **Marktplätze**, weil das Land am Kanal angekreuzt ist. Bei Amazon ändert sich dabei nichts. Steht dort „In <Land> nicht angeboten“, war die SKU beim letzten Laden bei Amazon in diesem Land nicht dabei. Gibt es den Artikel dort wirklich nicht, steht „Bei Amazon <Land> gibt es diesen Artikel nicht“.

Beim Bestand siehst du, wie du ausliefern lässt. Bei FBA steht „Stück bei Amazon“. Der Bestand kommt von Amazon und gilt für alle Länder. Bei Eigenversand steht „Stück · du versendest“. Die Versandkosten liefert Amazon nicht mit. Was du hier einträgst, ist deine eigene Angabe.

Hat ein Artikel Varianten, gibt es einen Hauptartikel. Bilder des Hauptartikels, Titel, Marke, Stichpunkte, Beschreibung und Kategorie gelten für alle Varianten. Der Hauptartikel selbst wird nicht verkauft und braucht keine Zuordnung. Ein Klick auf eine Variante öffnet sie.

## Angebot ändern

Im Bearbeiten-Fenster änderst du Titel, Beschreibung, Stichpunkte, Preis je Variante und Land sowie die Menge je Variante. Die Menge gilt nur bei Eigenversand. Bei FBA zählt Amazon. Versandkosten sind eine eigene Angabe und bleiben in teleint. Bilder, Kategorie und Maße kannst du dort nur ansehen.

- Geänderte Felder sind orange markiert: „geändert, noch nicht gesendet“. Mit „zurücksetzen“ nimmst du eine Änderung zurück.
- **Speichern** speichert nur in teleint. Am Rand steht dann „gespeichert in Teleint, bei Amazon noch alt“.
- **An Amazon senden** zeigt erst die Übersicht „Das ändert sich bei Amazon“, mit „vorher“ und „nachher“. Über „← zurück zum Bearbeiten“ kommst du zurück.
- Pro Feld siehst du das Ergebnis: übernommen, abgelehnt (mit Amazons Meldung) oder unklar. Eine Ablehnung hält weitere Änderungen dieses Artikels an.

Du bearbeitest immer nur das Land des Reiters. Andere Länder bleiben, wie sie sind. Amazon übernimmt Änderungen meist in wenigen Minuten, manchmal dauert es länger.

Senden geht nur, wenn der Schalter „Geänderte Artikel an Amazon senden“ für den Shop an ist. Ist er aus, kannst du trotzdem ändern und speichern. Die Änderungen warten dann, bis das Senden freigegeben ist.

### Diese Eingaben prüft teleint

- Der Titel braucht mindestens ein Zeichen. Der Zähler zeigt „n / Höchstzahl Zeichen“.
- Eine leere Beschreibung wird nicht an Amazon gesendet.
- Es gibt höchstens fünf Stichpunkte.
- Der Preis muss über 0 liegen.
- Die Menge ist eine ganze Zahl ab 0.
- Bei den Versandkosten genügt ein Betrag ab 0, zum Beispiel 4,90.

Eine abgelehnte Änderung bleibt als „geändert, noch nicht gesendet“ stehen. Mit **Abgelehnte ändern** passt du sie an und sendest noch einmal.

## Kopieren nach …

Mit **Kopieren nach …** legst du einen Entwurf in einem anderen Amazon-Land oder auf einem anderen Marktplatz an. Du wählst die Quelle (Land und Variante) und die Ziele. Je Ziel setzt du den Preis selbst oder nimmst den KI-Vorschlag. teleint übersetzt Titel, Beschreibung und Stichpunkte und füllt Pflichtfelder. Mit **Entwürfe anlegen (n)** entstehen die Entwürfe. Gesendet wird erst, wenn du im Reiter „Entwürfe“ auf „Senden“ klickst.

Der Preisvorschlag ist der Preis des Basislandes plus dein Aufschlag. Ohne Aufschlag gilt der Quellpreis zum EZB-Kurs, aufgerundet auf ,90.

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/artikel/amazon-angebote-2-dunkel.png"><img src="../bilder/artikel/amazon-angebote-2.png" alt="Fenster „Kopieren nach …“: alle Amazon-Länder auf einen Blick, mit Vorschlägen (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Fenster „Kopieren nach …“: alle Amazon-Länder auf einen Blick, mit Vorschlägen (erfundene Daten einer Beispielfirma)*

Zu Pan-EU und EFN gibt es hier keinen Schalter. Es gilt die Einstellung deines Amazon-Kontos.

## Entwürfe prüfen und senden

Im Reiter **Entwürfe (n)** steht jeder Entwurf mit Ziel, Artikel und Sprache, dazu „von KI übersetzt“ oder „noch nicht übersetzt“. Der Zähler „✓ n von m gefüllt“ zeigt die Pflichtfelder. Rot heißt fehlt, gelb heißt bitte prüfen. Nährwerte prüft teleint auf Plausibilität. Wirken sie unstimmig, ist Senden gesperrt. Gesperrt ist es auch bei fehlendem Preis oder fehlendem Produkttyp.

Du kannst im Entwurf alles anpassen: den Titel mit Zähler „n / 200 Zeichen“, die Stichpunkte („n von 5“), die Beschreibung und den Preis. **Speichern** behält deine Änderungen im Entwurf. **Verwerfen** löscht den Entwurf. Den Preis gibst du als Zahl ein, zum Beispiel 16,90. Unter jedem Feld steht der Wert aus dem Quell-Angebot, damit du vergleichen kannst.

Mit **Senden an <Ziel>** geht der Entwurf raus. Bei Erfolg steht dort „An <Ziel> gesendet. Amazon prüft das Angebot jetzt.“ Bei Ablehnung öffnest du **Fehler ansehen ›**.

## Ein Beispiel aus dem Alltag

Das ist ein erfundenes Beispiel. Eine Beispielfirma verkauft ein Gewürz auf Amazon Deutschland für 9,90 €. Sie möchte es in Italien anbieten. Sie öffnet den Artikel, klickt auf **Kopieren nach …** und wählt Italien als Ziel. Als Preisvorschlag zeigt teleint einen Wert aus dem Quellpreis plus Aufschlag, den sie übernimmt. Mit **Entwürfe anlegen (1)** entsteht der Entwurf.

Im Reiter **Entwürfe (1)** steht „von KI übersetzt“. Der Zähler zeigt „✓ 8 von 10 gefüllt“. Zwei Felder sind rot: Herkunftsland und Lagerung. Sie trägt beides ein, speichert und klickt auf **Senden an Italien**.

## Häufige Fragen

**Warum ist „Senden an Amazon“ gesperrt?**
Entweder ist der Schalter „Geänderte Artikel an Amazon senden“ für den Shop aus, oder ein Entwurf hat fehlende Pflichtfelder, keinen Preis oder keinen Produkttyp.

**Kann ich die Menge bei FBA ändern?**
Nein. Bei Versand durch Amazon zählt Amazon den Bestand.

**Gehen meine Versandkosten an Amazon?**
Nein. Sie bleiben nur in teleint.

## So hilft dir die KI

Schreib in den Chat: „Kopiere meine Amazon-Artikel nach Italien.“ Die KI legt übersetzte Entwürfe an, füllt Pflichtfelder und macht erst einen Probelauf. Senden bleibt ein Klick von dir. Den ganzen Ablauf liest du in [Amazon-Artikel in andere Länder kopieren](../ki/amazon-artikel-kopieren-ki.md).

## Weiterlesen

- [Amazon-Artikel in andere Länder kopieren](../ki/amazon-artikel-kopieren-ki.md)
- [Preise und Texte](../artikel/preise-und-texte.md)
- [Änderungen: Vorschau und Ja](../ki/aenderungen.md)

---

‹ [Zuordnung](zuordnung.md) · [Preise und Texte](preise-und-texte.md) ›
