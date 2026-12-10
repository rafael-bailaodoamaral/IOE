# IOE – Vollständige Zusammenfassung

## Lernziele des Moduls

Nach dem Modul können die Lernenden:

- IoE- und IoT-Grundbegriffe erklären und die vier Bestandteile von IoE nennen: Personen, Prozesse, Daten und Dinge.
- Beispiele für IoE-Anwendungen und Geschäftsprozesse nennen, beispielsweise Einkaufen, Hausdienste oder Gerätesteu­erungen.
- Sensoren, Aktoren, Prozesse und Daten voneinander unterscheiden und in einem IoE-System zuordnen.
- Mindestens zwei grosse IoE-Plattformen nennen, beispielsweise Amazon, Google, Apple, Philips Hue oder IFTTT.
- Mindestens fünf schützenswerte Datenarten nennen, beispielsweise Gesundheitsdaten, politische Ansichten, religiöse Ansichten, Bilder, finanzielle Situation oder Behördenkontakte.
- Die vier Verarbeitungsschichten des IoE erklären: Sensing Layer, Network Layer, Processing/Middleware Layer und Application Layer.
- Mindestens zwei Gründe nennen, weshalb IoT-Geräte in einem eigenen Netzwerk betrieben werden sollten: Schutz anderer Dienste und Begrenzung der Geräteanzahl beziehungsweise Angriffsfläche.
- Häufig verwendete gerätenahe Protokolle nennen und erklären: UART, I2C, SPI und GPIO.
- Netzwerkprotokolle wie MQTT, HTTP, DDS, BLE, LoRaWAN, WLAN, Zigbee, Z-Wave, NFC/RFID und Mobilfunk nennen, vergleichen und Einsatzgebiete zuordnen.
- MQTT und den Begriff Topic erklären.
- Die wichtigsten Funktionen, Hilfsprogramme und Entwicklungsumgebungen des M5Stack kennen.
- Einen M5Stack in Betrieb nehmen und ein kleines Programm mit UIFlow/Blockly ausführen.
- Eine IoT-Lösung sicher planen, in Betrieb nehmen, testen und dokumentieren.
- Datenschutz-, Sicherheits- und Lebensdaueraspekte von IoT-Systemen beurteilen.
- Testfälle als Blackbox- oder Whitebox-Test formulieren und dokumentieren.
- Einen Netzplan mit Geräten, Verbindungen, Netzwerken und Datenflüssen erstellen.

---

## 1. Internet of Everything (IoE) und Internet of Things (IoT)

### Begriff

- **IoT (Internet of Things):** Physische Geräte und Dinge sind über das Internet oder untereinander verbunden.
- **IoE (Internet of Everything):** Erweitert das IoT um Personen, Prozesse und Daten.
- IoT ist deshalb ein Teil von IoE.

### Die vier Bestandteile von IoE

#### Personen

- Personen sind Sender oder Empfänger von aufbereiteten Informationen.
- Sie interpretieren Daten und ordnen sie in einen Kontext ein.
- Rohdaten sind für Menschen oft schwer verständlich.
- Menschen kommunizieren natürlicherweise lieber mit Menschen als mit Maschinen.
- Menschliche Sprache ist für Maschinen noch sehr komplex.

#### Prozesse

- Prozesse sind Algorithmen, Software oder Dienste, die bei bestimmten Bedingungen aktiviert werden.
- Sie benötigen einen Auslöser, Daten und Parameter.
- Beispiele:
  - Das Smartphone wird gedreht und die Anzeige dreht mit.
  - Kopfhörer werden gekoppelt und die Audiowiedergabe wird umgeleitet.
- Prozesse laufen lokal oder bei einem Dienstanbieter beziehungsweise in der Cloud.
- Ihre Aufgabe ist es, Rohdaten in verständliche Informationen oder Aktionen umzuwandeln.
- Menschen bestimmen, welche Daten wann, wo und wie sinnvoll verarbeitet werden.

#### Daten

- Daten repräsentieren Zustände und bilden die Grundlage für Informationen und Entscheidungen.
- Eine einzelne Zahl ist noch keine Information; erst mit Kontext entsteht eine verständliche Information.
- Daten können von Menschen, Sensoren, Apps oder externen Geräten erzeugt werden.
- Beispiele:
  - Akku-Ladestand
  - WLAN-Verbindungen
  - Zugangsdaten
  - Nachrichten und E-Mails
  - Bilder, Audio und Video
  - Helligkeit, Temperatur oder Neigung
  - Daten von Smartwatch, Fitbit oder anderen Geräten
- Speicherung und Verarbeitung können lokal, beim App-Hersteller, beim Dienstanbieter oder in der Cloud erfolgen.

#### Dinge

- Dinge sind physische Geräte, die miteinander oder mit dem Internet verbunden sind.
- Beispiele:
  - Smartphones
  - Autos
  - Kassensysteme
  - Wetterstationen
  - Webcams
  - Sensoren
