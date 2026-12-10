# Protokolle
## Lernziele
#### benennen in eigenen Worten und ohne Hilfsmittel drei Verbindungsschnittstellen des IOE-Gerätes korrekt. 
- SPI (Serial Peripheral Interface)
- UART (Universal Asynchronous Receiver-Transmitter)
- I2C (Inter-Integrated Circuit)



#### erläutern die wichtigsten Eigenschaften inklusive deren Adressierung von mindestens drei Protokollen korrekt.

- SPI: Synchronisierte Datenübertragung über MOSI, MISO, SCK und Chip-Select.
- BLE: Drahtlose Kommunikation über 2,4 GHz mit Geräteadressierung.
- LoRaWAN: Energieeffiziente Funkübertragung über grosse Distanzen mit DevAddr.
- Weitere Protokolle wie WLAN, Zigbee oder NFC kennen und unterscheiden.


#### beschreiben selbstständig mögliche Einsatzgebiete zu mindestens drei Protokollen richtig. 

- SPI: Verbindung von Sensoren, Displays und Speicherbausteinen mit einem Mikrocontroller.
- BLE: Verbindung von Smartphones, Smartwatches und anderen Geräten über kurze Distanzen.
- LoRaWAN: Übertragung von Sensordaten über grosse Distanzen, beispielsweise in der Landwirtschaft oder bei der Gebäudeüberwachung.
- WLAN: Verbindung von IoT-Geräten mit dem Internet und lokalen Netzwerken.
- Zigbee / Z-Wave: Vernetzung und Steuerung von Smart-Home-Geräten.
- NFC: Kontaktloses Bezahlen und Identifikation mittels Chip.



## SPI - Serial Peripheral Interface / UART
- Wie viele Teilnehmende gibt es?
  - 2 Teilnehmende
- Wie funktioniert die Verbindung?
  - Hauptknoten = Taktsignal
  - Daten über MOSI und MISO gesendet und empfangen
  - Das Taktsignal synchrinisiert die Datenübertragung
- Wie werden die Teilnehmenden adressiert?
  - über das Chip-Select-Signal
    - Regulare Mode
    - Daisy-Chain
- Welche Anwendungsbereiche gibt es / Funktionalität?
  - Sensoren
  - Speicherbausteine (SRAM)
  - Schalter
  - Elektronische Messsysteme
- Was sind die Vor- und Nachteile der Verbindung?
  - Hohe Übertragungsgeschwindigkeit
  - Die Taktphasen müssen zum Unterknoten passen

## Bluetooth Low Energy (BLE) / Bluetooth 
- Wie viele Teilnehmende gibt es?
  - 2 - 7
- Wie funktioniert die Verbindung?
  - Zwischen 2,402 GHz bis 2,480GHz
- Wie werden die Teilnehmenden adressiert?
  - Über die MAC-Adresse
- Welche Anwendungsbereiche gibt es / Funktionalität?
  - Als Schlüssel
  - Audiosignale versenden
  - Eingabegeräte koppeln
  - Mobiltelefon-Sync (Kontakte, Musikdatei, Internetzugang)
- Was sind die Vor- und Nachteile der Verbindung?
  - Kleine Baugrössen, keine störende kabel
  - Zuverlässige Funkverbindung

## LoRa WAN
- Wie viele Teilnehmende gibt es?
  - Keine Grenze
- Wie funktioniert die Verbindung?
  - Star-of-Stars-Topologie = Mehrere Sternförmige Topologien zusammen
- Wie werden die Teilnehmenden adressiert?
  - DevAddr 32-Bit-Adresse
- Welche Anwendungsbereiche gibt es / Funktionalität?
  - Landwirtschaft (Messung von Bodenfeuchtigkeit..)
  - Parkplatz überwachung
  - Gebäude und Industrie (Maschienenüberwachung)
  - Wasser und Stromzähler
- Was sind die Vor- und Nachteile der Verbindung?
  - Mit LPN LoRaWAN können kleine Datenmengen kostengünstig und äusserst energieeffizient übertragen werden.

## LTE / 4G / 5G
- Wie viele Teilnehmende gibt es?
  - Keine feste Grenze
- Wie funktioniert die Verbindung?
  - Über ein Funknetz zum Provider
- Wie werden die Teilnehmenden adressiert?
  - IMEI
  - IP-Adresse
  - IMSI
  - GUTI
- Welche Anwendungsbereiche gibt es / Funktionalität?
  - Mobiles Internet
  - Mobile Anlagen
  - Fahrzeuge
  - Intelligente Stromnetz
- Was sind die Vor- und Nachteile der Verbindung?
  - Hohe Datenrate
  - Grosse Netzabdeckung
  - Hoher Energieverbrauch
  - Abhängig vom Provider

## Zigbee
- Wie viele Teilnehmende gibt es?
  - 65000
- Wie funktioniert die Verbindung?
  - Mesh Netzwerk
- Wie werden die Teilnehmenden adressiert?
  - IEEE-Adresse
- Welche Anwendungsbereiche gibt es / Funktionalität?
  - SmartHome (LEDs, Kameras..)
  - Automationen
- Was sind die Vor- und Nachteile der Verbindung?
  - Viele Teilnehmende
  - Automatisierung
  - Keine Internetverbindung notwendig
  - Störanfälligkeiten
  - Komplex

## Z-Wave
- Wie viele Teilnehmende gibt es?
  - 232 Geräte
- Wie funktioniert die Verbindung?
  - Mesh Netzwerk
- Wie werden die Teilnehmenden adressiert?
  - Home ID
  - Node ID
- Welche Anwendungsbereiche gibt es / Funktionalität?
  - Smart Home
- Was sind die Vor- und Nachteile der Verbindung?
  - Geringe Störanfälligkeit
  - Geringe Datenrate als WLAN / Bluetooth

## NFC - Near Field Communication / RFID
- Wie viele Teilnehmende gibt es?
  - 2
- Wie funktioniert die Verbindung?
  - induktive Kopplung (magnetisches Feld)
- Wie werden die Teilnehmenden adressiert?
  - Hardware-ID
- Welche Anwendungsbereiche gibt es / Funktionalität?
  - Kontaktloses Bezahlen
  - Logistik & Warenwirtschaft
- Was sind die Vor- und Nachteile der Verbindung?
  - Sehr einfache bedienung
  - Sehr geringe Reichweite
  - niedrige Datenrate

## WIFI 802.11 ah sowie 802.11ax
- Wie viele Teilnehmende gibt es?
  - Bis 8191 Geräte
- Wie funktioniert die Verbindung?
  - Sub-GHz-ISM-Band
- Wie werden die Teilnehmenden adressiert?
  - MAC-Adresse
- Welche Anwendungsbereiche gibt es / Funktionalität?
  - Smart Cities (Strassenlaterne)
  - Industrie
- Was sind die Vor- und Nachteile der Verbindung?
  - Grosse Reichweite
  - Geringe Datenrate

# Alle Protokolle im Überblick
<img width="1413" height="1007" alt="image" src="https://github.com/user-attachments/assets/8e803ff6-514a-45cf-b946-4c569c6ddadb" />



## Netzwerk und ihre Ausdehnung
<img width="1270" height="991" alt="image" src="https://github.com/user-attachments/assets/5ffeb370-7563-4144-92c1-be7bc4084dac" />


