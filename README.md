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

- Erkennungszeichen ist die Signal-Linie (`src/components/SignalLine.astro`): erst ein unruhiges Signal, dann ein Pause-Zeichen, dann eine ruhige, langsame Welle (bewusst keine flache Linie, die würde wie ein EKG-Stillstand wirken). Am Ende der Seite geht über der ruhigen Linie eine Sonne auf (`Horizon.astro`). „Über mich“ ist ein Weg mit Stationen, darunter Pause und Semikolon. Die Motive stammen aus Florians Tattoo, das Tattoo selbst ist nicht auf der Seite.
- Farben „Waldnacht“: Tannengrün (#10201a), helles Papier (#eeede4) und ein lautes Sonnengelb (#ffc23d, `--mark`), das nur für die Erkennungszeichen benutzt wird. Alles andere bleibt ruhig.
- Schriften: Bricolage Grotesque für Überschriften und Zahlen, Newsreader für Fließtext, Instrument Sans für Bedienelemente.
- „Was ich baue“ (`#projekte`) zeigt Riffwerk (Screenshot aus `riffwerk-website`, liegt in `src/assets/riffwerk/`), den Bandbereich (verlinkt `/angebot`) und Venivo als Vorschau ohne Link. Die Venivo-Bilder (`src/assets/venivo/`) sind Aufnahmen aus dem echten Programm (lokaler Build, Kamera per `window.__office` gesetzt); die KI-Mitarbeiter an den Tischen sind für die Aufnahme nur im Browser eingesetzt. Bei Riffwerk keine andere App als Vergleich oder Vorbild nennen.
- Die Startseite liegt in `src/components/HomeContent.astro`, mit deutschem und englischem Text nebeneinander. `/` und `/en/` binden nur diese Komponente ein.
