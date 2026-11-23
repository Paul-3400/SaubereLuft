# SaubereLuft – Luftqualitäts-Überwachung mit Raspberry Pi

Autor: Paul Simmen mit Vibe (GLM-5-latest-short), 23.11.2026

> Messstation für Raum- und Aussenluft mit den Sensoren **Sensirion SCD41** (CO₂) und **Sensirion SPS30** (Feinstaub) an einem Raspberry Pi.

## Projektziel

Mit einem Raspberry Pi die Luftqualität laufend messen, aufzeichnen und in einem Dashboard sichtbar machen. Zwei Messwelten:

- **Raumluft drinnen:** CO₂ als Lüftungs-Indikator (Zimmer, Arbeitsplatz).
- **Aussenluft:** Feinstaub (Verkehr, Holzfeuerungen – in Burgdorf besonders im Winter relevant).

## Grundlage: Was «Luftqualität» bedeutet

«Luftqualität» ist keine einzelne Grösse, sondern ein Mix aus mehreren Messwerten:

| Messgrösse | Bedeutung | Typische Frage dahinter |
|---|---|---|
| CO₂ | Raumluft, Lüften | «Ist das Zimmer noch frisch?» (Faustregel: ab ~1000 ppm wird gelüftet) |
| Feinstaub PM1/PM2.5/PM10 | Partikel (Verkehr, Holzfeuer, Pollen) | «Wie belastet ist die Luft?» (PM2.5 ist die gesundheitsrelevanteste Grösse) |
| VOC | Flüchtige organische Stoffe (Kochen, Reiniger, Möbel) | «Gibt es Schadstoff-Spitzen?» (nur Trend, keine absoluten Einheiten) |
| Temperatur / Feuchte | Schimmelrisiko, Komfort | «Ist das Raumklima okay?» |

## Sensor-Entscheid

### Kandidaten und Vergleich

Bewertet am 23.11.2026 (Preise ca., je nach Bezugsquelle):

| Sensor | Misst | Schnittstelle | Preis ca. | Beurteilung |
|---|---|---|---|---|
| **Sensirion SCD41** | CO₂, T, RH | I²C (0x62) | ~CHF 25–30 | Photoakustisch, sehr gut als Lüftungs-Indikator, einfach am Pi |
| **Sensirion SPS30** | PM1/2.5/4/10 | I²C (0x69) / UART | ~CHF 40 | Qualitativ hochwertiger Feinstaub-Sensor, langlebig, leiser als PMS5003 |
| Sensirion SEN55 | PM, VOC, NOx, T, RH | I²C | ~CHF 50–60 | All-in-one, aber teurer; VOC nur Trend, kein echtes CO₂ |
| Plantower PMS5003 | PM1/2.5/10 | UART | ~CHF 15–20 | DIY-Standard, günstigste Feinstaub-Option, aber Lüfter-Verschleiss und Genauigkeitskorrektur nötig |
| MH-Z19C | CO₂ | UART | ~CHF 25 | Klassisches NDIR, robust, grösser |
| Bosch BME688 | VOC, T, RH, Druck | I²C/SPI | ~CHF 15–20 | Günstig, VOC nur als Trend (BSEC-Auswertung) |
| Sensirion SGP40 | VOC-Index | I²C | ~CHF 12 | Nur VOC, gut kombinierbar mit SCD41 |
| MQ-135 | «Luftqualität» grob | analog | ~CHF 5–10 | Nicht gewählt: stark querempfindlich, Einbrennzeit, keine echten Einheiten |

### Entscheid (23.11.2026)

Bestellt: **SCD41 + SPS30**. Begründung:

1. **Zwei getrennte Messgrössen mit klarer Aussage:** CO₂ (drinnen, Lüften) und PM2.5 (drinnen/draussen, Gesundheit) sagen mehr als jeder VOC-Trend-Wert.
2. **Beide von Sensirion:** hochwertige Hersteller-Doku, ausgereifte Python-Bibliotheken, grosse Community.
3. **Beide mit I²C:** kein Umbau der seriellen Konsole am Pi nötig; beide Sensoren teilen sich einen Bus (I²C-Adressen 0x62 und 0x69, konfliktfrei).
4. **SPS30 statt PMS5003:** langlebiger, leiser und genauere, besser reproduzierbare Werte (siehe Quellen zur Genauigkeitsdebatte).

### Hinweise zu den bestellten Sensoren

- **SCD41:** 3,3 V, I²C-Adresse 0x62. Nach Inbetriebnahme Ruhe geben: Die Automatik-Kalibrierung (ASC) setzt voraus, dass der Sensor regelmässig Frischluft sieht (Referenz ~400 ppm).
- **SPS30:** Achtung, Versorgungsspannung 5 V (Original-Modul); I²C-Logik mit den 3,3-V-Pullups des Pi kompatibel (bei Ankunft anhand Datenblatt verifizieren). Ventilator nicht im Dauerbetrieb laufen lassen, sondern Duty-Cycling einbauen (z. B. 1 min Messung alle 10 min) – deutlich längere Lebensdauer. Misst keine Temperatur/Feuchte, nur PM.

## Geplante Architektur

- Host: Raspberry Pi (Kandidat: ein freier Zero W oder Zero 2 W der bestehenden Flotte)
- Beide Sensoren am I²C-Bus
- Python-Auslese-Skript, Logging in CSV
- Optional, nach dem Muster des INA226-Monitors: MQTT an Mosquitto, Flask-Dashboard im Heimnetz mit Verlaufsgrafik
- systemd-Dienst mit Autostart

## Offene Punkte / nächste Schritte

- [ ] Sensoren entgegennehmen, Verdrahtung nach Datenblatt prüfen (SPS30: 5 V!)
- [ ] Raspberry-Pi-Host bestimmen (z. B. offline geparkter Zero W reaktivieren)
- [ ] Standort klären: SCD41 drinnen (Raumluft), SPS30 Richtung Aussenluft (wettergeschützt, aber mit Luftaustausch)
- [ ] Duty-Cycling für den SPS30-Ventilator definieren
- [ ] Python-Auslese-Skript; danach CSV-Logging; danach optional MQTT/Flask
- [ ] SCD41 mind. 1–2 Tage ausreifen lassen, bevor Werte bewertet werden

## Quellen und weiterführende Links

- Sensirion SCD41 – Datenblatt/Doku: https://sensirion.com/products/catalog/SCD41/
- Sensirion SPS30 – Datenblatt/Doku: https://sensirion.com/products/catalog/SPS30/
- PM-Sensor-Genauigkeit PMS5003 vs. SPS30 vs. SEN55 (inkl. Korrekturfaktor): https://www.bigiron.cc/guides/pm25-sensor-accuracy-pms5003-vs-sps30-sen55
- PM-Sensor-Kaufberatung nach Qualitätsklassen: https://loopstring.io/blog/particulate-pm-sensors-buyers-guide
- Vergleich BME280/BME680/SGP40 (VOC-Grundlagen): https://lumodom.com/de-de/guides/capteurs-air-bme280-bme680-sgp40-esphome

## Projektstatus

| Datum | Ereignis |
|---|---|
| 23.11.2026 | Sensor-Entscheid (SCD41 + SPS30), Sensoren bestellt, Repo angelegt |
