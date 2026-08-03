# Phorest-Integration

Die Phorest-Integration (Flagship-Funktion in Clokr v1.9) importiert Schichten aus der Salon-Software **Phorest** in Clokr. Der Import ist **einseitig**: Phorest ist die führende Quelle (Master), Clokr übernimmt die Daten. Ein Rückschreiben von Abwesenheiten nach Phorest ist **nicht** implementiert.

Die Konfiguration liegt im eigenen Admin-Tab **Admin → Phorest** – getrennt vom Tab „Integrationen" (WiFi-Präsenz).

## Verbindung

Trage die Zugangsdaten deines Phorest-Accounts ein und prüfe sie:

- **Business ID**
- **Branch ID**
- **API-Benutzername** (E-Mail)
- **API-Passwort**
- **Verbindung testen** – prüft die Anmeldung, bevor der erste Sync läuft

## Import-Einstellungen

- **Vor-/Nachbereitungszeit-Puffer** – 0–30 Minuten, tenant-global. Der Puffer erweitert eine importierte Schicht um Vorbereitungs- und Nachbereitungszeit. Er lässt sich **pro Mitarbeiter** auf der Mitarbeiter-Detailseite überschreiben (Vorrang vor dem globalen Wert).
- **Zeitfenster (Tage)** – wie weit in die Zukunft Schichten importiert werden (Standard: 7 Tage).
- **Auto-Sync** – optionaler automatischer Sync per Cron-Zeitplan.

## Mitarbeiter-Zuordnung

Phorest-Mitarbeiter werden mit Clokr-Mitarbeitenden verknüpft. **Nicht zugeordnete** Phorest-Mitarbeiter werden beim Sync übersprungen – ordne alle relevanten Personen zu, damit ihre Schichten importiert werden.

## Synchronisation

Der Sync läuft **manuell** („Jetzt synchronisieren") oder **automatisch** (Auto-Sync). Der Verlauf zeigt je Lauf:

- **Status** – Erfolg / Fehler / Verdächtig
- Anzahl **importierter**, **abgesagter** und **ersetzter** Schichten
- Anzahl wegen **Berufsschule übersprungener** Schichten

### Berufsschule schlägt kollidierende Schicht

Kollidiert eine Phorest-Schicht mit einer Berufsschul-Abwesenheit (`VOCATIONAL_SCHOOL`) in Clokr, hat die Berufsschule Vorrang – die Schicht wird beim Import übersprungen.

## Termine (Appointments) – PII-freier Read-only-Cache

Termine aus Phorest werden ausschließlich als **DSGVO-konformer, PII-freier Read-only-Cache** vorgehalten. Es werden **keine** Kundennamen oder Kontaktdaten gespeichert. Auf Basis dieses Caches erscheinen **schreibgeschützte Kollisionswarnungen** in den Urlaubs- und Schicht-Flows – Clokr verändert dabei nichts in Phorest.

## §615-Hinweis (Roster-Soll)

Aus Phorest importierte Schichten – inklusive der Vor-/Nachbereitungszeit-Puffer – erweitern den Roster-Soll und fließen in den schichtbasierten Saldo (§ 615 Annahmeverzug) ein. Mehr zur rechtlichen Einordnung steht unter **[[Compliance und Revisionssicherheit|Compliance-und-Revisionssicherheit]]**.

## Was Phorest **nicht** tut

- Kein Rückschreiben von Abwesenheiten (Urlaub/Krankheit) nach Phorest
- Keine Speicherung personenbezogener Termindaten (nur PII-freier Cache)
- Keine Änderung von Schichten in Phorest – der Fluss ist strikt Phorest → Clokr

---

Weiter: **[[Admin-Handbuch]]** · **[[Compliance und Revisionssicherheit|Compliance-und-Revisionssicherheit]]**
