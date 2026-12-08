# 01 – Grundlagen

Die Befehle, die man bei jedem Projekt braucht: Repository anlegen, Änderungen vormerken, speichern und den Verlauf ansehen.

## Repository anlegen

```bash
git init -b main
```

Macht den aktuellen Ordner zu einem Git-Repository. `-b main` legt den Hauptbranch direkt als `main` an, statt mit dem alten Standardnamen `master`.

## Identität festlegen (einmalig pro Rechner)

```bash
git config --global user.name "Vorname Nachname"
git config --global user.email "mail@example.de"
```

Jeder Commit wird mit Name und E-Mail gespeichert. Ohne diese Angaben verweigert Git den Commit.

## Status prüfen

```bash
git status
```

Zeigt, welche Dateien geändert, neu oder schon vorgemerkt sind. Das ist der wichtigste Befehl zur Orientierung, im Zweifel immer zuerst `git status`.

## Änderungen vormerken (Staging)

```bash
git add datei.md      # eine bestimmte Datei
git add .             # alle Änderungen im Ordner
```

Legt fest, was in den nächsten Commit kommt. Dadurch lassen sich zusammengehörige Änderungen gezielt gemeinsam speichern.

## Commit erstellen

```bash
git commit -m "Kurze Beschreibung: was und warum"
```

Speichert den vorgemerkten Stand dauerhaft in der Historie. Eine gute Nachricht beschreibt nicht nur, _was_ geändert wurde, sondern auch _warum_, denn genau das sucht man später.

## Verlauf ansehen

```bash
git log            # ausführlich
git log --oneline  # kompakt, eine Zeile pro Commit
```

Zeigt alle bisherigen Commits mit Autor, Datum und Nachricht.

## Änderungen vergleichen

```bash
git diff           # noch nicht vorgemerkte Änderungen
git diff --staged  # bereits vorgemerkte Änderungen
```

Zeigt zeilengenau, was sich geändert hat. Damit lässt sich vor dem Commit prüfen, ob wirklich nur das Gewollte drin ist.

## Typischer Ablauf

```bash
git status
git add .
git commit -m "Beschreibung"
```

Erst schauen, dann vormerken, dann speichern. Dieser Dreischritt wiederholt sich bei jeder Arbeit.
