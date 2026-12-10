# Netzwerk Protokolle
## Lernziele
- Du nennst mind. zwei häufig verwendete Netzwerkprotokolle bei IoE-Lösungen.
- Du kannst im Zusammenhang mit dem Protokoll MQTT den Begriff «Topic» erklären.

## Umsetzung M5Stack -> RFID -> MQTT
NFC-Karte -> RFID Lesegerät -> I2C -> M5Stack -> WIFI -> MQTT

```mermaid
flowchart
    A["NFC-Karte / RFID-Tag"] -->|"Funkübertragung (RFID)"| B["RFID-Lesegerät / Terminal"]
    B -->|"I2C"| C["M5Stack (ESP32)"]
    C -->|"WLAN (WiFi)"| D["MQTT-Broker"]
    D --> E["Weitere Geräte / Anwendungen"]

    style A fill:#dbeafe,stroke:#2563eb,color:#000
    style B fill:#dbeafe,stroke:#2563eb,color:#000
    style C fill:#dcfce7,stroke:#16a34a,color:#000
    style D fill:#fef3c7,stroke:#d97706,color:#000
    style E fill:#f3e8ff,stroke:#9333ea,color:#000
```

## Protokolle im TCP/IP
<img width="876" height="809" alt="image" src="https://github.com/user-attachments/assets/7d044340-eeec-43ef-8b7d-8cd33f551199" />

## Netzwerkbasierte Protokolle im IOE
- HTTP - Hyper Text Transfer Protocol
- MQTT - Message Queue Telemetry Transport
- DDS - Data Distribution Service
  - Ähnlich MQTT (Publish/Subscribe-Prinzip) jedoch umfangreicher, aber komplexer
  - Viele Implementationen der API (C#, C++, C, Java, Python, LUA, Ruby, Ada, …)

## HTTP - Hypertext Transfer Protocol
- Daten via URL abfragen: HTTP Request -> JSON
- TCP oder UDP basiert 
- Client/Server-Architektur
- Unicast
- REST-APIs
- Meist auch gesicherte Varianten vorhanden (HTTPS)

## DDS - Data Distribution Service For Real-Time Systems
- Entwickelt für IoT (M2M) von der Object Management Group https://www.omg.org/
- Mehr als nur ein Protokoll  Standard
- Publish/Subscribe-Architektur
- Brokerless
- Datenverteilung via Real-Time Streaming Protocol (RTSP).

## MQTT - Message Queue Telemetry Transport
- Entwickelt für IoT (M2M)
- TCP basiert 
- Publish/Subscribe-Architektur
- Broker nötig
- Nur für kleinere Datenmengen geeignet
- Unicast und Multicast
- Sicherung via SSL/TLS möglich


### MQTT Publish - Subscribe Architektur
<img width="1865" height="583" alt="image" src="https://github.com/user-attachments/assets/8172c1c9-a93a-4a95-9aaa-ddd4ffe19601" />

### Topics und Subtopics
- IoE/Time
- IoE/Environment/Temperature
- IoE/Environment/Humidity
- IoE/Environment/# -> Alle Subtopics von IoE/Environment -> nur für Subscriber
- IoE/+/Temperature -> Alle Subtopics mit Temperature, die obere Hierarchiestufe beliebig z.B. IoE/Halle/Temperature oder IoE/Environment/Temperature


### Spezielle Topic-Eigenschaften
Dem MQTT-Broker können sogenannten Topic-Eigenschaften mitgegeben werden. Der Broker reagiert je nach Topic-Eigenschaft anders auf ein bestimmtes Ereignis:
- **«Last Will and Testament» (LWT)** <br> Was tut der Broker wenn eine Verbindung zu einem Client offline geht.
- **Retained Message** <br> Nachricht wird bis zum Überschreiben vom Broker behalten, auch wenn kein Client diese abonniert hat.
- **Persistent Session** <br> Clients halten die Session zum Broker offen, auch wenn die Verbindung verloren geht.
- **Quality of Service (QoS)** <br> Garantiert eine Auslieferung der Nachricht nach verschiedenen Levels Siehe Notizen zur Folie.

### Addressierung
Broker und Client besitzen eine IP-Adresse.
Der Broker kann so eingestellt werden, dass Benutzername und Passwort zur Anmeldung erforderlich sind.
Daten werden über Topics und Subtopics organisiert.
Clients können durch Subscriptions auf passende Topics die zu empfangenden Daten filtern.
Subscriber und Publisher können andere Clients nicht direkt ansprechen.


### Vorteile
- Einfach zu handhaben
- Ressourcenschonend
- Teilnehmerzahl nahezu unbegrenzt
- Client-Implementierungen für viele Programmiersprachen verfügbar.
- Subscriber und Publisher müssen sich nicht kennen.

### Nachteile
- Keine direkte Kommunikation, Daten werden immer über den Broker geleitet.
- TCP/IP Anbindung erforderlich.
- Request + Antwort aufwändig
