# OLED/TFT-Display-Konfiguration

## Screen config (0=automatic; 1-5=predefined; other=custom)
Wählt die Layout-Datei (Wert X → Datei `screensX.txt`).

Wert 0 wählt automatisch (meist die gewünschte Einstellung) anhand anderer Parameter:
* Display type OLED (SSD1306 oder SH1106): screens1.txt
* Display type ILI9225: TFT orientation 1 oder 3 (Querformat): screens2.txt, sonst (Hochformat) screens3.txt
* Display type ILI9341, ILI9342 oder ST7789: TFT orientation 1 oder 3 (Querformat): screens4.txt, sonst (Hochformat) screens5.txt

ST7796 ist in dieser automatischen Auswahl nicht enthalten. Bei Screen config 0 fällt es derzeit auf screens1.txt (OLED-Layout) zurück. Bis das bestätigt ist, besser eine passende screens-Datei manuell wählen.

Die gewählte screens-Datei muss zur Hardware passen.
Eigene Layout-Dateien können erstellt, hochgeladen und hier ausgewählt werden.

(Ein Wechsel der Screen config erfordert vermutlich einen Neustart.)

## Display screens (scan, default, ...)
Legt fest, welche Screens aus der Layout-Datei verwendet werden. Links werden alle Einträge aus screens#.txt angezeigt. Eine Liste von Nummern eingeben: die erste sollte ein „Scan“-Layout sein; danach Screens, die per Taster durchgeschaltet werden.

## Display saver (0=never/1=always/2=ifnorx [+10*n: after n sec.])
Steuert, wann das Display abgeschaltet (leer) wird.

* 0: nie abschalten
* Einerstelle 1: auch während Empfang abschalten
* Einerstelle 2: nur abschalten, wenn nichts empfangen wird
* `10*n` addieren für ca. n Sekunden Verzögerung (Beispiel: 52 schaltet nach etwa 5 s ohne Empfang ab)

## OLED contrast (-1=use default; 0..255=set contrast)
* -1: Werkskontrast belassen
* 0..255: OLED-Kontrast setzen

Gilt für OLED-Displays, nicht als TFT-Helligkeit.

## No-RX-timeout in seconds (-1=disabled)
Bei -1 bleibt eine Decoder-Anzeige dauerhaft aktiv, auch ohne Signal. Jeder andere Wert X löst nach X Sekunden ohne Empfang die No-RX-Aktion aus (im Standard-Screen typischerweise Aktion „0“ → zurück in den Scan-Modus).

Technisch wird jeder Buchstabe „N“ in screens#.txt beim Einlesen durch den No-RX-Timeout-Wert ersetzt. Änderungen wirken daher erst, wenn die Datei erneut gelesen wird (z. B. nach Reset).

## TFT orientation (0/1/2/3), OLED flip: 3
Dreht das TFT-Display (0=Hochformat, 1=Querformat, 2=Hochformat 180°, 3=Querformat 180°).
Beim OLED bedeuten 0,1,2 „normal“, 3 „180° gedreht“. 90°-Drehung wird beim OLED nicht unterstützt.
