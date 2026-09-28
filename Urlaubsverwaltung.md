# Urlaubsverwaltung

Diese Seite beschreibt die betriebsweiten Urlaubsvorgaben (Jahresurlaub, Übertrag und Verfall nach BUrlG/EuGH), Sonderurlaubsregeln und Betriebsurlaub. Zuständig ist der Bereich **Urlaubsverwaltung** in der Seitenleiste (`/admin/vacation`, mehrere Reiter) sowie **Betriebsurlaub** (`/admin/shutdowns`).

> Der frühere eigenständige Bereich „Sonderurlaubs-Typen" (`/admin/special-leave`) wurde in den Reiter **Sonderurlaub** von Urlaubsverwaltung übernommen; alte Lesezeichen leiten automatisch dorthin um.

## Jahresurlaub, anteilig, Übertrag und Verfall

Auf dem Reiter **Standards** legen Sie im Abschnitt **Urlaubsanspruch** die betriebsweiten Grundwerte fest:

- **Jahresurlaub (Basis 5-Tage-Woche)** – die Anzahl Urlaubstage bei Vollzeit auf Basis einer 5-Tage-Woche. Ein Hinweistext zeigt live die anteilige Umrechnung für eine 4-Tage-Woche.
- **Resturlaub verfällt am** – Tag und Monat des Folgejahres, zu dem nicht genommener Resturlaub verfällt

Die **anteilige Berechnung** bei unterjährigem Ein- oder Austritt erfolgt automatisch: Ist bei einem Mitarbeiter ein **Austrittsdatum** gesetzt, wird der Jahresurlaub nach § 5 Abs. 2 BUrlG anteilig berechnet (siehe **[[Mitarbeiter verwalten|Mitarbeiter-verwalten]]**). Für Teilzeitkräfte sorgt auf dem Reiter **Anträge & Krankheit** der Abschnitt **Teilzeit-Urlaub** für eine automatische Pro-Rata-Berechnung nach BUrlG, wenn die Checkbox **Automatische Pro-Rata-Berechnung (BUrlG)** aktiv ist – dazu legen Sie fest, ob eine Vollzeitstelle **5 Tage (Mo–Fr)** oder **6 Tage (Mo–Sa)** umfasst.

Im Abschnitt **Urlaubsübertrag & Mindesturlaub (§ 7 BUrlG)** auf dem Reiter **Anträge & Krankheit** konfigurieren Sie:

- **Gesetzlichen Mindesturlaub durchsetzen (Warnung wenn nicht genommen)**
- **Übertrag ins Folgejahr erfordert Begründung (Krankheit, betriebliche Gründe)**
- **Verfall-Erinnerung ab Monat** (August bis Dezember wählbar) – ab diesem Monat werden Mitarbeiter über verfallenden Urlaub informiert (Hinweispflicht nach EuGH C-684/16)
- **Hinweispflicht – Verfall-Warnungen**: automatischer täglicher Versand (06:00 Uhr) mit frei konfigurierbaren **Schwellwerten (Tage vor Verfall)**, z. B. `60, 30, 14, 7`

<!-- SCREENSHOT file=images/urlaubsverwaltung-01-standards.png role=admin url=/admin/vacation show="Reiter 'Standards' von Urlaubsverwaltung mit den Abschnitten 'Arbeitszeit & Überstunden' und darunter 'Urlaubsanspruch' (Jahresurlaub, Resturlaub verfällt am); der Abschnitt 'Urlaubsübertrag & Mindesturlaub' liegt auf dem Reiter 'Anträge & Krankheit', nicht hier" -->
![Einstellungen für Jahresurlaub und Verfall](images/urlaubsverwaltung-01-standards.png)

## Urlaubsanträge: Vorlaufzeit und Halbtage

Auf dem Reiter **Anträge & Krankheit** im Abschnitt **Urlaubsanträge**:

- **Vorlaufzeit (Tage)** – wie viele Tage im Voraus ein Urlaubsantrag mindestens gestellt werden muss (0 = keine Vorlaufzeit; gilt nicht für Krankmeldungen)
- **Max. Vorausbuchung (Monate)** – wie weit im Voraus Urlaub gebucht werden darf (0 = unbegrenzt)
- Checkbox **Halbe Tage erlauben**

Im Abschnitt **Krankmeldungen** legen Sie fest, ob Mitarbeiter Krankmeldungen selbst eintragen dürfen und nach wie vielen Kalendertagen ein Attest (AU) Pflicht wird (§ 5 Abs. 1 EFZG, Standard 3 Tage).

Im Abschnitt **Heiligabend & Silvester** desselben Reiters bestimmen Sie außerdem, ob der 24.12. bzw. 31.12. als **Normaler Arbeitstag**, **Halber Tag frei** oder **Ganzer Tag frei** gilt, sowie ab welchem Jahr (**Gültig ab Jahr**) diese Regel gilt.

## Abwesenheitsarten: beantragt vs. angeordnet

Clokr unterscheidet zwei Arten von Abwesenheit:

- **Beantragter Urlaub** (Urlaub, Krankheit, Sonderurlaub) durchläuft einen Genehmigungsprozess mit Status und Anspruchsprüfung. Details zum Genehmigen: **[[Genehmigungen]]**.
- **Angeordnete Abwesenheit** (z. B. Berufsschule, Mutterschutz, Elternzeit) wird nicht beantragt, sondern tritt ein und wird entsprechend erfasst.

