# CS-02062 Augur Hochwasserabschätzung

## Betriebs- und Organisationshandbuch

| | |
|---|---|
| Bearbeitungsdatum | 1.4.2026 |
| Gever-Dok-Nummer | 4375692 |
| Dokumentstatus | In Arbeit |
| Klassifizierung | intern |
| Autor/-in | Christoph Suter (suter-burri.ch), Georg Heim |
| Herausgabe | BVD |

---

## Inhaltsverzeichnis

1. [Einleitung](#1-einleitung)
   1. [Ziel und Zweck](#11-ziel-und-zweck)
   2. [Gültigkeitsbereich](#12-gültigkeitsbereich)
   3. [Referenzierte Dokumente & Links](#13-referenzierte-dokumente--links)
   4. [Kontaktdaten – Organisation](#14-kontaktdaten--organisation)
2. [Systemübersicht und Beschreibung](#2-systemübersicht-und-beschreibung)
   1. [Allgemein](#21-allgemein)
   2. [Systemarchitektur](#22-systemarchitektur)
   3. [Applikationszugriff](#23-applikationszugriff)
      1. [Rollen und Benutzer](#231-rollen-und-benutzer)
   4. [Betriebsabhängigkeiten zu anderen Services](#24-betriebsabhängigkeiten-zu-anderen-services)
3. [Support, Anfragen und Prozesse](#3-support-anfragen-und-prozesse)
   1. [1st-Level-Support Grundversorgung: Servicedesk KAIO](#311-1st-level-support-grundversorgung-servicedesk-kaio)
   2. [2nd-Level-Support: Service Manager / Fachverantwortlicher](#312-2nd-level-support-service-manager--fachverantwortlicher)
   3. [3rd-Level Support: Lieferant](#313-3rd-level-support-grundversorgung-und-leitsystem-lieferant)
   4. [Betriebszeiten und Verfügbarkeit](#32-betriebszeiten-und-verfügbarkeit)
   5. [Fragen, Incidents & Problems](#33-fragen-incidents--problems)
   6. [Standard Requests](#34-standard-requests-service-anfragen)
   7. [Request for Change (RFC)](#35-request-for-change-rfc--änderungswünsche--weiterentwicklung)
4. [Backup](#4-backup)
5. [Unterbrechung oder Beendigung des Betriebes](#5-unterbrechung-oder-beendigung-des-betriebes)
6. [Finanzen](#6-finanzen)
7. [Dokument-Protokoll](#7-dokument-protokoll)

---

# 1 Einleitung

Augur-Hakesch ist eine webbasierte Applikation zur Hochwasserabschätzung auf Basis der schweizerischen HAKESCH-Methode, neu kalibriert auf ausgewählten Einzugsgebieten unter Verwendung der neuen Niederschlagsklimatologie des Bundesamts für Meteorologie und Klimatologie (MeteoSchweiz). Die Applikation ist Teil der [AUGUR](https://augur.world)-Plattform und wird im Auftrag der Bau- und Verkehrsdirektion des Kantons Bern (BVD) entwickelt und betrieben.

Die Anwendung ermöglicht es, für beliebige Einzugsgebiete in der Schweiz Hochwasserspitzen (HQ) für verschiedene Jährlichkeiten und Klimaszenarien (aktuell, +1.5°C, +2°C, +3°C) zu berechnen. Unterstützte Berechnungsverfahren sind:

- **Modifizierte Fliesszeit (NAM.BE)** – iterative Ermittlung der Konzentrations- und Basiszeit
- **Koella** – klassische HAKESCH-Methode nach Koella
- **Clark-WSL** – modifiziertes Clark-Einheitshydrographen-Verfahren
- **NAM** – Niederschlag-Abfluss-Modell mit GIS-basierter Parameterextraktion

Das System besteht aus einer webbasierten Benutzeroberfläche (Frontend), einer REST-API (Backend), einem asynchronen Aufgaben-Worker für rechenintensive GIS-Analysen sowie einer externen Datenbankinfrastruktur.

## 1.1 Ziel und Zweck

Dieses Handbuch verschafft eine Übersicht des Systems. Die Aufgaben, Kompetenzen und Verantwortlichkeiten (AKV) im Betrieb werden geregelt.

## 1.2 Gültigkeitsbereich

Das Betriebs- und Organisationshandbuch gilt für alle beteiligten Instanzen:

- Betreiber der SaaS-Lösung
- Service Manager
- Fachverantwortliche

### Verwendete Begriffe / Abkürzungen

| Abkürzung | Beschreibung |
|-----------|--------------|
| BVD | Bau- und Verkehrsdirektion des Kantons Bern |
| KAIO | Kantonales Amt für Organisation und Informatik |
| Bedag | Bernische Daten AG |
| FaV | Fachverantwortliche |
| ICT (IKT) | Information and Communication Technology (Informations- und Kommunikations-Technologie) |
| ISDS | Informationssicherheit und Datenschutz |
| SaaS | Software as a Service |
| SM | Service Manager |
| SSO | Single Sign-On – Authentifizierungsverfahren, bei dem sich Benutzer einmalig anmelden und auf mehrere Anwendungen zugreifen können |
| SO | Service Owner |
| RFC | Request for Change = Änderungswunsch |
| HQ | Hochwasserspitzenabfluss (m³/s) |
| GIS | Geoinformationssystem |
| API | Application Programming Interface |
| IdP | Identity Provider |
| ORM | Object-Relational Mapping |

## 1.3 Referenzierte Dokumente & Links

| Nr. | Bezeichnung und Ablage | GEVER Nr. |
|-----|------------------------|-----------|
| 1 | Vertrag GEVER | |
| 2 | ISDS Analyse | |
| 3 | AUGUR Plattform: https://augur.world | – |
| 4 | Augur-Hakesch GitHub Repository | – |
| 5 | | |

## 1.4 Kontaktdaten – Organisation

| **Rolle** | **Name** | **Telefonnummer** | **E-Mail** |
|-----------|----------|-------------------|------------|
| 1st Level Support Grundversorgung Kanton Bern | Service Desk KAIO | +41 31 633 44 44 (Mo–Fr 07:00–17:00) | [ITSM Serviceportal](https://beitsmsprod.service-now.com/ict) |
| Fachverantwortlicher | | | |
| Fachverantwortliche Stv. | | | |
| Service Manager | | | |
| Service Manager Stv. | | | |
| Service Owner | | | |

### Lieferant / Betreiber des Services

| **Rolle** | **Name** | **Telefonnummer** | **E-Mail** |
|-----------|----------|-------------------|------------|
| Zentrale | suter-burri.ch | | |
| Leiter SW Engineering | Christoph Suter | | |
| Ansprechpartner | | | |
| Pikett-Telefon | | | |

---

# 2 Systemübersicht und Beschreibung

## 2.1 Allgemein

> **Diagramm:** `docs/diagrams/01_systemuebersicht.drawio` (in draw.io öffnen)

Augur-Hakesch ist eine webbasierte Fachapplikation für die Hochwasserabschätzung kleiner Einzugsgebiete in der Schweiz. Benutzer können über einen Webbrowser ein Einzugsgebiet definieren (durch Setzen eines Auslaufpunkts auf der Karte), worauf das System automatisch folgende GIS-Analysen durchführt:

- Extraktion des Einzugsgebiets und der Fliessgewässer aus einem digitalen Höhenmodell (DHM)
- Ermittlung der IDF-Parameter (Niederschlag-Intensität-Dauer-Frequenz) aus MeteoSchweiz-Klimadaten
- Bestimmung der Landnutzungs- und Bodenkennwerte (Curve Numbers, Abflussbeiwerte)
- Berechnung der Hochwasserspitzenabflüsse für verschiedene Jährlichkeiten (HQ2–HQ300) und Klimaszenarien

Alle Berechnungen werden serverseitig ausgeführt. Die Ergebnisse werden in interaktiven Diagrammen und Tabellen dargestellt und können als CSV exportiert werden. Projekte lassen sich importieren und exportieren (SQLite/ZIP-Format).

Das System wird als containerbasierte SaaS-Lösung (Docker) betrieben. Datenhaltung erfolgt in einer externen PostgreSQL-Datenbank. Die Authentifizierung erfolgt über Keycloak (SSO).

## 2.2 Systemarchitektur

> **Diagramm:** `docs/diagrams/02_systemarchitektur.drawio` (in draw.io öffnen)

Die Applikation besteht aus mehreren Docker-Containern, die über Docker Compose orchestriert werden:

```
Browser (HTTPS)
      |
      v
[view: SvelteKit Frontend :3000]
      |             |
      | REST/JSON   | Prisma ORM (direkt auf DB)
      v             v
[api: FastAPI Backend :8000]   [PostgreSQL Datenbank]
      |
      | Celery Tasks (asynchron)
      v
[worker-heavy: Celery :—]  (RAM-Limit 16 GB)
[worker-light: Celery :—]  (RAM-Limit 8 GB)
      |
      v
[redis: Redis :6379]   (Message Broker & Result Backend)
      
[Keycloak IdP :443]   (externe Auth-Instanz, https://id.augur.world)
[monitor: Monitoring-Service]  (optional, externe Überwachung)
```

### Dienste und Technologien

| Service | Technologie | Port | Beschreibung |
|---------|-------------|------|--------------|
| **api** | FastAPI (Python 3.13) | 8000 | REST-API für Berechnungen und Datenverwaltung |
| **view** | SvelteKit (Node.js 23) | 3000 | Webbasiertes Frontend (Browser) |
| **worker-heavy** | Celery (Python) | — | Asynchroner Worker für rechenintensive GIS-Operationen (bis 16 GB RAM) |
| **worker-light** | Celery (Python) | — | Asynchroner Worker für leichte Berechnungen (bis 8 GB RAM) |
| **redis** | Redis 8.2 | 6379 | Message Broker und Result Backend für Celery |
| **dashboard** | Flower | 5556 | Celery Task-Monitoring (nur Entwicklungsumgebung) |
| **PostgreSQL** | extern | 5432 | Persistente Datenhaltung (Projekte, Benutzer, Berechnungsresultate) |
| **Keycloak** | extern (https://id.augur.world) | 443 | Identity Provider für Authentifizierung |
| **monitor** | Python-Dienst | — | Externe Überwachung von CPU, RAM, Disk; E-Mail-Alerting |

### Statische GIS-Daten

Folgende statische Rasterdaten werden beim Initialisieren des Systems heruntergeladen und im API-Container unter `/usr/src/app/data` abgelegt:

- Digitales Höhenmodell (DHM) der Schweiz
- MeteoSchweiz Niederschlagsklimatologie (IDF-Raster, aktuelle und Klimaszenario-Daten)
- Bodentyp- und Landnutzungsdaten

## 2.3 Applikationszugriff

Der Zugriff erfolgt ausschliesslich über einen Webbrowser (Chrome, Firefox, Edge, Safari – aktuelle Versionen). Eine Installation auf dem Gerät des Benutzers ist nicht erforderlich.

**URL:** Wird durch den Betreiber festgelegt (produktive Instanz).

**Authentifizierung:** Die Anmeldung erfolgt über Keycloak (SSO). Benutzer werden über ihren organisationseigenen Identity Provider oder direkt in Keycloak verwaltet. Nach der Anmeldung erhält die Applikation ein JWT-Token, das für alle API-Anfragen verwendet wird.

**Zweifaktor-Authentifizierung:** Kann in Keycloak pro Realm/Benutzergruppe konfiguriert werden.

### 2.3.1 Rollen und Benutzer

In der aktuellen Version von Augur-Hakesch wird die Benutzerverwaltung über Keycloak geregelt. Jeder authentifizierte Benutzer erhält Zugriff auf seine eigenen Projekte. Folgende funktionale Rollen sind im System vorgesehen:

| **Gruppe** | **Recht** | **Beschreibung** |
|------------|-----------|------------------|
| Benutzer (authentifiziert) | Read / Write (eigene Projekte) | Vollzugriff auf eigene Projekte: Erstellen, Bearbeiten, Berechnen, Exportieren und Löschen eigener Projekte. Kein Zugriff auf Projekte anderer Benutzer. |
| Administrator | Read / Write / Admin | Gleiche Rechte wie Benutzer, zusätzlich Zugriff auf System-Monitoring-Endpoints, Benutzerverwaltung via Keycloak-Admin-Console, News-Verwaltung, Support-Ticket-Verwaltung. |

Benutzerverwaltung (Anlegen, Mutieren, Sperren) erfolgt über die Keycloak Admin Console durch den Administrator.

| **Gruppe** | **Benutzername** | **Konto** |
|------------|------------------|-----------|
| Benutzer | (gemäss Keycloak-Realm) | Persönliches Benutzerkonto |
| Administrator | (gemäss Keycloak-Realm) | Persönliches Benutzerkonto |

## 2.4 Betriebsabhängigkeiten zu anderen Services

| **Abhängigkeit** | **Typ** | **Beschreibung** | **Auswirkung bei Ausfall** |
|------------------|---------|------------------|---------------------------|
| PostgreSQL Datenbank | extern, kritisch | Persistente Datenhaltung aller Projekte, Benutzer und Berechnungsresultate | Applikation nicht nutzbar (Daten nicht lesbar/schreibbar) |
| Keycloak IdP | extern, kritisch | Authentifizierung aller Benutzer | Login nicht möglich, kein Zugriff auf Applikation |
| Redis | intern (Container) | Message Broker und Result Backend für Celery Task Queue | Asynchrone Berechnungen (NAM, ClarkWSL, Koella) nicht möglich |
| MeteoSchweiz / GIS-Daten | statisch (lokal) | IDF-Klimaraster und DHM-Daten; werden einmalig beim Setup heruntergeladen | Bereits initialisiertes System funktioniert; Neuinstallation ohne Internetverbindung nicht möglich |

---

# 3 Support, Anfragen und Prozesse

> **Diagramm:** `docs/diagrams/03_support_prozess.drawio` (in draw.io öffnen)

Anfragen, Störungen und Änderungswünsche werden direkt über das in der Applikation integrierte Ticketing-System erfasst. Dieses informiert automatisch den Fachverantwortlichen und die Programmierer (suter-burri.ch). Fachverantwortlicher und Programmierer entscheiden gemeinsam über das weitere Vorgehen.

## 3.1 Ticketing-System

Augur-Hakesch verfügt über ein eingebautes Kontakt- und Ticketing-System, erreichbar direkt in der Webapplikation unter dem Menüpunkt «Support». Jeder angemeldete Benutzer kann dort ein Ticket erfassen.

**Ablauf:**
1. Benutzer erfasst Ticket (Betreff, Beschreibung, Priorität) im Support-Formular der Applikation
2. Das System benachrichtigt automatisch per E-Mail den Fachverantwortlichen und die Programmierer (suter-burri.ch)
3. Fachverantwortlicher und Programmierer beurteilen das Ticket gemeinsam und entscheiden über das Vorgehen (Bugfix, Weiterentwicklung, Ablehnung oder Zurückstellung)
4. Der Benutzer wird über den Fortschritt im Ticketing-System informiert

### 3.1.1 1st-Level-Support Grundversorgung: Servicedesk KAIO

Der Servicedesk KAIO ist die Anlaufstelle für Probleme der **Grundversorgung** (Notebook, Internetverbindung, Browser, Netzwerkzugang). Für Fragen zur Applikation selbst wird das integrierte Ticketing-System verwendet.

### 3.1.2 2nd-Level-Support: Fachverantwortlicher und Programmierer

Tickets, die über das Ticketing-System eingehen, werden direkt durch den Fachverantwortlichen (BVD) und die Programmierer (suter-burri.ch) bearbeitet. Es gibt keinen dazwischenliegenden Service-Manager-Eskalationsstufe für applikationsbezogene Anfragen.

### 3.1.3 3rd-Level Support Grundversorgung und Leitsystem: Lieferant

Für komplexe technische Probleme, die über das Ticketing-System gemeldet werden, entscheiden Fachverantwortlicher und Programmierer gemeinsam über die Umsetzung und Priorisierung.

## 3.2 Betriebszeiten und Verfügbarkeit

Die Applikation wird nach dem Prinzip **Best Effort** betrieben. Es besteht keine Verfügbarkeitsgarantie (kein SLA, keine 99%-Verfügbarkeit). Ausfälle von bis zu einer Woche sind im Rahmen des normalen Betriebs möglich und werden toleriert.

Geplante Wartungsarbeiten werden über das News-System der Applikation kommuniziert. Ein automatischer Monitor-Dienst überprüft alle 5 Minuten die Systemressourcen (CPU, RAM, Disk) und verschickt E-Mail-Alarme bei kritischen Schwellwerten (Standard: >90%).

| **Aspekt** | **Ausprägung** |
|------------|----------------|
| Betriebsmodell | Best Effort |
| Verfügbarkeitsgarantie | Keine (kein SLA) |
| Tolerierter Ausfall | Bis ca. 1 Woche |
| Reaktionszeit auf Tickets | Nach Möglichkeit, keine Frist garantiert |
| Betriebszeiten Programmierer | Werktags, nach Vereinbarung |

## 3.3 Fragen, Incidents & Problems

Störungen werden vom Benutzer über das integrierte Ticketing-System gemeldet. Fachverantwortlicher und Programmierer priorisieren und beheben Probleme nach Möglichkeit.

Typische Störungsbilder:

| **Symptom** | **Mögliche Ursache** | **Massnahme** |
|-------------|----------------------|---------------|
| Login schlägt fehl | Keycloak nicht erreichbar oder Benutzer gesperrt | Ticket erfassen; Administrator prüft Keycloak |
| Berechnung startet nicht / bleibt hängen | Celery Worker ausgefallen oder Redis nicht erreichbar | Ticket erfassen; Programmierer prüft Container-Status |
| Kartenanzeige leer / Geodaten fehlen | GIS-Daten nicht initialisiert | Ticket erfassen |
| Applikation nicht erreichbar | Container ausgefallen | Ticket erfassen; Programmierer startet Dienste neu |

## 3.4 Standard Requests (Service Anfragen)

### 3.4.1 Passwort Reset

Passwortverwaltung erfolgt über Keycloak. Benutzer können ihr Passwort über die Keycloak-Anmeldeseite selbst zurücksetzen (sofern Self-Service aktiviert) oder ein Ticket erfassen. Der Administrator setzt das Passwort über die Keycloak Admin Console zurück.

### 3.4.2 Usermutation, Eintritt, Austritt

Benutzermutationen erfolgen durch den Administrator direkt in der Keycloak Admin Console. Bei Eintritt und Austritt von Mitarbeitenden ist der Fachverantwortliche zu informieren.

## 3.5 Request for Change (RFC) / Änderungswünsche / Weiterentwicklung

Änderungswünsche werden über das integrierte Ticketing-System erfasst. Fachverantwortlicher und Programmierer (suter-burri.ch) entscheiden gemeinsam, ob und wann ein Wunsch umgesetzt wird. Es besteht kein Anspruch auf Umsetzung. Der Source Code wird im GitHub-Repository versioniert.

---

# 4 Backup

## Datenbankbackup (PostgreSQL)

Die gesamte persistente Datenhaltung (Projekte, Berechnungsresultate, Benutzerdaten) liegt in der externen PostgreSQL-Datenbank. Der Datenbankbetreiber ist verantwortlich für:

- Tägliche automatisierte Backups der PostgreSQL-Datenbank
- Aufbewahrung der Backups gemäss den Vorgaben der BVD (empfohlen: mind. 30 Tage)
- Regelmässige Überprüfung der Wiederherstellbarkeit

## Projektexport / Datensicherung durch Benutzer

Augur-Hakesch bietet eine eingebaute Export-Funktion: Einzelne Projekte können als SQLite-Datei oder ZIP-Archiv heruntergeladen werden. Dies ermöglicht eine Datensicherung auf Projektebene durch den Benutzer selbst.

## Statische GIS-Daten

Die statischen GIS-Daten (DHM, MeteoSchweiz-Klimaraster) werden beim Setup heruntergeladen und lokal gespeichert. Diese Daten sind öffentlich verfügbar und können bei Bedarf erneut heruntergeladen werden (`task init`). Ein separates Backup ist empfohlen, um Wiederherstellungszeiten zu minimieren.

## Keycloak

Konfiguration und Benutzerdaten des Keycloak-Realms sollten regelmässig exportiert und gesichert werden (Realm-Export via Keycloak Admin Console oder CLI).

## Wiederherstellung

Die Applikation kann jederzeit aus dem Source Code und einem Datenbankbackup wiederhergestellt werden. Das Vorgehen ist im Repository dokumentiert (`README.md`). Ziel-Wiederherstellungszeit (RTO): **< 4 Stunden** bei vollständigem Systemausfall mit verfügbarem Datenbankbackup.

---

# 5 Unterbrechung oder Beendigung des Betriebes

## 5.1 Massnahmen zur Beendigung des Betriebes

Wird der Betrieb beendet, werden die Daten zuvor final gesichert und dem jeweiligen Datenbesitzer ausgehändigt. Die Löschung der Daten und der Rückbau werden erst nach Bestätigung durch die Kundenseite durchgeführt. Dies sollte spätestens 6 Monate nach Beendigung des Betriebes geschehen.

Die nachgeführte Dokumentation und der Source Code werden der Auftraggeberin (BVD) übergeben.

Konkrete Schritte:
1. Finales Datenbankbackup erstellen und an BVD übergeben
2. Projektexporte aller Benutzer erstellen und sichern
3. Keycloak Realm exportieren
4. Source Code und Dokumentation übergeben
5. Container und Infrastruktur nach Freigabe abbauen
6. Datenlöschung bestätigen

## 5.2 Migration

Wird das System migriert (z.B. am Ende des Lebenszyklus der Betriebsverpflichtung oder bei Neuvergabe), unterstützt der aktuelle Betreiber die Migration. Das Vorgehen kann gemäss Kapitel 4 bzw. 5.1 ablaufen.

Da die Anwendung auf Standard-Technologien (Docker, PostgreSQL, Keycloak) basiert und der Source Code übergeben wird, ist ein Betreiberwechsel mit überschaubarem Aufwand möglich.

---

# 6 Finanzen

Ein gültiger Wartungs- und Betriebsvertrag mit dem Lieferanten (suter-burri.ch) ist Voraussetzung für den Betrieb. Der Vertrag regelt:

- Betriebsleistungen (Hosting, Updates, Monitoring)
- Support-Leistungen und Reaktionszeiten
- Weiterentwicklungsleistungen (nach Aufwand oder Pauschal)

Referenz: Vertrag GEVER Nr. (siehe Kapitel 1.3)

---

# 7 Dokument-Protokoll

## 7.1 Änderungskontrolle

| **Version** | **Name** | **Datum** | **Bemerkungen** |
|-------------|----------|-----------|-----------------|
| 0.1 | Christoph Suter / Georg Heim | 01.04.2026 | Ersterstellung |
| | | | |

## 7.2 Prüfung

| **Version** | **Name** | **Datum** | **Bemerkungen** |
|-------------|----------|-----------|-----------------|
| 0.1 | | | |
| | | | |

## 7.3 Freigabe

| **Version** | **Name** | **Datum** | **Bemerkungen** |
|-------------|----------|-----------|-----------------|
| | | | |
