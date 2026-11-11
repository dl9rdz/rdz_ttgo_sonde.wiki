# Hardware-Konfiguration

Im Webinterface den Reiter **Config** wählen. Wenn die Autokonfiguration die I/O-Pins nicht richtig setzt, können hier unten Einstellungen angepasst werden (Änderung erfordert Neustart nach dem Speichern):

* Display:
  * Display type (0=OLED/SSD1306, 1=ILI9225, 2=OLED/SH1106, 3=ILI9341, 4=ILI9342, 5=ST7789, 6=ST7796)
  * OLED SDA/TFT SDA und OLED SCL/TFT CLK (sowie OLED RST/TFT RST bei Reset-Leitung) für 0,9"/1,3"-OLEDs
  * Dieselben SDA/CLK/RST-Felder plus TFT CS und TFT RS für SPI-TFTs
  * TFT SPI speed: SPI-Takt für das TFT. Manche Controller (besonders ILI9341) brauchen einen niedrigeren Takt als den Default; siehe [[Supported displays]]
  * Hat der TFT-Anschluss einen „LED“-Pin, diesen an VCC legen
  * OLED: TFT orientation „3“ dreht um 180°; andere Werte „normal“. TFT: 0/1/2/3 in 90°-Schritten. Für Quer- und Hochformat unterschiedliche Screen-Layouts verwenden (siehe Display-Konfiguration).
* Tasten:
  * Bis zu zwei Tasten über Button input port und Button 2 input port (GPIO-Nummer). Vorhandene Board-Taster werden oft automatisch gesetzt. Zusätzliche echte Taster oder ESP32-Touch (Draht am Pin berühren) möglich.
  * Echte Taster zwischen Pin und GND. Interner Pull-up wo möglich (GPIO&lt;33); sonst externer Pull-up nach 3V3.
  * Touch button threshold (0 for calib mode): bei 0 und Neustart erscheint eine Kalibrieranzeige. Schwelle etwa 10–15 unter den Werten ohne Berührung (niedriger = unempfindlicher).
  * Use AXP192 PWR as Button 2: ungleich null nutzt den AXP192-Power-Taster als Button 2 (Autoconfig bei T-Beam 1.0/1.1 und M5 Core2).
* Power control port:
  * GPIO als Ausgang, standardmäßig LOW (128 zur Pinnummer addieren für HIGH). Nützlich für Heltec v2 (GPIO21 schaltet Display-VCC).
* LED output port:
  * GPIO, der beim Empfang blinkt. -1 schaltet die LED aus. Mute über Button 2/medium press mutes LED/Buzzer (minutes) in der allgemeinen Konfiguration.
* GPS:
  * Mit GPS (on-board T-Beam oder extern) berechnet rdzTTGOsonde Entfernung und Peilung. GPS RXD pin (-1 to disable) setzen. Erwartet NMEA (RMC) 9600 8N1. GPS TXD pin (optional, only for GPS reset) meist -1 lassen.
  * Mit gesetztem TXD sendet die Software beim Start „Restore Factory Defaults“ an den GPS-Chip (hilfreich, wenn andere Software die NMEA-Ausgabe geändert hat). Wirkung erst nach Stromzyklus des GPS:
    * TXD setzen und speichern (T-Beam 1.0/1.1 typisch GPIO12)
    * Reset am TTGO, Start abwarten (persistente GPS-Config zurückgesetzt, Laufzeit-Config noch alt)
    * GPS stromlos machen (USB und Akku; ggf. langer Power-Druck). Ein weiterer Reset reicht nicht!
* Battery measurement pin:
  * GPIO für Spannungsteiler-ADC ohne PMU. -1 = aus. Autoconfig TTGO LoRa32 v2.1 oft GPIO 35.
* SX1278-Radio-SPI:
  * SX1278 SS, SX1278 MISO, SX1278 MOSI, SX1278 SCK. Defaults sind die üblichen Board-SPI-Pins. Nur ändern, wenn das Radio anders verdrahtet ist (z. B. M5 Core, CYD).
