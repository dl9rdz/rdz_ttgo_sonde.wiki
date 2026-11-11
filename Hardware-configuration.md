
On the web interface, select the **Config** tab. If autoconfiguration does not select the right I/O pins automatically, you can adjust some hardware settings here (at the bottom of the page; changing these settings require restarting the board after saving the configuration):

* Display: 
  * Display type (0=OLED/SSD1306, 1=ILI9225, 2=OLED/SH1106, 3=ILI9341, 4=ILI9342, 5=ST7789, 6=ST7796)
  * Configure OLED SDA/TFT SDA and OLED SCL/TFT CLK (and also OLED RST/TFT RST if a reset line is connected to your display) for the 0.9"/1.3" OLED displays
  * Configure OLED SDA/TFT SDA, OLED SCL/TFT CLK, OLED RST/TFT RST, TFT CS and TFT RS for SPI-based TFT displays
  * TFT SPI speed: SPI clock used for the TFT. Some controllers (especially ILI9341) need a lower speed than the default; see [[Supported displays]] for practical guidance.
  * If your TFT display connector has a "LED" pin, connect it to VCC
  * For the OLED display, setting TFT orientation to "3" will flip the display by 180° (upside down); all other values correspond to "normal" mode. For the TFT display, you can use 0/1/2/3 to rotate the display in 90° steps.  Note that you should use different screen layouts for landscape and portrait mode (see software config).
* Buttons:
  * Up to two buttons are supported via Button input port and Button 2 input port; enter the GPIO number of the pins. If your supported board comes with a physical button, this button is automatically configured. You can add additional buttons, either "real" buttons, or use the touch button mode of ESP32 (in which you just connect a piece of wire to a pin and then just touch that pin).
  * For real buttons, you need to connect the button between pin and GND. The internal pull-up resistor of the ESP32 is activated where supported by hardware (i.e., for GPIO<33). For other input pins, you need to manually connect a pull-up resistor between pin and 3V3.
  * Touch button threshold (0 for calib mode): you might have to change the threshold value. If you set threshold to 0 and reboot your board, a calibration display is shown. Set the threshold to about 10-15 below the values shown on the calibration display without touching the input pins (lower value=less sensitive; higher value=more sensitive)
  * Use AXP192 PWR as Button 2: set to a non-zero value to use the AXP192 power button as button 2 (T-Beam 1.0/1.1 and M5 Core2 autoconfig set this).
* Power control port:
  * Configured GPIO pin will be configured as output and driven LOW (add 128 to pin number for HIGH). Useful for Heltec v2 boards that use GPIO21 to switch the display's VCC on.
* LED output port:
  * GPIO blinked while a sonde is being received. Set to -1 to disable the LED.
    You can mute the LED Button 2/medium press (see General configuration).
* GPS:
  * If you have a GPS receiver on your board (on-board for a T-Beam, or external), rdzTTGOsonde can calculate distance and bearing from your current position to the received sonde. Configure GPS RXD pin (-1 to disable). The software expects NMEA data (RMC records) at 9600 baud, 8N1. Usually, the software is not sending data to the GPS board, so you can leave GPS TXD pin (optional, only for GPS reset) at -1. 
  * If you configure the TXD pin, then on startup the software will send a "Restore Factory Defaults" command to the GPS chip in startup. This may help if other software changed the GPS chip configuration to not sending NMEA data on the serial port with 9600 baud. (The factory defaults will be used only after the next power cycling of the GPS chip!). Detailed instructions:
    * Set TXD pin in config and save (should be GPIO12 for T-Beam 1.0/1.1)
    * Press Reset button and let the TTGO start up (now the persistent config of the GPS chip is reset to factory results, but the GPS is still using its non-persistent configuration)
    * Restart the GPS chip by removing the power (USB cable and 18650 battery; maybe a "long" press on power button is also good enough). Another Reset is not sufficient!
* Battery measurement pin:
  * GPIO for a resistor-divider battery ADC reading when the board has no PMU. Set to -1 to disable. Autoconfig for TTGO LoRa32 v2.1 typically uses GPIO 35.
* SX1278 radio SPI pins:
  * SX1278 SS, SX1278 MISO, SX1278 MOSI, SX1278 SCK. Defaults are the board SPI pins used by typical TTGO LoRa boards. Change them only when the radio is wired differently (for example M5 Core or CYD boards).
