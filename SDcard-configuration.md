CS, MISO, MOSI, CLK
* Specify the pins where the SD card is connected (set to -1 to disable SD card interface)
* For the popular TTGO LoRa32 v2.1.6, the values are 13, 2, 15, 14
* Make sure to not re-use the pins otherwise (default config uses pins 2 and 14 as touch input pins)
* The code uses the HSPI interface (that is also used for the large SPI TFT displays). If you are using such a display, you have to use the same pins (for MISO, MOSI, CLK) as for the TFT display (and a different CS pin). The VSPI interface is used for the LoRa chip.

Sync interval: How often is data actually written to SD card (approximately). Tradeoff between data loss in case of power outage/crash and SD card wear.

SD card naming (0=flat, 1=YYMM folders):
* 0 (flat): one file per sonde serial at `/sd/<serial>.csv`.
* 1 (YYMM folders): the same serial file, under a month folder `/sd/YYMM/<serial>.csv` (YYMM from the sonde timestamp).
* A sonde with no valid id is always written to `/sd/noid.csv`.
* The first time the card is opened with naming set to 1, existing CSV files in the root (except `mypos.csv`) are moved into YYMM folders based on each file's modification time.

SD card SPI speed (Hz, 0=default, e.g. 4000000, 8000000, 16000000): SPI clock in Hz. 0 uses the library default. The built-in default is 4000000.

### LittleFS history (0=off, 1=last_rx.csv, 2=last_rx + light tracks lt_*.csv)

This setting is about logging sonde data to the internal flash filesystem, not the SD card.

* 0: off
* 1: write `/last_rx.csv` (This file stores the last known positions of the last 8 sondes received)
* 2: also write light tracks `/lt_<serial>.csv` (This file stores simplified tracks: due to space
limitations on the internal flash, only one position per 2 minutes (above 2000m)/per 10 seconds (below)
is samples.  To minimize flash wear, samples are written to file system every 10 samples.

You can acccess the sd card content at http://rdzsonde.local/sdfiles.html
