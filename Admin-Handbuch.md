# Admin-Handbuch

Dieses Handbuch richtet sich an Administratoren und Manager. Es beschreibt die Verwaltungsfunktionen im Admin-Bereich. Die Endnutzer-Sicht steht im **[[Benutzerhandbuch]]**.

## Rollen

| Rolle       | Rechte                                                                       |
| ----------- | ---------------------------------------------------------------------------- |
| `ADMIN`     | Vollzugriff: Mitarbeitende, Systemeinstellungen, Audit-Log, Schichten, Import |
| `MANAGER`   | Urlaub genehmigen, Reports einsehen, Schichten verwalten                     |
| `EMPLOYEE`  | Eigene Zeiteinträge, Urlaubsanträge, Überstundenansicht                      |

## Aufbau des Admin-Bereichs

Die Admin-Navigation ist in fünf Gruppen gegliedert:

- **PERSONAL** – Mitarbeitende · Urlaubsverwaltung (inkl. Sonderurlaubs-Typen als Tab) · Betriebsurlaub
- **PLANUNG** – Schichtplan · Verfügbarkeit
- **COMPLIANCE** – Monatsabschluss · Audit & Log
- **DATEN** – CSV Import · DATEV Export
- **SYSTEM** – Allgemein · Branding & Themes · Integrationen · Phorest

---

## PERSONAL

### Mitarbeitende

**Admin → Mitarbeitende** – Liste aller Mitarbeitenden mit Detailseite pro Person.

**Anlegen:** **+ Mitarbeiter anlegen** → Pflichtfelder Vorname, Nachname, E-Mail, Rolle, Eintrittsdatum. Optional: Personalnummer, Bundesland (für Feiertage), Arbeitszeitmodell. Nach dem Speichern geht automatisch eine Einladungs-E-Mail raus.

**Arbeitszeitmodelle:**

- **Feste Wochenstunden (FIXED_WEEKLY)** – wöchentliche Stunden mit Verteilung auf Wochentage (z. B. 40 h/Woche, Mo–Fr je 8 h). Tägliches Soll; Feiertage und Urlaub reduzieren die Sollstunden. Vertragswechsel sind nur zum Monatsersten möglich.
- **Monatsstunden (MONTHLY_HOURS)** – monatliches Stundenbudget für flexible Arbeit / Minijob. Kein tägliches Soll, keine Feiertags- oder Abwesenheitsabzüge. Optional ohne Stundenlimit (reine Zeiterfassung).

Auf der Mitarbeiter-Detailseite (Tabs: Stammdaten, Arbeitszeit, Urlaub, Berechtigungen, Danger Zone) werden Stammdaten, Arbeitszeitmodell und Urlaubskonfiguration gepflegt. Hier lässt sich auch der Phorest-Puffer individuell überschreiben (siehe **[[Phorest-Integration]]**).

**DSGVO – Mitarbeiter löschen (Anonymisierung):** Ausgeschiedene Mitarbeiter werden **nicht** hart gelöscht, sondern anonymisiert (Art. 17 DSGVO) – erreichbar über die **Danger Zone** auf der Detailseite mit zusätzlicher Bestätigung:

- Name → „Gelöscht / GELÖSCHT-XXX"
- E-Mail → anonymisiert, Login deaktiviert
- NFC-Karte / WiFi-MACs → entfernt
- Zeiteinträge, Urlaub, Überstunden → **bleiben erhalten** (gesetzliche Aufbewahrungspflicht)

Details siehe **[[Compliance und Revisionssicherheit|Compliance-und-Revisionssicherheit]]**.

### Urlaubsverwaltung

**Admin → Urlaubsverwaltung** – jahresbezogener Gesamtüberblick. Die Urlaubskonfiguration **pro Mitarbeiter** liegt auf der Mitarbeiter-Detailseite:

- Jahresanspruch in Tagen
- Übertrag aus dem Vorjahr (manuell oder automatisch nach Monatsabschluss)
- Verfallsdatum für Resturlaub (Standard: 31. März des Folgejahres)

**Tab „Sonderurlaub"** – Konfiguration der Sonderurlaubstypen (Typ, gesetzliche Grundlage, Anzahl Tage), z. B. Hochzeit (2 Tage), Umzug (1 Tag), Todesfall (3 Tage).