## Genehmigte Anträge korrigieren

Ist ein bereits genehmigter Urlaubs- oder Sonderurlaubsantrag fehlerhaft, kann eine Managerin oder ein Manager ihn nachträglich korrigieren, ohne ihn zu stornieren. Diese Funktion finden Sie nicht in den Admin-Einstellungen, sondern im Bereich **Team → Anträge** bei einem genehmigten Antrag über die Schaltfläche **Korrigieren**.

**So geht's:**

1. Im Dialog **„Antrag korrigieren"** Art, Zeitraum (**Von**/**Bis**), **Halber Tag** und optional eine **Notiz** anpassen
2. Im Pflichtfeld **Begründung (Pflichtfeld)** angeben, warum korrigiert wird
3. Mit **Bestätigen** speichern

Der Saldo der betroffenen Person wird nach der Korrektur automatisch neu berechnet. Details zum Genehmigungs-Workflow: **[[Genehmigungen]]**.

## Sonderurlaub-Regeln

Auf dem Reiter **Sonderurlaub** verwalten Sie die im Betrieb verfügbaren Sonderurlaubsanlässe als Tabelle mit Anlass, Anzahl Tage, ob ein Nachweis erforderlich ist, ob es sich um eine gesetzliche oder betriebliche Regel handelt, sowie dem Aktiv-Status.

**So geht's – neue Regel anlegen:**

1. Auf **Neue Regel** klicken – Dialog **„Sonderurlaubsregel anlegen"** öffnet sich
2. **Anlass** und optional eine **Beschreibung** eintragen
3. **Tage** festlegen, die bei diesem Anlass gewährt werden
4. Bei Bedarf **Nachweis erforderlich** aktivieren
5. Speichern

Eine bestehende Regel öffnen Sie über **Bearbeiten** in der jeweiligen Zeile; dort lässt sie sich zusätzlich über den Schalter **Aktiv** deaktivieren, ohne sie zu löschen.

<!-- SCREENSHOT file=images/urlaubsverwaltung-02-sonderurlaub.png role=admin url=/admin/vacation show="Reiter 'Sonderurlaub' mit Tabelle mehrerer Sonderurlaubsregeln (Anlass, Tage, Nachweis, Gesetzlich/Betrieblich-Badge, Aktiv-Status) sowie geöffnetem Dialog 'Sonderurlaubsregel anlegen'" -->
![Tabelle der Sonderurlaubsregeln mit Anlage-Dialog](images/urlaubsverwaltung-02-sonderurlaub.png)

## Betriebsurlaub (Schließzeiten)

Über **Betriebsurlaub** in der Seitenleiste (`/admin/shutdowns`) legen Sie unternehmensweite Schließzeiten an, z. B. eine Weihnachtsschließung.

**So geht's:**

1. Auf **+ Betriebsurlaub** klicken – Dialog **„Schließzeit"** öffnet sich
2. **Bezeichnung**, **Startdatum** und **Enddatum** eintragen
3. Checkbox **Vom Urlaubskonto abziehen** setzen, falls die Schließzeit den Jahresurlaub der Mitarbeiter belasten soll
4. Optional eine interne **Notiz** hinterlegen
5. Speichern

**Ausnahmen:** Über die Aktion **Ausnahmen** bei einer Schließzeit können Sie einzelne Mitarbeiter als von ihr ausgenommen kennzeichnen (z. B. wegen Notdienst). Wählen Sie dazu den **Mitarbeiter** aus und tragen optional einen **Grund** ein.

> **Hinweis:** Die Anzeige „Zieht vom Urlaubskonto ab" auf dieser Seite ist zum Zeitpunkt dieser Dokumentation ein reines Datenfeld – ein tatsächlicher automatischer Abzug vom Urlaubskonto der Mitarbeitenden findet dafür (noch) nicht statt. Betriebsurlaub wirkt sich derzeit als Information/Planungszeitraum aus, nicht als automatische Verbuchung. Prüfen Sie den Urlaubsverbrauch betroffener Mitarbeiter im Zweifel manuell.

<!-- SCREENSHOT file=images/urlaubsverwaltung-03-betriebsurlaub.png role=admin url=/admin/shutdowns show="Leerer Zustand 'Keine Betriebsurlaube' (im Demo-Mandanten ist noch keine Schließzeit angelegt) mit geöffnetem Dialog 'Schließzeit' und ausgefüllten Feldern Bezeichnung/Startdatum/Enddatum sowie aktivierter Checkbox 'Vom Urlaubskonto abziehen'" -->
![Betriebsurlaub-Liste mit Anlage-Dialog für eine Schließzeit](images/urlaubsverwaltung-03-betriebsurlaub.png)

## Siehe auch

- **[[Abwesenheiten]]** – Urlaub aus Sicht der Mitarbeitenden beantragen
- **[[Genehmigungen]]** – Anträge prüfen, genehmigen und korrigieren
- **[[Mitarbeiter verwalten|Mitarbeiter-verwalten]]** – Austrittsdatum und Personalstruktur pro Person
- **[[Compliance & Revisionssicherheit|Compliance-und-Revisionssicherheit]]** – BUrlG- und EFZG-Hintergrund der Regeln