- Ein Ding wird Teil von IoE, wenn es Daten aufbereitet und weiterleitet oder Daten aus dem Internet empfängt, verarbeitet oder darstellt.
- Das Internet ist nicht zwingend immer Bestandteil; lokale M2M-Kommunikation ist ebenfalls möglich.

### Kommunikationsbeziehungen

- **P2P – Person zu Person:** Messenger, E-Mail, Telefon; Konvention ist menschliche Sprache.
- **M2M – Maschine zu Maschine:** Bits, Bytes, Zeichenketten, JSON oder andere Datenformate.
- **P2M – Person zu Maschine:** Schalter, Sensoren, Statusanzeigen, Displays oder Sprachsteuerung.

### Beispiel Smartphone

Ein Smartphone ist Teil von IoE, weil es:

- verschiedene Verbindungen aufbauen kann,
- unterschiedliche Dienste nutzt,
- Daten erzeugt, verarbeitet, speichert und präsentiert,
- lokale und Cloud-basierte Prozesse ausführt.

---

## 2. Geräte, Sensoren, Aktoren und Daten

### Sensoren

Sensoren erfassen Zustände oder physikalische Messgrössen:

| Sensor | Erfasst |
|---|---|
| Mikrofon | Schall |
| Temperatursensor | Temperatur |
| Feuchtigkeitssensor | relative Luftfeuchtigkeit |
| Helligkeitssensor | Lichtstärke |
| Kamera/Bildsensor | Bilddaten |
| Touchscreen/Taster/Tastatur | Berührung oder Druck |
| Windsensor | Windgeschwindigkeit |
| Gyroskop | Lage des Geräts in bis zu drei Dimensionen |
| Gewichtssensor | Gewicht |
| LIDAR | Entfernung beziehungsweise Umgebung |

Weitere mögliche Messwerte sind Anwesenheit, Position, Gesundheit, Strom, Wasser, Türen beziehungsweise Fenster und weitere Gerätezustände.

### Aktoren

Aktor­en verändern Zustände oder führen Aktionen aus:

- Schalter für Licht oder Heizung
- Schrittmotor zum Öffnen eines Fensters
- Lautsprecher für Ton, Sprache oder Signale
- Bildschirm für Bild- oder Videoausgabe
- Lampe oder RGB-LED-Streifen
- Relais
- Ventil
- Summer
- Display

Eine Lampe ist ein Aktor und kein Sensor. MQTT ist ein Protokoll und kein Aktor.

### Prozesse als Verbindung zwischen Sensoren und Aktoren

Ein Prozess verarbeitet Sensorinformationen und löst gegebenenfalls eine Aktion aus.

**Beispiel:**

1. Der Regensensor erkennt Regen.
2. Der Prozess prüft den Fenstersensor.
3. Ist das Fenster offen, wird dem Fenstermotor ein Schliessbefehl gesendet.

### Datentypen

| Sensor oder Zustand | Möglicher Datentyp |
|---|---|
| Anwesenheit | Boolean |
| Position/GPS | Double oder eigener Datentyp |
| Geräteadresse | String |
| Gesundheitstemperatur | Double |
| Schrittanzahl | Integer |
| Bild oder Video | Blob |
| Ton oder Sprachaufnahme | Double oder Blob |
| Tür/Fenster offen oder geschlossen | Boolean |
| Wasser/Feuchte | Boolean oder Double |
| Strom/Batterie | Integer oder Double |
| Licht an/aus | Boolean |
| Lichtstärke | Double |

### Datenschutz bei Daten

- Daten können je nach Kontext besonders schützenswert sein.
- Beispiel: Bilddaten einer Türkamera zusammen mit einem Zeitstempel.
- Unverschlüsselte Übertragung ermöglicht Abhören, insbesondere über das Internet.
- IoT-Lösungen sollten deshalb möglichst in eigenen, geschützten Netzwerken betrieben werden.

---

## 3. IoE-Verarbeitungsschichten

IoE-Daten werden auf mehreren Schichten gesammelt, übertragen, verarbeitet und dargestellt.

### Sensing Layer

- Erfassung lokaler Daten durch Sensoren und Geräte.
- Beispiele: Temperatur, Anwesenheit, Position, Gesundheit, Bilder, Videos, Töne, Türzustände, Wasser, Strom und Licht.

### Network Layer

- Übertragung von Daten vom Sensing Layer zum Processing Layer und von Befehlen zurück zu Aktoren.
- Übertragungsarten:
  - Ethernet
  - WLAN
  - BLE
  - LoRaWAN
  - Funk
  - IR
- Protokolle:
  - MQTT
  - XMPP
  - REST
  - WebSockets

### Processing Layer beziehungsweise Middleware

