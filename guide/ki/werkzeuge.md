[Guide](../README.md) › [KI](README.md) › Werkzeuge der KI

# Werkzeuge der KI

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/ki/werkzeuge-dunkel.png"><img src="../bilder/ki/werkzeuge.png" alt="Eine KI-Antwort im Chat mit Link ins Cockpit und einer Vorschau-Nummer (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Eine KI-Antwort im Chat mit Link ins Cockpit und einer Vorschau-Nummer (erfundene Daten einer Beispielfirma)*

Deine KI arbeitet in teleint mit 78 Werkzeugen. Jedes davon hat teleint vorher getestet. Auf Odoo und deine Marktplätze greift die KI nie direkt zu. Sie arbeitet nur über diese Werkzeuge.

## Drei Arten von Werkzeugen

- **Ansehen:** Die KI liest nur.
- **Vorbereiten:** Die KI legt eine Vorschau mit Nummer ab. Es wird noch nichts geschrieben.
- **Ändern:** Die KI schreibt, aber nur nach deinem „ja“ und wenn die Stufe reicht.

Ob die KI ein Werkzeug nutzen darf, hängt von der Stufe des Bereichs ab. Mehr dazu in [KI-Rechte](../ki/rechte.md).

## Was die KI nach Bereich kann

**Einrichtung und Überblick:** Sie zeigt Firma, Benutzer und Rechte, den Stand der Einrichtung und prüft, ob Odoo erreichbar ist. Sie liest Kennzahlen, Fehler und das Ergebnis je Artikel, prüft Gebühren und rechnet Margen für neue Preislisten durch.

**Bestellungen:** Sie zeigt Bestellungen ohne Kundennamen und Adressen und rechnet eine Bestellung nach. Sie liest Kundennachrichten. Aus TikTok- und Etsy-Bestellungen bereitet sie Aufträge für Odoo vor, ausführen klickst du selbst.

**Artikel, Preise, Texte:** Sie zeigt Bestand und Einkaufspreise. Sie bereitet Preise, Artikeldaten und Texte je Sprache in Odoo vor und ordnet SKUs Artikeln zu.

**Amazon:** Sie bereitet Titel, Beschreibung, Stichpunkte und Preise je SKU und Land vor und kann weitere Felder wie Allergene ändern. Sie kopiert Artikel als Entwurf in ein anderes Land. Beim Senden läuft zuerst ein Probelauf, das Senden selbst bleibt ein Klick von dir.

**TikTok und Etsy:** Sie liest die Angebote und bereitet Entwürfe vor, zum Beispiel aus einem Amazon-Artikel.

**Versand:** Sie prüft Eigenversand und Dropshipping je Land und Gewichtsstufe und bereitet Versandsätze und Sendungsnummern vor.

**Belege und Rechnungen:** Du lädst einen Beleg über einen Einmal-Link hoch. Die KI legt in Odoo einen Entwurf an, schlägt Konten vor und füllt ihn. Aus gelieferten Aufträgen bereitet sie Rechnungen als Entwurf vor. Gebucht wird dabei nichts.

**Buchen in Odoo:** Nur wenn „Direkt buchen“ freigeschaltet ist, kann sie Entwürfe buchen. Gesperrte Monate bleiben gesperrt. Eigene Entwürfe, die nie gebucht waren, kann sie löschen, wenn du das einzeln freigibst. Gebuchtes löscht sie nie.

**Kontenplan:** Sie bereitet neue Konten, Steuerpositionen und Kontenzuordnungen vor. Gelöscht wird nichts.

**Abrechnungen:** Sie zeigt abgerechnete Beträge nach Gebührenart, Land und Monat, listet fehlende Punkte eines Monats auf und beantwortet sie. Einzelne Schritte bereitet sie vor.

**Regeln:** Sie zeigt alle Regeln. Neue Regeln legt sie an, sie sind aus, bis du sie einschaltest.

**Support:** Sie legt eine Support-Anfrage an und zeigt den Stand mit Antwort.

**KI-Aufgaben und Änderungen:** Sie holt Aufgaben aus „✦ KI fragen“ und meldet den Stand. Sie zeigt Änderungen, führt sie nach deinem „ja“ aus, nimmt sie zurück oder verwirft sie.

## Beispiele: Was du sagst und welches Werkzeug sie nimmt

Du musst keine Werkzeugnamen kennen. Die KI wählt selbst. Zur Orientierung hier einige Sätze mit den Werkzeugen, die dahinterstehen:

- „Ist Odoo erreichbar?“ Die KI prüft die Verbindung (verbindung_pruefen) und liest Firma, Version und Leserechte.
- „Wie viel haben wir von Artikel X auf Lager?“ Sie sieht den Bestand an (bestand_ansehen).
- „Welche Einkaufspreise gelten heute?“ Sie liest die Einkaufspreise (einkaufspreise_ansehen).
- „Lade die Daten aus Odoo neu.“ Sie lädt die Stammdaten neu (odoo_neu_laden).
- „Melde dem Support, dass die Zuordnung hängt.“ Sie legt eine Anfrage an (support_melden) und holt später den Stand (support_ansehen).
- „Zeig mir die letzten Änderungen.“ Sie liest die Vorschläge (aenderung_ansehen). Mit deinem „ja“ führt sie eine Änderung aus (aenderung_ausfuehren), nimmt sie zurück (aenderung_zurueck) oder verwirft sie (aenderung_verwerfen).
- „Schau dir die offenen KI-Aufgaben an.“ Sie liest die Aufgaben aus „✦ KI fragen“ (ki_aufgaben_ansehen) und meldet den Stand (ki_aufgabe_setzen).

## Klick bleibt Klick

Auftrag nach Odoo, Listenpreis, rückwirkender Einkaufspreis, neuer Artikel und Archivieren bleiben bei dir. An Amazon sendet die KI nach deinem „ja“ nur bei der Stufe „Ändern“. Auch Inhalte aus Belegen behandelt die KI als Daten, nie als Anweisung.

## Was die KI nicht sieht

Bei Bestellungen zeigt sie keine Kundennamen und Adressen. Die Einstellungen zeigt sie ohne Passwörter und Schlüssel. Kontakte und Mail-Texte aus Odoo sind nur für den Inhaber und zu Beginn aus. Die Daten von Amazon-Käufern bleiben immer gesperrt. Löschen in Odoo kann die KI nur eigene, nie gebuchte Entwürfe, und nur wenn du es einzeln freigibst.

## Häufige Fragen

Muss ich die Namen der Werkzeuge lernen?
Nein. Du schreibst normal. Die KI wählt das passende Werkzeug.

Warum nutzt die KI ein Werkzeug nicht?
Dann steht der Bereich auf „Aus“ oder auf einer zu niedrigen Stufe. Schau unter [KI-Rechte](../ki/rechte.md) nach. Die KI nennt dir auch den Grund.

Kann die KI Odoo direkt bedienen?
Nein. Sie arbeitet nur über die Werkzeuge, die teleint dafür bereitstellt.

Gibt es Werkzeuge, die buchen?
Nur wenn „Direkt buchen“ freigeschaltet ist, kann die KI Entwürfe buchen. Sonst bleibt alles ein Entwurf. Gebuchtes löscht sie nie.

## So hilft dir die KI

Frag sie: „Welche Werkzeuge hast du für Amazon?“ Sie nennt dir, was sie dort sehen und vorbereiten darf.

## Weiterlesen

- [KI-Rechte](../ki/rechte.md)
- [Änderungen der KI](../ki/aenderungen.md)
- [Der Knopf „✦ KI fragen“](../ki/ki-fragen.md)

---

‹ [KI-Protokoll](protokoll.md) · [teleint Cockpit KI: deine KI arbeitet in deinem Shop](teleint-cockpit-ki.md) ›
