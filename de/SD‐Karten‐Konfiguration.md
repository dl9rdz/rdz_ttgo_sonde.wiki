# SD-Karten-Logger-Konfiguration

## SD card CS / SD card MISO/DI / SD card MOSI/DO / SD card CLK
* Pins der SD-Karte angeben (-1 = SD-Schnittstelle aus)
* Für TTGO LoRa32 v2.1.6 typisch: 13, 2, 15, 14
* Pins nicht anderweitig doppelt belegen (Standard nutzt oft 2 und 14 als Touch-Eingänge)
* Es wird die HSPI-Schnittstelle verwendet (auch für große SPI-TFT-Displays). Mit SPI-TFT dieselben Pins für MISO/MOSI/CLK nutzen (anderer CS). VSPI ist für den LoRa-Chip.

## SD card sync interval [s]
Wie oft ungefähr auf die SD-Karte geschrieben wird. Abwägung zwischen Datenverlust bei Stromausfall/Absturz und SD-Verschleiß.

## SD card naming (0=flat, 1=YYMM folders)
* 0 (flat): eine Datei pro Sonden-Seriennummer unter `/sd/<serial>.csv`
* 1 (YYMM folders): dieselbe Serial-Datei unter `/sd/YYMM/<serial>.csv` (YYMM aus dem Sonden-Zeitstempel)
* Ohne gültige ID immer `/sd/noid.csv`
* Beim ersten Öffnen mit Naming 1 werden vorhandene CSV-Dateien im Root (außer `mypos.csv`) anhand der Änderungszeit in YYMM-Ordner verschoben

## SD card SPI speed (Hz, 0=default, e.g. 4000000, 8000000, 16000000)
SPI-Takt in Hz. 0 = Bibliotheks-Default. Eingebauter Standard: 4000000.

## LittleFS history (0=off, 1=last_rx.csv, 2=last_rx + light tracks lt_*.csv)

Dieses Setting steht im selben Config-Abschnitt, schreibt aber auf den internen Flash (LittleFS), nicht auf die SD-Karte.

* 0: aus
* 1: `/last_rx.csv` (letzte bekannte Positionen der zuletzt empfangenen Sonden, bis zu 8)
* 2: zusätzlich vereinfachte Tracks `/lt_<serial>.csv` (wegen begrenztem Flash nur eine Position alle 2 Minuten oberhalb 2000 m bzw. alle 10 Sekunden darunter; Schreiben auf das Dateisystem gebündelt alle 10 Samples)

SD-Karteninhalt: http://rdzsonde.local/sdfiles.html
