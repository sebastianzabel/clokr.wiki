# Benutzerhandbuch

Dieses Handbuch richtet sich an Mitarbeitende (Rolle **EMPLOYEE**): tägliche Zeiterfassung, Urlaubsanträge, Überstunden und persönliche Einstellungen. Aufgaben für Admins und Manager stehen im **[[Admin-Handbuch]]**.

## Dashboard

Nach dem Login zeigt das Dashboard auf einen Blick:

- **Einstempeln / Ausstempeln** – aktueller Status mit Uhrzeit
- **Heute** – geleistete Stunden des aktuellen Tages
- **Diese Woche** – Wochenstunden vs. Soll
- **Überstunden** – aktueller Gesamtsaldo
- **Resturlaub** – verbleibende Urlaubstage im Jahr
- **Meine Woche** – Kalenderübersicht der aktuellen Woche
- **Offene Vorgänge** – fehlende Zeiteinträge, ausstehende Genehmigungen

---

## Zeiterfassung

### Ein- und Ausstempeln

Über den **Einstempeln**-Button auf dem Dashboard oder per NFC-Karte am Terminal. Der aktuelle Status (Eingestempelt / Ausgestempelt) wird in Echtzeit angezeigt.

### Zeiteinträge manuell erfassen

1. **Zeiterfassung → + Neuer Eintrag**
2. Datum, Beginn, Ende und optional Pausen eintragen
3. Speichern

> Pro Tag ist genau **ein** Zeiteintrag erlaubt (mit beliebig vielen Pausen innerhalb dieses Eintrags). Existiert bereits ein Eintrag, öffnet sich automatisch das Bearbeitungsformular statt eines neuen.

### Pausen

Pausen werden als Zeitfenster (Beginn/Ende) innerhalb des Tageseintrags erfasst. Clokr berücksichtigt sie automatisch bei der Netto-Arbeitszeit und den ArbZG-Prüfungen.

### Kalender- und Listenansicht

Die **Monatsansicht** kennzeichnet jeden Tag:

- **Grün** – vollständiger Eintrag
- **Rot / –8:00 h** – fehlender Eintrag (Soll nicht erfüllt)
- **Urlaub / Feiertag** – entsprechend markiert
- **Heute** – lila umrandet

Die **Listenansicht** zeigt alle Einträge des Monats tabellarisch mit Soll/Ist-Vergleich und Saldo.

### ArbZG-Hinweise

Clokr prüft jeden Eintrag automatisch:

- **§ 3** – tägliche Höchstarbeitszeit (10 h absolutes Limit)
- **§ 4** – Pausenpflicht (> 6 h → 30 min, > 9 h → 45 min)
- **§ 5** – Mindestruhezeit (11 h zwischen Arbeitsende und nächstem Beginn)

Bei einem Verstoß erscheint ein Hinweis im Eintrag. Das Speichern wird dabei nicht blockiert (Korrekturen bleiben möglich). Details siehe **[[Compliance und Revisionssicherheit|Compliance-und-Revisionssicherheit]]**.

---

## Abwesenheiten & Urlaub

### Neuen Antrag stellen

1. **Abwesenheiten → + Neuer Antrag**
2. Abwesenheitstyp wählen (Urlaub, Krankheit, Sonderurlaub etc.)
3. Zeitraum auswählen
4. Absenden – der Antrag geht zur Genehmigung an den Manager

### Antragsstatus

| Status                  | Bedeutung                                         |
| ----------------------- | ------------------------------------------------- |
| Ausstehend              | Wartet auf Genehmigung                            |
| Genehmigt               | Bestätigt, wird im Kalender angezeigt             |
| Abgelehnt               | Nicht genehmigt                                   |
| Stornierung angefragt   | Stornierung beantragt, wartet auf zweiten Manager |
| Storniert               | Urlaub wurde rückgängig gemacht                   |

### Urlaubsanspruch

Die Zusammenfassung über dem Kalender zeigt:

- **Jahresanspruch** – gesetzlicher + vertraglicher Anspruch
- **Resturlaub** – Übertrag aus dem Vorjahr
- **Genommen** – bereits verbrauchte Tage
- **Geplant** – genehmigte, zukünftige Abwesenheiten
- **Verbleibend** – noch verfügbare Tage

### Urlaub stornieren

1. In **Meine Anträge** den genehmigten Antrag öffnen
2. **Stornierung beantragen** klicken
3. Ein **anderer** Manager bestätigt die Stornierung (Vier-Augen-Prinzip)

> Solange eine Stornierung aussteht, können Zeiteinträge für diesen Zeitraum angelegt werden – sie werden zunächst als ungültig markiert und erst nach Genehmigung der Stornierung aktiviert. Bis dahin bleibt der Urlaub aktiv (im Kalender sichtbar, saldowirksam).

---

## Überstundenkonto

Deinen Saldo siehst du unter **Zeiterfassung** (Monats- und Gesamt-Saldo) sowie im Überstundenkonto:

- **Saldo** = geleistete Stunden − Sollstunden (seit Eintrittsdatum)
- Urlaub, Feiertage und Abwesenheiten reduzieren die Sollstunden
- Beim **Monatsabschluss** wird der Saldo eingefroren und als Snapshot gespeichert

---

## Persönliche Einstellungen

Über das Profilmenü oben rechts → **Mein Profil**:

- Passwort ändern
- Benachrichtigungseinstellungen
- Aktive Sessions verwalten (andere Geräte abmelden)

Falls WiFi-Präsenz (automatisches Stempeln) in deinem Unternehmen aktiv ist, kannst du deine zugeordneten Geräte und deine Einwilligung unter **Meine Geräte** einsehen und widerrufen.
