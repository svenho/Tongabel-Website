# Design: Tongabel Webseite

**Datum:** 2026-05-18

## Überblick

Eine einzelne, statische `index.html`-Datei ohne externe Abhängigkeiten. Die Seite ist mobil-optimiert und zeigt genau einen großen Button. Ein Klick spielt einen Sinuston (D4) für 10 Sekunden ab. Ein zweiter Klick während der Wiedergabe stoppt den Ton sofort.

## Architektur

- Eine einzige Datei: `index.html`
- Kein Build-Prozess, keine externen Bibliotheken
- Web Audio API für Tonerzeugung (im Browser nativ verfügbar)

## Visuelles Design

- Hintergrund: fast schwarz (`#111111`)
- Text/Akzent: helles Grau oder Weiß
- Button: groß, zentriert (vertikal und horizontal per Flexbox), runde Ecken, responsiv via `vmin`-Einheiten
- Kein unnötiger Inhalt außer dem Button

## Ton

- Wellenform: Sinus (`sine`)
- Frequenz: D4 = 293,66 Hz
- Dauer: 10 Sekunden
- Fade-out: sanftes Gain-Ramp am Ende (letzte ~0,3 Sekunden), um ein hartes Klicken zu vermeiden
- Toggle-Verhalten: läuft der Ton bereits, wird er beim erneuten Klick sofort gestoppt

## Mobil-Optimierung

- `<meta name="viewport" content="width=device-width, initial-scale=1">`
- `touch-action: manipulation` am Button (verhindert Doppeltipp-Zoom)
- Keine hover-only Styles; Feedback über `:active`-State

## Zustandslogik

| Zustand | Klick-Aktion |
|---|---|
| Kein Ton aktiv | Ton starten (10 s) |
| Ton läuft | Ton sofort stoppen |
| Ton endet automatisch | Zurück zu „kein Ton aktiv" |

## Dateistruktur

```
Website/
└── index.html
```
