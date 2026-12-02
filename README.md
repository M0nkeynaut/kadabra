# K.A.D.A.B.R.A

**Konstruktion Am Desktop: Alle Bauteile Rendern und Ausgeben**

> **Dieses Projekt ist vibe-codet.** Der gesamte Code wurde von der KI Claudet (Anthropic) geschrieben. M0nkeynaut hat die Anforderungen formuliert, die Ergebnisse ausprobiert und über die nächsten Schritte entschieden, den Code aber nicht Zeile für Zeile selbst geschrieben oder geprüft. Wer das Programm nutzt oder den Code übernimmt, sollte das wissen und Ergebnisse vor dem Druck kontrollieren.

K.A.D.A.B.R.A ist ein CAD-Werkzeug für einfache 3D-Druck-Modelle. Die Bedienung orientiert sich an Tinkercad. Das ganze Programm steckt in einer einzigen HTML-Datei, die ohne externe Bibliotheken und ohne Internetverbindung läuft.

## Starten

`kadabra.html` per Doppelklick in Chrome, Edge oder Firefox öffnen. Eine Installation ist nicht nötig.

Man kann die Datei auch über einen Webserver ausliefern, lokal zum Beispiel so:

```
python -m http.server 8765
```

Danach `http://localhost:8765/kadabra.html` aufrufen.

## Funktionen

- Grundformen Würfel, Zylinder, Kugel, Kegel, Pyramide, Keil und Text sowie Bohrung-Würfel und Bohrung-Zylinder
- Körper und Bohrungen: Beim Gruppieren werden Bohrungen von den Körpern abgezogen. Gruppen lassen sich verschachteln und wieder aufheben.
- Ziehgriffe im 3D-Fenster für Größe (Ecken und Kanten), Höhe, Anheben und Drehen um X, Y und Z in 15°-Schritten. Mit Umschalt wird proportional skaliert bzw. in 1°-Schritten gedreht.
- Text in verschiedenen Systemschriften, wahlweise fett. Als Bohrung in einen Körper gruppiert ergibt er eine Gravur.
- Spiegeln an der X-, Y- oder Z-Achse, bei mehreren Objekten um deren gemeinsame Mitte
- Abstände zu den Kanten eines Bezugsobjekts (z.B. Bohrlochmitte 20 mm von der linken Plattenkante) direkt eingeben, ab Mitte oder Kante, dazu „Mittig"
- Fangen an Kanten und Mittelpunkten anderer Objekte beim Verschieben und Skalieren, mit Hilfslinien; Skalieren von der Mitte aus mit Strg
- Bei Zylinder, Kegel und Kugel lässt sich der Durchmesser direkt eingeben, auch für mehrere runde Objekte auf einmal (z.B. alle Bohrungen auf 5,5 mm). Die Unterkante bleibt dabei liegen.
- Größe, Position und Drehung als genaue Werte in mm bzw. Grad, Raster zum Einrasten, Ausrichten mehrerer Objekte, „Auf Ebene legen"
- Rückgängig und Wiederholen, Duplizieren, Kopieren und Einfügen
- Färben: ganze Objekte, Flächen (Füllen bis zu einem einstellbaren Knickwinkel) und Pinselstriche, dazu Radierer. Für den Pinsel wird ein Objekt beim ersten Strich automatisch fein unterteilt. Gruppen behalten die Farben ihrer Teile, abschaltbar pro Gruppe.
- Export als STL (nur Form) oder 3MF (mit Farben, jedes Objekt als eigenes Teil), jeweils mit geschlossenen Netzen; STL-Import
- **Gridfinity-Generator** (Knopf „Gridfinity" in der Toolbar):
  - **Grundplatte:** Aussenmasse eingeben (z. B. 300 × 500 mm für eine Schublade), das Tool berechnet automatisch, wie viele 42-mm-Rastereinheiten passen, und erzeugt die Platte mit Vertiefungen und gleichmässigem Rand
  - **Standard-Behälter:** Rastereinheiten, Höhe, Wand-/Bodenstärke und optionale Stapellippe konfigurieren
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

Alle Tastenkürzel zeigt der ?-Knopf in der App. Die ausführliche Anleitung mit Tipps zum Konstruieren, zu Toleranzen und zum 3D-Druck steht in [anleitung.html](anleitung.html) und ist in der App über den Knopf „Anleitung" erreichbar.

## Hinweise

Die automatische Speicherung im Browser gilt jeweils nur für eine Adresse. Eine per Doppelklick geöffnete Datei und eine Version auf einem Server teilen sich die gespeicherte Szene deshalb nicht. Zum Austausch dienen „Speichern" und „Öffnen".

Nicht gruppierte Bohrungen werden nicht exportiert.

Die 3MF-Datei speichert die Farben in einer gemeinsamen Farbgruppe der 3MF-Materials-Erweiterung (`m:colorgroup`), pro Dreieck und mit einer Grundfarbe pro Objekt. Gleiche Farben in verschiedenen Objekten haben denselben Index und werden im Slicer so zu einem Filament. Creality Print, OrcaSlicer und Bambu Studio lesen diese Form nach den Angaben anderer Projekte. PrusaSlicer übernimmt Farben aus 3MF-Dateien fremder Programme wahrscheinlich nicht; die Objekte kommen dort trotzdem als getrennte Teile an. Mit einem echten Slicer ist das noch nicht geprüft.

In Creality Print die Datei auf eine leere Druckplatte ziehen (nicht in ein offenes Projekt einfügen) und CFS aktivieren, sonst wird sie als einfarbiger Druck behandelt.

| Taste | Färben |
|---|---|
| P | Färbe-Modus an/aus |
| Esc | Färbe-Modus beenden |

Text wird aus einem Pixelraster der Schrift erzeugt. Die Kanten sind dadurch fein gestuft, eine Stufe ist etwa 1/100 der Texthöhe.

## Name

**K.A.D.A.B.R.A** steht für **K**onstruktion **A**m **D**esktop: **A**lle **B**auteile **R**endern und **A**usgeben — und ist gleichzeitig eine Hommage an das Pokémon Kadabra, das mit Psychokinese Materie verbiegt, so wie dieses Tool digitale Bauteile formt.

## Mitwirkende

- [M0nkeynaut](https://github.com/M0nkeynaut): Idee, Anforderungen, Tests
- [Claudet](https://claude.ai) (Anthropic): Code und Dokumentation, in den Commits als Co-Autor eingetragen

## Ideen für später

- Arbeitsebene auf schräge Flächen legen
- Glattere Textkanten (Umrisse statt Pixelraster)

---

*Vibe-codet mit [Claudet](https://claude.ai) (Anthropic).*
