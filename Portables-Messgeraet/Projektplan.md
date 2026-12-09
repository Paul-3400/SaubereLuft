# Portables Messgerät zur Messung der Umweltbedingungen – Projektplan

Autor: Paul Simmen mit Vibe (GLM-5-latest-short), 08.12.2026

> Erweiterung des Projekts SaubereLuft: Die Sensoren SCD41 (CO₂/T/RH) und SPS30 (Feinstaub) werden zu einem **mobilen, autarken Messgerät** mit ePaper-Display, Remote-Dashboard und selbstgebauter USV ausgebaut. Dokumente-Ablage-Regel: alles gehört ins GitHub-Repo **Paul-3400/SaubereLuft**.

## 1. Ziel und Einsatzprofil

- Mobil einsetzbares Messgerät für Raum- und Aussenluft an wechselnden Standorten.
- Lokale Anzeige der aktuellen Werte auf dem 4.26″ ePaper (EDP0426A02), auch ohne Strom lesbar.
- Remote-Ausgabe/Steuerung über WLAN-Dashboard (bewährtes INA226-Muster: Flask + CSV-Logging).
- Autonomer Betrieb **mind. 12 h** aus 18650-Akkus, Netzspeisung 12 V / 1.5 A über USV.

## 2. Architektur-Entscheid (08.12.2026)

**Variante A: Pi Zero W als «Gehirn», EE05/XIAO nur als Display.** Konfidenz hoch.

| Baustein | Rolle | Begründung |
|---|---|---|
| Raspberry Pi Zero W | Mess-Einheit: liest SCD41 + SPS30 per I²C, CSV-Logging, Flask-Dashboard, Mosquitto | Bewährtes Muster (INA226-Monitor v2), Python-Komfort, SD-Karten-Logging |
| XIAO ESP32-S3 Plus auf EE05 | Display-Einheit: abonniert MQTT-Topics, rendert ePaper, Deep Sleep zwischen Updates | ePaper braucht nur bei Refresh Strom; Deep Sleep senkt Dauerstrom massiv |
| EDP0426A02 (4.26″, 480×800) | Anzeige CO₂, PM2.5/PM10, T, RH, Betriebszeit, Akkustatus | Kompatibilität mit EE05 geprüft (Konfidenz hoch) |
| USV (2S-18650) | Speisung aller Komponenten mit 5 V; Ladung aus 12 V / 1.5 A | Siehe Abschnitt 5 |

**Kommunikation:** Pi läuft als Access-Point-Client im Heimnetz (oder eigener Hotspot am Einsatzort). Mosquitto-Broker auf dem Pi; XIAO holt sich die Werte per MQTT und aktualisiert das Display alle 1–5 min. Entkoppelt Display-Rendering vom Messbetrieb: fällt das Display aus, läuft die Messung weiter.

**I²C-Adressen:** SCD41 = 0x62, SPS30 = 0x69 (konfliktfrei). SPS30 braucht 5 V Versorgung, I²C-Logik ist 3.3-V-kompatibel (beim Verdrahten anhand Datenblatt verifizieren).

## 3. Messstrategie (mobiler Einsatz)

- **SPS30 Duty-Cycling** statt Dauerbetrieb: z. B. 1 min Messung alle 10 min (Ventilator-Schonung, Lebensdauer). Standortwechsel: vor Ort eine «Sofortmessung» über Dashboard-Taster triggern.
- **SCD41:** periodische Messung (z. B. alle 30 s). ASC-Kalibrierung funktioniert gut, weil das Gerät mobil regelmässig Frischluft (Referenz ~400 ppm) sieht. Nach Inbetriebnahme 1–2 Tage Ausreifen lassen.
- **Vorteil mobiler Einsatz:** das Gerät sieht verschiedene Umgebungen, das kalibriert die ASC mit und liefert vergleichbare Standort-Snapshots.

## 4. Software-Bausteine auf dem Pi (Bewährtes wiederverwenden)

1. Python-Messdienst: smbus2/sensirion-Bibliotheken, CSV-Logging im Append-Modus (Stromausfall-sicher, Muster INA226: recording_state.json).
2. Mosquitto-Broker, Topics z. B. umwelt/messung, umwelt/cmd.
3. Flask-Dashboard: aktuelle Werte, Verlaufsgrafik, manuelle Sofortmessung, USV-/Akku-Anzeige.
4. systemd-Services mit Autostart (Messdienst, Broker, Dashboard).
5. Firmware XIAO (Arduino, Seeed_GFX2, PSRAM aktivieren): MQTT-Subscriber + ePaper-Renderer, nach Update Deep Sleep.