- Sammelt und führt Daten zusammen.
- Verarbeitet und speichert Daten.
- Erweitert Rohdaten mit Kontext.
- Bildet die aktive Zwischenschicht zwischen Dingen und Anwendungen.
- Kann lokal, in einem privaten Netzwerk oder in der Cloud laufen.
- Datenschutz und Datensicherheit sind ab dieser Schicht besonders relevant.

### Application Layer

- Führt Daten zusammen.
- Definiert und führt Aktionen aus.
- Bereitet Daten für Benutzer auf.
- Präsentiert Informationen über Apps, Displays, Sprache oder andere Schnittstellen.

### Lokal oder Cloud?

#### Lokal

- Eigene Datenhoheit.
- Wissen darüber, welche Prozesse laufen.
- Zusätzliche Infrastruktur wie Netzwerke und Server nötig.
- Hoher Know-how- und Unterhaltsaufwand.
- Kann «Bastelei» erfordern.

#### Cloud

- Meist schnelle Inbetriebnahme und «out of the box».
- Praktische App und geringe technische Einstiegshürde.
- Integration in bestehende Infrastruktur.
- Abhängigkeit vom Hersteller.
- Datenschutz und Datensicherheit sind nicht immer gewährleistet.

#### Auswahl nach Anwendungsfall

- Rauchmelder: lokale Verbindung zur Brandlöschanlage ist besonders wichtig; gleichzeitig kann eine Meldung an die Feuerwehr sinnvoll sein.
- Ampelsteuerung: muss auch ohne WAN-Verbindung funktionieren; externe Steuerung durch Rettungsdienste und Effizienzdaten können zusätzlich benötigt werden.
- Consumer-Geräte: stellen häufig direkt eine Verbindung zur Cloud her, weil beim Kunden keine eigene Infrastruktur vorausgesetzt werden kann.

---

## 4. Big Data im IoE

### Datenquellen

- Überwachungssysteme in Industrie, Polizei oder Privathaushalten
- Kunden- und Bankdaten
- Elektronische Kommunikation und Social Media
- Fitnesstracker und -apps
- Vernetzte Autos und Lastwagen
- Smart Home
- Behördendaten

### Die vier beziehungsweise fünf V-Dimensionen

#### Volume – Datenmenge

- Daten können auf dem Sensor beziehungsweise Gerät oder in einer Datenbank gespeichert werden.
- Die benötigte Bandbreite muss berücksichtigt werden.
- Datenreduktion kann Kosten sparen.
- Mehr Messpunkte führen zu genaueren Analysen.

#### Velocity – Geschwindigkeit und Zeitpunkt

- Daten müssen oft in Echtzeit verarbeitet werden.
- Der Nutzen hängt davon ab, wann die Daten verarbeitet werden.
- Daten können für eine aktuelle Entscheidung oder erst später relevant sein.

#### Variety – Vielfalt

- Daten können strukturiert, halbstrukturiert oder unstrukturiert sein.
- Sie können von Menschen oder Maschinen stammen.
- Daten und Metadaten müssen in einem sinnvollen Format gespeichert werden.

#### Veracity – Glaubwürdigkeit

- Quelle muss authentifiziert werden.
- Daten sollten verschlüsselt übertragen und gespeichert werden.
- Datenhygiene ist wichtig:
  - Ausreisser erkennen
  - Defekte Sensoren identifizieren
  - Fehlerhafte Messungen entfernen oder markieren

#### Optional Value – Wert

- Daten sind erst wertvoll, wenn sie einen Nutzen für Entscheidungen oder Prozesse liefern.

### Auswertung

- Viele Datenpunkte
- Viele Eigenschaften pro Datenpunkt
- Schnelle Verarbeitung
- Vernetzung verschiedener Datenquellen
- Muster und Zusammenhänge können mit KI beziehungsweise Analyseverfahren erkannt werden.

### Vorteile

- Automatisierung von Geschäftsprozessen
- Wartung von Maschinen und Infrastruktur
- Wetter- und Klimawarnungen
- Krebsforschung und -erkennung
- Optimierung der Nahrungsmittelproduktion

---

## 5. Geräte und Verbindungsmöglichkeiten

### Typische IoE-Geräte

- Smart Speaker
- Smart Home-Komponenten
- Wetterstation
- RFID-System
- M5Stack
- Raspberry Pi
- Smartphones
- Smartwatches
- Sensoren und Aktoren

### Verbindungsmöglichkeiten

- LAN beziehungsweise WLAN
- LoRaWAN
- Bluetooth beziehungsweise BLE
- RFID
- NFC
- 4G/5G

### Auswahlkriterien für Übertragung

- Distanz
- Datenmenge beziehungsweise Datenrate
- Energieverbrauch
- Verfügbarkeit der Infrastruktur
- Sicherheitsanforderungen

### Typische Reichweiten und Datenmengen

