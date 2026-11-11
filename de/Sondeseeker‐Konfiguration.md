# Sondeseeker-Konfiguration

Diese Seite beschreibt den **Sondeseeker**-UDP-JSON-Feed in rdzTTGOsonde:

Decodierte Sondentelemetrie und Scanner-/QRG-Kanalwechsel an einen konfigurierbaren Host.

## Einstellungen im Reiter Config

### Sondeseeker active (0=disabled, 1=active)

* 0: deaktiviert (Standard)
* ungleich 0: aktiv

### Sondeseeker UDP host / Sondeseeker UDP port

Hostname oder IP und UDP-Port des Empfängers

## Nachrichtentypen

Alle Nachrichten sind **UDP-Datagramme** an Host und Port.

### 1. Decodierte Sondendaten

JSON-Objekt mit denselben Feldern wie der interne JSON-Helper (auch MQTT / Web-Karte), unter `"sonde"`:

```json
{"sonde": { "lat": ..., "lon": ..., "alt": ..., "type":"...", "ser": "...", "freq": ..., ... }}
```

Enthalten u. a. Position, Geschwindigkeiten, optionale Umweltsensoren, Typ/Seriennummer, Frame-Zähler, Frequenz, RSSI/AFC, Launchsite usw.

### 2. Scanner-/QRG-Kanalwechsel

Wenn der aktive Scan-Kanal wechselt:

```json
{"channel": 1, "type": "RS41", "site": "LaunchSiteOrLabel", "freq": 404.000}
```
