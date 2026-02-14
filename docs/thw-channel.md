# Ice-MTastik -- THW OMUO Kanal

Dokumentation zum THW-OMUO Meshtastic-Kanal fuer den Einsatz im Technischen Hilfswerk.

## Inhaltsverzeichnis

1. [Was ist THW OMUO](#was-ist-thw-omuo)
2. [Kanal-Konfiguration](#kanal-konfiguration)
3. [Kanal zu neuen Geraeten hinzufuegen](#kanal-zu-neuen-geraeten-hinzufuegen)
4. [Channel-URL zum Teilen](#channel-url-zum-teilen)
5. [Einsatzszenarien](#einsatzszenarien)

---

## Was ist THW OMUO

**THW** steht fuer **Technisches Hilfswerk**, die deutsche Bundesanstalt fuer technische Hilfe im Bevoelkerungsschutz und Katastrophenhilfe. Das THW ist dem Bundesministerium des Innern unterstellt und arbeitet ueberwiegend mit ehrenamtlichen Helfern.

**OMUO** steht fuer den lokalen **Ortsverband** des THW. Im Kontext dieses Projekts wird ein dedizierter Meshtastic-Kanal fuer die Kommunikation zwischen THW-Helfern bereitgestellt.

### Warum Meshtastic fuer das THW?

- **Netzunabhaengig:** Funktioniert ohne Mobilfunk, Internet oder sonstige Infrastruktur
- **Reichweite:** Mehrere Kilometer ueber LoRa, erweiterbar durch Repeater
- **Mesh-Routing:** Automatische Weiterleitung ueber mehrere Hops
- **Kostenguenstig:** Geraete ab ca. 30 EUR, kein Betriebskosten
- **Einfach:** Kanal teilen genuegt, keine komplexe Einrichtung noetig
- **Ergaenzung:** Zum bestehenden BOS-Funk als zusaetzlicher Textkanal

### Einsatzzweck

Der THW-OMUO Kanal dient als:
- Textbasierter Kommunikationskanal bei Einsaetzen und Uebungen
- GPS-Positions-Sharing fuer Einsatzkraefte
- Backup-Kommunikation bei Ausfall anderer Systeme
- Alarmierungs- und Statusmeldungen im Nahbereich

---

## Kanal-Konfiguration

| Parameter | Wert |
|-----------|------|
| **Kanal-Index** | 2 |
| **Name** | `THW-OMUO` |
| **PSK** | `AQ==` (Base64) |
| **PSK (Hex)** | `01` (1 Byte) |
| **Uplink** | aktiviert |
| **Downlink** | aktiviert |

### Warum PSK `AQ==`?

Der Pre-Shared Key `AQ==` ist ein 1-Byte-Schluessel (Wert `0x01`). Dies bietet:

- **Maximale Kompatibilitaet:** Leicht zu teilen, kein langer Schluessel noetig
- **Minimale Huerde:** Neue Helfer koennen schnell eingebunden werden
- **Grundverschluesselung:** Nicht im Klartext, aber bewusst einfach gehalten
- **Standard bei THW-Meshtastic-Gruppen:** Weit verbreitete Konvention

**Wichtig:** Dieser Schluessel bietet keine echte kryptographische Sicherheit. Er dient lediglich dazu, den Kanal von oeffentlichen Kanaelen abzugrenzen. Fuer vertrauliche Kommunikation sollte ein staerkerer PSK (256-bit) verwendet werden.

---

## Kanal zu neuen Geraeten hinzufuegen

### Methode 1: Meshtastic CLI

```bash
# THW-OMUO Kanal auf Index 2 konfigurieren
meshtastic --port /dev/ttyUSB0 --ch-index 2 --ch-set name "THW-OMUO"
meshtastic --port /dev/ttyUSB0 --ch-index 2 --ch-set psk "AQ=="
meshtastic --port /dev/ttyUSB0 --ch-index 2 --ch-enable

# Optional: MQTT Uplink/Downlink aktivieren (nur auf Gateway-Geraeten)
meshtastic --port /dev/ttyUSB0 --ch-index 2 --ch-set uplink_enabled true
meshtastic --port /dev/ttyUSB0 --ch-index 2 --ch-set downlink_enabled true
```

### Methode 2: Meshtastic App (Android/iOS)

1. App oeffnen und mit Geraet verbinden (Bluetooth oder WiFi)
2. **Einstellungen** -> **Kanaele** -> **+** (Kanal hinzufuegen)
3. **Name:** `THW-OMUO`
4. **PSK:** `AQ==` eingeben
5. Speichern

### Methode 3: Channel-URL / QR-Code

Die einfachste Methode fuer mehrere Geraete. Siehe naechster Abschnitt.

### Methode 4: Meshtastic Web-Interface

1. Geraet per USB verbinden
2. https://client.meshtastic.org oeffnen
3. Serial-Verbindung herstellen
4. **Channels** -> Kanal 2 konfigurieren

---

## Channel-URL zum Teilen

### URL generieren

```bash
# QR-Code und URL fuer alle Kanaele generieren
meshtastic --port /dev/ttyUSB0 --qr
```

Die generierte URL hat das Format:
```
https://meshtastic.org/e/#<base64-encoded-channel-config>
```

### URL verwenden

1. URL an den neuen Teilnehmer senden (z.B. per Messenger)
2. Teilnehmer oeffnet URL auf dem Smartphone
3. Meshtastic App oeffnet sich automatisch
4. Kanal wird zum Geraet hinzugefuegt

### QR-Code

Der QR-Code kann auch ausgedruckt und bei Einsaetzen/Uebungen verteilt werden. Neue Helfer scannen den Code mit der Meshtastic App und sind sofort im Kanal.

### Nur THW-OMUO Kanal teilen

Um nur den THW-OMUO Kanal (ohne die privaten Kanaele LongFast und IceMesh) zu teilen:

```bash
# Temporaer ein Geraet nur mit THW-OMUO konfigurieren und dann --qr ausfuehren
# Oder in der App: Kanal auswaehlen -> "Teilen" -> nur den einzelnen Kanal

# Alternativ: Manuell die Kanal-Parameter kommunizieren:
#   Name: THW-OMUO
#   PSK:  AQ==
#   Modem: LONG_FAST
#   Region: EU_868
```

---

## Einsatzszenarien

### Uebung

1. Vor der Uebung: QR-Code / Channel-URL an alle Teilnehmer verteilen
2. Alle Geraete auf `EU_868` und `LONG_FAST` konfigurieren
3. THW-OMUO Kanal hinzufuegen
4. Kommunikation testen (Ping senden)

### Einsatz (BOS-Ergaenzung)

1. Meshtastic-Geraete als Ergaenzung zum BOS-Digitalfunk
2. Textbasierte Statusmeldungen und Lageberichte
3. GPS-Positions-Tracking der Einsatzkraefte
4. Besonders nuetzlich in Gebieten ohne Mobilfunk

### Katastrophenfall (Infrastruktur-Ausfall)

1. Meshtastic funktioniert komplett ohne Infrastruktur
2. Repeater an erhoehten Positionen aufstellen
3. Mesh-Netzwerk baut sich automatisch auf
4. Kommunikation im Umkreis von mehreren Kilometern moeglich

### Empfohlene Geraeteausstattung pro Einsatzkraft

| Geraet | Empfehlung | Kosten (ca.) |
|--------|-----------|-------------|
| T-Beam (Standard) | Basis-Geraet, kompakt | 30-40 EUR |
| T-Beam Supreme | Wenn OLED-Display gewuenscht | 50-60 EUR |
| T-Deck | Wenn Tastatur/Display noetig | 70-90 EUR |
| RAK WisBlock | Kompakt, energieeffizient | 40-50 EUR |

**Hinweis:** Alle Geraete muessen auf dieselbe Region (`EU_868`), dasselbe Modem-Preset (`LONG_FAST`) und denselben Kanal (`THW-OMUO`, PSK `AQ==`) konfiguriert sein.
