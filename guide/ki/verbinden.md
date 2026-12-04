[Guide](../README.md) › [KI](README.md) › KI verbinden

# KI verbinden

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/ki/verbinden-dunkel.png"><img src="../bilder/ki/verbinden.png" alt="Menü „KI“, Reiter „Einstellungen und Rechte“ mit „Claude verbinden“ und der Adresse zum Kopieren (erfundene Daten)" width="100%"></picture>

*Menü „KI“, Reiter „Einstellungen und Rechte“ mit „Claude verbinden“ und der Adresse zum Kopieren (erfundene Daten)*

teleint hat keine eigene KI eingebaut. Du verbindest die KI, die du schon nutzt, zum Beispiel Claude oder ChatGPT. Auch ein eigener Agent geht. Das dauert etwa eine Minute.

## In drei Schritten verbinden

1. Öffne im Menü **KI** den Reiter **Einstellungen und Rechte** und klicke auf **Claude verbinden**.
2. Kopiere die Adresse und trage sie in deiner KI ein.
3. Melde dich bei teleint an. Auf der Zustimmungsseite siehst du, welche Firma und welche Rechte die KI bekommt. Bestätige sie.

Fertig. Ab jetzt spricht deine KI mit teleint. teleint selbst ruft keine KI auf.

### Die Schritte im Detail

Auf der Seite stehen die drei Schritte für Claude noch einmal in Kurzform:

1. In Claude: **Plugins › Hinzufügen › Benutzerdefinierten Konnektor hinzufügen**.
2. **Adresse einfügen** und speichern.
3. Bei teleint **anmelden und erlauben**. Firma und Rechte wählst du dort.

Mit **Kopieren** legst du die Adresse in die Zwischenablage. Dann meldet die Seite „Adresse kopiert“. Klappt das Kopieren nicht, markierst du die Adresse und kopierst sie von Hand.

## Die Zustimmungsseite

Nach dem Anmelden erscheint „KI-Zugriff erlauben“ mit der Überschrift „… möchte auf Teleint zugreifen“. Oben steht, als wer du angemeldet bist. Bist du es nicht, klickst du auf **Nicht du? Abmelden**. Danach gehst du so vor:

1. Wähle bei „Für welche Firma?“ die Firma.
2. Lies bei „Was darf …?“ die Rechte. Bei „Lesen“ sieht die KI deine Daten und legt Änderungen nur als Vorschlag ab. Ausführen tust du selbst per Klick in teleint.
3. Klicke auf **Erlauben**. Willst du nicht, klickst du auf **Ablehnen**.

Die Auswahl gilt für diese Firma. Deine anderen Firmen sieht die KI auch, dort aber mit den Standard-Rechten, also Lesen. Mehr schaltest du später unter **KI › Rechte** ein.

### Bei einem eigenen Agenten

Heißt der Eintrag „Eigener Agent“, läuft ein Programm auf deinem eigenen Rechner. Es läuft nicht bei Claude oder ChatGPT. Erlaube den Zugriff nur, wenn du die Anmeldung gerade selbst gestartet hast. Sonst klickst du auf **Ablehnen**.

## Eine Adresse für alle Firmen

Für alle deine Firmen gibt es nur eine Adresse. Hast du mehrere Firmen, muss die KI bei jedem Aufruf sagen, in welcher Firma sie arbeitet. So wird nichts verwechselt. Jeder Aufruf sieht nur die Daten genau dieser einen Firma.

## Wie sich die KI zeigt

Den Namen der KI erkennt teleint an der Herkunft: Claude, ChatGPT oder „Eigener Agent“. In der Liste deiner Verbindungen stehen je Verbindung:

- KI-Name
- Benutzer
- Rolle
- verbunden seit
- zuletzt aktiv

Ist noch keine KI verbunden, steht dort „Noch keine KI verbunden. Folge den drei Schritten oben.“

## Neu verbinden und trennen

Verbindest du dieselbe KI für denselben Benutzer neu, ersetzt die neue Verbindung die alte.

Mit **Trennen** sperrst du alle Werkzeuge der KI sofort. teleint fragt vorher nach. Das wirkt auch, wenn der Benutzer nicht mehr in der Firma ist oder die Firma gesperrt ist. Die Verbindungen anderer Benutzer können nur ihr Benutzer und der Inhaber umstellen.

## Was die KI beim Verbinden bekommt

Beim Verbinden stehen die meisten Lese-Bereiche auf „Lesen“. Kontakte, Mail-Texte und die Bereiche, die etwas ändern, starten auf „Aus“. Den Kontenplan und das Löschen von Entwürfen schaltest du nur einzeln frei. Verbindungen von Mitarbeitern können nur lesen. Wie du das änderst, steht unter [KI-Rechte](../ki/rechte.md).

## Was die KI nie direkt tut

Deine KI greift nie direkt auf Odoo oder deine Marktplätze zu. Sie nutzt nur Werkzeuge, die teleint dafür bereitstellt. Eine Übersicht findest du unter [Werkzeuge](../ki/werkzeuge.md).

## Wenn die KI nicht zugreifen kann

Dann nennt die KI einen Grund. Typische Gründe sind:

- „Kein aktives Abo, siehe Menü Abo“: Das Abo ist nicht bezahlt.
- „Verbindung getrennt“: Du oder der Inhaber habt getrennt. Verbinde neu.
- „zu viele Aufrufe in kurzer Zeit“: Warte kurz und fasse Abfragen zusammen.
- „KI-Tagesgrenze dieser Firma ist erreicht, ab morgen geht es weiter“: Die Tagesgrenze der Firma ist erreicht.
- „Rolle darf das nicht“: Die Rolle des Benutzers erlaubt es nicht.

## Beispiel aus dem Alltag

Beispiel: Du hast zwei Firmen, eine für Gewürze und eine für Tee. Du verbindest Claude einmal und wählst auf der Zustimmungsseite die Gewürz-Firma. Fragst du später „Was ist heute zu tun?“, nennt die KI zuerst, in welcher Firma sie nachsieht. Für die Tee-Firma stellst du die Rechte getrennt unter **KI › Rechte** ein.

## Der erste Satz

Frag deine KI nach dem Verbinden: „Was ist heute zu tun?“ Sie antwortet mit dem Stand deiner Firma und Links ins Cockpit.

## Häufige Fragen

Brauche ich ein eigenes KI-Abo?
Ja. teleint hat keine KI eingebaut. Du verbindest deine eigene.

Kann ich mehrere KIs gleichzeitig verbinden?
Jede verbundene KI hat ihren eigenen Kasten im Reiter „Einstellungen und Rechte“, untereinander. Nur dieselbe KI für denselben Benutzer ersetzt die alte Verbindung.

Was passiert mit meinen Daten, wenn ich trenne?
Trennen beendet nur die Verbindung. Die KI kann danach nicht mehr zugreifen.

## Weiterlesen

- [KI-Rechte](../ki/rechte.md)
- [Protokoll](../ki/protokoll.md)
- [Benutzer und Rollen](../start/benutzer-und-rollen.md)

---

[KI-Rechte](rechte.md) ›
