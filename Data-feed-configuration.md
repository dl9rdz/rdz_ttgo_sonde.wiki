# KISS TNC/AXUDP/AXTCP data feed configuration

rdzTTGOsonde can send data to external devices. Currently supported are AXUDP packets sent to aprsmap on a PC, and KISS over TCP/IP for APRSdroid, and MQTT.  Also supported is APRS over TCP/IP, Chasemapper via JSON/UDP, and Sondehub v2 API.


## KISS TCP parameters (APRSdroid)
* Set "KISS TNC" to 1 to enable the KISS service on TCP port 14580. This setting is read at network setup, so a change needs a reboot.

In APRSdroid you have to configure
* Connections: TNC (KISS)
* Type of connection: TCP/IP
* Server for TNC TCP/IP: _IP address of ESP32 board_

APRSdroid will connect to the rdzTTGOsonde board and receive all position reports via TCP/IP (AX25 KISS frames)

## AXUDP parameters (aprsmap)
* AXUDP active: 0=disabled, 1=enabled
* AXUDP host[:port]: hostname or IP address of the computer running aprsmap. You can append a port, for example `192.168.1.10:9002`. If no port is given, 9002 is used.
* Rate limit: minimum number of seconds between AXUDP packets

rdzTTGOsonde will send all position updates using AXUDP protocol to the configured host and destination port.

On aprsmap you need to configure
Config -> RF Ports -> RF-Port 1 -> ":9001:9002"

_(or RF-Port 2/3/4; the port number at the end must match the port in AXUDP host[:port], or 9002 if none was specified.)_

## APRS parameters (for example, for radiosondy.info)

Connects to an aprs server, using call as login
* Note: If you use multiple receivers, each one MUST use a different SSID (such as N0CALL-1, N0CALL-2, N0CALL-3, etc.) for its "call"
* Passcode: APRS login passcode
* APRS TCP active: 1=enabled, 0=disabled
* APRS TCP timeout [s] (0=off, 25=on): seconds without inbound data before the connection is closed. 0 turns this check off. A value such as 25 closes the connection after that many seconds without data.
* APRS TCP host[:port] (default port 14580): hostname or IP address, optionally with a port. Example: `radiosondy.info` (port 14580). You can use port 14590 (`radiosondy.info:14590`) for the radiosondy.info port that does not forward to aprs.fi servers – this forwarding is (as of now) completely disabled, so there should be no difference between the two ports.
* APRS TCP host2[:port]: second server, same host[:port] form
* Note: Do not put the identical servers as host and host2 in the config (not even with different ports)
* Rate limit: number of seconds between aprs position reports, must be >= 5 for public aprs servers
* APRS object call: if set, object reports use a different source callsigns (APRS login and tracker location beacons are always sent with the main callsign specified above). For wettersonde.net, this is the "Objectcall" (and "Call" is the "Gatecall"). For most other servers, this can be left empty.
* APRS tracker symbol: must be 4 characters. The first two are used for "fixed" mode (Table ID, Symbol Code), the second two are used for "chase" mode. See https://www.aprsdirect.com/symbol/list
* APRS location reporting: configure if/how to send APRS beacons with tracker position: fixed sends receiver fixed position from general configuration, chase sends GPS position (requires GPS), auto switches automatically (GPS fix available and away from fixed position => chase, otherwise fixed)
* APRS location comment: appended to the tracker position beacon
