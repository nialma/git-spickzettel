# 02 – Tags und Versionen

Tags markieren einen bestimmten Commit dauerhaft, meistens eine fertige Version. Anders als ein Branch bewegt sich ein Tag nicht weiter, er zeigt immer auf genau denselben Stand.

## Versionsnummern nach SemVer

Aufbau: **MAJOR.MINOR.PATCH**, zum Beispiel `1.4.2`

| Stelle | Wann erhöhen?                                       | Beispiel      |
| ------ | --------------------------------------------------- | ------------- |
| MAJOR  | Änderungen, die nicht mehr rückwärtskompatibel sind | 1.4.2 → 2.0.0 |
| MINOR  | Neue Funktionen, bestehendes funktioniert weiter    | 1.4.2 → 1.5.0 |
| PATCH  | Nur Fehlerkorrekturen                               | 1.4.2 → 1.4.3 |

Wird eine Stelle erhöht, beginnen alle Stellen rechts davon wieder bei 0. Die erste fertige Version ist `1.0.0`.

## Tags anzeigen

```bash
git tag
```

Listet alle vorhandenen Tags auf.

## Annotierten Tag anlegen

```bash
git tag -a v1.0.0 -m "Erste vollständige Version"
```

Ein annotierter Tag speichert zusätzlich Autor, Datum und eine Nachricht. Für Versionen ist er deshalb die richtige Wahl.

## Tags hochladen

```bash
git push origin v1.0.0    # einen einzelnen Tag
git push origin --tags    # alle lokalen Tags
```

**Wichtig:** Ein normales `git push` lädt keine Tags hoch. Sie müssen immer ausdrücklich mitgeschickt werden.

## Stand eines Tags ansehen

```bash
git switch --detach v1.0.0
```

Holt den Stand dieser Version ins Arbeitsverzeichnis, ohne einen Branch zu verändern. Zurück geht es mit `git switch main`.