Hinweis Zero W (armv6): Pi OS 13 Trixie Lite 32-bit läuft bewährt auf RpPiZeroW-001. Single-Core ist für MQTT + Flask + zwei Sensoren ausreichend; Dashboard-Rendering kann die Messung kurz verzögern, daher Messdienst mit hoher Prozesspriorität. Konfidenz mittel für das Performance-Feintuning.

## 5. USV-Auslegung

### Energiebudget (Abschätzung, Konfidenz mittel)

| Verbraucher | Mittlere Leistung |
|---|---|
| Pi Zero W (Messen + WLAN + Flask) | ~0.7–1.0 W |
| SCD41 (periodisch) | ~0.05 W |
| SPS30 (1 min / 10 min Duty) | ~0.05 W |
| EE05/XIAO (Refresh + Deep Sleep) | ~0.1 W |
| Wandler-Verluste | ~15 % |
| **Total** | **~1.1–1.4 W** |

12 h Betrieb → **13–17 Wh**.

### Akku-Pack

- **2S2P aus 4× 18650** (z. B. 2600–3400 mAh Zellen): ~38–50 Wh nominal, ~30–40 Wh nutzbar → **über 20 h Reserve**, komfortabel über der 12-h-Anforderung.
- Minimalvariante 2S1P (2 Zellen, ~19 Wh) würde 12 h knapp schaffen, aber ohne Reserve; 2S2P empfohlen.
- BMS: **HX-2S-JH20** (bekannt aus dem Solarbatterie-USB-C-Projekt; dort offener Prüfpunkt: Verhalten nach Tiefentladung beim Ersttest klären).

### Lade-/Versorgungspfad (USV-Prinzip: Akku immer im Strompfad)

1. Netzteil 12 V / 1.5 A → CC/CV-Buck-Modul auf 8.4 V / max. ~1 A (lädt den 2S-Pack über das BMS).
2. Pack → Step-Down auf 5 V (sparsames Modul mit niedrigem Ruhestrom wie MP1584; kein LM2596, dessen Ruhestrom den Pack schneller leert) → speist Pi, SPS30 und EE05 (5-V-Pin).
3. Vorteil: kein Umschaltmoment, das Gerät läuft beim Ziehen des Netzteils nahtlos weiter; im Netzbetrieb lädt der Pack dabei gleichzeitig mit.

### Offene Punkte USV

- Akkustatus ins Dashboard: **INA226-Modul (HW899)** am I²C (Adresse 0x40, Muster INA226-Monitor v2) misst Pack-Spannung und Strom dauerhaft – ersetzt den früher erwogenen ADS1115-Weg.
- 3962A identifiziert (08.12.2026, Fotos): 1S/2S-Buck-Ladeboard mit SET-8.4V-Lötbrücke (Referenz/ex Backup für den TP5100).
- Ersttest wie beim Solarbatterie-Projekt: Ruhestrom des Pfads ohne Last messen, Tiefentlade-Verhalten des JH20 prüfen.

## 6. Offene Fragen / nächste Schritte

- [ ] Verdrahtungsplan skizzieren (Pi-Pinout, I²C-Bus, 5-V-Pfade, Absicherung je Zweig mit Flachsicherung/Polyfuse)
- [ ] Gehäusekonzept: mobil heisst robust; Luftöffnungen für SPS30 (Ventilator braucht freie Bahn), Transportlage fixieren
- [ ] Messsoftware-Grundgerüst (Pi) und XIAO-Display-Sketch (EE05) im Repo ablegen
- [ ] USV aufbauen und Ruhestrom messen, dann 12-h-Test mit vollem Messbetrieb
- [ ] SCD41-Ausreifephase einplanen (1–2 Tage)
- [ ] Eichung/Plausibilisierung: SPS30 grob gegen offizielle Luftqualitätsdaten (z. B. Burgdorf) abgleichen

## 7. Konfidenz-Übersicht

- Architektur Variante A passt zum Anforderungsprofil (Remote-Dashboard + mobiler Betrieb): **hoch**.
- EPD0426A02 am EE05 kompatibel: **hoch** (Kompatibilitätsprüfung existiert im EE05-Repo).
- Energiebudget und 12-h-Autonomie mit 2S2P: **hoch** (grosszügige Reserve), einzelne Leistungswerte: **mittel**.
- Performance-Feintuning Zero W (armv6) unter Volllast Dashboard + MQTT: **mittel**.
- LM2596-Ruhestrom-Kritik: **mittel** (aus Erfahrungswerten, im eigenen Test verifizieren).

