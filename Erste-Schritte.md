# Erste Schritte

Diese Anleitung bringt dich von null zu einer laufenden Clokr-Instanz mit dem ersten echten Mitarbeiter. Clokr wird selbst gehostet und über Docker Compose betrieben.

## Voraussetzungen

- [Docker](https://docs.docker.com/get-docker/) und Docker Compose
- Ein Server oder lokaler Rechner mit mindestens 1 GB RAM

## Installation

Lade die Konfigurationsdateien herunter und lege deine `.env` an:

```bash
curl -fsSLO https://raw.githubusercontent.com/sebastianzabel/clokr/main/docker-compose.prod.yml
curl -fsSLO https://raw.githubusercontent.com/sebastianzabel/clokr/main/.env.example
cp .env.example .env
```

## Konfiguration

Öffne `.env` und trage deine Werte ein. Die drei Secrets müssen zufällige Strings mit mindestens 32 Zeichen sein – jeweils einen erzeugst du so:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

```bash
# Pflichtfelder (je ein eigener generierter String)
JWT_SECRET=<generierter-string>
JWT_REFRESH_SECRET=<generierter-string>
ENCRYPTION_KEY=<generierter-string>

# URL, unter der Clokr erreichbar ist
CORS_ORIGIN=http://example.com:3000
APP_URL=http://example.com:3000
```

> Eine vollständige Liste aller Umgebungsvariablen findest du unter **[[Configuration]]** und **[[Deployment]]**.

## Starten

```bash
docker compose -f docker-compose.prod.yml up -d
```

Clokr ist danach unter **http://localhost:3000** erreichbar. Die API migriert die Datenbank beim ersten Start automatisch.

## Erster Login

Beim ersten Start werden Demo-Daten angelegt:

| Rolle         | E-Mail           | Passwort          |
| ------------- | ---------------- | ----------------- |
| Administrator | `admin@clokr.de` | `admin1234`       |
| Mitarbeiter   | `max@clokr.de`   | `mitarbeiter5678` |

> **Wichtig:** Ändere die Demo-Passwörter direkt nach dem ersten Login (Profilmenü oben rechts → **Mein Profil**).

## Ersten echten Mitarbeiter anlegen

1. Als Admin anmelden
2. **Admin → Mitarbeitende → + Mitarbeiter anlegen**
3. Pflichtfelder ausfüllen: Vorname, Nachname, E-Mail, Rolle, Eintrittsdatum (optional: Personalnummer, Bundesland, Arbeitszeitmodell)
4. Speichern – der Mitarbeiter erhält automatisch eine Einladungs-E-Mail mit Link zur Passwort-Vergabe

Damit E-Mails versendet werden, konfiguriere SMTP unter **Admin → Allgemein** (siehe **[[Admin-Handbuch]]**).

## Updates

```bash
docker compose -f docker-compose.prod.yml pull
docker compose -f docker-compose.prod.yml up -d
```

## Version pinnen

Um eine bestimmte Release zu fixieren, setze in `.env`:

```bash
CLOKR_VERSION=1.9.2
```

---

**Weiter geht es hier:**

- **[[Benutzerhandbuch]]** – tägliche Nutzung durch Mitarbeitende
- **[[Admin-Handbuch]]** – Verwaltung, Genehmigungen, Import/Export
- **[[Deployment]]** – Produktionsbetrieb und Betrieb im Detail (EN)