| Verbindung | Typische Distanz | Datenmenge |
|---|---:|---|
| LAN | ca. 100 m über Kupfer, Kilometer über Glasfaser | gross |
| WLAN | ca. 50–100 m | gross |
| LoRaWAN | ca. 10–15 km | klein |
| RFID/NFC | Zentimeter bis wenige Meter | klein |
| Bluetooth/BLE | ca. 10–30 m | klein bis mittel |

---

## 6. Gerätenahe Protokolle

### UART

- Universal Asynchronous Receiver-Transmitter.
- Serielle, asynchrone Kommunikation zwischen zwei Geräten.
- TX-Leitung sendet, RX-Leitung empfängt.
- Kein gemeinsamer Takt; Sender und Empfänger müssen dieselbe Übertragungsrate verwenden.
- Benötigt nur zwei Signalleitungen.
- UART ist technisch eher eine Schnittstelle beziehungsweise ein Bauteil als ein komplexes Netzwerkprotokoll.

### I2C

- Inter-Integrated Circuit.
- Serielle Kommunikation zwischen mehreren Chips über gemeinsame Daten- und Taktleitungen.
- Ein Master steuert mehrere Slaves.
- Der Master muss alle Adressen und den Aufbau der Slaves kennen.
- Vorteile:
  - Einfacher Aufbau
  - Wenig Hardware und Software
  - Mehrere Teilnehmer möglich
  - Physischer Zugriff wird für Datenzugriff benötigt
- Nachteile:
  - Nur kurze Kabelstrecken
  - Begrenzte Geschwindigkeit
  - Adressverwaltung durch den Master

### SPI

- Serial Peripheral Interface.
- Synchronisierte Datenübertragung.
- Leitungen:
  - MOSI: Master Output, Slave Input
  - MISO: Master Input, Slave Output
  - SCK: Takt
  - CS/SS: Chip Select
- Der Master synchronisiert die Datenübertragung mit dem Takt.
- Teilnehmer werden über Chip-Select adressiert.
- Einsatz:
  - Sensoren
  - Displays
  - Speicherbausteine
  - Schalter
  - Elektronische Messsysteme
- Vorteile:
  - Hohe Übertragungsgeschwindigkeit
- Nachteile:
  - Taktphasen müssen zum Slave passen.

### GPIO

- General Purpose Input/Output.
- Generische Ein- und Ausgänge eines integrierten Schaltkreises.
- Kann digitale beziehungsweise analoge Ein- und Ausgänge bereitstellen.
- Einsatz:
  - Taster
  - LEDs
  - Bewegungsmelder
  - Relais
  - Andere externe Komponenten

### RFID und NFC

- RFID = drahtlose Identifikation.
- Ein aktiver Teil ist erforderlich.
- Das Terminal erzeugt ein elektromagnetisches Feld.
- Der passive Transponder wird über dieses Feld mit Energie versorgt und aktiviert.
- Der Transponder sendet seine gespeicherten Daten an das Terminal.
- Das Terminal verarbeitet die Daten oder leitet sie weiter.
- Einsatz:
  - Zeiterfassung
  - Fahrzeugidentifikation
  - Debit- und Kreditkarten
  - Tier- und Personenidentifikation
  - Diebstahlschutz
  - Logistik
  - Kontaktloses Bezahlen
- NFC arbeitet über induktive Kopplung und ist für sehr kurze Distanzen ausgelegt.

---

## 7. Netzwerkprotokolle im IoE

### HTTP

- Hypertext Transfer Protocol.
- Daten werden über URLs abgefragt.
- Client/Server-Architektur.
- Meist Unicast.
- REST-APIs verwenden HTTP.
- HTTP basiert auf TCP oder UDP.
- HTTPS ist die gesicherte Variante.

### MQTT

- Message Queue Telemetry Transport.
- Für IoT und M2M entwickelt.
- TCP-basiert.
- Publish/Subscribe-Architektur.
- Ein Broker vermittelt Nachrichten.
- Geeignet für kleine Datenmengen.
- Unterstützt Unicast und Multicast.
- Standardport 1883; mit TLS 8883.
- SSL/TLS kann zur Sicherung verwendet werden.

#### MQTT-Topic

Ein Topic ist ein hierarchischer Kanal beziehungsweise Pfad für Nachrichten.

Beispiele:

- `IoE/Time`
- `IoE/Environment/Temperature`
- `IoE/Environment/Humidity`

Wildcards:

- `IoE/Environment/#`: alle Subtopics unter `IoE/Environment`
- `IoE/+/Temperature`: alle Temperaturtopics einer beliebigen oberen Ebene

#### MQTT-Ablauf

1. Publisher sendet Daten an einen Topic.
2. Broker nimmt die Nachricht entgegen.
3. Subscriber, die diesen Topic abonniert haben, erhalten die Nachricht.
4. Publisher und Subscriber müssen sich nicht direkt kennen.

