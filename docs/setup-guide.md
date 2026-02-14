# Ice-MTastik -- Setup-Anleitung

Schritt-fuer-Schritt Anleitung zur Einrichtung eines Meshtastic Mesh-Netzwerks mit Home Assistant Integration.

## Inhaltsverzeichnis

1. [Voraussetzungen](#voraussetzungen)
2. [Firmware flashen](#firmware-flashen)
3. [Geraetekonfiguration](#geraetekonfiguration)
4. [Channel-Setup](#channel-setup)
5. [MQTT-Konfiguration (Gateway)](#mqtt-konfiguration-gateway)
6. [Home Assistant Integration](#home-assistant-integration)
7. [Dashboard einrichten](#dashboard-einrichten)

---

## Voraussetzungen

### Hardware

| Geraet | Rolle | Chip | Anmerkung |
|--------|-------|------|-----------|
| LilyGO T-Beam SX1276 | MQTT Gateway | SX1276 | WiFi-Anbindung an lokalen MQTT-Broker |
| LilyGO T-Beam Supreme SX1262 | Repeater | SX1262 | "IceRepeater", OLED-Display |
| LilyGO T-Deck Plus | Client | SX1262 | "IceDeck", portabel mit Tastatur/Display |

### Software

- **Meshtastic Firmware**: 2.7.15 (oder neuer)
- **Meshtastic Python CLI**: `pip install meshtastic`
- **Home Assistant**: mit Mosquitto MQTT Addon
- **esptool**: `pip install esptool` (zum Flashen)

### Netzwerk

- WiFi-Netz im IoT-VLAN (VLAN 12) oder Hauptnetz erreichbar
- Mosquitto Broker auf Home Assistant (`192.168.178.108:1883`)
- MQTT-Benutzer angelegt (Mosquitto Addon -> Konfiguration)

---

## Firmware flashen

### 1. Firmware herunterladen

```bash
# Von https://meshtastic.org/downloads
# Fuer T-Beam SX1276:
wget https://github.com/meshtastic/firmware/releases/download/v2.7.15/firmware-tbeam-2.7.15.bin

# Fuer T-Beam Supreme SX1262:
wget https://github.com/meshtastic/firmware/releases/download/v2.7.15/firmware-tbeam-s3-core-2.7.15.bin

# Fuer T-Deck Plus:
wget https://github.com/meshtastic/firmware/releases/download/v2.7.15/firmware-t-deck-2.7.15.bin
```

### 2. Geraet in Bootloader-Modus versetzen

- T-Beam: IO0-Button halten, dann Reset druecken
- T-Beam Supreme: BOOT-Button halten, dann USB verbinden
- T-Deck: BOOT-Button halten, dann USB verbinden

### 3. Flashen

```bash
# Seriellen Port ermitteln
ls /dev/ttyACM* /dev/ttyUSB*

# Flash (Beispiel T-Beam)
esptool.py --port /dev/ttyUSB0 erase_flash
esptool.py --port /dev/ttyUSB0 write_flash 0x0 firmware-tbeam-2.7.15.bin
```

**Hinweis:** Nach dem Flashen startet das Geraet neu und ist ueber USB/Bluetooth erreichbar.

---

## Geraetekonfiguration

### Grundkonfiguration (alle Geraete)

```bash
# Region auf EU_868 setzen (PFLICHT!)
meshtastic --port /dev/ttyUSB0 --set lora.region EU_868

# LoRa-Preset setzen
meshtastic --port /dev/ttyUSB0 --set lora.modem_preset LONG_FAST

# Hop-Limit (max. Weiterleitungen)
meshtastic --port /dev/ttyUSB0 --set lora.hop_limit 3

# Sendeleistung (max erlaubt in EU: 20 dBm = 100 mW)
meshtastic --port /dev/ttyUSB0 --set lora.tx_power 20
```

### Gateway (T-Beam SX1276)

```bash
# Geraetename setzen
meshtastic --port /dev/ttyUSB0 --set-owner "IceMesh GW"
meshtastic --port /dev/ttyUSB0 --set-owner-short "GW"

# Rolle: CLIENT_MUTE (Gateway soll nicht rebroadcasten)
meshtastic --port /dev/ttyUSB0 --set device.role CLIENT_MUTE

# WiFi aktivieren
meshtastic --port /dev/ttyUSB0 --set network.wifi_enabled true
meshtastic --port /dev/ttyUSB0 --set network.wifi_ssid "IoT-Netz"
meshtastic --port /dev/ttyUSB0 --set network.wifi_psk "<WIFI_PSK>"
```

### Repeater (T-Beam Supreme)

```bash
meshtastic --port /dev/ttyUSB0 --set-owner "IceRepeater"
meshtastic --port /dev/ttyUSB0 --set-owner-short "REP"

# Rolle: REPEATER (leitet Pakete weiter, minimaler Stromverbrauch)
meshtastic --port /dev/ttyUSB0 --set device.role REPEATER
```

### Client (T-Deck Plus)

```bash
meshtastic --port /dev/ttyUSB0 --set-owner "IceDeck"
meshtastic --port /dev/ttyUSB0 --set-owner-short "DECK"

# Rolle: CLIENT (normaler Teilnehmer)
meshtastic --port /dev/ttyUSB0 --set device.role CLIENT
```

---

## Channel-Setup

Es werden drei Kanaele konfiguriert:

| Index | Name | PSK | Verwendung |
|-------|------|-----|------------|
| 0 | LongFast | Default PSK (1) | Oeffentlicher Standardkanal |
| 1 | IceMesh | Custom PSK | Privater Familienkanal |
| 2 | THW-OMUO | `AQ==` (Klartext) | THW Ortsverband, max. Kompatibilitaet |

### Kanaele konfigurieren

```bash
# Kanal 0: LongFast (Default, bereits voreingestellt)
# Ueberpruefen:
meshtastic --port /dev/ttyUSB0 --ch-index 0 --info

# Kanal 1: IceMesh (privat, eigener PSK)
meshtastic --port /dev/ttyUSB0 --ch-index 1 --ch-set name "IceMesh"
meshtastic --port /dev/ttyUSB0 --ch-index 1 --ch-set psk "<CHANNEL_PSK>"
meshtastic --port /dev/ttyUSB0 --ch-index 1 --ch-enable

# Kanal 2: THW-OMUO (AQ== = minimaler PSK fuer max. Kompatibilitaet)
meshtastic --port /dev/ttyUSB0 --ch-index 2 --ch-set name "THW-OMUO"
meshtastic --port /dev/ttyUSB0 --ch-index 2 --ch-set psk "AQ=="
meshtastic --port /dev/ttyUSB0 --ch-index 2 --ch-enable
```

**Wichtig:** Die Channel-Konfiguration muss auf **allen drei Geraeten identisch** sein, damit sie kommunizieren koennen. Am einfachsten per QR-Code / Channel-URL uebertragen.

### Channel-URL generieren

```bash
# Alle Kanaele als URL exportieren (zum Teilen)
meshtastic --port /dev/ttyUSB0 --qr
```

---

## MQTT-Konfiguration (Gateway)

Nur das Gateway-Geraet (T-Beam SX1276) wird mit MQTT verbunden.

```bash
# MQTT aktivieren
meshtastic --port /dev/ttyUSB0 --set mqtt.enabled true

# Lokalen Broker konfigurieren (Mosquitto auf HA)
meshtastic --port /dev/ttyUSB0 --set mqtt.address "192.168.178.108"
meshtastic --port /dev/ttyUSB0 --set mqtt.username "meshtastic"
meshtastic --port /dev/ttyUSB0 --set mqtt.password "<MQTT_PASSWORD>"

# JSON-Output aktivieren (wichtig fuer HA-Sensoren!)
meshtastic --port /dev/ttyUSB0 --set mqtt.json_enabled true

# Verschluesselung deaktivieren (JSON ist Klartext)
meshtastic --port /dev/ttyUSB0 --set mqtt.encryption_enabled false

# Konfiguration ueber MQTT senden erlauben
meshtastic --port /dev/ttyUSB0 --set mqtt.config_ok_to_mqtt true

# MQTT-Uplink fuer alle Kanaele aktivieren
meshtastic --port /dev/ttyUSB0 --ch-index 0 --ch-set uplink_enabled true
meshtastic --port /dev/ttyUSB0 --ch-index 0 --ch-set downlink_enabled true
meshtastic --port /dev/ttyUSB0 --ch-index 1 --ch-set uplink_enabled true
meshtastic --port /dev/ttyUSB0 --ch-index 1 --ch-set downlink_enabled true
meshtastic --port /dev/ttyUSB0 --ch-index 2 --ch-set uplink_enabled true
meshtastic --port /dev/ttyUSB0 --ch-index 2 --ch-set downlink_enabled true
```

### MQTT-Topics

Nach erfolgreicher Konfiguration veroeffentlicht das Gateway auf:

```
msh/2/json/LongFast/!1c5079a0
msh/2/json/IceMesh/!1c5079a0
msh/2/json/THW-OMUO/!1c5079a0
```

Zum Testen:

```bash
mosquitto_sub -h 192.168.178.108 -u meshtastic -P "<MQTT_PASSWORD>" -t "msh/2/json/#" -v
```

---

## Home Assistant Integration

### 1. Mosquitto Addon installieren

Falls noch nicht geschehen:

1. **Settings** -> **Add-ons** -> **Mosquitto broker** installieren
2. Addon starten und Autostart aktivieren
3. Benutzer anlegen unter **Settings** -> **Add-ons** -> **Mosquitto broker** -> **Konfiguration**

### 2. Package-Datei installieren

Die Meshtastic-Sensoren sind als HA Package definiert. Die Datei wird in `packages/meshtastic.yaml` abgelegt.

```bash
# Datei kopieren nach HA config
cp packages/meshtastic.yaml /config/packages/meshtastic.yaml
```

Die Package-Datei enthaelt:
- Input Helpers (Nachrichtentext, Kanalauswahl)
- MQTT Sensoren (Batterie, Spannung, Channel Util, Air Util TX, Uptime, GPS, RSSI/SNR)
- Template Sensoren (Uptime-Text, aktive Nodes)
- Script zum Nachrichtenversand

### 3. Automations installieren

```bash
cp automations/meshtastic.yaml /config/automations/meshtastic.yaml
```

Enthaelt:
- Benachrichtigung bei eingehender Nachricht
- Batterie-niedrig-Warnung (GW < 20%)
- GPS Tracker Updates
- Schnellnachrichten-Buttons (Ping, Status OK, Komme heim)

### 4. Konfiguration pruefen und neu laden

```yaml
# In configuration.yaml sicherstellen:
homeassistant:
  packages: !include_dir_named packages/

automation: !include_dir_merge_list automations/
```

Dann:
1. **Entwicklerwerkzeuge** -> **YAML** -> **Konfiguration pruefen**
2. **MQTT neu laden**, **Automations neu laden**, **Template Entities neu laden**

---

## Dashboard einrichten

### 1. Dashboard-Datei installieren

```bash
cp dashboards/meshtastic.yaml /config/dashboards/meshtastic.yaml
```

### 2. Dashboard in configuration.yaml registrieren

```yaml
lovelace:
  mode: storage
  dashboards:
    lovelace-meshtastic:
      mode: yaml
      title: Meshtastic
      icon: mdi:radio-tower
      show_in_sidebar: true
      filename: dashboards/meshtastic.yaml
```

### 3. Voraussetzungen fuer das Dashboard

Folgende HACS-Frontend-Komponenten werden benoetigt:

- **mushroom-cards**: `custom:mushroom-template-card`, `custom:mushroom-chips-card`, `custom:mushroom-select-card`
- **card-mod**: Fuer CSS-Anpassungen

Installation ueber HACS -> Frontend -> Suchen und installieren.

### 4. Dashboard-Tabs

Das Dashboard besteht aus drei Tabs:

| Tab | Inhalt |
|-----|--------|
| **Status** | Netzwerk-Ueberblick, Node-Status (Batterie, Uptime), Signalqualitaet, Kanalauslastung |
| **Nachrichten** | Kanalauswahl, Texteingabe, Senden-Button, Schnellnachrichten, letzte empfangene Nachricht |
| **Karte** | GPS-Karte mit allen Geraetepositionen, GPS-Details |

---

## Troubleshooting

### Keine MQTT-Daten in HA

1. Pruefen ob Gateway WiFi-Verbindung hat: `meshtastic --port /dev/ttyUSB0 --info`
2. MQTT-Verbindung pruefen: `mosquitto_sub -h 192.168.178.108 -t "msh/#" -v`
3. Korrekte Broker-Adresse und Credentials sicherstellen

### Sensoren bleiben "unknown"

- Telemetrie-Intervall abwarten (Standard: 15 Minuten)
- Pruefen ob `json_enabled` aktiv ist
- Pruefen ob Uplink auf den Kanaelen aktiviert ist

### GPS-Position nicht verfuegbar

- GPS braucht Freisicht zum Himmel
- Erster Fix kann mehrere Minuten dauern
- Position wird nur gesendet wenn sich das Geraet bewegt (smart_position)

### Nachricht senden funktioniert nicht

- Pruefen ob `downlink_enabled` auf dem Kanal aktiv ist
- MQTT-Topic-Format: `msh/2/json/<channel>/!1c5079a0`
- Payload-Format: `{"sender":"!1c5079a0","type":"sendtext","payload":"Text"}`
