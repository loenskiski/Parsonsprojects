# Parsonsprojects

Kleine Einheit mit Parsons Problems in LiaScript. Jede Aufgabe dauert ca. 15 Minuten insgesamt und besteht aus zwei Blöcken:

- `scratch/`: Block in Scratch
- `python/`: Block in Python

## Struktur

```
Parsonsprojects/
├── README.md                  # diese Datei
├── course.md                  # Kursdatei (LiaScript), Einstiegspunkt
├── scratch/                   # Kapitel und Aufgaben für Scratch
├── python/                    # Kapitel und Aufgaben für Python
├── .claude/skills/parsons-course/
│   └── SKILL.md               # Konventionen für Claude Code (wird noch ausgearbeitet)
└── .github/
    └── pull_request_template.md
```

## Kursansicht

Nach dem Hochladen auf GitHub kann der Kurs direkt im Browser geöffnet werden:

```
https://liascript.github.io/course/?https://raw.githubusercontent.com/<ORGANISATION>/Parsonsprojects/main/course.md
```

`<ORGANISATION>` durch euren GitHub-Benutzernamen oder Organisationsnamen ersetzen.

## Mitarbeit (Branches und Review)

1. Repository klonen: `git clone https://github.com/<ORGANISATION>/Parsonsprojects.git`
2. Neuen Branch anlegen: `git switch -c aufgabe/<kurzname>`
3. Änderungen machen und committen.
4. Branch hochladen: `git push -u origin aufgabe/<kurzname>`
5. Pull Request auf GitHub öffnen. Mindestens eine andere Person schaut drüber, bevor gemergt wird.
6. Nach dem Merge den Branch löschen und lokal `main` aktualisieren: `git switch main && git pull`

Direkte Commits auf `main` sind nicht vorgesehen.
