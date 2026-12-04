# teleint-Werkzeuge

Alle Werkzeuge des teleint-MCP-Servers (https://app.teleint.com/mcp). *Lesen* liest nur. *Ändern* ändert Daten in teleint; Änderungen in Odoo oder bei Marktplätzen laufen immer über eine Vorschau mit Nummer und erst nach deinem ausdrücklichen „ja“ (`aenderung_ausfuehren`).

| Werkzeug | Titel | Art | Was es macht |
|---|---|---|---|
| `abrechnung_ansehen` | Abrechnung ansehen | Lesen | Abgerechnete Beträge der Marktplätze: Summen nach Gebührenart, Land, Monat oder Marktplatz, nach Abrechnungs- oder Bestelldatum; mit bestellung alle Zeilen einer Bestellung (auch was bei einer Rücksendung gebucht wurde); gruppe provision = Provision in Prozentstufen je Marktplatz, Ware und Versand getrennt, mit Ausnahmen. |
| `abrechnung_vorbereiten` | Abrechnung: Rechnungen, Gebührenbelege, Auszahlung (Vorschau) | Lesen | Bereitet einen Schritt der Abrechnung vor, genau wie die Knöpfe unter Buchhaltung › Abrechnungen: rechnungen = fehlende Kundenrechnungen einer Abrechnung (alle oder die genannten bestellungen), gutschriften = fehlende Gutschriften zu Erstattungen einer Abrechnung (Odoo kehrt die gebuchte Rechnung um; alle oder die genannten bestellungen), gebuehrenbelege = Gebührenbelege des Monats, auszahlung = Auszahlung einer Abrechnung nach Odoo, steuerposition = Steuerposition am Auftrag oder an der gebuchten Rechnung richtigstellen, uid = UID aus dem Steuerbericht am Kunden nachtragen (beide brauchen einen eigenen Haken an der Odoo-Verbindung). |
| `abrechnungspunkt_antwort_zurueckziehen` | Antwort zu einem Abrechnungspunkt zurückziehen | Ändern | Löscht deine Antwort zu einer Bestellung; sie verschwindet in Teleint am Punkt. |
| `abrechnungspunkt_beantworten` | Abrechnungspunkt beantworten | Ändern | Speichert deine Antwort zu einer Bestellung einer Abrechnung; der Punkt ist damit für dich abgehakt und die Antwort steht in Teleint am Punkt. |
| `abrechnungspunkte_ansehen` | Abrechnungspunkte ansehen | Lesen | Was in den Amazon-Abrechnungen eines Monats noch fehlt, wie auf der Seite Buchhaltung › Abrechnungen: ohne abrechnung die Abrechnungen mit der Zahl der offenen Punkte; mit abrechnung die Punkte je Bestellung und je Punktart Frage, Lösungsweg und wo du nachsiehst; mit bestellung Steuerbericht, Odoo-Auftrag, Buchungsvorschlag und bei 0 % den Grund (ohne_steuer_grund). |
| `aenderung_ansehen` | Änderung ansehen | Lesen | Stand einer vorbereiteten Änderung per Nummer: Status und jede Zeile mit Ergebnis. |
| `aenderung_ausfuehren` | Änderung ausführen | Ändern | Führt eine vorbereitete Änderung per Nummer aus – nur nach dem ausdrücklichen „ja“ und nur, wenn die Stufe des Bereichs reicht: „Entwurf“ für Änderungen, die nur einen Entwurf anlegen, sonst die oberste Stufe („Buchen/Bestätigen“ bzw. |
| `aenderung_verwerfen` | Vorschau verwerfen | Ändern | Verwirft eine vorbereitete, noch nicht ausgeführte Änderung per Nummer; sie gilt danach als abgelaufen. |
| `aenderung_zurueck` | Änderung zurücknehmen | Ändern | Setzt eine ausgeführte Änderung per Nummer auf die alten Werte zurück; Zeilen, die seitdem jemand anders geändert hat, bleiben. |
| `amazon_attribute_suchen` | Amazon-Felder suchen | Lesen | Sucht in den gespeicherten Amazon-Feldern aller eigenen Angebote (kein Aufruf an Amazon, Stand des letzten Artikel-Abrufs), welche ein Attribut haben, z. |
| `amazon_attribute_vorbereiten` | Amazon-Felder ändern (Vorschau) | Lesen | Bereitet vor, beliebige Felder (Attribute) bestehender Amazon-Angebote zu ändern oder zu löschen, z. |
| `amazon_felder_laden` | Amazon-Felder neu holen | Lesen | Holt alle Felder einzelner Amazon-Angebote frisch von Amazon und speichert sie bei uns (nur lesend bei Amazon): zeilen mit sku und land, höchstens 20. |
| `amazon_vorbereiten` | Amazon-Angebote ändern (Vorschau) | Lesen | Bereitet eine Änderung an Titel, Beschreibung, Stichpunkten und/oder Preis von Amazon-Angeboten vor, eine Zeile je SKU und Land. |
| `angebot_neu_vorbereiten` | Odoo: freies Angebot als Entwurf (Vorschau) | Lesen | Bereitet ein freies Angebot in Odoo vor – Kunde und Zeilen gibst du an, ohne Bestellung. |
| `artikel_vorbereiten` | Artikel in Odoo (Vorschau) | Lesen | Bereitet Änderungen an Artikeln in Odoo vor: Artikelnummer, EAN, Gewicht, Volumen, verkaufbar, einkaufbar, aktiv (Archiv), Steuern, Kategorie, Routen, Typ, Einheit und neuer Lieferant; außerdem neue Artikel und Kategorien anlegen (Pflicht: name, taxes_id, supplier_taxes_id, categ_id, is_storable; uom_id sonst Odoo-Vorgabe; Steuern und Kategorien vorher mit odoo_lesen holen). |
| `auftrag_steuer_vorbereiten` | Auftrag ändern: Steuerposition, Steuer, Erlöskonto (Vorschau) | Lesen | Wie „Auftrag ändern“ in der Bestellkarte. |
| `auftrag_vorbereiten` | Bestellung nach Odoo (Vorschau) | Lesen | Bereitet für TikTok- und Etsy-Bestellungen vor: Auftrag in Odoo anlegen und – je nach Einstellung der Verbindung – bestätigen; ist er schon angelegt, nur bestätigen. |
| `beleg_ablegen` | Beleg hochladen | Ändern | Gibt einen Link, über den der Benutzer eine Belegdatei (PDF, JPG, PNG, E-Rechnung) hochlädt: einmal, 15 Minuten. |
| `beleg_ansehen` | Belege ansehen | Lesen | Ohne Angabe die offenen Belege (gelesen = false: Werte fehlen noch). |
| `beleg_entwurf_vorbereiten` | Eingangsrechnung als Entwurf (Vorschau) | Lesen | Bereitet vor, den Entwurf der Eingangsrechnung in Odoo mit dem Vorschlag zu füllen: Lieferant, Nummer, Datum, Zeilen mit Konto und Steuer. |
| `beleg_vorschlag_zurueckziehen` | Beleg-Vorschlag zurückziehen | Ändern | Zieht einen eigenen, noch offenen Beleg-Vorschlag zurück (z. |
| `beleg_vorschlagen` | Beleg vorschlagen | Ändern | Legt für eine Eingangsrechnung einen Buchungsvorschlag in Teleint ab, den der Benutzer dort prüft; in Odoo wird nichts geschrieben. |
| `bestand_ansehen` | Bestand ansehen | Lesen | Bestand je SKU und Marktplatz: verfügbar, reserviert, unterwegs; 20 je Seite. |
| `bestellkosten_ansehen` | Kosten einer Bestellung | Lesen | Rechnet eine Bestellung nach: Erlös netto, Erstattung, Gebühren, Einkauf, Versand, Ergebnis – jede Zeile mit Herkunft. |
| `bestellung_ansehen` | Bestellung ansehen | Lesen | Eine Bestellung im Detail: Stand, was noch fehlt, Artikel, Versandweg, Sendung, Odoo-Auftrag und -Rechnung; Marktplatz getrennt vom Lieferland. |
| `bestellungen_ansehen` | Bestellungen ansehen | Lesen | Bestellungen mit Nummer, Datum, Kanal, Stand, Versand, Betrag und Land; 20 je Seite, Summe je Währung. |
| `ebay_ansehen` | eBay-Artikel ansehen | Lesen | Gespeicherte eBay-Inventarartikel mit Angeboten (Stand des letzten Holens). |
| `einkaufspreise_ansehen` | Einkaufspreise ansehen | Lesen | Heute gültige Lieferantenpreise je Artikel aus den geladenen Odoo-Daten: Lieferant, Preis je Einheit in der genannten Währung, Mindestmenge, gültig ab/bis. |
| `einrichtung_ansehen` | Einrichtung ansehen | Lesen | Stand der Einrichtung: je Schritt fertig oder offen, was fehlt, der nächste Schritt, Link und die Anleitung, wie du mit dem Benutzer vorgehst. |
| `einrichtung_vorschlagen` | Einrichtung vorschlagen | Lesen | Legt Vorschläge für Firma, Journale, Konten, Steuern, Gebührengruppen und Marktplatz-Partner ab. |
| `einstellungen_ansehen` | Einstellungen ansehen | Lesen | Firma und Verbindungen mit ihren Vorgaben – ohne Passwörter, Schlüssel und Tokens. |
| `ergebnis_ansehen` | Ergebnis ansehen | Lesen | Ergebnis je Artikel, Plattform und Land (Tabelle „Ergebnis je Artikel“ im Cockpit): Stück, Erlös, Gebühren, Ware, Ergebnis, Marge; 20 je Seite. |
| `etsy_ansehen` | Etsy-Angebote ansehen | Lesen | Etsy-Angebote mit Titel je Sprache und Varianten (product_id, Preis in Cent, Menge), Stand der letzten Abholung. |
| `etsy_uebertragen_vorbereiten` | Amazon-Artikel zu Etsy (Vorschau) | Lesen | Bereitet vor, ein Amazon-Angebot als neuen Etsy-Entwurf anzulegen oder als Variante in ein bestehendes Etsy-Angebot aufzunehmen. |
| `etsy_vorbereiten` | Etsy-Angebote ändern (Vorschau) | Lesen | Bereitet Titel und Beschreibung je Sprache und Preise je Variante von Etsy-Angeboten vor. |
| `fehler_ansehen` | Fehler ansehen | Lesen | Was hakt: Verbindungen mit Fehler, Bestellungen mit Problemen, offene Aufgaben, verkaufte SKUs ohne Artikel (skus_ohne_artikel) und alle aktiven Angebote ohne Artikel je Marktplatz, auch ohne Verkauf (angebote_ohne_artikel). |
| `gebuehren_auskunft_ansehen` | Gebühren-Auskunft ansehen | Lesen | Was Amazon je Stück an Gebühren nennt: je SKU und Land zum aktuellen Verkaufspreis, nach Art, mit Prozent vom Bruttopreis. |
| `gebuehren_pruefen` | Gebühren prüfen | Lesen | Artikel, deren Gebühren über der Schwelle und mindestens 5 Prozentpunkte über dem Schnitt ihrer Plattform liegen. |
| `ki_aufgabe_setzen` | KI-Aufgabe setzen | Ändern | Stand deiner Aufgabe setzen: in_arbeit, sobald du anfängst, wartet_klick, wenn nur noch ein Klick des Benutzers fehlt (in antwort Seite, Knopf und Link nennen), erledigt, wenn alles fertig ist; antwort = kurz, was du getan hast. |
| `ki_aufgaben_ansehen` | KI-Aufgaben ansehen | Lesen | Dein Aufgaben-Ordner in Teleint: Fragen, die der Benutzer mit „KI fragen“ an dich gestellt hat (letzte 10, neueste zuerst). |
| `kopie_senden_vorbereiten` | Entwurf an Amazon senden (Vorschau) | Lesen | Bereitet vor, Amazon-Entwürfe (ids aus kopien_ansehen) an Amazon zu senden. |
| `kopien_ansehen` | Entwürfe (Kopien) ansehen | Lesen | Zeigt die Entwürfe aus „Kopieren nach …“ mit Stand (entwurf, gesendet, fehler), Texten, Preis und fehlenden Pflichtfeldern. |
| `kopieren_vorbereiten` | Artikel kopieren (Vorschau) | Lesen | Bereitet vor, einen Amazon-Artikel als Entwurf in ein anderes Land oder eine andere Plattform zu kopieren (z. |
| `kundennachrichten_ansehen` | Kundennachrichten ansehen | Lesen | Nachrichten von Kunden zu Bestellungen: Datum, Kanal, Bestellnummer, Betreff, Text der Nachricht, Stand (offen oder beantwortet) und ein gespeicherter Antwort-Entwurf; 20 je Seite. |
| `land_fehlt_ansehen` | Was fehlt in einem Land? | Lesen | Zeigt je Amazon-SKU des Ausgangslands (Vorgabe DE), ob es den Artikel im Zielland schon gibt (aktiv), als Entwurf oder gar nicht (fehlt), mit Preis-Vorschlag nach der Preisregel und was dort noch fehlt (Titel, Preis, Pflichtfelder, Amazon-Pflicht des Produkttyps). |
| `marge_pruefen` | Marge prüfen | Lesen | Rechnet eine neue Preisliste des Lieferanten (oder neue Verkaufspreise) gegen die Verkäufe: geänderte Preise, alte und neue Marge je Plattform und Land, Verkaufspreis für die Zielmarge. |
| `marktplatz_felder_laden` | Marktplatz-Felder neu holen | Lesen | Holt TikTok-Produkte (product_id), eBay-Artikel (SKU) oder mit alle = true alle Artikel eines TikTok-, eBay- oder Shopify-Kanals mit allen Feldern neu – nur lesend beim Marktplatz, gespeichert bei uns. |
| `nach_sperre_vorbereiten` | Beleg vor der Odoo-Sperre am ersten offenen Tag buchen (Vorschlag) | Lesen | Liegt das Datum einer Rechnung oder Gutschrift (Bestellnummer) in einem in Odoo gesperrten Zeitraum: nicht hineinbuchen und nicht liegen lassen. |
| `odoo_bisher_gebucht` | Bisher gebucht | Lesen | Wie in Odoo bisher gebucht wurde (nur lesen): je Konto und Steuer Anzahl, Summe und letztes Datum der gebuchten Zeilen, häufigstes zuerst; ohne Zeitraum die letzten 12 Monate. |
| `odoo_buchen_vorbereiten` | Odoo: Entwürfe buchen (Vorschau) | Lesen | Bereitet das Buchen von Entwürfen in Odoo vor – Rechnung, Gutschrift, Eingangsrechnung, Eingangsgutschrift. |
| `odoo_entwurf_loeschen_vorbereiten` | Odoo: eigene Entwürfe löschen (Vorschau) | Lesen | Bereitet das Löschen von Entwürfen in Odoo vor – nur Belege, die Teleint selbst angelegt hat (Rechnungen, Gutschriften, Gebührenbelege, Auszahlungen der Abrechnung) und die nie gebucht waren. |
| `odoo_felder` | Odoo-Felder ansehen | Lesen | Felder eines Odoo-Modells mit Name, Typ, Bezug (relation) und Bezeichnung; gesperrte Felder fehlen. |
| `odoo_lesen` | Odoo lesen | Lesen | Liest Datensätze eines Odoo-Modells (nur lesen): Filter als Odoo-Domain, Felder, Sortierung, Seite, höchstens 100 je Seite. |
| `odoo_neu_laden` | Odoo neu laden | Ändern | Lädt die Stammdaten aus Odoo neu nach Teleint (Firma, Konten, Steuern, Journale, Partner, Artikel, Lieferantenpreise), wie der Nachtlauf. |
| `odoo_stammdaten_vorbereiten` | Odoo: Konten, Steuerpositionen, Kontenzuordnungen und Steuern (Vorschau) | Lesen | Bereitet das Anlegen neuer Konten, Steuerpositionen, Kontenzuordnungen und Steuern in Odoo vor. |
| `odoo_steuerpositionen` | Steuerpositionen ansehen | Lesen | Alle Steuerpositionen aus Odoo mit ihrer Steuerzuordnung (welche Steuer wird durch welche ersetzt) und Kontenzuordnung (welches Erlöskonto wird durch welches ersetzt), mit Kontonummern und Steuernamen. |
| `odoo_summen` | Odoo-Summen | Lesen | Summen je Gruppe aus Odoo (nur lesen), z. |
| `pflichtfelder_ansehen` | Amazon-Pflichtfelder ansehen | Lesen | Zeigt alle Felder eines Amazon-Entwurfs wie auf Artikel › Entwürfe: Pflicht laut Amazon (je Produkttyp und Zielland), erlaubte Werte, Wert je Feld mit Herkunft (neu, entwurf, ki, quelle, fehlt) und was noch fehlt. |
| `preise_vorbereiten` | Preise in Odoo (Vorschau) | Lesen | Bereitet Einkaufspreise (neue Lieferantenzeile ab einem Datum, die alte endet am Vortag) und Listenpreise in Odoo vor. |
| `probe_ansehen` | Probe ansehen | Lesen | So würde eine Amazon-Abrechnung gebucht: Zeilen mit Konto, Text, Herkunft, Soll und Haben in Euro (Kundeneingänge je Konto zusammengefasst, ohne Namen). |
| `rechnung_neu_vorbereiten` | Odoo: freie Rechnung als Entwurf (Vorschau) | Lesen | Bereitet eine freie Rechnung in Odoo vor – Kunde und Zeilen gibst du an, ohne Bestellung oder Auftrag. |
| `rechnung_vorbereiten` | Rechnung aus geliefertem Auftrag (Vorschau) | Lesen | Ohne auftraege: Liste der gelieferten, nicht berechneten Odoo-Aufträge der freigegebenen Verkaufsteams (grund = warum es nicht geht, null = geht; cent = Auftragssumme brutto). |
| `regel_vorbereiten` | Regel anlegen oder ändern (Vorschau) | Lesen | Ablauf-Regel anlegen (ohne regel), ändern, ein- oder ausschalten (mit regel aus regeln_ansehen). |
| `regeln_ansehen` | Regeln ansehen | Lesen | Alle Regeln des Händlers wie auf der Seite Buchhaltung › Regeln. |
| `sendung_vorbereiten` | Sendungsnummer eintragen (Vorschau) | Lesen | Sendungsnummer zu einer Bestellung. |
| `shopify_ansehen` | Shopify-Produkte ansehen | Lesen | Geladene Shopify-Produkte mit Varianten (Preis in Cent, Bestand), Stand der letzten Abholung. |
| `support_ansehen` | Support-Anfragen ansehen | Lesen | Stand einer Support-Anfrage (nummer, z. |
| `support_melden` | Support-Anfrage ablegen | Ändern | Fehler, etwas Fehlendes, einen Verbesserungswunsch oder ein Zusatzmodul an das Teleint-Team melden – mit genauer Beschreibung (was getan, was erwartet, was passiert, wo). |
| `texte_vorbereiten` | Artikeltexte in Odoo (Vorschau) | Lesen | Bereitet Artikeltexte in Odoo je Sprache vor: Name, Verkaufs- und Einkaufsbeschreibung, Meta-Titel, Meta-Beschreibung, Stichwörter. |
| `tiktok_ansehen` | TikTok-Produkte ansehen | Lesen | Gespeicherte TikTok-Produkte (Stand des letzten Holens). |
| `tiktok_vorbereiten` | TikTok-Entwürfe anlegen (Vorschau) | Lesen | Bereitet vor, Amazon-Artikel als Entwurf in einem TikTok-Shop anzulegen (ein Hauptartikel nimmt seine Varianten mit). |
| `ueberblick_ansehen` | Überblick ansehen | Lesen | Kennzahlen, Plattformen, offene Aufgaben, Versandarten, Bestandswarnungen, Top-Artikel und neueste Bestellungen wie auf der Startseite. |
| `verbindung_ansehen` | Verbindung ansehen | Lesen | Mit welcher Firma und welchem Benutzer du verbunden bist, deine Rechte je Bereich (mit Grund, wenn aus), alle Werkzeuge und wo der Benutzer Rechte und Einstellungen ändert (Links). |
| `verbindung_pruefen` | Odoo-Verbindung prüfen | Lesen | Prüft, ob Odoo erreichbar ist: Firma, Version und ob die Leserechte für die Einrichtung reichen. |
| `versand_pruefen` | Versand prüfen | Lesen | Eigenversand und Dropshipping je Land und Gewichtsstufe: was der Kunde für Versand zahlt, was Paket und Amazon-Provision kosten, was übrig bleibt. |
| `versand_vorbereiten` | Versandsätze ändern (Vorschau) | Lesen | Bereitet eine Änderung an Versandsätzen vor (Seite Versand & Lager, nur für die Berechnung): eigener Preis eines Satzes oder neuer Satz. |
| `versandvorlagen_ansehen` | Amazon-Versandvorlagen ansehen | Lesen | Alle Amazon-Versandvorlagen je Land (Name und Kennung von Amazon), wie viele selbst versendete Angebote sie nutzen und die vom Händler eingetragenen Kosten je Bestellung in Euro bzw. |
| `zuordnung_ansehen` | Zuordnung ansehen | Lesen | SKUs von Amazon und Etsy mit zugeordnetem Artikel, Menge und Vorschlägen; ohne Angabe nur die offenen. |
| `zuordnung_vorbereiten` | Artikel zuordnen (Vorschau) | Lesen | Bereitet vor, welche SKU zu welchem Artikel gehört und wie viele Stück je Packung (Seite Artikel › Zuordnung, nur in Teleint). |

79 Werkzeuge.
