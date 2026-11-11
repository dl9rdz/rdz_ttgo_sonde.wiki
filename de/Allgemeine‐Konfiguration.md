# Allgemeine Konfiguration
(Im Reiter **Config** der Weboberfläche)

## Wifi mode (0=off, 1=client, 2=AP, 3=client or AP, 4=client-noscan)
- 0: WLAN deaktiviert
- 1: WLAN-Client-Modus. Verbindet im Hintergrund zum Access Point und bezieht dynamisch eine IP-Adresse (bei erfolgreicher Verbindung: IP-Adresse auf dem Display). Verbindung zum Netzwerk aus dem Reiter WiFi / `network.txt` mit dem besten RSSI. Bei Verbindungsabbruch wird automatisch neu verbunden.
- 2: WLAN-AP-Modus. Erstellt einen Access Point (AP-Symbol + IP-Adresse 192.168.4.1 auf dem Display). Clients (PC oder Telefon) erhalten eine IP per DHCP.
- 3: WLAN-Client/AP-Autoselect. Beim Start wird das Scan-Ergebnis angezeigt und eine Verbindung zum ersten verfügbaren Netzwerk in `network.txt` versucht. Ist keines verfügbar, startet das Board im AP-Modus.
- 4: WLAN-Client ohne Scan. Verbindet nur zum ersten konfigurierten Netzwerk. Kein Scan, daher schnelleres Verbinden und Unterstützung versteckter SSIDs.

In den Modi 1 und 4 kann man während des initialen WLAN-Scans bzw. der Verbindung beim Start eine beliebige Taste drücken, um in den AP-Modus zu wechseln.

Ephemeris-Daten für den RS92-Decoder werden nur im Client-Modus geladen, nur wenn beim Start eine RS92-Sonde aktiv konfiguriert ist, und nur wenn die WLAN-Verbindung beim Start gelingt. (Kein Download, wenn RS92 später konfiguriert oder die Verbindung später hergestellt wird – dann neu starten.)

## Network mDNS name
Ermöglicht Namensauflösung, sodass man z. B. http://rdzsonde.local/ (bei konfiguriertem Namen `rdzsonde`) statt http://&lt;IP-Adresse&gt;/ verwenden kann. Funktioniert nur im gleichen lokalen Subnetz und wenn Gerät/Browser mDNS unterstützen.

## FTP server for ephemeris data (RS92 decoder)
Eine RS92-Sonde sendet keine fertige GPS-Position, sondern Rohdaten, die mit aus dem Internet geladenen Ephemeris-Daten umgerechnet werden. Es wird ein Server mit anonymem FTP-Download benötigt.

Der Wert hat die Form `host/pfad`. Der Pfad darf Datumsplatzhalter enthalten:

* `$Y`: vierstellige Jahreszahl
* `$D`: dreistelliger Tag im Jahr
* `$y`: zweistellige Jahreszahl

Standard: `gssc.esa.int/cddis/gnss/data/daily/$Y/$D/brdc$D0.$yn.gz`

Enthält ein gespeicherter Wert keinen `$`-Platzhalter, wird er beim Start durch diesen Standard ersetzt.

## Debug level (0=err/1=warn/2=info/3=all;+10=color)

Steuert, wie viel auf der **seriellen** Konsole ausgegeben wird (und bei manchen Werten zusätzliche Hinweise auf dem Display). Logzeilen nutzen vier Stufen: **errors**, **warnings**, **info**, **debug**.

- **0** — nur Fehler
- **1** — Fehler + Warnungen
- **2** — Fehler + Warnungen + Info
- **3** — alles einschließlich Debug

Zu einem der Werte **10** addieren, um **ANSI-Farbpräfixe** auf dem seriellen Log zu aktivieren (Terminal muss Escape-Sequenzen unterstützen). Beispiele: **10** = nur Fehler mit Farbe; **13** = volle Ausführlichkeit mit Farbe.

Einige ältere Codepfade behandeln Debug-Wert 1 an isolierten Stellen noch als „etwas mehr Detail“ (z. B. QRG-Parsing); die Stufen oben sind das Hauptverhalten über den gemeinsamen Logger.

## Maximum number of QRG entries (must be ≤ 50)
Anzahl der Einträge im Reiter „QRG“. Muss ≤ 50 und größer als 0 sein.

## Receiver fixed latitude / Receiver fixed longitude / Receiver fixed altitude
Feste Empfängerposition. Wenn kein GPS vorhanden ist (oder kein Fix vorliegt), wird diese Position verwendet – z. B. für Entfernung/Richtung auf dem Display, für SondeHub (Empfänger auf sondehub.org), für die Startposition der LiveMap usw.

## Button 2/medium press mutes LED/Buzzer (minutes)

Dauer in **Minuten** (Ganzzahl). **0** schaltet das Verhalten aus.

Während des Empfangs blinkt normalerweise die konfigurierte LED. Ist der Wert ungleich null, startet ein **mittlerer Druck** auf **Button 2** (ca. 1,5–4 s) ein Mute-Fenster: **LED-Blinken wird** für diese Minuten **unterdrückt**. Ein **zweiter** mittlerer Druck auf Button 2 beendet das Mute vorzeitig.
