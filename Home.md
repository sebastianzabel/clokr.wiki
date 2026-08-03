# Clokr Wiki

**Clokr** ist eine selbst gehostete, revisionssichere Zeiterfassungs- und Urlaubsverwaltung für deutschsprachige Teams. Sie deckt Arbeitszeiten, Pausen, Überstunden-Saldo, Urlaubsanträge mit BUrlG-konformem Übertrag, ArbZG-Compliance-Prüfungen, NFC-Terminals und die Phorest-Schichtintegration ab – ohne SaaS-Abo, mit deinen Daten auf deinem Server.

> **Für wen?** Kleine bis mittlere Unternehmen, die eine vollständige, rechtskonforme Lösung für Arbeitszeit und Urlaub benötigen (ArbZG, BUrlG, DSGVO, gesetzliche Aufbewahrungsfristen).

---

## 📘 Anwender-Dokumentation (Deutsch)

- **[[Erste Schritte|Erste-Schritte]]** – Installation, erster Login, ersten Mitarbeiter anlegen
- **[[Benutzerhandbuch]]** – Zeiterfassung, Urlaub, Saldo und Profil für Mitarbeitende
- **[[Admin-Handbuch]]** – Verwaltung, Genehmigungen, Monatsabschluss, Import/Export
- **[[Phorest-Integration]]** – Schichtimport aus Phorest, Puffer, Kollisionswarnungen
- **[[Compliance und Revisionssicherheit|Compliance-und-Revisionssicherheit]]** – ArbZG, BUrlG, DSGVO, Aufbewahrung
- **[[FAQ]]** – Häufige Fragen und schnelle Antworten

## 🛠️ Technical Reference (English)

- **[[Deployment]]** – Docker Compose, production setup, updates
- **[[Configuration]]** – Environment variables and tenant settings
- **[[Database Migrations|Database-Migrations]]** – Prisma migration workflow
- **[[Security and CVE Handling|Security-and-CVE-Handling]]** – Vulnerability process
- **[[Architecture]]** – System design, layers, data flow

---

## Funktionsüberblick

- **Zeiterfassung** – Ein-/Ausstempeln, manuelle Einträge, Monatskalender, ein Eintrag pro Tag mit mehreren Pausen, ArbZG-Prüfungen (§ 3, § 4, § 5)
- **Urlaubsverwaltung** – Urlaub, Krankheit, Mutterschutz/Elternzeit, Überstundenausgleich; Genehmigungs- und Stornierungs-Workflow; BUrlG-Übertragsregeln
- **Überstundenkonto** – Saldo-Tracking mit Monatsabschluss, Jahresübertrag und Auszahlung
- **Schichtplanung** – Wochenraster, Vorlagen, Schnellzuweisung
- **Phorest-Integration** – Einseitiger Schichtimport (Phorest führend), PII-freier Read-only-Termincache, Kollisionswarnungen
- **Reports** – Monatsauswertungen, Urlaubsübersicht, PDF- und DATEV-CSV-Export
- **Revisionssicher** – Soft-Delete, vollständiger Audit-Trail, gesperrte Monate immutabel, konfigurierbare Aufbewahrung (Standard 10 Jahre)
- **Weiteres** – In-App-Benachrichtigungen, iCal-Export, optionale 2FA (E-Mail-OTP), 4 Farbthemes, NFC-Desktop-Terminal

## Schnellstart

Der schnellste Weg zu einer laufenden Instanz steht in **[[Erste Schritte|Erste-Schritte]]**: Docker-Compose-Datei laden, Secrets erzeugen, starten – und mit dem Demo-Zugang anmelden.

---

> **Stand:** Clokr 1.9.2 · Diese Wiki-Seiten beschreiben den implementierten Funktionsumfang.
