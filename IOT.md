# IOT und IOE
Internet of Things und Internet of Everything

## Es gibt 4 Teile von IOE
>[!NOTE]
>IoT ist ein Teil von IoE
### Personen
Verbindet die richtigen Personen

#### Was ist die Aufgabe / die Funktion der «Personen», sprich Menschen im IoE?
Personen sind Absender oder Empfänger von aufbereiteten Informationen.

#### Was sind die Vorteile von «Personen»?
Personen können Daten und Informationen interpretieren und in einen Kontext stellen.

#### Was sind die Nachteile von «Personen»?
- Personen können schlecht mit «Rohdaten» umgehen, brauchen Kontext für das Verständnis.
- Personen kommunizieren lieber mit Personen als mit Maschinen
- Die Sprache von Personen ist noch zu komplex für Maschinen



### Prozesse
Die richtigen Informationen zur richtigen Zeit am richtigen Ort

#### Was sind Prozesse?
Algorithmen, Software, Dienste die bei bestimmten Bedingungen aktiviert werden und Daten verarbeiten/aufbereiten

#### Was benötigen Prozesse?
- Prozesse benötigen einen Auslöser/Start und Daten und Parameter zur Verarbeitung
  - z.B. Phone wird gedreht -> Anzeige dreht auch, Kopfhörer gekoppelt -> Ausgabe wird umgeleitet,

#### Wo laufen Prozesse?
Lokal, wenn die Speicher- und Rechenleistung ausreicht oder bei einem Dienstanbieter (Software- oder Plattformhersteller)
Cloud: zB. iCloud erkennt Termine in Mails und trägt dieses in den Kalender ein, Erkennt Arbeitsort und Home-Adresse

#### Was ist die grundlegende Funktion der Prozesse?
Rohdaten von Sensoren oder Inputs je nach Situation zu verarbeiten und dem Benutzer oder einem anderen System «verständlich» zu präsentieren.

#### Wer ist für die Prozesse verantwortlich?
Personen legen fest, welche Daten, wann, wo und wie «nützlich» sind. Daraus ergeben sich die verarbeitenden Prozesse.

### Daten
Aus Daten relevante Informationen für Entscheidungen erstellen
>[!TIPP]
>Eine Information ist nur eine, wenn die Daten dafür mit Kontext stehen. Eine Zahl (Daten) alleine kann noch keine Information daarstellen.

Am Beispiel des Smartphones:
#### Wo werden Daten generiert?
Akku-Ladestand, WLAN Verbindungen, Zugangsdaten/Konten, Nachrichten, Mails, Bilder, Audiodateien, Videos, Sensordaten (Helligkeit, Temperatur, Neigung, …)

#### Welche Art von Daten werden generiert?
Vom Benutzer (Texte, Bilder, Video, Audio,…), von Sensoren (auch Seitenkanäle), von Apps, von externen Sensoren/Geräten (Smartwatch, Fitbit, …)

#### Wie werden diese Übertragen?
WLAN, Bluetooth, NFC

#### Wo werden Daten gespeichert?
Lokal, beim Dienstanbieter (Google, Apple, Microsoft; …), beim App-Hersteller, CloudDienst

#### Wie und wo werden Daten verarbeitet?
Lokal, beim Dienstanbieter, CloudDienst


### Dinge
Physikalische Geräte und Dinge mit dem Internet oder untereinander Verbunden.
#### Was sind die «Dinge» im Internet of Everything?
- Mobilephone, Auto, Kassen, Wetterstationen, Webcams, spezifische Sensoren, ….

#### Wann wird «ein Ding» zu einem Teil des Internet of Everything?
- Wenn die Sensoren ihre Daten aufbereiten und an weitere Geräte weiterleiten können; 
- Das «Internet» ist nicht immer zwingender Bestandteil. Oder wenn Daten aus dem Internet angezeigt/verarbeitet werden.


## Beispiel
Das Smartphone ist ein Teil von IoE.
- Es stellt verschiedene Verbindungen her
- Es nutzt und speist verschiedene Dienste
- Es generiert und präsentiert Daten.


## Beziehung im IOE
Die verschiedenen Teile des IoE Kommunizieren unterschiedlich untereinander:
- P2P: Personen mit Personen
  - Messenger, Mail, Telefon
	- Konvention: Sprache
- M2M: Maschinen mit Maschinen
	- Bits/Bytes, Zeichenketten, JSON, …
- P2M: Personen mit Maschinen
  - Schalter, Sensoren, Status-Anzeigen
