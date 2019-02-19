**NEOMON** (**Neonate Monitor**) is an ESP8266 and MAX30100 powered open source wearable-ready device. Its primary usage is to monitor newborn vital signs namely Heartbeat (BPM), SpO2 (Blood Oxygen Saturation) and also Body Temperature (°C/°F). These vital signs are the first line in pneumonia diagnosis and treatment in newborn babies.

Being an open source project, NEOMON is designed to be easy reproduce-able by anyone interested. Use cases are primarily targeted for poor, hard-to-reach communities and by low-skilled care providers. i.e Conflict Zone, War-torn countries. Its Bill of Materials (BOM) are also has to be kept reasonable (MYR100 @ USD$24).

## Resources
### Hardware
* [Main Unit - Wemos D1 Mini](https://wiki.wemos.cc/products:d1:d1_mini)
* [IR Sensor - MAX30100](https://www.maximintegrated.com/en/products/analog/sensors-and-sensor-interface/MAX30100.html)
* [Temperature Sensor - 10k NPN Thermistor](http://www.lisha.ufsc.br/teaching/esl/exercises/tempcontrol.html)
* [Button - Push-pull](https://en.wikipedia.org/wiki/Push-button)
* [Display - ST7920 Graphic LCD](http://www.lcd-module.de/eng/pdf/zubehoer/st7920_chinese.pdf)
* [LiPo Charger Board TP4056](https://www.aliexpress.com/item/5-pcs-Micro-USB-1A-Lithium-Battery-Charging-Board-Charger-Module-With-Protection/32402345380.html?spm=a2g0s.9042311.0.0.XWdevW)
* [DC Step Up Board 3V - 5V](https://www.aliexpress.com/item/DC-DC-Boost-Module-Booster-Circuit-Board-3V-to-5V-1A-Highest-Efficiency-96/32260769487.html?spm=a2g0s.9042311.0.0.XWdevW)
* [Wiring Schematics](https://github.com/nurfaizfoat/neomon-opensource-oxymetry/wiki/Wiring-Schematics)

### Software
* [Main Sketch Files](https://github.com/nurfaizfoat/neomon-opensource-oxymetry/blob/master/Software/neomon_build.ino)
* [Display Library - u8g2lib by oliver](https://github.com/olikraus/u8g2)
* [Epoch Time Library - NTPClient by Fabrice Weinberg](https://github.com/arduino-libraries/NTPClient)
* [Main MCU Library - ESP8266 Esspresif](https://github.com/esp8266)
* [IR Sensor Library - MAX30100 by OXullo Intersecans](https://github.com/oxullo/Arduino-MAX30100)

### Bill of Materials (BOM)
ESP8266 Wemos D1 Mini - USD$4.00  
ST7920 GLCD Display - USD$5.00  
Logic Shifter - USD$0.40  
MAXIM MAX30100 IR Sensor - USD$7.00  
1200mAh LiPo Battery - USD$7.00  
SPDT Momentary Switch - USD$0.10  
5V Step Up DC Booster 0 USD$1.00  
USB LiPo Battery Charger USD$0.10  
#### TOTAL USD$24.60 (MYR103.00)

### Casing/Enclosure

* [Work in Progress]()