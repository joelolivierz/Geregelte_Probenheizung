# Geregelte Probenheizung

Firmware für eine **geregelte Heizpatrone mit Touchscreen-Bedienung**, entwickelt für ein ESP32-Mikrocontrollerboard. Das System misst die Ist-Temperatur über einen Pt1000-Widerstandssensor, vergleicht sie mit einer über Touchscreen einstellbaren Soll-Temperatur und regelt die Heizpatrone entsprechend – inklusive Statusanzeige, akustischem Signal und Speicherung des Sollwerts im EEPROM.

Das Projekt entstand im Rahmen einer IPA (Individuelle Praktische Arbeit).

## Funktionsweise

Die Firmware läuft auf einem ESP32 und nutzt dessen zwei Kerne parallel (FreeRTOS-Tasks):

- **Kern 0** liest kontinuierlich die Ist-Temperatur über den ADC (MCP3426) aus.
- **Kern 1** kümmert sich um Touchscreen-Eingaben, Display-Updates und die eigentliche Regelungslogik (Zustandsautomat).

### Temperaturmessung

Die Temperatur wird über einen **Pt1000-Widerstandssensor** ermittelt. Aus der gemessenen Spannung wird über eine Callendar-Van-Dusen-Näherung (Konstanten `A`, `B`, `RNULL`) die Temperatur berechnet und anschliessend mit einer aus einer Systemkalibrierung gewonnenen Korrekturfunktion feinjustiert.

**1. Kennlinie des Pt1000-Sensors:**

$$R_{\vartheta} = R_{0} \cdot (1 + a \cdot T + b \cdot T^{2})$$

**2. Brückenspannung der Messbrücke ($R_5 = R_6 = R_7 = 1\,\text{k}\Omega$, $U_{\text{ein}} = 3{,}3\,\text{V}$) und ADC-Umrechnung ($1\,\text{LSB} = 62{,}5\,\mu\text{V}$, Verstärkung $V_U = 7$):**

$$U_{\text{MEAS}} = \frac{\text{ADC}_{\text{Wert}} \cdot 62{,}5\,\mu\text{V}}{7} = R_{\vartheta} \cdot \frac{U_{\text{ein}}}{R_{7} + R_{\vartheta}} - R_{6} \cdot \frac{U_{\text{ein}}}{R_{5} + R_{6}}$$

Aufgelöst nach dem Sensorwiderstand $R_{\vartheta}$:

$$R_{\vartheta} = \frac{R_{7} \cdot \left(U_{\text{MEAS}} + \frac{R_{6} \cdot U_{\text{ein}}}{R_{5} + R_{6}}\right)}{U_{\text{ein}} - U_{\text{MEAS}} - \frac{R_{6} \cdot U_{\text{ein}}}{R_{5} + R_{6}}}$$

**3. Unkorrigierte Temperatur $T_{\text{unadj}}$ (via Mitternachtsformel):**

$$T_{\text{unadj}} = \frac{-a + \sqrt{a^{2} - 4b \left[1 - \left(\frac{R_{7} \cdot \left(U_{\text{MEAS}} + \frac{R_{6} \cdot U_{\text{ein}}}{R_{5} + R_{6}}\right)}{R_{0} \cdot \left(U_{\text{ein}} - U_{\text{MEAS}} - \frac{R_{6} \cdot U_{\text{ein}}}{R_{5} + R_{6}}\right)}\right)\right]}}{2b}$$

**4. Systemkalibrierung (Korrekturfunktion):**

$$T_{\text{adj}} = T_{\text{unadj}} - (-0{,}0079 \cdot T_{\text{unadj}} + 0{,}8069)$$

### Regelung (Zustandsautomat)

Die Heizpatrone wird über folgende Zustände gesteuert:

| Zustand | Beschreibung |
|---|---|
| `EVALUATE` | Ermittelt anhand der Temperaturdifferenz, in welchen Modus gewechselt wird |
| `HEATING` | Volle Heizleistung, bis die berechnete Abschalttemperatur (inkl. Nachlauf/Überschwingen) erreicht ist |
| `SOFTHEATING` | Reduzierte Leistung (ca. 20 % PWM) für sanftes Annähern an die Solltemperatur |
| `COOLING` | Heizpatrone aus, da Ist- über Solltemperatur liegt |
| `REGULATING` | Hält die Solltemperatur mittels PWM (10–20 % Leistung, abhängig vom Temperaturbereich) |
| `STANDBY` | Heizpatrone deaktiviert |

