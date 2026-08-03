# FAQ – Häufige Fragen

Kurze Antworten auf die häufigsten Fragen. Ausführliche Anleitungen stehen im **[[Benutzerhandbuch]]**, **[[Admin-Handbuch]]** und unter **[[Compliance und Revisionssicherheit|Compliance-und-Revisionssicherheit]]**.

### Wie lege ich einen Mitarbeiter an?

Als Admin: **Admin → Mitarbeitende → + Mitarbeiter anlegen**. Vorname, Nachname, E-Mail, Rolle und Eintrittsdatum eingeben und speichern. Der Mitarbeiter erhält automatisch eine Einladungs-E-Mail mit Link zur Passwort-Vergabe. (Voraussetzung: SMTP ist unter **Admin → Allgemein** konfiguriert.)

### Was passiert bei der Löschung eines Mitarbeiters (DSGVO)?

Clokr löscht Mitarbeiter **nicht hart**, sondern **anonymisiert** sie (DSGVO Art. 17): Name, E-Mail, NFC-Karte und Notizen werden entfernt, der Login wird deaktiviert. Zeiteinträge, Urlaub und Überstunden **bleiben erhalten** – wegen der gesetzlichen Aufbewahrungspflicht. Die Aktion läuft über die **Danger Zone** auf der Mitarbeiter-Detailseite mit zusätzlicher Bestätigung.

### Warum kann ich einen abgeschlossenen Monat nicht bearbeiten?

Nach dem **Monatsabschluss** ist der Monat gesperrt und **unveränderlich** – auch für Admins (Revisionssicherheit). Änderungen sind nur über Entsperren + Korrektur + erneuten Abschluss möglich; Korrekturen erzeugen dabei einen neuen Eintrag mit Referenz auf das Original, statt den alten zu überschreiben. Alles wird im Audit-Log protokolliert.

### 8 Stunden am Tag überschritten – ist das illegal?

Nein, nicht automatisch. Die 8-Stunden-Grenze des ArbZG ist ein **Durchschnitt über 24 Wochen / 6 Monate**, kein Tageslimit. Das harte Tageslimit liegt bei **10 h**. Ein Tag mit z. B. 9,75 h ist zulässig; Clokr warnt erst, wenn der rollierende 24-Wochen-Durchschnitt 8 h/Werktag übersteigt.

### Warum darf ich pro Tag nur einen Zeiteintrag anlegen?

Clokr erlaubt genau **einen Eintrag pro Tag und Mitarbeiter** – mit beliebig vielen Pausen innerhalb dieses Eintrags. Existiert bereits ein Eintrag, öffnet sich beim „Neuen Eintrag" automatisch das Bearbeitungsformular.

### Wie funktioniert der Phorest-Import?

Über **Admin → Phorest**: Verbindung eintragen und testen, Phorest-Mitarbeiter den Clokr-Mitarbeitenden zuordnen, dann manuell oder automatisch synchronisieren. Der Import ist **einseitig** (Phorest ist führend → Clokr). Nicht zugeordnete Mitarbeiter werden übersprungen. Details: **[[Phorest-Integration]]**.

### Werden Termine oder Kundendaten aus Phorest gespeichert?

Nein. Termine werden nur als **PII-freier, DSGVO-konformer Read-only-Cache** vorgehalten – **ohne** Kundennamen oder Kontaktdaten. Auf dieser Basis erscheinen schreibgeschützte Kollisionswarnungen in den Urlaubs- und Schicht-Flows.

### Was bedeutet der Vor-/Nachbereitungszeit-Puffer?

Der Puffer (0–30 Min.) erweitert eine importierte Phorest-Schicht um Vor- und Nachbereitungszeit. Er gilt tenant-global und ist **pro Mitarbeiter** auf der Mitarbeiter-Detailseite überschreibbar. Der gepufferte Roster fließt in den schichtbasierten Saldo (§ 615) ein.

### Was passiert bei einer Kollision zwischen Berufsschule und Phorest-Schicht?

Die **Berufsschule hat Vorrang**: Eine kollidierende Phorest-Schicht wird beim Import übersprungen und im Sync-Verlauf entsprechend ausgewiesen.

### Wie storniere ich einen bereits genehmigten Urlaub?

In **Meine Anträge** den genehmigten Antrag öffnen → **Stornierung beantragen**. Die Stornierung muss von einem **anderen** Manager bestätigt werden (Vier-Augen-Prinzip). Solange sie aussteht, bleibt der Urlaub aktiv; Zeiteinträge in diesem Zeitraum werden zunächst als ungültig markiert.

### Wo ändere ich mein Passwort?

Profilmenü oben rechts → **Mein Profil**. Dort lassen sich Passwort, Benachrichtigungen und aktive Sessions verwalten.

### Welche Rollen gibt es?

- **ADMIN** – Vollzugriff (Mitarbeitende, Systemeinstellungen, Audit-Log, Schichten, Import)
- **MANAGER** – Urlaub genehmigen, Reports einsehen, Schichten verwalten
- **EMPLOYEE** – eigene Zeiteinträge, Urlaubsanträge, Überstundenansicht

### Wie lange werden meine Daten aufbewahrt?

Standard sind **10 Jahre** (pro Tenant konfigurierbar, Minimum 2 Jahre). Die Frist startet am Ende des Kalenderjahres der Erstellung; gelöscht wird jährlich zum Stichtag. Hintergründe: **[[Compliance und Revisionssicherheit|Compliance-und-Revisionssicherheit]]**.

### Wie pinne ich eine bestimmte Version?

In der `.env` die Variable setzen, z. B. `CLOKR_VERSION=1.9.2`, und die Container neu starten. Siehe **[[Erste Schritte|Erste-Schritte]]** und **[[Deployment]]**.

### Wo finde ich die technische Dokumentation zum Betrieb?

Im englischen Technical-Reference-Teil: **[[Deployment]]**, **[[Configuration]]**, **[[Database Migrations|Database-Migrations]]**, **[[Security and CVE Handling|Security-and-CVE-Handling]]** und **[[Architecture]]**.