#### MQTT-Sonderfunktionen

- **Last Will and Testament (LWT):** Nachricht, die beim unerwarteten Verbindungsabbruch veröffentlicht wird.
- **Retained Message:** Nachricht bleibt beim Broker bis zur nächsten Nachricht auf diesem Topic.
- **Persistent Session:** Sitzung bleibt bei Verbindungsverlust erhalten.
- **Quality of Service (QoS):** verschiedene Garantielevel für die Zustellung.

#### Vorteile

- Einfach
- Ressourcenschonend
- Nahezu unbegrenzt viele Teilnehmer
- Viele Client-Implementierungen
- Publisher und Subscriber kennen sich nicht

#### Nachteile

- Kommunikation läuft immer über den Broker.
- TCP/IP-Anbindung erforderlich.
- Request/Response ist aufwendig.

### DDS

- Data Distribution Service for Real-Time Systems.
- Standard der Object Management Group.
- Publish/Subscribe-Architektur.
- Brokerless.
- Datenverteilung über Real-Time Streaming Protocol.
- Vergleichbar mit MQTT, aber umfangreicher und komplexer.
- Implementierungen existieren für viele Programmiersprachen.

### BLE und Bluetooth

- Funkkommunikation im 2,4-GHz-Bereich.
- Typischerweise zwei bis sieben Teilnehmer.
- Adressierung über die MAC-Adresse.
- Einsatz:
  - Schlüssel
  - Audiosignale
  - Eingabegeräte
  - Synchronisation mit Smartphones
- Vorteile:
  - Kleine Geräte
  - Keine Kabel
  - Zuverlässige Funkverbindung

### LoRaWAN

- Energieeffiziente Funkübertragung über grosse Distanzen.
- Star-of-Stars-Topologie aus mehreren Sternnetzwerken.
- Adressierung über eine 32-Bit-DevAddr.
- Keine feste Teilnehmergrenze.
- Einsatz:
  - Landwirtschaft
  - Parkraumüberwachung
  - Gebäude- und Industrieüberwachung
  - Wasser- und Stromzähler
- Vorteil: kleine Datenmengen kostengünstig und energieeffizient übertragen.

### LTE/4G/5G

- Funknetz zum Provider.
- Adressierung über:
  - IMEI
  - IP-Adresse
  - IMSI
  - GUTI
- Einsatz:
  - Mobiles Internet
  - Mobile Anlagen
  - Fahrzeuge
  - Intelligente Stromnetze
- Vorteile:
  - Hohe Datenrate
  - Grosse Netzabdeckung
- Nachteile:
  - Hoher Energieverbrauch
  - Abhängigkeit vom Provider

### Zigbee

- Mesh-Netzwerk.
- Bis zu etwa 65'000 Teilnehmer.
- Adressierung über die IEEE-Adresse.
- Einsatz:
  - Smart Home
  - LEDs
  - Kameras
  - Automationen
- Vorteile:
  - Viele Teilnehmer
  - Automatisierung
  - Keine Internetverbindung notwendig
- Nachteile:
  - Störanfällig
  - Komplex

### Z-Wave

- Mesh-Netzwerk.
- Bis zu 232 Geräte.
- Adressierung über Home ID und Node ID.
- Einsatz hauptsächlich im Smart Home.
- Vorteile:
  - Geringe Störanfälligkeit
- Nachteile:
  - Geringere Datenrate als WLAN oder Bluetooth

### WLAN 802.11ah und 802.11ax

- 802.11ah arbeitet im Sub-GHz-ISM-Band.
- Bis zu 8191 Geräte möglich.
- Adressierung über die MAC-Adresse.
- Einsatz:
  - Smart Cities
  - Strassenlaternen
  - Industrie
- Vorteile:
  - Große Reichweite
- Nachteile:
  - Geringe Datenrate

---

## 8. OSI-Schichten und Adressierung

Wichtige Zuordnungen:

| Element | OSI-Schicht |
|---|---|
| MAC-Adresse | 2 – Sicherung |
| IP-Adresse | 3 – Netzwerk |
| Socket, IP-Adresse und Port | 4 – Transport |
| URL beziehungsweise URI | 7 – Anwendung |
| Geräte-ID | 7 – Anwendung |

- Die Schichten 5 und 6 sind in der Praxis meist nicht separat zugeordnet.
- Eine MAC-Adresse identifiziert eine Netzwerkschnittstelle lokal.
- Eine IP-Adresse identifiziert ein Gerät beziehungsweise eine Schnittstelle im Netzwerk.
- Ein Socket kombiniert IP-Adresse und Port.
- Ein Topic ist eine Anwendungsebene zur logischen Nachrichtenadressierung.

---

## 9. M5Stack

### Hardware

- Der M5Stack basiert auf einem ESP32.
- ESP32-Schnittstellen:
  - GPIO
  - DAC
  - SPI
  - I2C
  - UART
