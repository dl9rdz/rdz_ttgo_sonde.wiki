# Spektrum-Anzeige-Konfiguration

## Show spectrum on start (-1=no, 0=forever, >0=time [sec])
Bei einem Wert ≥ 0 wird nach dem Neustart der Spektrum-Modus gestartet (sonst der Scan-Modus).

Bei einem Wert > 0 bleibt die Spektrumanzeige nur so viele Sekunden aktiv und wechselt dann automatisch in den Scan-Modus.

Wert -1 deaktiviert die Spektrumanzeige.

## Start frequency (MHz, default 400)
Startfrequenz in MHz, üblicherweise 400 MHz.

## Bandwidth (kHz)
Konfigurationswert für RXBW während der Spektrumaufnahme (noch mit Vorbehalt; möglicherweise sollte auch AGCBW gesetzt werden).

## Spectrum MHz marker
Zeigt MHz-Werte (Anfang, Ende) im Spektrum-Modus auf dem Display.

## Spectrum noisefloor
RSSI-Wert am unteren Rand der Anzeige.
