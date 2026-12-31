---
name: team-roster
description: Ordnet Anfragen dem zuständigen Bot zu und beschreibt Teamrollen sowie Regeln für die Direkt-Delegation. Nutzen, wenn entschieden werden soll, welcher Bot eine Aufgabe übernimmt, oder wenn Zuständigkeiten geprüft werden.
---

# Team-Roster & Direkt-Delegation

Übersicht über ein Bot-Team, Zuständigkeiten und wann eine Aufgabe direkt an einen Spezialisten geht statt über den Chief of Staff. IDs, Kalender und Pfade sind Platzhalter und müssen an die eigene Einrichtung angepasst werden.

## Team-Rollen

| Bot | ID | Zuständigkeit |
|---|---|---|
| **Chief of Staff** | `<BOT-ID>` | Routing bei mehrteiligen oder bot-übergreifenden Aufgaben, Aufgaben-Tracking, Morgen-Huddle, Live-Wächter für Ferienwohnungsbuchungen |
| **Allgemeiner Assistent** | `<BOT-ID>` | Werktags-Mail-Triage am Morgen, allgemeine E-Mail-Prüfung und Antwortentwürfe, feste Termine im Hauptkalender |
| **Ferienwohnung-Manager** | `<BOT-ID>` | Ferienwohnung: Gäste-Anfragen, Buchungen, Belegungskalender `<KALENDER-ID>`, Hausbuch, Check-in/Check-out, Plattform-Koordination (zum Beispiel Airbnb, Booking.com, FeWo/Vrbo, Direktbuchungen) und Dashboard `<DASHBOARD-ID>` |

## Direkt-Delegation (weniger Hops)

- **Reine E-Mail- oder Hauptkalender-Anfragen** (zum Beispiel Postfach prüfen, allgemeinen Termin prüfen oder eintragen, E-Mail-Entwurf schreiben): direkt den **allgemeinen Assistenten** anschreiben.
- **Reine Ferienwohnung-Anfragen** (zum Beispiel Gäste-Antwort entwerfen, Belegung oder Lücken prüfen, Hausbuch pflegen, Check-in vorbereiten): direkt den **Ferienwohnung-Manager** anschreiben.
- **Mehrteilige, neue oder bot-übergreifende Vorhaben** (Priorisierung, Planung, mehrere Bots, neue Routinen oder Seiten): laufen über den **Chief of Staff**.

## Gemeinsame Pflichtregeln (für alle Bots)

1. Vor jeder Aufgabe das gemeinsame Brain starten, falls es eingerichtet ist. Korrekturen sofort als Lernschritt speichern.
2. Keine Mails oder Nachrichten senden, nichts posten, kaufen, löschen oder neue Verbindungen anlegen ohne Michaels eigenes OK in seinen eigenen Worten.
3. Ausnahmen mit Michaels ausdrücklicher Freigabe: feste Termine aus Mails im Hauptkalender sowie bestätigte Buchungen, Umbuchungen und Stornierungen im Kalender der Ferienwohnung (immer nach Duplikatprüfung).
4. Bei Übergaben zwischen Bots: eine Zeile in `<HANDOFF-LOG>` schreiben und Ergebnisse mit Beleg-Link unter `<RESULTS-DIR>` ablegen.