### Betriebsurlaub

**Admin → Betriebsurlaub** – firmenweite Schließzeiten. Zeitraum und Name eintragen, Ausnahmen für einzelne Mitarbeitende möglich. Betriebsurlaub wird automatisch vom Urlaubsanspruch abgezogen.

---

## PLANUNG

### Schichtplan

**Admin → Schichtplan** – Wochenpläne pro Mitarbeiter. Schichtvorlagen erstellen (Name, Beginn, Ende, Pausen), Wochenplan zuweisen, einzelne Tage abweichend überschreiben.

### Verfügbarkeit

**Admin → Verfügbarkeit** – hinterlegte Verfügbarkeiten der Mitarbeitenden als Grundlage für die Schichtplanung.

---

## COMPLIANCE

### Monatsabschluss

Der Monatsabschluss friert den Überstunden-Saldo eines Monats ein:

1. **Admin → Monatsabschluss → Monat auswählen**
2. Alle Mitarbeiter prüfen (fehlende Einträge, offene Genehmigungen)
3. **Abschließen** – der Monat ist danach gesperrt und unveränderlich

> Gesperrte Monate können nur über Entsperren + Korrektur + erneuten Abschluss geändert werden. Jede Änderung wird im Audit-Log protokolliert. Korrekturen an gesperrten Monaten erzeugen einen neuen Korrektureintrag mit Referenz auf das Original – nie ein Inplace-Update.

Der Monatsabschluss läuft auch automatisch per Cron; das System benachrichtigt Manager bei fehlenden Einträgen.

### Audit & Log

**Admin → Audit** – vollständige Protokollierung aller Änderungen:

- Wer hat was wann geändert (inkl. IP-Adresse und User-Agent)
- Vor- und Nachher-Werte bei Updates
- Nicht löschbar, nicht editierbar

---

## DATEN

### CSV Import

**Admin → CSV Import** – Massendaten per CSV importieren (Upload → Vorschau → Importieren):

- **Mitarbeiter-Import**: Name, E-Mail, Rolle, Eintrittsdatum, Arbeitsstunden
- **Zeiteintrags-Import**: Mitarbeiternummer, Datum, Beginn, Ende, Pausen

CSV-Vorlagen stehen zum Download bereit.

### DATEV Export

**Admin → DATEV Export** – Export der Lohn-/Zeitdaten im DATEV-CSV-Format zur Weitergabe an die Lohnbuchhaltung. Monat wählen, exportieren, CSV herunterladen.

---

## SYSTEM

### Allgemein (Systemeinstellungen)

**Admin → Allgemein** – unternehmensweite Einstellungen und Feature-Toggles:

| Einstellung     | Beschreibung                                       |
| --------------- | -------------------------------------------------- |
| Bundesland      | Bestimmt die gesetzlichen Feiertage                |
| Zeitzone        | Zuordnung von Zeitstempeln                         |
| 2FA             | E-Mail-OTP bei Login aktivieren                    |
| Session-Timeout | Automatische Abmeldung nach Inaktivität            |
| Account-Lockout | Sperrung nach X Fehlversuchen                      |
| SMTP            | E-Mail-Versand konfigurieren                       |
| API-Schlüssel   | Programmatischer Zugriff für externe Tools         |

### Branding & Themes

**Admin → Branding & Themes** – Erscheinungsbild und Farbthemes (Pflaume, Nacht, Wald, Schiefer).

### Integrationen (WiFi-Präsenz)

**Admin → Integrationen** – Anwesenheitserkennung über WLAN-Präsenz. Präsenzquellen konfigurieren und Geräte den Mitarbeitenden zuordnen. WiFi-Auto-Stempeln erfordert eine Einwilligung pro Mitarbeiter (Opt-In, DSGVO Art. 6 – siehe **[[Compliance und Revisionssicherheit|Compliance-und-Revisionssicherheit]]**).

> **Hinweis:** „Integrationen" ist **nicht** Phorest – Phorest hat einen eigenen Tab.

### Phorest

**Admin → Phorest** – Import von Schichten aus der Salon-Software Phorest. Ausführlich beschrieben in **[[Phorest-Integration]]**.

---

Weiterführend: **[[Phorest-Integration]]** · **[[Compliance und Revisionssicherheit|Compliance-und-Revisionssicherheit]]**
