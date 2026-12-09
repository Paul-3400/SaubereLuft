# Inbetriebnahme: XIAO ePaper Display Board EE05 mit 4.26" ePaper (EPD0426A02)

Autor: Paul Simmen mit Vibe (GLM-5-latest-short), 09.12.2026

> Schritt-für-Schritt-Anleitung für den Erstbetrieb des EE05 mit dem 4.26-Zoll-ePaper-Display (praktisch erprobt am 09.12.2026). Dieses Display zeigt künftig die Luftqualitätswerte des SaubereLuft-Projekts (CO₂ und Feinstaub).

## Benötigte Hardware

- XIAO ePaper Display Board EE05 (Seeed, SKU 100057220, mit XIAO ESP32-S3 Plus)
- 4.26" ePaper EPD0426A02 (SSD1677, 480×800, 24-Pin-FPC 0.5 mm)
- USB-C-Kabel (Datenkabel, nicht nur Ladekabel!)
- Optional: 3.7-V-LiPo-Akku (JST 2.0) für netzunabhängigen Betrieb
- PC/Mac mit Chrome oder Edge

## Schritt 1: Display und Board verbinden

1. Arbeitsfläche ohne statische Aufladung vorbereiten, gutes Licht.
2. Board spannungsfrei: kein USB, kein Akku, Schieber auf OFF.
3. Display nur an den Kanten halten, Kontakte nicht berühren.
4. FPC-Kabel gerade und vollständig in den 24-Pin-Stecker einfügen; Kontakte richtig orientiert (falsche Orientierung kann das Panel beschädigen).
5. Stecker-Verschluss fest schliessen.
6. USB-C mit dem PC verbinden.

## Schritt 2: Firmware brennen (SenseCraft Seeedash)

**Wichtig:** Das Kit liefert ohne Display-Firmware. Schwarzes Display beim ersten Start ist normal, kein Defekt!

1. SenseCraft Seeedash im Browser öffnen (Chrome oder Edge): <https://sensecraft.seeed.cc/hmi/tools/firmware>
2. Tools → **Firmware Flasher**
3. Device: **XIAO EE05 DIY Kit**
4. Screen: **4.26 inch Monochrome ePaper 800×480**
5. Flash starten, seriellen Port wählen. Erscheint kein Port: RESET-Taste drücken oder anderes Datenkabel versuchen.
6. Nach dem Flash erscheint der Welcome-Screen («ePaper DIY Kit, Powered by SenseCraft HMI»).

## Schritt 3: Wi-Fi konfigurieren

1. Mit dem Konfigurations-WLAN des Boards verbinden (Name der Bauart nach, z. B. «ePaper DIY Kit 636M»; hat kein Internet, das ist normal).
2. QR-Code scannen oder <http://192.168.4.1> im Browser öffnen.
3. Heim-WLAN auswählen und Passwort eingeben.
4. Das Display aktualisiert sich und zeigt den **Pair-Code**.

## Schritt 4: Gerät koppeln

1. Auf der Seeedash-Plattform einloggen. <https://sensecraft.seeed.cc/hmi/device>
2. Gerätemanager → **New Device** → Pair-Code vom Display eingeben.
3. Das Gerät erscheert in der Plattform; Oberflächen (Templates) lassen sich per Drag-and-Drop erstellen und mit «Apply» auf das Display pushen.

**Ergebnis (09.12.2026):** Kopplung erfolgreich, erste Wetter-Vorlage (Current Weather, Temperatur, Regen, Uhrzeit) wurde auf dem Display dargestellt.

## Serielles Log (USB, 115200 Baud) – typische Zeilen

| Zeile | Bedeutung |
|---|---|
| `ePaper display initialization succeed` | Panel wird korrekt initialisiert |
| `MicroSD initialization failed` | Harmlos – keine SD-Karte gesteckt |
| `DisableWatchdog Error: Failed to read REG05` | Harmloser Hinweis aufs Lade-IC, auch im Normalbetrieb |
| `Device battery level: xx` | Akku-Erkennung |
| `Connected to SSID <Name>` / `STA Got IP` | Wi-Fi erfolgreich verbunden |
| `BIND: Triggering API request (Attempt: n)` | Kopplungsversuch mit der Seeedash-Plattform |

## Fehlerbehebung

| Problem | Lösung |
|---|---|
| Kein serieller Port im Flasher | RESET drücken, Datenkabel verwenden (kein Ladekabel) |
| Display bleibt schwarz | Firmware für die richtige Displaygrösse (4.26"/800×480) flashen |
| Kein Pair-Code | Log auf BIND-Versuche prüfen; Internetzugang des Boards kontrollieren (Router-Firewall/DNS) |
| Bild schwach kontrastiert | Bei Drittanbieter-Panels VCOM-abhängig; notfalls per Arduino/Seeed_GFX2 justieren |
| Kein Akkubetrieb | Schieber auf ON, JST-Polung prüfen, Akku via USB-C laden |

## Verwendung in SaubereLuft

Die Seeedash-Plattform bezieht Anzeigedaten aus Web-APIs; geplant ist, die Messwerte des Raspberry Pi (CO₂/SCD41, Feinstaub/SPS30, siehe README) über eine einfache HTTP-Schnittstelle aufs Display zu bringen. Details zur Hardware des Displays: [EE05-Projekt-Repo](https://github.com/Paul-3400/Projekte-mit-dem-XIAO-ePaper-Display-Board-EE05).

## Quellen

- Seeed Wiki: Getting Started with EE05 – <https://wiki.seeedstudio.com/epaper_ee05/>
- Kompatibilitätsprüfung des Panels: [EPD0426A02-4.26-Zoll-Kompatibilitaetspruefung](https://github.com/Paul-3400/Projekte-mit-dem-XIAO-ePaper-Display-Board-EE05/blob/main/Displays/EPD0426A02-4.26-Zoll-Kompatibilitaetspruefung.md)
- Seeed-Datenblatt 4.26" Monochrome ePaper (SKU 114993631) – <https://files.seeedstudio.com/Bazaar/product_pdf/114993631.pdf>
- SenseCraft Seeedash – <https://sensecraft.seeed.com>
