# website_flogge

Persönliche Autorenwebsite — gebaut mit [Astro](https://astro.build).

## Setup

```bash
npm install
npm run dev
```

Öffne `http://localhost:4321` im Browser.

## Build

```bash
npm run build
```

Output landet in `dist/`.

## Design

Konzept: **Erst Signal. Dann Stille.** Ein Sachbuch über KI, ein Memoir über den Stillstand.

- Erkennungszeichen ist die Signal-Linie (`src/components/SignalLine.astro`): erst ein unruhiges Signal, dann eine flache Linie. Sie taucht im Hero, im Hörbereich und beim Kontakt auf.
- Farben: Nacht (#141210), Papier (#f3efe7) und Signal-Orange (#ff5b29) aus dem Cover von „Warum KI kein Hype ist“. Die Abschnitte wechseln zwischen dunkel, hell und orange.
- Schriften: Bricolage Grotesque für Überschriften und Zahlen, Newsreader für Fließtext, Instrument Sans für Bedienelemente.
- Die Startseite liegt in `src/components/HomeContent.astro`, mit deutschem und englischem Text nebeneinander. `/` und `/en/` binden nur diese Komponente ein.
