# Datenverarbeitung
## Lernziele
#### Die Lernenden benennen nach dem Block mind. 2 grosse Plattformen an, die die IoE Geräte angebunden sind, resp. angebunden werden können (Amazon, Google, Apple, Philips Hue, …).
- sd


#### Die Lernenden nennen nach dem Block 2 Begründungen, wieso IoT Geräte in einem eigenen Netzwerk betrieben werden sollten (Sicherheit der anderen Dienste, Anzahl der Geräte im Netzwerk).
- s

## Schichten im IOE
Daten werden auf mehreren Schichten gesammelt und verarbeitet:
- **Application Layer:** Zusammenführen der Daten, Aktionen definieren und ausführen, Aufbereitung für Benutzer
- **Middleware oder Processing Layer:** Verarbeitung der Rohdaten
- **Network Layer:** Datenübertragung
- **Sensing Layer:** hier werden die Daten gemessen

<br>

<img width="851" height="825" alt="image" src="https://github.com/user-attachments/assets/980bfdb3-cde7-4c22-8622-864c94880dd8" />

## Sensing Layer
- Lokale Daten von Sensoren:
- Temperatur
- Anwesenheit
- Positionsdaten
- Weitere verfügbare Geräte
- Gesundheit
- Bilder / Videos
- Töne / Sprachaufnahmen
- Weitere Zustände:Türen/Fenster offen/geschlossen, Wasser, Strom, Licht, …





### Daten und Datentypen

| Sensor/Zustand | Mögliche Messgrösse | Datentyp |
|---|---|---|
| Anwesenheit | An/-Abwesend | Boolean |
| Positionsdaten | Koordinaten / GPS | Double / Eigener Datentyp |
| Weitere verfügbare Geräte | MAC-/IP-Adressen | String |
| Gesundheit | Temperatur in Grad, Anzahl Schritte | Double/Int |
| Bilder / Videos | Photos, Film | Blob |
| Töne / Sprachaufnahmen | Dezibel, Frequenz, Sample | Double, Blob |
| Türen/Fenster offen/geschlossen | Offen/Zu | Boolean |
| Wasser/Bewässerung/Feuchte | Nass/Trocken, Luftfeuchtigkeit | Boolean, Double |
| Strom/Batterie | Volt, Ampere | Int, Double |
| Licht | An-/Aus, Lux, Candela, … | Boolean, Double |



## Networking Layer
- Auf der Netzwerkschicht werden die Daten aus dem Sensing Layer / der Sensoren an den Processing-Layer übertragen oder umgekehrt für Aktionen / Aktoren.
- Die Übertragung erfolgt via Ethernet, WLAN, BLE, LoRA, Funk, IR, …
- Protokolle wie MQTT, XMPP, REST/Websockets kommen zum Einsatz.


<img width="943" height="766" alt="image" src="https://github.com/user-attachments/assets/4bff4073-5469-494c-ab70-443ed30a7a41" />


### Lokal in welchem LAN?
- Clients und Server werden in getrennten Netzen betrieben.
- Auch IoT sollte ein eigenes Netz haben:
>«Put it on a separate network at home. If you don't know how to do that, go and read up. If you don't want to do that: don't buy IoT !” <br> *Ken Munro, Pen Test Partners*

<img width="879" height="809" alt="image" src="https://github.com/user-attachments/assets/d9402bef-3eed-4422-b847-b3a2a4f7af3b" />


## Processing Layer / Middleware
**Where The Magic Happens**
<br>
- In der Verarbeitungsschicht (Processing Layer) werden die Daten der Sensing Layer gesammelt, zusammengeführt, (vor-)verarbeitet und gespeichert.
- Lokale Netzwerke und/oder in der Cloud  «Fog Layer»
- Aus rohen Daten werden Nutzdaten, mit Kontext angereichert.
- Bildet eine aktive Zwischenschicht zwischen «Dingen» (Things) und Applikationen daher der Begriff «Middleware».

>[!WARNING]
>Datenschutz und Datensicherheit spätestens ab hier relevant!


### Plattformschicht - Was wohin?

<img width="1862" height="760" alt="image" src="https://github.com/user-attachments/assets/0914321b-9756-4858-99c5-6e7b5fc44c8d" />

### Datenverarbeitung Lokal oder in der Cloud (Wolke)?
-Rauchmelder sollten möglichst direkt mit der Brandlöschanlage verbunden sein
  - Aber: Info an Feuerwehr erwünscht.
- Ampelsteuerungen sollten auch ohne WAN-Verbindung funktionieren. 
  - Aber: externe Steuerung durch Rettungsdienste erwünscht sowie Datenerhebung zur Effizienzsteigerung.
- Consumer-Electronics wie Webcams, Staubsauger, Spielzeug und SmartHome-Komponenten stellen oft direkt eine Verbindung zu einem Dienst im Internet her, da keine Infrastruktur beim Kunden erwartet werden kann.


# Lokal vs Cloud
## Lokal
- Datenhoheit
- Man weiss was läuft.
- Zusätzliche Infrastruktur
  - Netzwerke
  - «Server»
- Viel KnowHow notwendig
- Ev. «Bastelei»
- Unterhalt muss selber geleistet werden.

## Cloud
- Funktioniert meist «out-of-the-Box»
- Praktische App
- Wenig KnowHow nötig.
- Integriert sich in bestehende Infrastruktur z.B. Netzwerk.
- Basiert auf bekannten Diensten.
- Datensicherheit und Datenschutz nicht immer gewährleistet.
- Unterhalt abhängig vom Hersteller.



