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

<img width="1162" alt="schematic_mcu-sensors" src="https://user-images.githubusercontent.com/101291273/170597206-e77d6904-ad0f-4314-8208-3e1322b65df9.png">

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

The micro SD card itself needs to be formatted FAT32, and in order to be formatted that way, cannot be larger than 32GB.

---

## LM2596 Voltage Regulator
This component is used to step down the 12V battery voltage to 3.3V for the microcontroller and most sensors, and 9V for the anemometer. Supply 12V to the IN+ and IN- pads and measure the OUT+ and OUT- with a voltmeter. Use a small screwdriver to turn the potentiometer screw counterclockwise to lower the output voltage.

<img src="https://user-images.githubusercontent.com/101291273/167704807-0b9c896f-faa9-4262-b265-3c14be82dc3f.JPG" alt="LM2596" height="200"/>

One regulator is required for each output voltage.

---

## INA219 Voltage and Current Sensor Addressing
This component can measure the voltage and current of a circuit, up to ~30V and ~3A. Since it communicates via I2C, it shares data lines with all other I2C devices. In order to change its I2C address to avoid conflicts, or to use more than one INA219 sensor, the A0 and A1 pins can be shorted to other pins on the device. By default, both A0 & A1 are pulled low (GND). The following is a schematic of the relevant components on the INA219 board.
<figure>
<img width="550" alt="ina219_module_schematic" src="https://user-images.githubusercontent.com/101291273/168192815-a94e60cb-1db6-41ba-aed2-fb6b017041eb.png">
<figcaption><br>Taken from <a href="https://www.electroniclinic.com/ina219-current-sensor-with-arduino-circuit-and-code-explained/">this page</a></figcaption>
</figure>
<br>
<br>
From the picture of the actual INA219 board, it is clear that a solder blob can short Vcc to A0, A1, or both.
<br>
<figure>
<img width="350" src="https://user-images.githubusercontent.com/101291273/168191827-21a647a9-cf05-4d6b-8cd8-43118a2c7a6c.JPG" alt="ina219_board">
</figure>
<br>
<br>
This table show the resultant addresses when A0 and A1 are shorted to different combinations of the other pins.
<br>
<figure>
<img width="343" alt="ina219_address_pins_and_slave_addresses" src="https://user-images.githubusercontent.com/101291273/168193123-0fc46bc8-03ea-44a9-839e-8ef42269ec26.png">
<figcaption><br>Taken from the <a href="<img width="343" alt="ina219_address_pins_and_slave_addresses" src="https://user-images.githubusercontent.com/101291273/168193123-0fc46bc8-03ea-44a9-839e-8ef42269ec26.png">INA219 datasheet</a></figcaption>
</figure>