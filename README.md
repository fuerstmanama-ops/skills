# Persönliche Skill-Sammlung

Dieses Repository ist eine Sammlung von **AI-Agent-Skills**. Ein Skill ist eine kurze Anleitung in einer `SKILL.md`-Datei. Agenten wie Cursor, Claude Code oder Codex können diese Anleitung laden, wenn sie zu einer Aufgabe passt.

Das Repository ist **kein** Programm und enthält nicht den Quellcode der Skills-CLI. Zum Installieren wird das öffentliche Werkzeug `npx skills` verwendet.

Es ist als Fork von [vercel-labs/skills](https://github.com/vercel-labs/skills) entstanden. Der CLI-Code wurde entfernt; übrig bleibt eine schlanke Sammlung eigener Skills.

## Ordnerstruktur

Jeder Skill liegt in einem eigenen Ordner unter `skills/`:

```text
skills/
├── kurz-zusammenfassen/
│   └── SKILL.md
├── mein-schreibstil/
│   └── SKILL.md
├── team-roster/
│   └── SKILL.md
└── unstoppable/
    └── SKILL.md
vorlagen/
├── skill-vorlage.md
└── ANLEITUNG.md
```

- `skills/<skill-name>/SKILL.md` ist der Ort, an dem die Skills-CLI Skills in einem Repository findet.
- Der Ordnername sollte zum Feld `name` in der Datei passen.
- `vorlagen/` enthält eine Kopiervorlage und eine kurze Anleitung. Die Vorlage heißt bewusst nicht `SKILL.md`, damit die CLI sie nicht als Skill findet.

Eine `SKILL.md` beginnt mit einem YAML-Kopf (Frontmatter) und zwei Pflichtfeldern:

```markdown
---
name: kurz-zusammenfassen
description: Was der Skill tut und wann der Agent ihn verwenden soll.
---

# Titel

Die eigentliche Anleitung für den Agenten.
```

- `name`: kurzer Bezeichner in Kleinbuchstaben, Wörter mit Bindestrich getrennt
- `description`: ein bis zwei Sätze, **was** der Skill tut und **wann** er greifen soll

## Skills installieren

Node.js muss installiert sein. Danach im Terminal:

```bash
# Alle Skills aus diesem Repository anzeigen
npx skills add fuerstmanama-ops/skills --list

# Skills interaktiv installieren
npx skills add fuerstmanama-ops/skills

# Nur einen bestimmten Skill installieren
npx skills add fuerstmanama-ops/skills --skill kurz-zusammenfassen
```

Ohne weiteren Schalter landen die Skills im aktuellen Projekt. Mit `-g` werden sie für den Benutzer global installiert.

Weitere Befehle der CLI (Aktualisieren, Entfernen, Suchen) stehen in der Hilfe:

```bash
npx skills --help
```

## Neuen Skill hinzufügen

1. Vorlage kopieren: `vorlagen/skill-vorlage.md` nach `skills/<skill-name>/SKILL.md`
2. `name` und `description` anpassen
3. Die Anleitung darunter schreiben
4. Die Änderung committen und nach `main` bringen

Die ausführliche Schritt-für-Schritt-Anleitung steht in [`vorlagen/ANLEITUNG.md`](vorlagen/ANLEITUNG.md).

Dieses Repository ist öffentlich. In Skills gehören keine persönlichen Daten wie Adressen, Steuernummern, E-Mail-Adressen oder Telefonnummern.

## Vorhandene Skills

| Skill | Zweck |
| --- | --- |
| [`kurz-zusammenfassen`](skills/kurz-zusammenfassen/SKILL.md) | Beispiel-Skill: fasst einen Text in wenigen klaren Punkten zusammen |
| [`mein-schreibstil`](skills/mein-schreibstil/SKILL.md) | Schreibt Antwortentwürfe im persönlichen Stil von Michael |
| [`team-roster`](skills/team-roster/SKILL.md) | Beschreibt Bot-Rollen, Zuständigkeiten und wann direkt delegiert wird |
| [`unstoppable`](skills/unstoppable/SKILL.md) | Gemeinsames Brain für Bots; braucht `brain.py` aus dem Projekt unstoppable-grokbot |

## Lizenz

[MIT](LICENSE)
