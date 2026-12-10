# IOE Geräte
## Beispiele von IOE im Einsatz
**Sensoren**
- Gewichtssensor
- LIDAR
- Temperatur Sensor
- Kamera (KI)

**Kommunikation**
- Übers Internet zu Microsoft (Kalender), Apple iCloud, Wetterdaten
- Lokales Netz
- Lokale DB


## Verbindungsmöglichkeiten von Geräten
- (W)LAN
- LoRaWAN
- Bluetooth
- RFID
- NFC
- 4G/5G


## Sensoren - Erkennen von Zuständen
- Mikrofon -> Schall
- Thermosensor -> Temperatur
- Feuchtigkeitssensor -> Relative Luftfeuchtigkeit
- Helligkeitssensor -> Lichtstärke
- Bildsensor in Kamera -> Erfassen eines Bildes
- Touchscreen/Taster/Tastatur -> Berührung, Druck
- Windsensor -> Windgeschwindigkeit
- Gyroskop -> Lage des Geräts in bis zu 3 Dimensionen

## Aktioren - Verändern Zustände
Um eine Aktion auszuführen, werden Aktoren benötigt:
- Schalter z.B. für Lichtquelle / Heizung schalten.
- Schritt-Motoren z.B. zum Öffnen eines Fensters
- Lautsprecher: Ton- / Sprach-Musikausgabe, Signale
- Bildschirm: Bild- /Videoausgabe
- Licht: Lampe, RGB-LED-Stripe, ….

## Daten - Repräsentieren Zustände
- Alle Sensoren einer IoE-Lösung können Daten senden.
- Prozesse verarbeiten die empfangenen Daten.
- Prozesse senden Daten an die Aktoren.
- Vorsicht Datenschutz! Die Daten können je nach Kontext datenschutztechnisch relevant sein. z.B. Bilddaten einer Türkamera mit Zeitstempel.
- Daten können abgehört werden.z.B. bei ungesicherter Übertragung ins/via Internet.
- IoE-Lösungen werden daher wenn immer möglich, in eigenen, geschützten Netzwerken betreiben.

## Prozesse - Verknüpfen Zustände
Prozesse sind bei IoE-Lösungen essenziell.
Daten von einem Sensor werden durch einen Prozess verarbeitet/beurteilt. Der Prozess löst gegebenenfalls eine Aktion aus. 
<br><br>
**Beispiel:** <br>
Der Regensensor registriert Regen und schickt den Status an den Prozess. Der Prozess prüft via Fenstersensor, ob das Fenster geschlossen ist. Wenn das Fenster offen ist, sendet der Prozess den Befehl an den Fenstermotor, damit das Fenster geschlossen wird. 


## Verschlüsselung und Datenschutz von Smart Speakers
### HomePod
>Die gesamte Kommunikation zwischen dem HomePod und Apple-Servern wird verschlüsselt und anonyme IDs schützen deine Identität.
>
>[HomePod Sicherheit](https://support.apple.com/de-de/guide/homepod/apd99ee29027/homepod)

### Alexa
> Die verschlüsselte Übertragung von Daten in die Cloud wird von dem Lautsprecher mittels blauen Lichts angezeigt und somit dem Betroffenen transparent gemacht.
>
> [Alexa und der Datenschutz](https://www.dr-datenschutz.de/amazon-alexa-und-der-datenschutz/#Amazon-Echo-und-die-Sprachsteuerungssoftware-Alexa)

### Google Home
>*Keine Informationen gefunden*
>
>[Sicherheit und Datenschutz - Google Nest](https://safety.google/products/nest/)

## Bauteile
### HomePod
- Apple A8 Prozessor
- 4 Zoll High-Excursion, nach oben abstrahlender Tieftöner
- Sieben-Hochtöner-Array mit Beamforming
- Sechs-Mikrofon-Array mit Beamforming
- Niederfrequentes Mikrofon für die Echtzeit-Tieftönerkalibrierung
- Oben montierte Touch-Fläche
- 802.11ac WiFi mit MIMO + Bluetooth 5.0
[Quelle - HomePod Teardown](https://de.ifixit.com/Teardown/HomePod+Teardown/103133)
  
### Alexa
- 6,4-cm-Tieftöner mit einer Bassreflexöffnung für ein wenig mehr Bass
- 5,1-cm-Hochtöner
- 7-Mikrofon-Array
- Lautstärkeregelung per Leuchtring
- Fernbedienung
[Quelle - Alexa Echo Teardown](https://de.ifixit.com/Teardown/Amazon+Echo+Teardown/33953)


### Google Home
- Lautsprecher mit großem Hub, 2-Zoll-Dynamischer Lautsprecher + zwei 2-Zoll-Passivstrahler
- Fernfeld-Mikrofone
- Anpassbare Basis
- 802.11ac (2,4 GHz/5 GHz) WLAN
- „Touch-Oberfläche“-Steuerung
[Quelle - Google Home Teardown](https://de.ifixit.com/Teardown/Google+Home+Teardown/72684)

## Daten
### Welche Daten werden wo verarbeitet?
- Audio (Befehl) werden in der Cloud mit Spracherkennung zu Text umgewandelt
- Informationen werden zusammengestellt
- Antwort wird zurück gegeben
- Aktionen werden lokal ausgeführt
### Welche Daten kommen auf welchem Weg zurück?
- Übers Internet oder über den lokalen Router

## Benutzer
### Wer sind die Benutzer / Zielgruppe?
- Smart-Home-Einsteiger und Technikinteressierte: Menschen, die ihr Zuhause komfortabler, vernetzter und automatisierter gestalten möchten.
- Alltagsnutzer & Familien: Personen, die schnell und unkompliziert Informationen abrufen (Wetter, Timer, Nachrichten) oder Medien (Musik, Podcasts) steuern wollen.
- Menschen mit körperlichen Einschränkungen (Barrierefreiheit): Personen, für die eine Sprachsteuerung eine große Erleichterung im Alltag darstellt, da sie Geräte bedienen können, ohne aufstehen oder Knöpfe drücken zu müssen.

### Wie werden Daten ausgegeben und präsentiert (Schnittstellen)?
- Sprachausgabe & Töne
- Visuelle Anzeige (LED, Display)
- Smartphone App
- Schnittstelle mit Zigbee, Matter und / oder WLAN

### Was ist der Nutzen für die Benutzer?
- Komfort
- Zeit sparen / Effizient
- Automatisierung
- Zentralisierung = Alles in eine App



# Geräte Workshop
## Raspberry
- Mini Computer
- GPIO Anschlüsse
- Speichert auf MicroSD
- Micro HDMI
- MQTT

## M5Stack Core2
- Ähnlich wie das Raspberry
- Integriert
  - Touchscreen
  - Mikrofon
  - Bewegungssensoren
- Ablauf: M5Stack -> WLAN -> Router -> Internet -> Cloud (z.B MQTT)
- nur ein Prozess

## Beleuchtung IOE
- LED Chips, Mikrokontroller, Funkmodul, LED-Treiber, Kondensatoren, Lichtdifusor
- Sprachassistenten über Zigbee
- Bridge (Hue) sendet das Signal an die Beleuchtung und dient als Brücke = Bridge
- Über Zigbee von Bridge zum Smartphone
- Privatpersonen, Firmen, Hausbesitzer, Für im Garten
- Externe App

## Post Stift
- Funkttechnik
- Kamera
- Informationen versendet


