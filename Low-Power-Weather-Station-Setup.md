# Low Power Weather Station

## Components
- ESP8266 NodeMCU dev board
- ADS1115 4 channel analog to digital converter
- BME280 temperature, humidity, and pressure sensor
- DS18B20 waterproof temperature sensor
- PT334-6C 5mm phototransistor
- LM2596 buck converter
- Renogy Wanderer 10A charge controller
- 12V 7.2Ah AGM lead acid battery
- 12V 10W solar panel

---

## Circuit Schematics


*The following is the basic circuit schematic for the microcontroller and sensors.* 
<img width="1162" alt="schematic_mcu-sensors" src="https://user-images.githubusercontent.com/101291273/167522504-31dd5b7d-acbe-428b-adf4-e2393c773a6d.png">

All sensors and the MCU can be powered by the NodeMCU's USB, except the anemometer, which requires higher voltage. This can be useful for testing. Additional I2C devices can be added by connecting their SDA and SCL lines to the existing ones (brown wires in the schematic). Additional DS18B20 temperature sensors can be added by connecting its OneWire data line to that of the others (green wire in the schematic).

---

*This is the schematic for the weather station's power.* 
<img width="934" alt="schematic-power" src="https://user-images.githubusercontent.com/101291273/167522612-8b91bf9e-98fa-4ace-93d4-02bf77859bb4.png">

NOTE: please connect battery to charge controller before solar panel. When connecting or disconnecting solar panel, cover its PV cells.

---

## Charge Controller Configuration
The Renogy charge controller requires some configuration. By default, the load only receives power when the solar panel is not generating power (useful for solar powered lighting). We want the load to always get power from the battery. Pages 14-15 in the charge controller's [manual](https://www.renogy.com/template/files/Manuals/RNG-CTRL-WND10%20Manual_V1%EF%BC%8E0_20181130.pdf) describe how to change this setting. 


`Press "SELECT" until the load screen is shown.`

`Hold "ENTER" until you see a flashing number.`

`Press "SELECT" to cycle through mode numbers until you reach "17".`

`Press "ENTER" to confirm this choice.`

---



## Micro SD Card Reader
A micro SD to SD card adapter can be used to interface with the NodeMCU via SPI. The pins on the back of the uSD adapter take solder very easily, so header pins or wires can be soldered directly to the adapter. 

The pinout is as follows:

<img src="https://user-images.githubusercontent.com/101291273/167525641-2a196d4e-7bd2-4a8b-ae71-d9d170147677.JPG" alt="uSDadapter" width="200"/>

The micro SD card itself just needs to formatted in FAT32.

---

## LM2596 Voltage Regulator
This component is used to step down the 12V battery voltage to 3.3V for the microcontroller and most sensors, and 9V for the anemometer. Supply 12V to the IN+ and IN- pads and measure the OUT+ and OUT- with a voltmeter. Use a small screwdriver to turn the potentiometer screw counterclockwise to lower the output voltage.

<img src="https://user-images.githubusercontent.com/101291273/167704807-0b9c896f-faa9-4262-b265-3c14be82dc3f.JPG" alt="LM2596" height="200"/>

One regulator is required for each output voltage.