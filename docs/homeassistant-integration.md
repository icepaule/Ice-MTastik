# Ice-MTastik -- Home Assistant Integration

Dokumentation der Meshtastic-Integration in Home Assistant ueber reine MQTT-Sensoren (keine Custom Integration).

## Inhaltsverzeichnis

1. [Architektur](#architektur)
2. [Dateistruktur](#dateistruktur)
3. [MQTT Topic-Struktur](#mqtt-topic-struktur)
4. [Entity-Liste](#entity-liste)
5. [Automations](#automations)
6. [Dashboard](#dashboard)
7. [Nachrichten senden](#nachrichten-senden)

---

## Architektur

Die Integration basiert ausschliesslich auf nativen Home Assistant MQTT-Sensoren. Es wird **keine** Custom Integration verwendet.

```
LoRa-Geraete  ---(LoRa 868 MHz)--->  T-Beam GW  ---(WiFi)--->  Mosquitto  ---(MQTT)--->  HA Sensoren
                                      !1c5079a0                  :1883                     packages/
                                                                                           meshtastic.yaml
```

### Datenfluss

1. Mesh-Geraete senden Telemetrie, Position und Nachrichten ueber LoRa
2. Der Gateway (T-Beam SX1276, `!1c5079a0`) empfaengt alle Pakete
3. Gateway verbindet sich per WiFi mit dem lokalen MQTT-Broker (Mosquitto auf HA)
4. Gateway veroeffentlicht JSON-Nachrichten auf `msh/2/json/<channel>/!1c5079a0`
5. HA MQTT-Sensoren subscriben auf die Topics und extrahieren Daten per `value_template`
6. Template-Sensoren berechnen abgeleitete Werte (Uptime-Text, aktive Nodes)

### Warum kein Custom Integration?

- Meshtastic liefert bereits strukturiertes JSON ueber MQTT
- HA MQTT-Sensoren mit Jinja2 Templates sind flexibel genug
- Keine Abhaengigkeit von Drittanbieter-Code
- Einfacher zu debuggen und zu warten
- Volle Kontrolle ueber Entity-Definitionen

---

## Dateistruktur

```
homeassistant/
  configuration.yaml          # packages: !include_dir_named packages/
  packages/
    meshtastic.yaml           # Sensoren, Input Helpers, Script
  automations/
    meshtastic.yaml           # Automatisierungen
  dashboards/
    meshtastic.yaml           # Lovelace Dashboard (3 Tabs)
```

### Package: `packages/meshtastic.yaml`

Enthaelt:
- `input_text.meshtastic_message` -- Eingabefeld fuer Nachrichten
- `input_select.meshtastic_channel` -- Kanalauswahl (LongFast, IceMesh, THW-OMUO)
- MQTT Sensoren fuer alle 3 Geraete (Telemetrie, Position, Signal)
- Letzte-Nachricht-Sensoren (Text, Sender, Kanal, Zeit)
- Template Sensoren (Uptime-Text, aktive Nodes)
- Script `meshtastic_send` zum Nachrichtenversand

### Automations: `automations/meshtastic.yaml`

Enthaelt:
- Benachrichtigung bei eingehender Nachricht
- Batterie-niedrig-Warnung (GW < 20%)
- GPS Tracker Updates (`device_tracker.see`)
- Schnellnachrichten-Buttons

### Dashboard: `dashboards/meshtastic.yaml`

3-Tab Lovelace Dashboard mit Mushroom Cards.

---

## MQTT Topic-Struktur

### Subscribe-Topics (HA hoert zu)

```
msh/2/json/+/!1c5079a0
```

- `msh/2/` -- Meshtastic Root-Topic, Version 2
- `json/` -- JSON-Format (im Gegensatz zu Protobuf)
- `+` -- Wildcard fuer Kanal (LongFast, IceMesh, THW-OMUO)
- `!1c5079a0` -- Gateway Node ID

Alle Nachrichten von allen Kanaelen kommen ueber dieses eine Topic-Pattern. Der urspruengliche Absender steht im JSON-Payload (`sender`-Feld).

### Publish-Topics (HA sendet)

```
msh/2/json/<channel>/!1c5079a0
```

Zum Senden wird der Kanalname explizit angegeben:

```
msh/2/json/LongFast/!1c5079a0
msh/2/json/IceMesh/!1c5079a0
msh/2/json/THW-OMUO/!1c5079a0
```

### JSON-Payload Beispiele

**Telemetrie:**
```json
{
  "channel": 0,
  "from": 475036064,
  "id": 123456789,
  "sender": "!1c5079a0",
  "timestamp": 1707900000,
  "type": "telemetry",
  "payload": {
    "battery_level": 85,
    "voltage": 4.12,
    "channel_utilization": 2.3,
    "air_util_tx": 0.8,
    "uptime_seconds": 86400
  }
}
```

**Textnachricht:**
```json
{
  "channel": 1,
  "from": 1129993620,
  "id": 987654321,
  "sender": "!435a5594",
  "timestamp": 1707900100,
  "type": "text",
  "payload": {
    "text": "Hallo aus dem Mesh!"
  }
}
```

**Position:**
```json
{
  "channel": 0,
  "from": 1322481608,
  "id": 111222333,
  "sender": "!4ed377c8",
  "timestamp": 1707900200,
  "type": "position",
  "payload": {
    "latitude_i": 511234567,
    "longitude_i": 71234567,
    "altitude": 250,
    "precision_bits": 32
  }
}
```

**Hinweis:** `latitude_i` und `longitude_i` sind ganzzahlig und muessen durch 10.000.000 geteilt werden, um Dezimalgrad zu erhalten.

---

## Entity-Liste

### Input Helpers

| Entity ID | Typ | Beschreibung |
|-----------|-----|-------------|
| `input_text.meshtastic_message` | input_text | Texteingabe fuer Nachrichten (max 228 Zeichen) |
| `input_select.meshtastic_channel` | input_select | Kanalauswahl: LongFast, IceMesh, THW-OMUO |

### MQTT Sensoren -- T-Beam SX1276 Gateway (`!1c5079a0`)

| Entity ID | Beschreibung | Einheit |
|-----------|-------------|---------|
| `sensor.mesh_gw_battery` | Batteriestand | % |
| `sensor.mesh_gw_voltage` | Batteriespannung | V |
| `sensor.mesh_gw_channel_util` | Kanalauslastung | % |
| `sensor.mesh_gw_air_util_tx` | Sendeauslastung | % |
| `sensor.mesh_gw_uptime` | Laufzeit in Sekunden | s |
| `sensor.mesh_gw_latitude` | GPS Breitengrad | -- |
| `sensor.mesh_gw_longitude` | GPS Laengengrad | -- |
| `sensor.mesh_gw_altitude` | GPS Hoehe | m |

### MQTT Sensoren -- T-Beam Supreme (`!435a5594`)

| Entity ID | Beschreibung | Einheit |
|-----------|-------------|---------|
| `sensor.mesh_supreme_battery` | Batteriestand | % |
| `sensor.mesh_supreme_voltage` | Batteriespannung | V |
| `sensor.mesh_supreme_channel_util` | Kanalauslastung | % |
| `sensor.mesh_supreme_air_util_tx` | Sendeauslastung | % |
| `sensor.mesh_supreme_uptime` | Laufzeit in Sekunden | s |
| `sensor.mesh_supreme_latitude` | GPS Breitengrad | -- |
| `sensor.mesh_supreme_longitude` | GPS Laengengrad | -- |
| `sensor.mesh_supreme_rssi` | Empfangene Signalstaerke | dBm |
| `sensor.mesh_supreme_snr` | Signal-Rausch-Verhaeltnis | dB |

### MQTT Sensoren -- T-Deck Plus (`!4ed377c8`)

| Entity ID | Beschreibung | Einheit |
|-----------|-------------|---------|
| `sensor.mesh_deck_battery` | Batteriestand | % |
| `sensor.mesh_deck_voltage` | Batteriespannung | V |
| `sensor.mesh_deck_channel_util` | Kanalauslastung | % |
| `sensor.mesh_deck_air_util_tx` | Sendeauslastung | % |
| `sensor.mesh_deck_uptime` | Laufzeit in Sekunden | s |
| `sensor.mesh_deck_latitude` | GPS Breitengrad | -- |
| `sensor.mesh_deck_longitude` | GPS Laengengrad | -- |
| `sensor.mesh_deck_rssi` | Empfangene Signalstaerke | dBm |
| `sensor.mesh_deck_snr` | Signal-Rausch-Verhaeltnis | dB |

### MQTT Sensoren -- Nachrichten

| Entity ID | Beschreibung |
|-----------|-------------|
| `sensor.mesh_letzte_nachricht` | Text der letzten empfangenen Nachricht |
| `sensor.mesh_letzte_nachricht_sender` | Node ID des Absenders |
| `sensor.mesh_letzte_nachricht_kanal` | Kanalname (LongFast/IceMesh/THW-OMUO) |
| `sensor.mesh_letzte_nachricht_zeit` | Zeitstempel der letzten Nachricht |

### Template Sensoren

| Entity ID | Beschreibung |
|-----------|-------------|
| `sensor.mesh_gw_uptime_text` | GW Uptime als lesbarer Text (z.B. "2d 5h 30m") |
| `sensor.mesh_supreme_uptime_text` | Supreme Uptime als lesbarer Text |
| `sensor.mesh_deck_uptime_text` | Deck Uptime als lesbarer Text |
| `sensor.mesh_aktive_nodes` | Anzahl aktiver Nodes (z.B. "2/3") |

### Device Tracker (via Automation)

| Entity ID | Beschreibung |
|-----------|-------------|
| `device_tracker.meshtastic_gw` | GPS-Position Gateway |
| `device_tracker.meshtastic_supreme` | GPS-Position Supreme |
| `device_tracker.meshtastic_deck` | GPS-Position Deck |

### Script

| Entity ID | Beschreibung |
|-----------|-------------|
| `script.meshtastic_send` | Sendet Nachricht ueber den ausgewaehlten Kanal |

---

## Automations

### `meshtastic_message_notify` -- Neue Nachricht

- **Trigger:** MQTT-Nachricht auf `msh/2/json/+/!1c5079a0`
- **Bedingung:** `type == 'text'` und Absender ist nicht das Gateway
- **Aktion:** Persistent Notification mit Kanal, Absender und Text
- **Modus:** queued (max 10)

### `meshtastic_battery_low` -- GW Batterie niedrig

- **Trigger:** `sensor.mesh_gw_battery` faellt unter 20%
- **Aktion:** Persistent Notification mit Batterie- und Spannungswert
- **Modus:** single

### `meshtastic_gps_tracker` -- GPS Tracker Update

- **Trigger:** MQTT-Nachricht auf `msh/2/json/+/!1c5079a0`
- **Bedingung:** `type == 'position'` mit gueltigem `latitude_i` und `longitude_i`
- **Aktion:** `device_tracker.see` mit GPS-Koordinaten, Genauigkeit und Batteriestand
- **Modus:** queued (max 10)

### `meshtastic_quick_ping` -- Schnellnachricht Ping

- **Trigger:** Event `meshtastic_quick_ping`
- **Aktion:** Sendet "Ping" auf IceMesh-Kanal

### `meshtastic_quick_ok` -- Schnellnachricht Status OK

- **Trigger:** Event `meshtastic_quick_ok`
- **Aktion:** Sendet "Status OK - alles gut!" auf IceMesh-Kanal

### `meshtastic_quick_home` -- Schnellnachricht Komme heim

- **Trigger:** Event `meshtastic_quick_home`
- **Aktion:** Sendet "Komme heim!" auf IceMesh-Kanal

---

## Dashboard

Das Meshtastic Dashboard ist unter `lovelace-meshtastic` registriert und in der Sidebar sichtbar.

**URL:** `http://192.168.178.108:8123/lovelace-meshtastic/status`

### Tab 1: Status

- **Netzwerk-Ueberblick:** Region, Preset, aktive Nodes
- **Node-Status Chips:** GW, Supreme, Deck mit Batteriestand und Farbindikator
- **Geraetekarten:** Batterie, Spannung, Uptime pro Geraet (Mushroom Template Cards)
- **Signalqualitaet:** RSSI und SNR fuer Supreme und Deck (zum Gateway)
- **Kanalauslastung:** Channel Util und Air Util TX
- **Detail-Telemetrie:** Spannung, Hoehe

### Tab 2: Nachrichten

- **Kanalauswahl:** Dropdown (Mushroom Select Card)
- **Texteingabe:** Input-Feld fuer Nachrichtentext
- **Senden-Button:** Fuehrt `script.meshtastic_send` aus
- **Schnellnachrichten:** Ping, Status OK, Komme heim (Horizontal Stack)
- **Letzte Nachricht:** Markdown-Card mit Kanal, Sender, Zeit und Text

### Tab 3: Karte

- **GPS-Karte:** Alle drei Device Tracker auf einer Map (24h Verlauf)
- **GPS-Details:** Koordinaten und Hoehe aller Geraete

### Voraussetzungen (HACS Frontend)

- `mushroom` -- Mushroom Cards Collection
- `card-mod` -- Card Mod fuer CSS-Styling

---

## Nachrichten senden

### Ueber das Dashboard

1. Tab "Nachrichten" oeffnen
2. Kanal auswaehlen (LongFast, IceMesh, THW-OMUO)
3. Nachricht eingeben (max 228 Zeichen)
4. "Nachricht senden" Button klicken

### Ueber Script-Aufruf

```yaml
action: script.meshtastic_send
```

Das Script liest automatisch `input_text.meshtastic_message` und `input_select.meshtastic_channel`.

### Direkt ueber MQTT

```bash
mosquitto_pub -h 192.168.178.108 \
  -u meshtastic -P "<MQTT_PASSWORD>" \
  -t "msh/2/json/IceMesh/!1c5079a0" \
  -m '{"sender":"!1c5079a0","type":"sendtext","payload":"Hallo Welt!"}'
```

### Ueber HA Developer Tools

**Dienste** -> `mqtt.publish`:

```yaml
topic: "msh/2/json/IceMesh/!1c5079a0"
payload: '{"sender":"!1c5079a0","type":"sendtext","payload":"Test von HA"}'
```

### MQTT-Payload zum Senden

```json
{
  "sender": "!1c5079a0",
  "type": "sendtext",
  "payload": "Nachrichtentext hier"
}
```

- `sender`: Muss die Node ID des Gateways sein
- `type`: Muss `"sendtext"` sein
- `payload`: Der zu sendende Text (max 228 Zeichen)
- Das Topic bestimmt den Kanal: `.../LongFast/...`, `.../IceMesh/...`, `.../THW-OMUO/...`