- BLE steht für Bluetooth Low Energy.
- Der M5Stack Core2 enthält unter anderem:
  - Touchscreen
  - Mikrofon
  - Bewegungssensoren

### Erweiterungsmodule

- Environment Sensor
- RFID-Modul
- IR-Modul
- Motion Detector
- LoRaWAN Base
- LAN Base mit PoE
- GPS Base

### Funktionen

Nach dem Modul sollen Lernende drei Funktionen des Geräts benennen können:

- Sensoren und Erweiterungsmodule verwenden.
- Daten über WLAN und Bluetooth übertragen.
- Geräte über GPIO-Schnittstellen steuern.

### Hilfsprogramme

- **M5Burner:** Verwalten und Installieren der Firmware.
- **Blockly:** Visuelle Programmierung.
- **USB-Treiber:** Verbindung zum Computer.

### Entwicklungsumgebungen

- **UIFlow mit Blockly:** visuelle Entwicklungsumgebung.
- **Arduino IDE:** alternative Umgebung für C++.
- Für die Prüfung wird die Arbeit mit Blockly empfohlen.

### Inbetriebnahme

1. M5Stack über USB mit dem Computer verbinden.
2. Gerät einschalten.
3. Firmware prüfen beziehungsweise installieren.
4. Verbindung zur Entwicklungsumgebung herstellen.
5. Einfaches Programm erstellen.
6. Sensorwerte auslesen oder LEDs steuern.
7. Programm auf den M5Stack übertragen und ausführen.

### Datenfluss

M5Stack -> WLAN -> Router -> Internet -> Cloud, beispielsweise MQTT-Broker.

---

## 10. Praxisbeispiel: M5Stack, RFID und MQTT

### Datenfluss

NFC-Karte -> RFID-Lesegerät -> I2C -> M5Stack -> WLAN -> MQTT-Broker.

### Ablauf

1. NFC-Karte beziehungsweise RFID-Tag sendet ihre ID.
2. RFID-Lesegerät empfängt die Daten.
3. Das Lesegerät überträgt sie über I2C zum M5Stack.
4. Der M5Stack sendet die Daten über WLAN an den MQTT-Broker.
5. Weitere Geräte oder Anwendungen abonnieren das passende Topic.

---

## 11. Praxisbeispiel: miniWetterstation

### Ziel

Eine Wetterstation erzeugt Messwerte, sendet diese per MQTT und stellt Zeit sowie Status auf dem M5Stack dar.

### Ablauf

1. WLAN verbinden.
2. NTP-Server `ch.pool.ntp.org` mit Zeitzone 2 setzen.
3. MQTT-Client einrichten:
   - Broker-IP
   - Port 1883
   - Client-ID
4. Zwei Zufallszahlen erzeugen:
   - Temperatur: 0 bis 36
   - Luftfeuchtigkeit: 20 bis 100
5. Beide Werte alle drei Sekunden veröffentlichen:
   - `/sim/<benutzername>/Temperatur`
   - `/sim/<benutzername>/Luftfeuchtigkeit`
6. Temperaturtopic abonnieren.
7. Temperatur im Label `lbl_Temp_MQTT` in der oberen Hälfte anzeigen.
8. Zeit im Format `hh:mm:ss` jede Sekunde im Label `lbl_Time_NTP` in der unteren Hälfte anzeigen.
9. Hintergrund rot bei Temperatur über 25, sonst blau.

### Hinweis

Die Datei `main.m5f` enthält `de.pool.ntp.org`; laut Aufgabenstellung ist jedoch `ch.pool.ntp.org` zu verwenden.

---

## 12. NTP

- Network Time Protocol.
- Synchronisiert die Uhrzeit mit einem Zeitserver.
- Standardport: 123/UDP.
- Das Gerät benötigt eine Internetverbindung.
- Die Zeit wird für Logs, Messungen und zeitliche Zuordnung benötigt.

---

## 13. Inbetriebnahme von IoT-Geräten

### Gefahren

- Schlechte oder fehlende Planung
- Veraltete oder unsichere Firmware beziehungsweise Software
- Verschiedene Verbindungstypen wie BLE, WLAN, LAN oder RFID
- Unklare Kommunikation mit Herstellerdiensten
- Schwache Passwörter oder unzureichende Verschlüsselung
- Fehlender Schutz vor Hardwaremanipulation
- Ungeeigneter Schutz vor Witterung

### Planung

- «Think First – Act Later!»
- Nutzung des Geräts festlegen.
- Aktuellen Netzplan verwenden oder erstellen.
- IP-Konzept erstellen oder aktualisieren.
- Kommunikationsmatrix erstellen oder aktualisieren.
- Checkliste für Wiederholung erstellen.

### Hardware

- Gerät den Gegebenheiten anpassen:
  - Innen
  - Aussen
  - Mobil
