[Guide](../README.md) › [Buchhaltung](README.md) › Regeln

# Regeln

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/buchhaltung/regeln-dunkel.png"><img src="../bilder/buchhaltung/regeln.png" alt="Seite „Regeln“ mit Ablauf-Regeln und Steuer-zu-Erlöskonto (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Seite „Regeln“ mit Ablauf-Regeln und Steuer-zu-Erlöskonto (erfundene Daten einer Beispielfirma)*

Regeln sagen teleint, was von selbst geschehen soll. Du schaltest jede Regel einzeln ein oder aus. Mitgelieferte Vorlagen sind zuerst aus.

## Steuer & Konto

Diese Anzeige zeigt: Lager im Land X und Kunde im Land, dann gilt Steuerposition Y. Fehlt eine Position, steht dort „Position fehlt“. Mit **Lager & Steuer öffnen** gehst du hin. Sonst wählt Odoo selbst, zum Beispiel OSS.

## Steuer → Erlöskonto

Hier legst du fest, welches Erlöskonto zu welcher Steuer gehört. Aufträge, die abweichen, bekommen eine Warnung. Neue Regeln legst du mit **Neue Regel** an, oder du merkst sie am Auftrag mit **Als Regel merken**.

## Ablauf

Ablauf-Regeln lauten „Wenn Bedingung, dann Aktion“.

- **Bedingungen:** Herkunft (Amazon, Webshop, händisch, TikTok, Etsy, eBay), Zahlung (nur bezahlt oder auch unbezahlt), Lager (eigenes, Dropshipping, FBA), Lieferant, Lieferland, SKU
- **Aktionen:** Einkauf bestätigen, Auftrag bestätigen, Lieferung bestätigen, Rechnung anlegen

Rechnung anlegen erzeugt einen Entwurf. Gebucht wird sie nur, wenn Direkt buchen freigeschaltet ist. Als Vorlage kommt mit: Eine bezahlte Amazon-, Webshop- oder händische Bestellung bestätigt den Einkauf. Die Herkunft jeder Regel steht dabei: Vorlage, eigene, von der KI oder eingebaut. Regeln von der KI bleiben aus, bis du sie einschaltest.

Der Lauf geschieht stündlich. Unter **Zuletzt ausgeführt** siehst du das Protokoll.

## So hilft dir die KI

Schreib in den Chat: „Zeig mir alle Regeln.“ Die KI nutzt **regeln_ansehen**. Für eine neue Regel legt sie mit **regel_vorbereiten** eine Vorschau an. Neue Regeln sind aus, bis du sie einschaltest. Ausgeführt wird nur mit der passenden Stufe, nach deinem „ja“, oder per Klick.

## Weiterlesen

- [Gebühren und Zuordnung](../buchhaltung/gebuehren-und-zuordnung.md)
- [Ausgang](../buchhaltung/ausgang.md)
- [KI-Rechte](../ki/rechte.md)

---

‹ [Gebühren und Zuordnung](gebuehren-und-zuordnung.md) · [Monatssperren](monatssperren.md) ›
