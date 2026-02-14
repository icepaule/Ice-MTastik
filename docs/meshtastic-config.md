# Ice-MTastik -- Geraetekonfiguration Referenz

Vollstaendige Konfigurationsreferenz aller Meshtastic-Geraete im Ice-MTastik Mesh-Netzwerk.

## Inhaltsverzeichnis

1. [Geraeteuebersicht](#geraeteuebersicht)
2. [LoRa-Einstellungen](#lora-einstellungen)
3. [Channel-Konfiguration](#channel-konfiguration)
4. [MQTT-Einstellungen](#mqtt-einstellungen)
5. [CLI-Befehlsreferenz](#cli-befehlsreferenz)

---

## Geraeteuebersicht

| Eigenschaft | T-Beam SX1276 (Gateway) | T-Beam Supreme SX1262 (Repeater) | T-Deck Plus (Client) |
|-------------|--------------------------|------------------------------------|-----------------------|
| **Name** | IceMesh GW | IceRepeater | IceDeck |
| **Kurzname** | GW | REP | DECK |
| **Node ID (hex)** | `!1c5079a0` | `!435a5594` | `!4ed377c8` |
| **Node ID (dec)** | 475036064 | 1129993620 | 1322481608 |
| **Rolle** | CLIENT_MUTE | REPEATER | CLIENT |
| **LoRa-Chip** | SX1276 | SX1262 | SX1262 |
| **WiFi** | Ja (IoT-VLAN) | Nein | Nein |
| **MQTT** | Ja (lokaler Broker) | Nein | Nein |
| **GPS** | Ja | Ja | Ja |
| **Display** | Nein (nur LED) | OLED 3-Screen | TFT + Tastatur |
| **Kanaele** | LongFast, IceMesh, THW-OMUO | LongFast, IceMesh, THW-OMUO | LongFast, IceMesh, THW-OMUO |
| **Firmware** | Meshtastic 2.7.15 | Meshtastic 2.7.15 | Meshtastic 2.7.15 |

### Rollen erklaert

| Rolle | Beschreibung |
|-------|-------------|
| `CLIENT_MUTE` | Empfaengt und sendet Nachrichten, leitet aber **nicht** weiter. Ideal fuer Gateway, da Weiterleitung ueber MQTT erfolgt. |
| `REPEATER` | Leitet Pakete weiter, zeigt sie aber nicht an. Minimaler Stromverbrauch, ideal fuer stationaere Repeater. |
| `CLIENT` | Standard-Client, empfaengt, sendet und leitet Pakete weiter. |

---

## LoRa-Einstellungen

Alle Geraete verwenden identische LoRa-Parameter:

| Parameter | Wert | CLI-Flag |
|-----------|------|----------|
| **Region** | `EU_868` | `--set lora.region EU_868` |
| **Modem-Preset** | `LONG_FAST` | `--set lora.modem_preset LONG_FAST` |
| **Hop-Limit** | 3 | `--set lora.hop_limit 3` |
| **TX-Power** | 20 dBm (100 mW) | `--set lora.tx_power 20` |
| **Frequenz** | 869.525 MHz (EU_868 Default) | automatisch durch Region |

### LONG_FAST Preset Details

| Parameter | Wert |
|-----------|------|
| Spreading Factor | SF11 |
| Bandbreite | 250 kHz |
| Coding Rate | 4/5 |
| Max. Datenrate | ~1.07 kbps |
| Theoretische Reichweite | 5-15 km (abhaengig von Gelaende) |
| Duty Cycle | 10% (EU-Regulierung) |

### EU_868 Frequenzband

- Frequenzbereich: 869.4 - 869.65 MHz
- Maximale Sendeleistung: 27 dBm ERP (wir nutzen 20 dBm)
- Duty Cycle: 10%
- Keine Frequenzsprung-Pflicht in diesem Sub-Band

---

## Channel-Konfiguration

### Kanal 0: LongFast (Standard)

| Parameter | Wert |
|-----------|------|
| Index | 0 |
| Name | LongFast |
| PSK | Default (1) -- Standard-Meshtastic-Verschluesselung |
| Uplink | Ja |
| Downlink | Ja |

Dies ist der oeffentliche Standardkanal. Alle Meshtastic-Geraete mit Standard-Einstellungen koennen hier kommunizieren.

```bash
# Standardkanal verifizieren
meshtastic --port /dev/ttyUSB0 --ch-index 0 --info
```

### Kanal 1: IceMesh (Privat)

| Parameter | Wert |
|-----------|------|
| Index | 1 |
| Name | IceMesh |
| PSK | `<CHANNEL_PSK>` (benutzerdefiniert, 256-bit) |
| Uplink | Ja |
| Downlink | Ja |

Privater Familienkanal mit eigenem Pre-Shared Key.

```bash
meshtastic --port /dev/ttyUSB0 --ch-index 1 --ch-set name "IceMesh"
meshtastic --port /dev/ttyUSB0 --ch-index 1 --ch-set psk "<CHANNEL_PSK>"
meshtastic --port /dev/ttyUSB0 --ch-index 1 --ch-enable
meshtastic --port /dev/ttyUSB0 --ch-index 1 --ch-set uplink_enabled true
meshtastic --port /dev/ttyUSB0 --ch-index 1 --ch-set downlink_enabled true
```

### Kanal 2: THW-OMUO

| Parameter | Wert |
|-----------|------|
| Index | 2 |
| Name | THW-OMUO |
| PSK | `AQ==` (Base64, = 1 Byte, minimaler Schluessel) |
| Uplink | Ja |
| Downlink | Ja |

THW Ortsverband Kanal. Der PSK `AQ==` ist ein 1-Byte-Schluessel fuer maximale Kompatibilitaet -- jeder mit dem Schluessel kann teilnehmen, ohne komplexe Schluessel austauschen zu muessen.

```bash
meshtastic --port /dev/ttyUSB0 --ch-index 2 --ch-set name "THW-OMUO"
meshtastic --port /dev/ttyUSB0 --ch-index 2 --ch-set psk "AQ=="
meshtastic --port /dev/ttyUSB0 --ch-index 2 --ch-enable
meshtastic --port /dev/ttyUSB0 --ch-index 2 --ch-set uplink_enabled true
meshtastic --port /dev/ttyUSB0 --ch-index 2 --ch-set downlink_enabled true
```

### Channel-Uebersicht exportieren

```bash
# Alle Kanaele anzeigen
meshtastic --port /dev/ttyUSB0 --ch-index 0 --info
meshtastic --port /dev/ttyUSB0 --ch-index 1 --info
meshtastic --port /dev/ttyUSB0 --ch-index 2 --info

# QR-Code / URL zum Teilen generieren
meshtastic --port /dev/ttyUSB0 --qr
```

---

## MQTT-Einstellungen

Nur der **Gateway (T-Beam SX1276)** hat MQTT aktiviert.

| Parameter | Wert | CLI-Flag |
|-----------|------|----------|
| **Enabled** | true | `--set mqtt.enabled true` |
| **Broker-Adresse** | `192.168.178.108` | `--set mqtt.address "192.168.178.108"` |
| **Port** | 1883 (Default) | -- |
| **Username** | `meshtastic` | `--set mqtt.username "meshtastic"` |
| **Password** | `<MQTT_PASSWORD>` | `--set mqtt.password "<MQTT_PASSWORD>"` |
| **JSON Enabled** | true | `--set mqtt.json_enabled true` |
| **Encryption** | false | `--set mqtt.encryption_enabled false` |
| **Config to MQTT** | true | `--set mqtt.config_ok_to_mqtt true` |
| **Root Topic** | `msh/` (Default) | -- |

### Warum JSON und keine Protobuf?

- Home Assistant kann JSON nativ in MQTT-Sensoren verarbeiten
- Keine zusaetzliche Custom Integration noetig
- Einfaches Debugging mit `mosquitto_sub`
- Klartext-Nachrichten in MQTT Explorer sichtbar

### MQTT-Verschluesselung deaktiviert

Da der Broker lokal im eigenen Netzwerk laeuft und JSON-Payloads sowieso Klartext sind, ist die MQTT-Verschluesselungsschicht von Meshtastic deaktiviert. Die LoRa-Uebertragung bleibt weiterhin mit dem Channel-PSK verschluesselt.

---

## CLI-Befehlsreferenz

### Allgemeine Befehle

```bash
# Geraeteinfo anzeigen
meshtastic --port /dev/ttyUSB0 --info

# Alle Einstellungen anzeigen
meshtastic --port /dev/ttyUSB0 --get-all

# Knotenliste anzeigen
meshtastic --port /dev/ttyUSB0 --nodes

# Firmware-Version anzeigen
meshtastic --port /dev/ttyUSB0 --version
```

### LoRa-Konfiguration

```bash
# Region setzen
meshtastic --port /dev/ttyUSB0 --set lora.region EU_868

# Preset setzen
meshtastic --port /dev/ttyUSB0 --set lora.modem_preset LONG_FAST

# Hop-Limit
meshtastic --port /dev/ttyUSB0 --set lora.hop_limit 3

# TX-Power
meshtastic --port /dev/ttyUSB0 --set lora.tx_power 20
```

### Geraetekonfiguration

```bash
# Owner/Name setzen
meshtastic --port /dev/ttyUSB0 --set-owner "IceMesh GW"
meshtastic --port /dev/ttyUSB0 --set-owner-short "GW"

# Rolle setzen
meshtastic --port /dev/ttyUSB0 --set device.role CLIENT_MUTE

# WiFi
meshtastic --port /dev/ttyUSB0 --set network.wifi_enabled true
meshtastic --port /dev/ttyUSB0 --set network.wifi_ssid "IoT-Netz"
meshtastic --port /dev/ttyUSB0 --set network.wifi_psk "<WIFI_PSK>"
```

### Channel-Verwaltung

```bash
# Kanal konfigurieren
meshtastic --port /dev/ttyUSB0 --ch-index <N> --ch-set name "Kanalname"
meshtastic --port /dev/ttyUSB0 --ch-index <N> --ch-set psk "<PSK>"
meshtastic --port /dev/ttyUSB0 --ch-index <N> --ch-enable

# Kanal deaktivieren
meshtastic --port /dev/ttyUSB0 --ch-index <N> --ch-disable

# Uplink/Downlink (nur GW)
meshtastic --port /dev/ttyUSB0 --ch-index <N> --ch-set uplink_enabled true
meshtastic --port /dev/ttyUSB0 --ch-index <N> --ch-set downlink_enabled true
```

### MQTT

```bash
# MQTT aktivieren
meshtastic --port /dev/ttyUSB0 --set mqtt.enabled true
meshtastic --port /dev/ttyUSB0 --set mqtt.address "192.168.178.108"
meshtastic --port /dev/ttyUSB0 --set mqtt.username "meshtastic"
meshtastic --port /dev/ttyUSB0 --set mqtt.password "<MQTT_PASSWORD>"
meshtastic --port /dev/ttyUSB0 --set mqtt.json_enabled true
meshtastic --port /dev/ttyUSB0 --set mqtt.encryption_enabled false
```

### Nachrichten senden

```bash
# Nachricht auf bestimmtem Kanal senden
meshtastic --port /dev/ttyUSB0 --ch-index 1 --sendtext "Hallo IceMesh!"

# Direktnachricht an bestimmten Node
meshtastic --port /dev/ttyUSB0 --dest '!435a5594' --sendtext "Hallo Supreme!"
```

### Zuruecksetzen

```bash
# Auf Werkseinstellungen zuruecksetzen
meshtastic --port /dev/ttyUSB0 --factory-reset

# Nur Kanaele zuruecksetzen
meshtastic --port /dev/ttyUSB0 --ch-index 0 --ch-set psk default
```
