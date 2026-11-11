# MQTT-Datenfeed-Konfiguration

`rdzTTGOsonde` kann decodierte Sondenmessungen und Empfänger-Telemetrie per MQTT als JSON-Zeilen (newline-delimited) melden. Jede Nachricht lässt sich z. B. mit `json.loads` (Python) oder `jq` parsen. Die Beispiele unten sind formatiert; auf dem Draht ist jeweils eine Zeile.

## MQTT message selection bitfield: 1=Sondes, 2=Uptime, 4=PMU, 8=GPS, 16=Scanner/Spectrum Peak, 128=Debug. 0 to disable MQTT (needs reboot)

Hauptsteuerung für MQTT. Vor `dev20241225` war das ein einfacher Schalter (ungleich null = an). Viele „verbunden, aber keine Nachrichten“-Probleme kommen von Broker-ACLs.

Seit Commit [56f8fe9aac3ca47c62d234349ff867f3367d04f2](https://github.com/dl9rdz/rdz_ttgo_sonde/commit/56f8fe9aac3ca47c62d234349ff867f3367d04f2) ist es ein Bitfeld für verschiedene Topics.

Bitwerte wie im Config-Label: 1=Sondes (`packet`), 2=Uptime, 4=PMU, 8=GPS, 16=Scanner/Spectrum Peak (`qrg` / `spectrum`), 128=Debug. 0 schaltet MQTT aus (Neustart nötig).

Gemeldete GPS- und Systemzeit können wegen Caching um bis zu eine Sekunde abweichen; das ist nicht die Zeit der Radiosonde.

#### 0x01: packet
```
{
    "lat": 37.80481,
    "lon": -122.02071,
    "alt": 7087.3,
    "vs": 4.6,
    "hs": 36.9,
    "climb": 4.6,
    "speed": 36.9,
    "dir": 82.7,
    "type":"RS41",
    "id": "W3110601",
    "ser": "W3110601",
    "frame": 2331,
    "vframe": 2331,
    "time": 1732490972,
    "sats": 12,
    "freq": 404.00,
    "rssi": -108.5,
    "afc": 4333,
    "launchKT": 0,
    "burstKT": 0,
    "countKT": 0,
    "crefKT": 0,
    "launchsite": "Oakland",
    "res": 0,
    "batt": 2.9,
    "user": "radiosonde"
}
```

Messwerte der aktuell verfolgten Sonde. `rssi` ist in dBm (Rohwert × -0.5). Wenn der Decoder sie liefert, kommen optional `temp`, `humidity` und `pressure`. Am Ende steht `user` (MQTT-Benutzername).

#### 0x02: uptime
```
{
    "uptime": 51122.9,
    "user": "radiosonde",
    "time": "2024-12-26 20:11:41",
    "rxlat": 37.744502,
    "rxlon":  -122.223611,
    "SW": "rdzTTGOsonde",
    "VER": "dev20241225"
}
```

`time` ist ein ISO-ähnlicher Datums-/Zeit-String. Uptime in Sekunden, MQTT-Benutzername, aktuelle Zeit und ggf. feste Empfängerposition.

#### 0x04: pmu
```
{
    "I_Batt": 351.0,
    "V_Batt": 4.184,
    "I_Vbus": 417.0,
    "V_Vbus": 5.046,
    "T_sys": 55.3,
    "user": "radiosonde"
}
```

PMU: Temperatur (°C), Strom (mA) und Spannung (V) von Akku und USB. Positiver Strom = Laden, negativ = Entladen.

Boards ohne PMU senden nur die ADC-Akkuspannung, z. B. `{"V_Batt": 4.184, "user": "radiosonde"}`.

#### 0x08: gps
```
{
    "valid": 1,
    "systime": "2024-12-27 00:30:03",
    "gpstime": "2024-12-27 00:30:04",
    "lat": 37.744502,
    "lon": -122.223611,
    "alt": 6,
    "course":0,
    "speed":0.0,
    "sat": 10,
    "user": "radiosonde"
}
```

#### 0x10: rf

Je nach Bildschirmmodus: aktuelle Empfangsfrequenz auf Topic `qrg` oder Peak-Frequenz auf `spectrum`.

QRG (Scanner-Eintrag):
```
{
    "num": 2,
    "type": "RS41",
    "site": "Oakland",
    "freq": 404.000
}
```

Spectrum (Peak; muss keine Sonde sein):
```
{
    "time": "2024-12-17 23:31:25",
    "peak": 400.390,
    "rssi": -87.5
}
```

#### 0x80: debug

Kanal für eher unwichtige Diagnosemeldungen. Für dauerhaft nützliche Meldungen besser eigene Bits vorsehen und hier dokumentieren.

## MQTT client ID

Basis des Client-Identifiers (z. B. `oakrdz`). Ein zufälliges vierstelliges Suffix verhindert Kollisionen bei Reconnects (z. B. `oakrdz1234`).

## MQTT server hostname

Hostname oder IP des Brokers, z. B. `mqtt.example.com` oder `192.0.2.83`.

## MQTT port

Broker-Port. Standard `1883`; TLS wird noch nicht unterstützt.

## MQTT username

Benutzername für die MQTT-Verbindung.

## MQTT password

Passwort für die MQTT-Verbindung.

## MQTT prefix

Topic-Präfix. Standard `rdz_sonde_server/`; sinnvoll z. B. `sonde/sea/`, `sonde/sfo/`, `sonde/lax/` für mehrere Empfänger.

## MQTT reporting interval (ms)

Intervall in Millisekunden für Uptime-, GPS- und PMU-Meldungen. Standard 60000 (60 s).
