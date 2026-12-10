# M5Stack
ESP32 integriert <br>
BLE = Bluetooth Low Energy

>[!NOTE]
>Mit Blockly arbeiten ist empfohlen - für die Prüfung

## Lernziele
Die Lernenden benennen nach dem Block 3 Funktionen des IoE Geräts.
- Sensoren und Erweiterungsmodule verwenden
- Daten über WLAN und Bluetooth (BLE) übertragen
- Geräte über GPIO-Schnittstellen steuern
Die Lernenden kennen nach dem Block die wichtigsten Hilfsprogramme im Umgang mit dem IoE Gerät.
- M5Stack / M5Burner zum Verwalten und Installieren der Firmware
- Blockly zur visuellen Programmierung
- USB-Treiber zur Verbindung mit dem Computer
Die Lernenden benennen nach dem Block die Entwicklungsumgebung zum IoE Gerät.
- UIFlow mit Blockly als visuelle Entwicklungsumgebung
- Arduino IDE als alternative Entwicklungsumgebung für C++
Die Lernenden nehmen während des Blocks ein IoT Gerät in Betrieb.
- M5Stack über USB mit dem Computer verbinden
- Gerät einschalten und Firmware überprüfen bzw. installieren
- Verbindung zur Entwicklungsumgebung herstellen
Die Lernenden können bis zum Ende des Blocks ein eigenes kleines Programm nach Vorlage auf dem IoT-Gerät laufen lassen.
- Ein einfaches Programm mit Blockly erstellen
- Sensorwerte auslesen oder LEDs steuern
- Das Programm auf den M5Stack übertragen und ausführen


## Basis = ESP32
Als Hautpteil des M5Stack's, wird ein ESP32 verwendet.
<img width="319" height="319" alt="image" src="https://github.com/user-attachments/assets/5fef8655-5093-45db-8068-a1ccf1819d68" />
### Schnittstellen:
- GPIO
- DAC
- SPI
- I2C
- UART

## Erweiterungen
- Environment Sensor
- RFID Module
- IR Module
- Motion Detector
- ...

### Basis Module
- LoRa WAN Base
- LAN Base (PoE)
- GPS Base

## Programmierung
Eigentlich wird die Firmware mit C++ von Arduino geschrieben
<br>
Aber in diesem ÜK arbeiten wir mit Blockly = Auto Python Generator