- Kompatibilität mit bestehender Infrastruktur prüfen.
- Zugänglichkeit und Stabilität sicherstellen.
- Energieversorgung und Netzwerkverfügbarkeit prüfen.

### Firmware und Software

- Firmware aktualisieren.
- Steuerungssoftware aktuell halten.
- Regelmässig auf Updates prüfen.
- Hardware kann länger leben als der Software-Support.
- Für Langzeitbetrieb:
  - Update- und Firmware-Support vorher klären
  - Sicherheitslücken beobachten
  - Ersatz rechtzeitig planen

### Funktionstest

- Nach Firmware- oder Softwareänderung einen einfachen Funktionstest durchführen.
- Schwerpunkt auf häufig verwendete Funktionen legen.
- Testergebnisse nachvollziehbar protokollieren.

### Netzwerkverbindung

- Verbindung gemäss Planung konfigurieren.
- Nicht benötigte Verbindungsarten deaktivieren.
- Kommunikationsmatrix prüfen.

### Sicherheit

- Sichere und komplexe Passwörter verwenden.
- Standardpasswörter ändern.
- SSL beziehungsweise TLS verwenden.
- Verschlüsselung nutzen, wenn möglich.
- Gerät in einem eigenen Netz betreiben.
- Firewall beziehungsweise Zugriffsregeln einsetzen.
- Herstellerspezifische Kommunikation einschränken oder überwachen.

### Zusammenfassung der Inbetriebnahme

1. Planen.
2. Hardware passend auswählen und platzieren.
3. Firmware und Software aktualisieren.
4. Nicht benötigte Verbindungen deaktivieren.
5. Standardpasswörter ändern.
6. Gerät in einem eigenen, geschützten Netz betreiben.
7. Funktion testen und dokumentieren.

---

## 14. Sicherheitsrisiken

Typische Risiken:

- Standardpasswörter
- Fehlende Verschlüsselung
- Offener Fernzugriff
- Fehlende Updates
- Ungeschütztes Netzwerk
- Unsichere Herstellerdienste
- Fehlender physischer Schutz
- Fehlende Netztrennung

Zu jedem Risiko gehört eine Begründung und eine geeignete Gegenmassnahme:

- Standardpasswort -> ändern und komplexes Passwort verwenden.
- Keine Verschlüsselung -> TLS beziehungsweise SSL einsetzen.
- Offener Fernzugriff -> einschränken, absichern oder deaktivieren.
- Fehlende Updates -> Updateprozess etablieren.
- Ungeschütztes Netzwerk -> eigenes IoT-Netz und Firewall verwenden.

---

## 15. Datenschutz

### Besonders schützenswerte Personendaten

Nach dem Datenschutzgesetz gelten insbesondere als besonders schützenswert:

1. Religiöse, weltanschauliche, politische und gewerkschaftliche Ansichten
2. Gesundheit, Intimsphäre, Rassen- und Ethnienzugehörigkeit
3. Genetische Daten
4. Biometrische Daten, die eine Person eindeutig identifizieren
5. Strafrechtliche oder administrative Verfolgungen und Sanktionen
6. Massnahmen der sozialen Hilfe

Ein normales Foto ist nicht automatisch besonders schützenswert.

### Datenbasierter Wahlkampf

- Umfragen liefern Daten über Personen.
- Microtargeting zeigt unterschiedlichen Personen je nach Profil unterschiedliche Inhalte.
- Plattformen werden genutzt, um bestimmte Gruppen gezielt zu erreichen.
- Dabei können politische Meinungen und Verhaltensweisen ausgewertet werden.
- Emotionen wie Wut oder Begeisterung auf Social Media können zusätzliche Reaktionen auslösen.

### IoT und Datenprofile

- Daten aus Wearables, Smartphones und Smart Home werden zusammengeführt.
- Daraus entsteht ein Datenprofil.
- Das Profil kann geteilt oder verkauft werden.
- Hardware kann billig sein, wenn Einnahmen über Abonnements oder Datenverwertung erzielt werden.

### Personalisierte Onlinewerbung

- Nutzer hinterlassen digitale Spuren:
  - Logs
  - Cookies
  - Such- und Nutzungsverhalten
- Cookies können Nutzer über Websites hinweg verfolgen.
- Beispiel: Wer Fussballvideos anschaut oder liked, erhält künftig mehr Fussballinhalte.
- Google Analytics ist ein Beispiel für einen Trackingdienst.
- Ein Profil kann Angaben zu Alter, Hobby und Vorlieben enthalten.

### Staatliche Überwachung

- Staatliche Überwachung bedeutet das systematische Beobachten von Personen.
- Beispiele:
  - Gefahrenerkennung
  - Frühzeitiges Erkennen von Aufständen
  - Personenfindung über Kameras
- Gesammelte Daten können sein:
  - Personaldaten
  - Wohnort
  - Kamerabilder
  - E-Mails
  - Messenger-Inhalte
  - Transaktionsdaten
