# KISS-TNC/AXUDP/AXTCP-Datenfeed-Konfiguration

rdzTTGOsonde kann Daten an externe Geräte senden. Unterstützt werden AXUDP an aprsmap, KISS über TCP/IP für APRSdroid, MQTT, APRS über TCP/IP, Chasemapper per JSON/UDP und die SondeHub-v2-API. MQTT, Chasemapper, Sondeseeker und SondeHub haben eigene Wiki-Seiten.

## KISS TCP (APRSdroid)
* KISS TNC (port 14590) (needs reboot) auf 1 setzen, um den KISS-Dienst zu aktivieren. Der Dienst lauscht auf TCP-Port **14580**. Die Einstellung wird beim Netzwerk-Setup gelesen; eine Änderung erfordert einen Neustart.

In APRSdroid:
* Connections: TNC (KISS)
* Type of connection: TCP/IP
* Server for TNC TCP/IP: _IP-Adresse des ESP32-Boards_

APRSdroid verbindet sich mit dem Board und empfängt Positionsmeldungen als AX25-KISS-Frames über TCP/IP.

## AXUDP (aprsmap)
* AXUDP active: 0=aus, 1=an
* AXUDP host[:port]: Hostname oder IP des Rechners mit aprsmap. Optional Port anhängen, z. B. `192.168.1.10:9002`. Ohne Port wird 9002 verwendet.
* Rate limit: Mindestabstand in Sekunden zwischen AXUDP-Paketen

rdzTTGOsonde sendet Positions-Updates per AXUDP an Host und Port.

In aprsmap:
Config → RF Ports → RF-Port 1 → `:9001:9002`

_(oder RF-Port 2/3/4; die Portnummer am Ende muss zum Port in AXUDP host[:port] passen, sonst 9002.)_

## APRS (z. B. radiosondy.info)

Verbindung zu einem APRS-Server; Login mit Call
* Hinweis: Bei mehreren Empfängern muss jedes Gerät ein anderes SSID am Call nutzen (z. B. N0CALL-1, N0CALL-2, …)
* Passcode: APRS-Login-Passcode
* APRS TCP active: 1=an, 0=aus
* APRS TCP timeout [s] (0=off, 25=on): Sekunden ohne eingehende Daten, danach Verbindung schließen. 0 schaltet die Prüfung aus. Ein Wert wie 25 schließt nach so vielen Sekunden ohne Daten.
* APRS TCP host[:port] (default port 14580): Hostname oder IP, optional mit Port. Beispiel: `radiosondy.info` (Port 14580). Port 14590 (`radiosondy.info:14590`) ist der radiosondy.info-Port ohne Weiterleitung an aprs.fi – diese Weiterleitung ist derzeit ohnehin deaktiviert, die Ports verhalten sich praktisch gleich.
* APRS TCP host2[:port]: zweiter Server, gleiche Form
* Hinweis: Dieselbe Serveradresse nicht als host und host2 eintragen (auch nicht mit unterschiedlichen Ports)
* Rate limit: Sekunden zwischen APRS-Positionsmeldungen, für öffentliche Server ≥ 5
* APRS object call: wenn gesetzt, nutzen Object-Reports ein anderes Quell-Callsign (APRS-Login und Tracker-Beacons immer mit dem Haupt-Call). Bei wettersonde.net ist das der „Objectcall“ (Call = „Gatecall“). Sonst meist leer lassen.
* APRS tracker symbol: genau 4 Zeichen. Die ersten zwei für „fixed“ (Table ID, Symbol Code), die zweiten zwei für „chase“. Siehe https://www.aprsdirect.com/symbol/list
* APRS location reporting (0=off, 1=fixed, 2=chase/GPS, 3=auto): ob/wie Tracker-Position gesendet wird: fixed = feste Position aus der allgemeinen Konfiguration, chase = GPS (GPS nötig), auto wechselt automatisch (GPS-Fix und entfernt von fester Position → chase, sonst fixed)
* APRS location comment: wird an das Tracker-Positions-Beacon angehängt
