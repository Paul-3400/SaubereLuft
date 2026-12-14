# Gehäusekonzept – Portables Messgerät (SaubereLuft)

Autor: Paul Simmen mit Vibe (GLM-5-latest-short), 14.12.2026

> Gehäuse in Sperrholz 3 mm, gelasert (NEJE 5 A40640). Grundfläche ca. **150 x 130 mm (L x B), Höhe ca. 60 mm**. Ergänzt Architektur A (Projektplan.md) und den Verdrahtungsplan.md.

## 1. Aufbau (vertikal)

| Ebene | Inhalt |
|---|---|
| **Deckel (Höhe ~60 mm)** | Display-Sandwich: Frontrahmen mit Fenster -> **Plexischeibe als Schutz** -> ePaper-Panel EPD0426A02 (92 x 62 mm) -> weiche Hinterlage -> Rückplatte. Darauf geklebt: **XIAO/EE05-Board hinter dem Display** (FPC-Weg kurz, mit Zugentlastung) |
| **Boden (Zwischenboden, Höhe ~25 mm)** | Darauf: Pi Zero W, SCD41, SPS30 (nahe Seitenwand) |
| **Unterer Bereich (0–25 mm)** | Akkupack 2S2P (**80 x 95 mm**) auf einer Seite; daneben im **70-mm-Streifen**: TP5100, Step-Down (LM2596S/XL4015), INA226/HW899, BMS HX-2S-JH20, 1N5825; **12-V-Buchse** in der Wand |

## 2. Fügetechnik (Entscheid Paul, 14.12.2026)

- **Wände: Zinken** (Finger Joints) im Laserschnitt – steif, selbstjustierend, klebefreundlich.
- **Zwischenboden und Deckel: verschraubt auf Distanzbolzen M3** mit dem Zwischenboden bzw. mit den Wänden; beide Ebenen demontierbar für Service (SD-Karte, Sensoren, Display-Anschluss).
- Kerf des Diodenlasers (~0.1–0.2 mm) im Schnitt berücksichtigen; Passung eher 0.3 mm Luft als Verspannung, besonders am Display-Fenster (Öffnung ca. 2 mm kleiner als Panel, Rand 1–2 mm trägt).

## 3. Display-Befestigung (Sandwich-Prinzip)

1. Frontrahmen 3 mm mit Fenster (Aktivfläche frei)
2. **Plexischeibe** als Schutz vor dem Panel (Schutzscheibe-Entscheid 14.12.2026)
3. ePaper-Panel (nur am Rand belastet, seitlich 0.3–0.5 mm Luft)
4. Weiche Hinterlage (Moosgummi/Schaumstoff) auf Rückplatte
5. Rückplatte 3 mm; **XIAO/EE05 darauf geklebt**
6. Schrauben M2.5 nur im Rahmenbereich; **FPC-Zugentlastung** zwingend (Klappe/Kabelbinder-Clip)

## 4. Funktionsdetails

- **Luftführung SPS30:** Sensor nahe Seitenwand; Luftschlitze in der Wand (Eintritt vorne, Austritt seitlich) – kein toter Innenraum um den Sensor.
- **Schalter** (5-V-Schiene, mechanisch) in der Wand, gut erreichbar; **12-V-Buchse** im Unterteil daneben.
- **Akkufach mit eigener Klappe** (Boden oder Rückseite) für Zellenwechsel ohne Zerlegen des Zwischenbodens.
- Schwerpunkt unten (Akku im Unterteil) -> kippsicher.
- Option später: schräger Deckel (15–30°, gelaserte Keile) als Tischinstrument.

## 5. Mass-Kontrollen

| Prüfpunkt | Rechnung | Ergebnis |
|---|---|---|
| Akku unterm Zwischenboden | Pack flach ~18–20 mm hoch, Boden bei 25 mm | passt (~5 mm Luft) |
| USV-Streifen | 70 x 130 mm für TP5100 + Buck + INA226 + BMS + Diode | passt |
| Höhe über Boden | 60 - 25 - ~8 mm Deckel-Sandwich | ~27 mm intern: Pi flach, SPS30 (12 mm) ok |
| Display im Deckel | Panel 92 x 62 mm auf 150 x 130 mm | passt mit Rahmenrand |

## 6. Offen / nächste Schritte

- [ ] Genaue Ausschnitte: Fenster, Luftschlitze, Buchse, Schalter, Plexi (2 mm Acrylglas, mit Schutzfolie beidseitig einlassen)
- [ ] Distanzbolzen-Positionen und M3-Gewinde im Zwischenboden festlegen
- [ ] Kerf am eigenen Material ausmessen (Musterstück lasern)
- [ ] Steam: Placement SPS30 final (nahe welcher Wand, Zugang für Reinigung)
- [ ] Software: Pi-Messdienst + XIAO-Display-Sketch
