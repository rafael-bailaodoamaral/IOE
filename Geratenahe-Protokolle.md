# Gerätenahe Protokolle im IoE
## Lernziele
#### Du nennst mind. zwei häufig verwendete gerätenahe Protokolle bei IoT-Geräten.
- UART (Universal Asynchronous Receiver-Transmitter): Serielle, asynchrone Kommunikation zwischen zwei Geräten.
- I2C (Inter-Integrated Circuit): Serielle Kommunikation zwischen mehreren Chips über eine gemeinsame Daten- und Taktleitung.
- Zusätzlich: SPI zur schnellen Kommunikation zwischen Mikrocontroller und externen Bauteilen.


#### Du weisst, wie bei RFID die Daten vom Transponder (RFID-Tag) zum Terminal gelangen
- Das Terminal erzeugt ein elektromagnetisches Feld, über das der passive Transponder mit Energie versorgt wird.
- Dadurch wird der Transponder aktiviert.
- Der Transponder übermittelt seine gespeicherten Daten drahtlos an das Terminal.
- Das Terminal empfängt und verarbeitet die Daten oder leitet sie weiter.


#### Du benennst mind. zwei der mitgelieferten externen Sensoren/Aktoren des M5-Stacks nach Protokoll (GPIO/I2C/UART)
- **GPIO:** Digitale Ein- und Ausgänge, beispielsweise Taster, LEDs oder Bewegungsmelder.
- **I2C:** Sensoren wie Temperatur-, Luftfeuchtigkeits- und Umweltsensoren.
- **UART:** Serielle Module, beispielsweise GPS- oder Kommunikationsmodule.





## UART
- Geht über den Transmitter Leitung und von dort dann zu den Recieve Leitung
- Async: Es gibt keinen Takt, sondern die Übertragungsrate muss gleich sein / stimmen
- Für einfache Device-to-device Kommunikation, seriell, asynchron
- Ist ein Bauteil, nicht wirklich ein Protokoll.
- Benötigt nur zwei Signalträger/Drähte für Kommunikation.

## I2C
- Master gibt befehle an die Slaves (Sklaven)
- Master muss alle Adressen der Slaves kennen
- Für Kommunikation zwischen ICs (Chips), seriell

<img width="1168" height="430" alt="image" src="https://github.com/user-attachments/assets/e05e2487-d7c2-4d97-b319-f777ff43e5cf" />

### Vorteile
Datendiebstahl ist schwierig -> Physikalischer Zugriff nötig
Einfach aufgebautes Protokoll.
Wenig Hard- und Software zur Umsetzung benötigt.
Mehrere Teilnehmende möglich


### Nachteile
Kommunikation nur über kurze Strecken per Kabel möglich.
Geschwindigkeit ist begrenzt.
Master muss die Adressen aller Slaves und deren Aufbau kennen.



## RFID
- Badge = Transponder
- Lesegerät = Terminal
Badge -> Terminal
- Drahtlose Identifikation
- Mind. ein aktiver Teil nötig (mit Strom versorgt)
- Transponder / Terminal basiert
- 1-to-1 Kommunikation

### Anwendung
- Zeiterfassungssysteme mit Badges
- Fahrzeugidentifikation
- Debit- und Kreditkarten
- Identifizierung von Tieren und Personen
- Diebstahlschutz in Läden
- Logistik
- …

### Teilnehmer (Transponder - Terminal) - Funktion
- Terminal liefert Energie und Taktsignal mittels elektro-magnetischem Feld an den Transponder.
- Durch das EM-Feld und den Takt wird der Transponder aktiviert.
- Transponder sendet Daten an Terminal.

<img width="911" height="570" alt="image" src="https://github.com/user-attachments/assets/39dc3c29-5e1e-433d-992c-094d2df5f402" />

### Details
#### Terminal
- Stellt Energie drahtlos zur Verfügung (induktiv via Spule/Coil).
- Verarbeitet Daten und / oder leitet sie weiter.




## I/O / GPIO - General Purpose Input Output:
- Generische Schnittstelle auf einen integrierten Schaltkreis (IC)
- Funktionalität abhängig vom IC, bietet meist Analog/Digital- 	sowie Digital/Analog- Wandlung.
- Parallel oder seriell



