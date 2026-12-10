# IoE Simulationsprüfung 2025 – Das musst du können

Hinweis: Einige Antworten in der ausgefüllten Prüfung waren falsch. Sie sind hier korrigiert.

## 1. Einsatzzweck und Geräte (Thema 1)

- Passende Geräte zuordnen: M5Stack für Schule und Einstieg mit kleinem Budget, Philips Hue für Smart Home.
- Paketüberwachung (Temperatur und Stösse): Datenlogger oder Tracker mit Temperatur- und Beschleunigungssensor. Ein Thermometer reicht nicht.

## 2. Datenübertragung (Thema 2)

| Art | Distanz | Datenmenge |
|---|---|---|
| LAN | ca. 100 m (Kupfer), km (Glasfaser) | gross |
| WLAN | ca. 50–100 m | gross |
| LoRaWAN | ca. 10–15 km | klein |
| RFID/NFC | cm bis wenige m | klein |
| Bluetooth | ca. 10–30 m | klein bis mittel |

Drei Auswahlfaktoren: Distanz, Datenmenge/Datenrate, Energieverbrauch.

## 3. Adressierung und OSI (Thema 3)

- MAC-Adresse: Schicht 2
- IP-Adresse: Schicht 3
- Socket (IP:Port): Schicht 4
- URL/URI und Geräte-ID: Anwendungsschicht (7)
- Die Schichten 5 und 6 sind in der Praxis meist nicht eigens zugeordnet.
- Passfoto auf NFC-Karte: nicht möglich, weil der Speicher nur wenige KB gross ist und das Foto zu gross wäre.

## 4. Sensoren und Aktoren (Thema 4)

- Sensoren mit Datentyp: Temperatur und Luftfeuchtigkeit (Double), Bewegung/Taster (Boolean), GPS (Double oder Text), Zähler (Int).
- Eine Lampe ist ein Aktor, kein Sensor.
- Aktoren: Lampe, Motor, Relais, Display, Summer, Ventil.
- MQTT ist ein Protokoll und kein Aktor.

## 5. Inbetriebnahme (Thema 5)

- **Aussensensoren:** Batterielaufzeit oder Solar, Funkreichweite, Wetterfestigkeit (IP-Schutzart), Temperaturbereich, Messgenauigkeit.
- **Innen-Konsole:** Kompatibilität mit den Sensoren (Funkprotokoll), Stromversorgung, angezeigte Einheiten, Anbindung (WLAN/App).

## 6. Betrieb und Lebensdauer (Thema 6)

- Die Hardware lebt meist länger als der Software-Support.
- Für den Langzeitbetrieb heisst das: Updates und Firmware-Support vorher klären, Sicherheitslücken im Auge behalten, Ersatz rechtzeitig planen.

## 7. Sicherheitsrisiken (Thema 7)

- Typische Risiken: Standardpasswörter, fehlende Verschlüsselung, offener Fernzugriff, fehlende Updates, ungeschütztes Netzwerk.
- Zu jedem Risiko gehört eine kurze Begründung.

## 8. Datenschutz, DSG (Thema 8)

Besonders schützenswerte Personendaten:

1. Religiöse, weltanschauliche, politische und gewerkschaftliche Ansichten
2. Gesundheit, Intimsphäre, Rassen- und Ethnienzugehörigkeit
3. Genetische Daten
4. Biometrische Daten, die eine Person eindeutig identifizieren
5. Strafrechtliche und administrative Verfolgungen und Sanktionen
6. Massnahmen der sozialen Hilfe (nur «schützenswert»)

Ein normales Foto ist keine besonders schützenswerte Datenart.

## 9/10. Praxis: miniWetterstation in UIFlow/Blockly (Themen 9 und 10)

1. WLAN verbinden.
2. NTP-Server `ch.pool.ntp.org` mit Zeitzone 2 setzen.
3. MQTT-Client einrichten: Broker-IP, Port 1883, Client-ID.
4. Zwei Zufallszahlen erzeugen: Temperatur 0–36, Luftfeuchtigkeit 20–100.
5. Beide Werte alle 3 s publishen auf:
   - `/sim/<benutzername>/Temperatur`
   - `/sim/<benutzername>/Luftfeuchtigkeit`
6. Das Topic Temperatur subscriben und im Label `lbl_Temp_MQTT` (obere Hälfte) anzeigen.
7. Die Zeit im Format hh:mm:ss jede Sekunde im Label `lbl_Time_NTP` (untere Hälfte) anzeigen.
8. Hintergrund rot bei Temperatur über 25, sonst blau.

Achtung: In der Datei `main.m5f` steht der NTP-Server `de.pool.ntp.org`. Verlangt ist `ch.pool.ntp.org`.

## 11. Dienste (Thema 11)

- **MQTT:**
  - Publish/Subscribe-Protokoll mit einem zentralen Broker.
  - Sender publishen auf ein Topic, Empfänger subscriben dieses Topic.
  - Standardport 1883, mit TLS 8883.
  - Leichtgewichtig und für IoT geeignet.
- **NTP:**
  - Network Time Protocol, Port 123/UDP.
  - Synchronisiert die Uhrzeit mit einem Zeitserver im Internet, daher braucht das Gerät eine Internetverbindung.

## 12. Testfälle (Thema 12)

- **Blackbox:** Der Tester kennt nur Eingabe und erwartetes Ergebnis, den inneren Aufbau nicht.
- **Whitebox:** Der Tester kennt Code und Programmablauf und testet gezielt Pfade und Schleifen.
- Felder eines Testfalls: Nr., Priorität, Testobjekt, Beschreibung, Voraussetzungen, Testschritte mit erwartetem Resultat, Pass/Fail.
- Beispiele für die Wetterstation:
  - Temperatur über 25 → Hintergrund rot
  - Zeit wird jede Sekunde aktualisiert

## 14. Netzplan-Dokumentation (Thema 14)

- Zeichne den M5Stack, der per WLAN (`ICT-Campus_IoT`) mit dem Router verbunden ist, und den MQTT-Broker im lokalen Netz (z. B. 192.168.3.33:1883).
- Dazu kommen der NTP-Server `ch.pool.ntp.org` im Internet und optional PC oder Tablet als MQTT-Clients.
- Beschrifte, woher welche Daten kommen (Zeit via NTP, Messwerte via MQTT) und welche Netzwerke betroffen sind (WLAN/IoT-Netz, LAN, Internet).