Die Abschalttemperatur beim Aufheizen wird über eine quadratische Näherungsfunktion (`AKONST`, `BKONST`, `CKONST`) so berechnet, dass das thermische Überschwingen der Heizpatrone möglichst genau auf der Solltemperatur landet.

**1. Empirische Überschwingfunktion $\ddot{u}(x)$ in Abhängigkeit von der Ausschalttemperatur $x$:**

$$\ddot{u}(x) = -0{,}0002x^{2} - 0{,}0011x + 5{,}0465$$

**2. Bedingung für die Solltemperatur $T_{\text{Soll}} = x + \ddot{u}(x)$:**

$$0 = -0{,}0002x^{2} + 0{,}9989x + (5{,}0465 - T_{\text{Soll}})$$

**3. Berechnete Ausschalttemperatur $T_{\text{Ausschalt}}$:**

$$T_{\text{Ausschalt}} = \frac{-0{,}9989 + \sqrt{(-0{,}9989)^{2} - 4 \cdot (-0{,}0002) \cdot (5{,}0465 - T_{\text{Soll}})}}{2 \cdot (-0{,}0002)}$$

### Bedienung

- Ein resistiver **Touchscreen** dient zur Eingabe:
  - Zwei Pfeiltasten zum Erhöhen/Verringern der Solltemperatur (Bereich 20–100 °C)
  - Eine START/STOPP-Taste zum Aktivieren/Deaktivieren der Regelung
- Ein **Farbdisplay** (HX8357, angesteuert über Adafruit-GFX-Bibliotheken) zeigt Soll- und Ist-Temperatur, eine Status-Ampel (rot = nicht geregelt, grün = im Sollbereich) sowie den Start/Stopp-Status.
- Ein **Buzzer** gibt bei Tastendruck sowie beim Erreichen der Regelung ein akustisches Signal.
- Die zuletzt eingestellte Solltemperatur wird im **EEPROM** gespeichert und beim Neustart automatisch geladen.

## Hardware

| Komponente | Beschreibung |
|---|---|
| Mikrocontroller | ESP32 (Dual-Core, FreeRTOS) |
| Temperatursensor | Pt1000, ausgelesen über MCP3426 (16-Bit-ADC via I²C) |
| Display | Adafruit HX8357 TFT-Farbdisplay |
| Touch-Eingabe | Resistiver Touchscreen (`TouchScreen`-Bibliothek) |
| Aktor | Heizpatrone, geschaltet über Digitalpin (Pin 33) |
| Signalgeber | Buzzer (Pin 27) |

### Pinbelegung (Auszug)

- **TFT:** CS = 21, DC = 14, RST = nicht verbunden
- **Touchscreen:** YP = A5, XM = A1, YM = 15, XP = 32
- **Heizpatrone:** Pin 33
- **Buzzer:** Pin 27

## Projektstruktur

```
Geregelte_Probenheizung/
├── Geregelte_Probenheizung.ino   Hauptprogramm: Setup, Regelungslogik, Zustandsautomat
├── Display.h / Display.cpp       GUI-Aufbau und Display-Updates (HX8357/Adafruit-GFX)
├── MCP3426.h / MCP3426.cpp       Ansteuerung des ADC zur Temperaturmessung
├── Buzzer.h / Buzzer.cpp         Ansteuerung des akustischen Signalgebers
├── debug.cfg                     OpenOCD-Konfiguration für JTAG-Debugging (ESP32-WROVER-KIT)
├── debug_custom.json             Debug-Konfiguration (z. B. für PlatformIO/VS Code)
└── esp32.svd                     Peripherie-Beschreibung des ESP32 für den Debugger
```

## Benötigte Bibliotheken

Zum Kompilieren mit der Arduino-IDE bzw. PlatformIO werden folgende Bibliotheken benötigt:

- `Adafruit_GFX`
- `Adafruit_HX8357`
- `TouchScreen` (Adafruit)
- `MCP342x`
- `Wire` (im ESP32-Core enthalten)
- `EEPROM` (im ESP32-Core enthalten)
- ESP32-Board-Unterstützung (Arduino-ESP32-Core) inkl. FreeRTOS

## Hinweis zur Kalibrierung

Die in `Geregelte_Probenheizung.ino` verwendeten Konstanten (`A`, `B`, `RNULL`, `AKONST`, `BKONST`, `CKONST`) stammen aus einer spezifischen **Pt1000- bzw. Systemkalibrierung** des verwendeten Aufbaus. Bei Verwendung eines anderen Sensors, einer anderen Heizpatrone oder eines abweichenden Messaufbaus müssen diese Werte neu ermittelt werden, damit Temperaturmessung und Überschwing-Kompensation korrekt funktionieren.
