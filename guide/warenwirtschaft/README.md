[Guide](../README.md) › Warenwirtschaft

# Warenwirtschaft

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/warenwirtschaft/index-dunkel.png"><img src="../bilder/warenwirtschaft/index.png" alt="Menü „Warenwirtschaft“ mit den Wahlkacheln „Wo führst du deine Artikel?“ (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Menü „Warenwirtschaft“ mit den Wahlkacheln „Wo führst du deine Artikel?“ (erfundene Daten einer Beispielfirma)*

Unter **Warenwirtschaft** legst du fest, wo du deine Artikel führst. Das führende System ist Odoo. Hast du kein Odoo, arbeitest du mit Dateien. teleint holt Artikel, Bestand und Preise von dort und ändert dort nichts, außer du erlaubst es. Jede Änderung landet im Protokoll.

## Die Frage „Wo führst du deine Artikel?“

Auf der Seite **System** siehst du vier Kacheln. Mit **Auswählen** wählst du eine aus und speicherst sie mit **Speichern**.

- **Odoo:** teleint liest Artikel, Konten und Steuern automatisch.
- **Per Datei:** Du lädst deine Artikelliste als Datei hoch.
- **Anderes System (anfragen):** Dein System ist noch nicht dabei. Du schreibst uns, welches du nutzt.
- **Ohne Warenwirtschaft:** Die Artikel kommen aus deinen Marktplätzen.

Die gewählte Kachel bleibt danach stehen. Über **Andere Warenwirtschaft wählen** klappst du die Liste wieder auf. Hast du schon ein System gewählt und wechselst es, fragt teleint nach. Zuordnungen und geladene Artikel bleiben erhalten, und der Wechsel steht im Protokoll.

## Ein Beispiel aus dem Alltag

Beispiel mit erfundenen Zahlen: Du verkaufst Kerzen und Duftöle. In Odoo führst du 120 Artikel. Du wählst die Kachel **Odoo**, trägst den Zugang ein und lädst die Daten. Danach sieht teleint für jeden Artikel Preis, Bestand und Steuer. Willst du später nur mit einer Excel-Liste arbeiten, wählst du **Per Datei**. Deine bisherigen Zuordnungen zu den Marktplätzen bleiben dabei erhalten.

## Wie es weitergeht

- Mit Odoo: Im Artikel [Odoo verbinden](../warenwirtschaft/odoo-verbinden.md) trägst du den Zugang ein und legst fest, was teleint in Odoo tun darf. Danach siehst du deine Artikel unter [Artikel laden](../warenwirtschaft/artikel-laden.md).
- Ohne Odoo: [Ohne Odoo arbeiten](../warenwirtschaft/ohne-odoo.md) zeigt die Artikelliste per Datei und die Datei-Exporte.

## Häufige Fragen

Ändert teleint etwas in meinem System?
Nein. Es holt Artikel, Bestand und Preise und ändert dort nichts. Bei Odoo kannst du ausdrücklich erlauben, dass teleint etwas anlegt. Ohne deinen Haken passiert nichts.

Gehen meine Zuordnungen verloren, wenn ich das System wechsle?
Nein. Zuordnungen und geladene Artikel bleiben erhalten. Der Wechsel steht im Protokoll.

Mein System fehlt in der Liste. Was tun?
Wähle **Anderes System (anfragen)** und schreibe ins Feld „Welches System nutzt du?“, welches du nutzt. Bis dahin kannst du mit Dateien arbeiten.

Ich habe gar keine Warenwirtschaft. Geht das?
Ja. Wähle **Ohne Warenwirtschaft**. Dann kommen deine Artikel (SKU, EAN, Name) aus dem „Führenden Marktplatz“.

## Artikel

1. [Odoo verbinden](odoo-verbinden.md)
2. [Artikel laden](artikel-laden.md)
3. [Ohne Odoo](ohne-odoo.md)
