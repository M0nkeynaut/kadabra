# Mini-Tinkercad

Ein kleines, offline lauffähiges CAD-Werkzeug für einfache 3D-Druck-Modelle, angelehnt an die Bedienlogik von Tinkercad. Alles steckt in einer einzigen HTML-Datei, ohne externe Bibliotheken.

## Starten

`mini-tinkercad.html` per Doppelklick im Browser öffnen (Chrome, Edge oder Firefox). Es braucht weder Installation noch Internet.

Alternativ über einen beliebigen Webserver ausliefern, z.B. lokal:

```
python -m http.server 8765
```

danach `http://localhost:8765/mini-tinkercad.html` aufrufen.

## Funktionen

- Grundformen: Würfel, Zylinder, Kugel, Kegel, Pyramide, Keil, Bohrung-Würfel und Bohrung-Zylinder
- Körper/Bohrung: Gruppieren zieht Bohrungen von Körpern ab (CSG). Gruppen lassen sich verschachteln und wieder aufheben.
- Ziehgriffe im 3D-Fenster: Größe (Ecken/Kanten), Höhe, Anheben und Drehen um X/Y/Z in 15°-Schritten (Umschalt = proportional bzw. 1°)
- Größe, Position und Drehung zusätzlich als genaue Werte in mm bzw. Grad, Raster zum Einrasten, Ausrichten, „Auf Ebene legen“
- Rückgängig/Wiederholen, Duplizieren, Kopieren/Einfügen
- STL-Export (geschlossene Netze) und STL-Import
- Projekte als `.json` speichern und öffnen, zusätzlich automatische Speicherung im Browser

## Bedienung

| Aktion | Eingabe |
|---|---|
| Ansicht drehen | Rechte Maustaste ziehen |
| Ansicht verschieben | Mittlere Maustaste oder Umschalt + rechts ziehen |
| Zoomen | Mausrad |
| Objekt verschieben | Links ziehen, Pfeiltasten (Umschalt = 10×) |
| Hoch/runter | Strg + ziehen, Bild↑ / Bild↓ |
| Gruppieren / aufheben | Strg+G / Strg+Umschalt+G |
| Körper ↔ Bohrung | H |
| Auf Ebene legen | D |
| Einpassen | F |

Alle Tastenkürzel zeigt der **?**-Knopf in der App.

## Hinweise

- Die automatische Speicherung im Browser gilt pro Adresse. Eine per Doppelklick geöffnete Datei und eine Server-Version teilen sich die gespeicherte Szene nicht. Zum Austausch „Speichern“/„Öffnen“ verwenden.
- Nicht gruppierte Bohrungen werden nicht exportiert.

## Ideen für später

- Text-Formen
- Arbeitsebene auf schräge Flächen legen
- Spiegeln
