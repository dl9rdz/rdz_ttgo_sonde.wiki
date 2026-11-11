# Empfängerkalibrierung und Bandbreitenkonfiguration

## Kalibrierung

Beim Empfang einer RS41 (versuchshalber auch M10/M20) ermittelt der RX-Chip automatisch den Frequenzfehler; er wird auf dem Display angezeigt. Bei anderen Sondentypen wird ebenfalls ein Wert gezeigt, der aber ungenauer sein kann, weil nur RS41 die AFC-Funktion des Chips direkt nutzt. Zur Kalibrierung möglichst eine RS41 verwenden.

Zeigt das Display einen deutlichen Frequenzfehler (besonders wenn mehrere Sonden ähnlich abweichen), stimmt der lokale Oszillator nicht. Dann unter RX frequency offset (Hz) einen Korrekturwert in Hz eintragen. Beispiel: Anzeige „-2.5k“ → „-2500“ als Offset.

## Bandbreite

Im Reiter Config lässt sich der Empfangs-Bandpassfilter einstellen. Für RS41 gibt es zwei Werte: RS41 AGC bandwidth und RS41 RX bandwidth (beide in Hz).

Dasselbe AGC-/RX-Paar gibt es für weitere Sondenfamilien:

* DFM AGC bandwidth / DFM RX bandwidth
* M10/M20 AGC bandwidth / M10/M20 RX bandwidth
* MP3H AGC bandwidth / MP3H RX bandwidth

RS92 unterscheidet sich etwas:

* RS92 RX (and AGC) bandwidth: ein Wert für RX- und AGC-Bandbreite
* RS92 2D fix default altitude: angenommene Höhe in Metern bei nur 2D-Fix (Standard 480)

Grundprinzip des RX-Chips (SX127x):
- Solange kein Signal empfangen wird, gilt AGCBW. Nach Präambel-Erkennung wird die Verstärkung angepasst, der Frequenzfehler gemessen (angezeigter Offset) und die Frequenz korrigiert.
- Während des folgenden Datenpakets gilt RXBW.
RXBW sollte zur HF-Bandbreite der Sonde passen. AGCBW sollte RXBW plus dem maximalen Frequenzfehler sein, für den noch decodiert werden soll. (SX127x: „The sum of the frequency offset and the 20 dB signal bandwidth must be lower than the base band filter bandwidth“)

Nur bestimmte diskrete Werte (Hz) werden unterstützt. Zu niedrige (&lt;2600) oder zu große (&gt;250000) Werte werden ignoriert (Meldung nur auf der seriellen Konsole). Andere Werte werden auf den nächsten unterstützten Wert **aufgerundet**: 2600, 3100, 3900, 5200, 6300, 7800, 10400, 12500, 15600, 20800, 25000 usw.

Frühere Defaults: AGCBW 25000, RXBW 12500. Kleinere Bandbreite erhöht die Empfindlichkeit (etwa halbierte Bandbreite ≈ 3 dB). Änderungen im Config-Reiter werden erst nach einem Frequenzwechsel aktiv.

Die automatische Frequenzmessung und -korrektur funktioniert gut vor allem bei RS41. RS92 und M10 haben keine vom SX1278 direkt unterstützte Präambel; dort ist eine manuelle Offset-Korrektur (mit RS41 gemessen) für gute Empfindlichkeit wichtig.
