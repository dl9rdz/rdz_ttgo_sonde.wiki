# SondeHub-Frequenzimport

Die QRG-Tabelle kann automatisch mit Informationen von SondeHub aktualisiert werden.
Voraussetzung: feste Empfängerposition (Allgemeine Konfiguration) oder gültiger GPS-Fix.
Außerdem braucht die QRG-Tabelle freie Slots. Ein Slot gilt als frei, wenn der Launchsite-Kommentar leer ist oder nur ein Leerzeichen enthält. Eine bestehende Frequenz, deren Launchsite leer ist, ein Leerzeichen ist oder mit `@` beginnt, kann vom Importer aktualisiert werden.

## SondeHub frequency import active (0=disabled, 1=active)
0=deaktiviert, 1=aktiv

## Import frequency (minutes, ≥ 5)
Intervall in Minuten, wie oft SondeHub abgefragt wird. Werte unter 5 werden auf 5 angehoben.

## Import maximum distance (km, ≤ 700)
Maximaldistanz für die SondeHub-Abfrage. Werte über 700 werden auf 700 begrenzt. 0 wird durch den Standard 150 km ersetzt.

## Import maximum age (hours, ≤ 48)
Maximales Alter der Daten in der Abfrage. Werte über 48 werden auf 48 Stunden begrenzt. 0 wird durch den Standard 2 Stunden ersetzt.
