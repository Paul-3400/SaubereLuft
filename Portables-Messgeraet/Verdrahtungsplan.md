# Verdrahtungsplan – Portables Messgerät (SaubereLuft)

Autor: Paul Simmen mit Vibe (GLM-5-latest-short), 09.12.2026

> Gesamtverdrahtung gemäss Architektur A (Projektplan.md, Abschnitte 2, 8, 9). Ohne Sicherungen (Entscheid Paul, 09.12.2026); Verpolungsschutz via 1N5825 am 12-V-Eingang; mechanischer Schalter in der 5-V-Schiene.

## 1. Übersicht Strompfad

```text
Netzteil 12 V / 1.5 A
   | (+) -> 1N5825 (Kathode Richtung TP5100, ~0.4-0.5 V Drop)
   v
TP5100 / HW-370C (2S-Modus: SET-8.4V-Brücke schliessen!)
   VOUT+ -> P+ (BMS)      VOUT- -> P- (BMS)
   v
HX-2S-JH20 BMS (Common Port: Laden und Entladen über P+/P-)
   B+ -> Zelle 1 + | BM -> Verbindung Zelle 1 - / Zelle 2 + | B- -> Pack -
   v (2S2P-Pack, 7.0-8.4 V)
P+ -> INA226 (HW899) IN+ | IN- -> Buck IN+
   v
Step-Down LM2596S oder XL4015 (auf exakt 5.0 V eingestellt)
   OUT+ -> mechanischer Schalter -> 5-V-Schiene
   OUT- -> GND-Schiene
   v
5-V-Verbraucher: Pi (micro-USB), XIAO/EE05 (USB-C), SPS30 (VDD)
```

- **INA226 (HW899)** sitzt zwischen BMS P+ und Buck-Eingang: misst Pack-Spannung (Bus) und Strom in beide Richtungen (Laden negativ/positiv, je nach Orientierung) – Werte laufen per I²C an den Pi fürs Dashboard (Akkustatus, Ladekurve).
- Der Schalter trennt nur die 5-V-Lasten: Im ausgeschalteten Zustand lädt der TP5100 den Pack weiter.
- Buck auf exakt 5.0 V einstellen (vor Anklemmen der Lasten, mit Multimeter/HW899 prüfen).

## 2. I²C-Bus (alles 3.3 V, gemeinsame Pullups auf 3.3 V)

| Teilnehmer | I²C-Adresse | Anschlüsse |
|---|---|---|
| Pi Zero W | Master | SDA = GPIO2 (Pin 3), SCL = GPIO3 (Pin 5) |
| SCD41 | 0x62 | VDD -> 3.3 V (Pin 1 des Pi), SDA/SCL an Bus, GND |
| SPS30 | 0x69 | VDD -> 5-V-Schiene, SDA (Pin 2) / SCL (Pin 3) an Bus, **SEL (Pin 4) -> GND** (I²C-Modus), GND (Pin 5) |
| INA226 (HW899) | 0x40 (Werkseinstellung) | VCC -> 3.3 V, SDA/SCL an Bus, GND an GND-Schiene |

- SPS30-Stecker: JST ZHR-5, Belegung 1=VDD 5 V, 2=SDA/RX, 3=SCL/TX, 4=SEL, 5=GND.
- Kein Level-Shifter nötig (SPS30-Pins laut Datenblatt 3.3-V-kompatibel).
- Der Pi-Bootloader aktiviert I²C: `dtparam=i2c_arm=on` in der config.txt.

## 3. UART Pi <-> XIAO (EE05)

| Pi Zero W | | XIAO ESP32-S3 Plus (auf EE05) | |
|---|---|---|---|
| GPIO14 / TXD (Pin 8) | -> | **D7 / GPIO44 (RX)** | Pi sendet Messwerte |
| GPIO15 / RXD (Pin 10) | <- | **D6 / GPIO43 (TX)** | Reserviert (z. B. Bedientasten, Ack) |
| GND (z. B. Pin 6) | <-> | GND | gemeinsame Masse zwingend |

- Pi: `enable_uart=1`, serielle Konsole deaktivieren, Messdienst schreibt JSON-Zeilen auf `/dev/serial0` (115200 Baud): `{"co2":623,"pm25":8.1,"pm10":12.3,"t":21.4,"rh":47,"bat":7.9}\n`
- XIAO lauscht auf D7, rendert beim Refresh das Display; dazwischen Light Sleep.

## 4. 5-V-Verteilung

| Verbraucher | Anschluss | Bemerkung |
|---|---|---|
| Pi Zero W | micro-USB (5 V) | Speisung über USB-Port; interner Regler macht 3.3 V |
| XIAO/EE05 | XIAO USB-C (5 V) | alternativ EE05-Batterie-JST; USB-C einfacher, gleiche Schiene |
| SPS30 | VDD (Pin 1) | Ventilator + Elektronik |
| Schalter | in OUT+ des Bucks | vor allen drei Verbrauchern |

## 5. Prüfliste vor dem ersten Einschalten

- [ ] TP5100: SET-8.4V-Brücke geschlossen, ohne Pack an VOUT **8.40 V** gemessen (HW899/Multimeter)
- [ ] 1N5825-Richtung: Strom fliesst nur vom Netzteil Richtung TP5100 (Kathode = Ring = Richtung TP5100)
- [ ] Buck-Ausgang **5.00 V** ohne Lasten eingestellt, danach Schalter in Stellung AUS, Lasten anklemmen
- [ ] INA226: Shunt-Strompfad in Reihe P+ -> IN+ / IN- -> Buck IN+ (nicht parallel!), Logik-Seite an 3.3 V
- [ ] SPS30 SEL auf GND, sonst startet der Sensor im UART-Modus
- [ ] I²C-Scan (`i2cdetect -y 1`): muss 0x40, 0x62, 0x69 zeigen
- [ ] UART-Loopback-Test: Pi-Python sendet Testzeile, XIAO-Sketch zeigt sie aufs Display
- [ ] BMS-Verdrahtung: BM (Mittelabgriff) korrekt an Zellenverbindung, sonst falsche Balancierung

## 6. Hinweise / bewusst in Kauf genommen

- **Ohne Sicherung** (Entscheid Paul): Kurzschluss-Schutz hängt allein am JH20-BMS (Kurzschluss-Abschaltung) und am Netzteil (1.5 A begrenzt). Bei direktem Kurzschluss in der 5-V-Verteilung vor dem BMS-Ausgang fehlt eine zusätzliche Stufe – Aufbau sorgfältig prüfen und Schiene mit isolierten Ringkabelschuhen/Heatshrink ausführen.
- Diode 1N5825 (3 A) reichlich dimensioniert für ~0.5-0.7 A Eingangsstrom.
- INA226 misst den Pack-Strom inkl. Ladestrom: Vorzeichen zeigt Ladung/Entladung; Kalibrierung des Shunts (HW899-Bestückung prüfen, meist R100) im Dashboard konfigurierbar machen.
