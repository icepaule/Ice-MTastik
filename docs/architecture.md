# Ice-MTastik -- Netzwerk-Architektur

Architekturuebersicht des Ice-MTastik Meshtastic Mesh-Netzwerks mit Mermaid-Diagrammen.

## Inhaltsverzeichnis

1. [Datenfluss](#datenfluss)
2. [Channel-Uebersicht](#channel-uebersicht)
3. [Netzwerk-Topologie](#netzwerk-topologie)
4. [MQTT-Nachrichtenfluss](#mqtt-nachrichtenfluss)

---

## Datenfluss

Kompletter Datenfluss vom Mesh-Geraet bis zur Visualisierung in Home Assistant.

```mermaid
flowchart LR
    subgraph LoRa["LoRa 868 MHz Mesh"]
        DECK["T-Deck Plus<br/>IceDeck<br/>!4ed377c8<br/>CLIENT"]
        SUP["T-Beam Supreme<br/>IceRepeater<br/>!435a5594<br/>REPEATER"]
        GW["T-Beam SX1276<br/>IceMesh GW<br/>!1c5079a0<br/>CLIENT_MUTE"]

        DECK -- "LoRa 868 MHz" --> SUP
        SUP -- "LoRa 868 MHz" --> GW
        DECK -- "LoRa 868 MHz<br/>(direkt)" --> GW
    end

    subgraph WiFi["WiFi / LAN"]
        MQTT["Mosquitto<br/>MQTT Broker<br/>192.168.178.108:1883"]
        GW -- "WiFi<br/>IoT-VLAN" --> MQTT
    end

    subgraph HA["Home Assistant"]
        SENSORS["MQTT Sensoren<br/>packages/meshtastic.yaml"]
        TEMPLATE["Template Sensoren<br/>Uptime Text, Active Nodes"]
        AUTO["Automations<br/>Benachrichtigungen<br/>GPS Tracker"]
        DASH["Dashboard<br/>Status | Nachrichten | Karte"]

        MQTT -- "subscribe<br/>msh/2/json/+/!1c5079a0" --> SENSORS
        SENSORS --> TEMPLATE
        MQTT --> AUTO
        SENSORS --> DASH
        TEMPLATE --> DASH
    end

    DASH -- "publish<br/>msh/2/json/CH/!1c5079a0" --> MQTT
    MQTT -- "WiFi" --> GW
    GW -- "LoRa TX" --> SUP
    GW -- "LoRa TX" --> DECK
```

### Beschreibung

1. **LoRa-Mesh:** Alle Geraete kommunizieren ueber LoRa 868 MHz (EU-Band). Der Repeater leitet Pakete automatisch weiter (bis zu 3 Hops).
2. **WiFi-Bridge:** Nur das Gateway hat WiFi. Es bridged zwischen dem LoRa-Mesh und dem IP-Netzwerk.
3. **MQTT-Broker:** Mosquitto laeuft als Home Assistant Addon. Das Gateway verbindet sich und veroeffentlicht JSON-Nachrichten.
4. **HA-Verarbeitung:** MQTT-Sensoren extrahieren Daten, Template-Sensoren berechnen Ableitungen, Automations reagieren auf Events.
5. **Dashboard:** Drei Tabs zeigen Status, Nachrichten und Karte.

---

## Channel-Uebersicht

Drei Kanaele werden parallel auf dem Mesh betrieben.

```mermaid
flowchart TB
    subgraph Channels["Meshtastic Kanaele"]
        direction TB
        CH0["Kanal 0: LongFast<br/>PSK: Default (1)<br/>Oeffentlich"]
        CH1["Kanal 1: IceMesh<br/>PSK: Benutzerdefiniert<br/>Privat / Familie"]
        CH2["Kanal 2: THW-OMUO<br/>PSK: AQ== (minimal)<br/>THW Ortsverband"]
    end

    subgraph Devices["Geraete"]
        GW["IceMesh GW"]
        SUP["IceRepeater"]
        DECK["IceDeck"]
    end

    subgraph MQTT_Topics["MQTT Topics"]
        T0["msh/2/json/LongFast/!1c5079a0"]
        T1["msh/2/json/IceMesh/!1c5079a0"]
        T2["msh/2/json/THW-OMUO/!1c5079a0"]
    end

    GW --- CH0
    GW --- CH1
    GW --- CH2
    SUP --- CH0
    SUP --- CH1
    SUP --- CH2
    DECK --- CH0
    DECK --- CH1
    DECK --- CH2

    CH0 --> T0
    CH1 --> T1
    CH2 --> T2
```

### Kanal-Details

| Kanal | Zweck | Verschluesselung | Teilnehmer |
|-------|-------|-----------------|------------|
| **LongFast** | Oeffentlich, Standard | Default PSK | Alle Meshtastic-Nutzer |
| **IceMesh** | Privat, Familie | 256-bit PSK | Nur eigene Geraete |
| **THW-OMUO** | THW Ortsverband | 1-Byte PSK (AQ==) | THW-Helfer mit Schluessel |

---

## Netzwerk-Topologie

Physische und logische Netzwerk-Topologie.

```mermaid
flowchart TB
    subgraph Outdoor["Outdoor / Mobil"]
        DECK["T-Deck Plus<br/>IceDeck<br/>Portabel<br/>Tastatur + Display"]
        SUP["T-Beam Supreme<br/>IceRepeater<br/>Stationaer / Outdoor<br/>OLED 3-Screen"]
    end

    subgraph Indoor["Indoor / Stationaer"]
        GW["T-Beam SX1276<br/>IceMesh GW<br/>USB-Stromversorgung<br/>WiFi-Anbindung"]
    end

    subgraph Netzwerk["Heimnetzwerk (VLAN 12 / IoT)"]
        AP["WiFi Access Point"]
        SW["Switch-Infrastruktur"]
        NUC["NUC-HA<br/>192.168.178.108"]
    end

    subgraph NUC_Services["NUC-HA Dienste"]
        HAOS["Home Assistant OS"]
        MOSQ["Mosquitto Addon<br/>Port 1883"]
        HADASH["HA Dashboard<br/>Port 8123"]
    end

    DECK -. "LoRa 868 MHz<br/>bis 15 km" .-> SUP
    SUP -. "LoRa 868 MHz<br/>bis 15 km" .-> GW
    DECK -. "LoRa 868 MHz<br/>direkt" .-> GW

    GW -- "WiFi 2.4 GHz" --> AP
    AP -- "Ethernet" --> SW
    SW -- "Ethernet" --> NUC

    NUC --> HAOS
    HAOS --> MOSQ
    HAOS --> HADASH
```

### Geraetestandorte

| Geraet | Standort | Stromversorgung | Anbindung |
|--------|----------|-----------------|-----------|
| **IceMesh GW** | Indoor, Fensterbank / Dachboden | USB 5V (permanent) | WiFi -> MQTT |
| **IceRepeater** | Outdoor, erhoehter Standort | Akku / Solar | Nur LoRa |
| **IceDeck** | Mobil, wird mitgefuehrt | Interner Akku | Nur LoRa |

---

## MQTT-Nachrichtenfluss

Detaillierter Nachrichtenfluss fuer eingehende und ausgehende Nachrichten.

```mermaid
sequenceDiagram
    participant DECK as IceDeck
    participant SUP as IceRepeater
    participant GW as IceMesh GW
    participant MQTT as Mosquitto
    participant HA as Home Assistant

    Note over DECK, HA: Eingehende Nachricht (Mesh -> HA)

    DECK->>SUP: LoRa: Text "Hallo!" (IceMesh)
    SUP->>GW: LoRa: Weiterleitung (hop 2)
    GW->>MQTT: MQTT Publish<br/>Topic: msh/2/json/IceMesh/!1c5079a0<br/>Payload: {"type":"text","sender":"!4ed377c8",...}
    MQTT->>HA: MQTT Deliver
    HA->>HA: sensor.mesh_letzte_nachricht = "Hallo!"
    HA->>HA: Automation: Persistent Notification

    Note over DECK, HA: Ausgehende Nachricht (HA -> Mesh)

    HA->>MQTT: MQTT Publish<br/>Topic: msh/2/json/IceMesh/!1c5079a0<br/>Payload: {"type":"sendtext","payload":"Antwort!"}
    MQTT->>GW: MQTT Deliver
    GW->>SUP: LoRa: Text "Antwort!" (IceMesh)
    GW->>DECK: LoRa: Text "Antwort!" (direkt)
    SUP->>DECK: LoRa: Weiterleitung (hop 2)

    Note over DECK, HA: Telemetrie (periodisch)

    GW->>MQTT: MQTT Publish<br/>{"type":"telemetry","payload":{"battery_level":85,...}}
    MQTT->>HA: MQTT Deliver
    HA->>HA: sensor.mesh_gw_battery = 85
```

### Nachrichtentypen

```mermaid
flowchart LR
    subgraph Types["JSON Message Types"]
        TEXT["type: text<br/>Textnachrichten"]
        TELEM["type: telemetry<br/>Batterie, Channel Util,<br/>Air Util, Uptime"]
        POS["type: position<br/>GPS Koordinaten,<br/>Hoehe, Genauigkeit"]
        NODE["type: nodeinfo<br/>Geraetename, Hardware,<br/>Firmware Version"]
    end

    subgraph Sensors["HA Sensoren"]
        S_MSG["mesh_letzte_nachricht<br/>mesh_letzte_nachricht_sender<br/>mesh_letzte_nachricht_kanal"]
        S_TEL["mesh_*_battery<br/>mesh_*_voltage<br/>mesh_*_channel_util<br/>mesh_*_uptime"]
        S_POS["mesh_*_latitude<br/>mesh_*_longitude<br/>mesh_*_altitude"]
        S_SIG["mesh_*_rssi<br/>mesh_*_snr"]
    end

    TEXT --> S_MSG
    TELEM --> S_TEL
    POS --> S_POS
    TELEM --> S_SIG
```

---

## Technische Eckdaten

| Parameter | Wert |
|-----------|------|
| **LoRa-Region** | EU_868 |
| **Frequenz** | 869.525 MHz |
| **Modem-Preset** | LONG_FAST (SF11, BW250, CR4/5) |
| **TX-Power** | 20 dBm (100 mW) |
| **Max. Hops** | 3 |
| **MQTT-Broker** | 192.168.178.108:1883 (lokal) |
| **MQTT-Root-Topic** | `msh/2/json/` |
| **Gateway Node ID** | `!1c5079a0` |
| **Anzahl Kanaele** | 3 (LongFast, IceMesh, THW-OMUO) |
| **HA-Integration** | Pure MQTT Sensoren (kein Custom Component) |
| **Dashboard** | Mushroom Cards, 3 Tabs |