- Daten können von öffentlichen Orten über Kameras und Sensoren stammen.
- Rechtlich ist eine Genehmigung erforderlich.
- Vorsammlung von Personendaten ist nicht erlaubt.

### Virtuelle Spielwelten

Trackingdaten können umfassen:

- Bewegungsdaten
- Installierte Apps
- Gerätedaten und Betriebssystem
- Browserverlauf
- Spielstände
- Google-Dienste
- Karten und Wetterdaten
- Kamera

AGBs können die Weitergabe von Daten beispielsweise für Werbung erlauben. Viele Benutzer wissen nicht genau, was mit ihren Daten geschieht.

### Schutzmassnahmen

- Browserdaten beziehungsweise User-Agent bewusst kontrollieren.
- Tracking-Plugins oder geeignete Browserfunktionen verwenden.
- Cookies verstehen und Einstellungen prüfen.
- Datenweitergabe in AGBs prüfen.
- Auf Datenschutzrichtlinien und Datenverarbeitung achten.

---

## 16. Testen

### Blackbox-Test

- Tester kennt nur Eingabe und erwartetes Ergebnis.
- Der interne Aufbau ist nicht bekannt.
- Geeignet für funktionale Tests.

### Whitebox-Test

- Tester kennt Code und Programmablauf.
- Pfade, Schleifen und Verzweigungen werden gezielt getestet.

### Felder eines Testfalls

- Nummer
- Priorität
- Testobjekt
- Beschreibung
- Voraussetzungen
- Testschritte
- Erwartetes Resultat
- Pass beziehungsweise Fail

### Beispiele für die Wetterstation

| Testfall | Eingabe beziehungsweise Voraussetzung | Erwartetes Resultat |
|---|---|---|
| Temperaturwarnung | Temperatur über 25 °C | Hintergrund wird rot |
| Normale Temperatur | Temperatur 25 °C oder darunter | Hintergrund bleibt blau |
| Zeitdarstellung | Gerät ist mit NTP verbunden | Zeit wird im Format `hh:mm:ss` angezeigt |
| Zeitaktualisierung | Eine Sekunde vergeht | Anzeige aktualisiert sich |
| MQTT-Senden | MQTT-Verbindung ist aktiv | Werte werden alle drei Sekunden publiziert |
| MQTT-Empfang | Temperaturtopic wird abonniert | Temperatur erscheint im Label |

---

## 17. Netzplan-Dokumentation

Ein Netzplan für die miniWetterstation sollte mindestens enthalten:

- M5Stack
- WLAN-Verbindung zum `ICT-Campus_IoT`
- Router
- MQTT-Broker im lokalen Netz, beispielsweise `192.168.3.33:1883`
- NTP-Server `ch.pool.ntp.org` im Internet
- Optional PC oder Tablet als MQTT-Client
- Betroffene Netzwerke:
  - WLAN beziehungsweise IoT-Netz
  - LAN
  - Internet

Zusätzlich sollen Datenflüsse beschrieben werden:

- Zeit kommt vom NTP-Server.
- Messwerte werden über MQTT publiziert und abonniert.
- Befehle beziehungsweise Statusdaten können über MQTT zurückgesendet werden.

---

## 18. Prüfungsrelevante Merksätze

- IoE besteht aus Personen, Prozessen, Daten und Dingen.
- Daten werden erst durch Kontext zu Informationen.
- Sensoren erfassen, Aktoren handeln, Prozesse verarbeiten.
- Die Verarbeitungsschichten sind Sensing, Network, Processing/Middleware und Application.
- IoT-Geräte gehören in ein eigenes Netz.
- Datenschutz und Datensicherheit sind in der Verarbeitungsschicht besonders wichtig.
- UART, I2C und SPI sind gerätenahe Schnittstellen.
- MQTT arbeitet mit Broker, Publisher, Subscriber und Topics.
- HTTP ist Client/Server-basiert; MQTT ist Publish/Subscribe-basiert.
- LoRaWAN eignet sich für kleine Datenmengen über grosse Distanzen.
- BLE eignet sich für kurze Distanzen und kleine Geräte.
- MAC-Adresse gehört zu OSI-Schicht 2, IP-Adresse zu Schicht 3 und Socket zu Schicht 4.
- Der M5Stack basiert auf einem ESP32.
- UIFlow/Blockly ist die empfohlene visuelle Entwicklungsumgebung.
- Vor der Inbetriebnahme: planen, Netzwerk- und IP-Konzept prüfen, Firmware aktualisieren.
- Standardpasswörter ändern und nicht benötigte Verbindungen deaktivieren.
- Hardware lebt oft länger als der Software-Support.
- Blackbox testet Funktionen ohne Kenntnis des Innenlebens; Whitebox testet Codepfade gezielt.
