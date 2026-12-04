[Guide](../README.md) › [Buchhaltung](README.md) › Ausgang

# Ausgang

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/buchhaltung/ausgang-dunkel.png"><img src="../bilder/buchhaltung/ausgang.png" alt="Ausgang mit Filtern und Kasten „So wird gebucht“ (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Ausgang mit Filtern und Kasten „So wird gebucht“ (erfundene Daten einer Beispielfirma)*

Unter **Buchhaltung › Ein- und Ausgang** schaltest du auf **Ausgang** um. Dort prüfst du Amazon-Rechnungen, Onlineshop- und TikTok-Verkäufe und B2B-Rechnungen, bevor sie an Odoo gehen.

## Filter

- **Status:** offen, bereit, Entwurf in Odoo, gebucht
- **Herkunft:** Amazon (VCS), Onlineshop & TikTok, B2B
- **Suche**

## Je Rechnung

Der Kasten „So wird gebucht“ zeigt Journal, Datum, Soll, Haben, Konten und den Sammelpartner je Land. Mit **Entwurf in Odoo anlegen** übergibst du eine Zeile. **Vorschau & Alle an Odoo** zeigt zuerst die Gesamtvorschau. Danach legt teleint alle bereiten Rechnungen als Entwurf an.

## Rechnung aus geliefertem Auftrag

Mit **Aufträge aus Odoo holen** siehst du gelieferte Aufträge ohne Rechnung. Das gilt nur für die Verkaufsteams, die du gewählt hast. Die Auswahl speichert nur der Inhaber. **Anlegen und buchen** erzeugt die Rechnung über den Assistenten von Odoo. Ist Direkt buchen freigeschaltet, wird sie gleich gebucht. Versendet wird nichts.

## So hilft dir die KI

Schreib in den Chat: „Welche gelieferten Aufträge haben noch keine Rechnung?“ Die KI nutzt **rechnung_vorbereiten** und legt eine Vorschau ab. Die Rechnungen sind dann Entwürfe. Buchen kann die KI sie danach über eine eigene Vorschau mit **odoo_buchen_vorbereiten**. Gebucht wird nur mit der passenden Stufe, nach deinem „ja“ und wenn Direkt buchen freigeschaltet ist, oder per Klick.

## Weiterlesen

- [Eingang](../buchhaltung/eingang.md)
- [Abrechnungen](../buchhaltung/abrechnungen.md)
- [Eigene Regeln](../buchhaltung/regeln.md)

---

‹ [Eingang](eingang.md) · [Steuerdatei](steuerdatei.md) ›
