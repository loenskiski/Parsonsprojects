<!--
author:   Leona
version:  0.1.0
language: de
narrator: Deutsch Female

title:    Parsons Problems: Scratch und Python
subtitle: Kurze Einheit in 15 Minuten pro Aufgabe

import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/master/README.md
import: https://raw.githubusercontent.com/LiaTemplates/ScratchBlocks/0.4.0/README.md
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-Kachel/main/README.md
-->

# Parsons Problems: Scratch und Python

> TODO: Kurzbeschreibung der Einheit, Zielgruppe und Lernziele.

## Lernziele

- TODO Lernziel 1
- TODO Lernziel 2

## Teil 1: Einführung

Bring die Satzteile in die richtige Reihenfolge:

@KachelfolgeN(`[->[(Gestern)]][->[(habe)]][->[(ich)]][->[(gelernt)]]`)

## Teil 2: Scratch

### Aufgabe S1: Begrüßung starten

Das Sprite begrüßt die Spielerin oder den Spieler und bewegt sich danach. Bringe die Blöcke in die richtige Reihenfolge.

<!-- data-randomize="true" -->

@KachelfolgeN(`[->[(wenn grüne Flagge angeklickt)]][->[(gehe zu x: 0 y: 0)]][->[(sage Hallo! für 2 Sekunden)]][->[(bewege 10 Schritte)]]`)

Vergleich mit dem Scratch-Block-Format:

```
[Sprite Katze]
costumes: katze-a, katze-b*

wenn grüne Flagge angeklickt
gehe zu x: (0) y: (0)
sage [Hallo!] für (2) Sekunden
bewege (10) Schritte
```

## Teil 3: Python

### Aufgabe P1: Gerade oder ungerade

Das Programm fragt eine Zahl ab und sagt, ob sie gerade oder ungerade ist. Bringe die Zeilen in die richtige Reihenfolge.

<!-- data-randomize="true" -->

@KachelfolgeN(`[->[(num = input("Zahl eingeben: "))]][->[(mod = num % 2)]][->[(if mod > 0:)]][->[(print("Ungerade Zahl."))]][->[(else:)]][->[(print("Gerade Zahl."))]]`)

Nach dem Lösen kannst du das Programm ausführen:

``` python
num = 7
mod = num % 2
if mod > 0:
    print("Ungerade Zahl.")
else:
    print("Gerade Zahl.")
```
@Pyodide.eval

### Aufgabe P2: Größte Zahl finden

Das Programm sucht die größte Zahl in einer Liste. Bringe die Zeilen in die richtige Reihenfolge.

<!-- data-randomize="true" -->

@KachelfolgeN(`[->[(zahlen = [4, 9, 2])]][->[(groesste = 0)]][->[(for z in zahlen:)]][->[(if z > groesste:)]][->[(groesste = z)]][->[(print("Groesste Zahl:", groesste))]]`)

Prüfe danach die Lösung:

``` python
zahlen = [4, 9, 2]
groesste = 0
for z in zahlen:
    if z > groesste:
        groesste = z
print("Groesste Zahl:", groesste)
```
@Pyodide.eval