## 8. USV-Modulzuordnung aus der Bastelkiste (08.12.2026)

Vorhandene Module geprüft und dem USV-Pfad zugeordnet:

| Modul | Rolle im Projekt | Beurteilung |
|---|---|---|
| **TP5100/HW-370C** | **CC/CV-Lademanagement** 12 V → 8.4 V (2S-Modus), bis 2 A | Perfekte Besetzung: Buck-Lader, Eingang 5–18 V, 1S/2S umschaltbar; ersetzt den generischen CC/CV-Buck. Konfidenz hoch |
| **HX-2S-JH20** | BMS des 2S2P-18650-Packs (Über-/Tiefentladung, Kurzschluss) | Wie geplant; Common-Port-Verhalten nach Tiefentladung beim Ersttest klären |
| **1N5825** (1 Stück) | Serienschottky (3 A/40 V) am 12-V-Eingang als Verpolungsschutz | ~0.4–0.5 V Durchlassspannung bei 12 V unkritisch |
| **LM2596S** oder **XL4015** | Step-Down Pack (7.4–8.4 V) → 5 V für Pi/SPS30/EE05 | Beide geeignet; im Ersttest Ruhestrom und Wirkungsgrad bei ~0.3 A vergleichen, besseres Modul einbauen |
| **HW899 (INA226)** | Pack-Monitoring: Spannung/Strom ans Pi-Dashboard (I²C 0x40) + Messgerät beim 12-h-Test | Vertraute Hardware (INA226-Monitor v2); INA226 misst Bus bis 26 V |
| **MT3608** | – (Reserve) | Boost-Wandler, für 2S → 5 V nicht geeignet (nur hochtaktend); in der Kiste lassen |
| **3962A Charger Module** | **CC/CV-Buck-Lader 1S/2S** (Fotos 08.12.2026): Aufdruck «单节4.2V / 双节8.4V», Lötbrücke **SET 8.4V** (noch offen = 1S-Modus) | Passt: gleiche Klasse wie TP5100. Für den 2S-Pack **SET-8.4V-Brücke schliessen** und Ladeschlussspannung vor Erstladung mit HW899 verifizieren |

**Resultierender Strompfad:** 12 V/1.5 A → 1N5825 → TP5100 (2S, 8.4 V, Ladestrom auf ~1 A konfigurieren) → HX-2S-JH20 → 2S2P-Pack → Step-Down (LM2596S/XL4015) → 5 V → Pi + SPS30 + EE05. Keine Umschaltlogik nötig: der Akku bleibt immer im Strompfad.

Hinweis TP5100: 2S-Modus per Lötbrücke/Jumper einstellen und Ladeschlussspannung mit dem HW899 gegen 8.4 V verifizieren, bevor der Pack zum ersten Mal daran hängt. Konfidenz hoch (Datenblatt), Details des HW-370C-Boards vor Inbetriebnahme am Board selbst prüfen.

## 9. Kommunikations- und Speisungsentscheid (09.12.2026)

- **Pi ↔ EE05: UART** (Pi GPIO14/15 TXD/RXD ↔ XIAO UART-Pins, gemeinsames GND; beide 3.3-V-Logik, kein Pegelwandler). USB verworfen: der einzige USB-Port des Zero W ist als Speiseport zu wertvoll, OTG-Lösung mechanisch fragil. Protokoll: JSON-Zeile pro Messzyklus ({"co2":…,"pm25":…,"t":…,"rh":…,"bat":…}). Pi: enable_uart=1, serielle Konsole auf serial0 deaktivieren, /dev/serial0. XIAO ohne WLAN, Light Sleep/Timer-Refresh. WLAN/MQTT bleibt dem Dashboard vorbehalten.
- **Speisung über USB:** Pi Zero W über micro-USB, EE05 über XIAO USB-C, beide generieren intern 3.3 V. Gleiche 5-V-Schiene (aus dem USV-Step-Down) speist auch den SPS30.
- **Kein Level-Shifter nötig:** Laut SPS30-Datenblatt sind RX/SDA und TX/SCL des Sensors "TTL 5V and LVTTL 3.3V compatible" bei VDD = 5 V. I²C-Bus komplett mit 3.3-V-Pullups fahren (Pi-seitig), gemeinsam mit SCD41. **SEL-Pin des SPS30 auf GND ziehen** (wählt I²C; offen = UART).
- 5-V-Schiene: Buck für ≥ 2 A dimensionieren (Pi-WLAN-Spitzen, ePaper-Refresh, SPS30-Ventilator).
