# Mini-Tinkercad

> **Dieses Projekt ist vibe-codet.** Der gesamte Code wurde von der KI Claude (Anthropic) geschrieben. M0nkeynaut hat die Anforderungen formuliert, die Ergebnisse ausprobiert und über die nächsten Schritte entschieden, den Code aber nicht Zeile für Zeile selbst geschrieben oder geprüft. Wer das Programm nutzt oder den Code übernimmt, sollte das wissen und Ergebnisse vor dem Druck kontrollieren.

Mini-Tinkercad ist ein kleines CAD-Werkzeug für einfache 3D-Druck-Modelle. Die Bedienung orientiert sich an Tinkercad. Das ganze Programm steckt in einer einzigen HTML-Datei, die ohne externe Bibliotheken und ohne Internetverbindung läuft.

## Starten

`mini-tinkercad.html` per Doppelklick in Chrome, Edge oder Firefox öffnen. Eine Installation ist nicht nötig.

Man kann die Datei auch über einen Webserver ausliefern, lokal zum Beispiel so:

```
python -m http.server 8765
```

Danach `http://localhost:8765/mini-tinkercad.html` aufrufen.

## Funktionen

- Grundformen Würfel, Zylinder, Kugel, Kegel, Pyramide, Keil und Text sowie Bohrung-Würfel und Bohrung-Zylinder
- Körper und Bohrungen: Beim Gruppieren werden Bohrungen von den Körpern abgezogen. Gruppen lassen sich verschachteln und wieder aufheben.
- Ziehgriffe im 3D-Fenster für Größe (Ecken und Kanten), Höhe, Anheben und Drehen um X, Y und Z in 15°-Schritten. Mit Umschalt wird proportional skaliert bzw. in 1°-Schritten gedreht.
- Text in verschiedenen Systemschriften, wahlweise fett. Als Bohrung in einen Körper gruppiert ergibt er eine Gravur.
- Spiegeln an der X-, Y- oder Z-Achse, bei mehreren Objekten um deren gemeinsame Mitte
- Bei Zylinder, Kegel und Kugel lässt sich der Durchmesser direkt eingeben, auch für mehrere runde Objekte auf einmal (z.B. alle Bohrungen auf 5,5 mm). Die Unterkante bleibt dabei liegen.
- Größe, Position und Drehung als genaue Werte in mm bzw. Grad, Raster zum Einrasten, Ausrichten mehrerer Objekte, „Auf Ebene legen“
- Rückgängig und Wiederholen, Duplizieren, Kopieren und Einfügen
- STL-Export mit geschlossenen Netzen und STL-Import
- Projekte als `.json` speichern und öffnen, dazu eine automatische Speicherung im Browser

## Bedienung

| Aktion | Eingabe |
|---|---|
| Ansicht drehen | Rechte Maustaste ziehen |
| Ansicht verschieben | Mittlere Maustaste oder Umschalt + rechts ziehen |
| Zoomen | Mausrad |
| Objekt verschieben | Links ziehen, Pfeiltasten (Umschalt = 10×) |
| Hoch/runter | Strg + ziehen, Bild↑ / Bild↓, dunkler Griff über dem Objekt |
| Gruppieren / aufheben | Strg+G / Strg+Umschalt+G |
| Körper ↔ Bohrung | H |
| Auf Ebene legen | D |
| Einpassen | F |

Alle Tastenkürzel zeigt der ?-Knopf in der App.

## Hinweise

Die automatische Speicherung im Browser gilt jeweils nur für eine Adresse. Eine per Doppelklick geöffnete Datei und eine Version auf einem Server teilen sich die gespeicherte Szene deshalb nicht. Zum Austausch dienen „Speichern“ und „Öffnen“.

Nicht gruppierte Bohrungen werden nicht exportiert.

Text wird aus einem Pixelraster der Schrift erzeugt. Die Kanten sind dadurch fein gestuft, eine Stufe ist etwa 1/100 der Texthöhe.

## Mitwirkende

- M0nkeynaut: Idee, Anforderungen, Tests
- Claude (Anthropic): Code und Dokumentation, in den Commits als Co-Autor eingetragen

## Ideen für später

- Arbeitsebene auf schräge Flächen legen
- Glattere Textkanten (Umrisse statt Pixelraster)
