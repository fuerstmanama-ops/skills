# Neuen Skill anlegen

Ein Skill ist ein Ordner mit einer Datei `SKILL.md`. Die Skills-CLI findet Skills in diesem Repository unter `skills/<skill-name>/SKILL.md`.

## Schritte

1. Einen neuen Ordner anlegen, zum Beispiel `skills/mein-neuer-skill/`.
2. Die Vorlage `vorlagen/skill-vorlage.md` dorthin kopieren und als `SKILL.md` speichern.
3. Im YAML-Kopf zwei Felder setzen:
   - `name`: gleicher Name wie der Ordner, nur Kleinbuchstaben und Bindestriche
   - `description`: was der Skill tut und wann er verwendet werden soll
4. Unter dem YAML-Kopf die Anleitung für den Agenten schreiben.
5. Prüfen, dass der Skill gefunden wird:

```bash
npx skills add . --list
```

6. Die Änderung committen und nach `main` bringen. Danach ist der Skill über `npx skills add fuerstmanama-ops/skills` installierbar.

## Gute Beschreibung

Die `description` entscheidet oft, ob ein Agent den Skill lädt. Sie sollte Aufgabe **und** Zeitpunkt nennen.

Beispiel:

```yaml
description: Schreibt eine höfliche Antwort auf eine Gästeanfrage. Nutzen, wenn eine Nachricht an Gäste formuliert oder überarbeitet werden soll.
```

## Was nicht in einen Skill gehört

Dieses Repository ist öffentlich. Deshalb keine persönlichen oder geheimen Angaben speichern, zum Beispiel:

- Adressen
- Steuernummern
- E-Mail-Adressen
- Telefonnummern
- Passwörter oder Zugangsdaten

Solche Angaben gehören in die jeweilige Unterhaltung mit dem Agenten, nicht in die Skill-Datei.
