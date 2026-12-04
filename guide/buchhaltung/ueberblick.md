[Guide](../README.md) › [Buchhaltung](README.md) › Überblick Buchhaltung

# Überblick Buchhaltung

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/buchhaltung/ueberblick-dunkel.png"><img src="../bilder/buchhaltung/ueberblick.png" alt="Buchhaltung mit Streifen, linker Leiste und Monats-Ampel (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Buchhaltung mit Streifen, linker Leiste und Monats-Ampel (erfundene Daten einer Beispielfirma)*

Die Buchhaltung ist der Teil von teleint, in dem aus Marktplatz-Zahlen Buchungen für Odoo oder Dateien für deinen Steuerberater werden. Das Menü zeigt am Punkt **Buchhaltung** die Zahl der offenen KI-Belegvorschläge im Eingang.

## Der Streifen oben

Auf jeder Buchhaltungsseite zeigt ein farbiger Streifen, was teleint gerade tut:

- **Pausiert:** „Übergabe pausiert: Teleint sendet gerade nichts an Odoo.“
- **Entwurf:** „Teleint legt nur Entwürfe in Odoo an. Gebucht wird nichts.“
- **Direkt:** „Teleint bucht die Belege direkt in Odoo.“
- **Datei:** „Teleint erstellt Dateien für deine Buchhaltung. Es wird nichts gesendet.“
- **Nicht verbunden:** „Noch kein Odoo verbunden.“

Direkt buchen schaltet nur der Inhaber frei, über den Link **Inhaber-Freischaltung verwalten ›**. Daneben steht das führende System: Odoo verbunden, Datei-Export oder nicht verbunden. Der Knopf **KI: <Stufe>** zeigt, was deine KI bei Belegen darf.

## Die linke Leiste

1. **Abrechnungen** mit der Zahl offener Abrechnungen
2. **Steuerdatei**, rot bei Monaten ohne Steuerdatei
3. **Ein- und Ausgang** mit Umschalter und Zähler
4. **Einstellungen & Verlauf** mit offenen Konten und Gebühren

Dazu kommen die Monats-Ampel, die Seiten Regeln, Gebühren, Zuordnung und die Prüfung.

## Was teleint nie tut

- Gebuchtes wird nie gelöscht.
- Zahlungen, Bankabgleich und Mailversand in Odoo macht teleint nie.
- Sperrdaten in Odoo ändert teleint nie. Es liest sie und hält sie ein.
- Löschen darf teleint nur eigene Entwürfe, die nie gebucht waren.

Der Bankstand kommt aus Odoo. teleint liest ihn nur.

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/buchhaltung/ueberblick-2-dunkel.png"><img src="../bilder/buchhaltung/ueberblick-2.png" alt="Was teleint darf und wohin jeder Vorgang geht (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Was teleint darf und wohin jeder Vorgang geht (erfundene Daten einer Beispielfirma)*

## So hilft dir die KI

Schreib in den Chat: „Zeig mir, was im November in der Buchhaltung fehlt.“ Die KI nutzt dafür **abrechnungspunkte_ansehen** und fasst zusammen. Bei Buchungen legt sie zuerst eine Vorschau an. Gebucht wird nur mit der passenden Stufe, nach deinem „ja“, oder per Klick von dir.

## Weiterlesen

- [Abrechnungen](../buchhaltung/abrechnungen.md)
- [Übergabe-Prüfung](../buchhaltung/uebergabe-pruefung.md)
- [KI-Rechte](../ki/rechte.md)

---

[Amazon FBA in Odoo einrichten](amazon-fba-odoo-einrichten.md) ›
