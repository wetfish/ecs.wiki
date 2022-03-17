### Low power Development Boards
- raspberry pi zero w -if collecting sensor data, this board would use less power and work with the current ecs code, or require minimal modification.
- [esp32](http://esp32.net) most powerful board has wifi, could program for a lot of functionality but may be overkill with 4mb of flash
- [arduino mkr1000](https://store-usa.arduino.cc/collections/iot/products/arduino-mkr1000-wifi-with-headers-mounted) middle of the road for storage and powerusage
- [arduino nano iot](https://store-usa.arduino.cc/collections/iot/products/arduino-nano-33-iot) has 256k flash storage, and slow clock but is the lowest power consumption.
- [ARDUINO UNO WiFi REV2](https://store-usa.arduino.cc/collections/iot/products/arduino-uno-wifi-rev2) same storage capacity as the uno but with wifi

***

### Temperature sensors
- [DHT11’s](https://www.mouser.com/datasheet/2/758/DHT11-Technical-Data-Sheet-Translated-Version-1143054.pdf) range, accuracy, and resolution seem insufficient
- [DHT22](https://www.sparkfun.com/datasheets/Sensors/Temperature/DHT22.pdf) looks good, and also has humidity sensor integrated
- [DS18B20](https://datasheets.maximintegrated.com/en/ds/DS18B20.pdf) also good, comes in waterproof casing, but no humidity
- [Comparison of these, plus a few other sensors](https://randomnerdtutorials.com/dht11-vs-dht22-vs-lm35-vs-ds18b20-vs-bme280-vs-bmp180/)
- [SHT30](https://docs.wemos.cc/en/latest/_static/files/sht30-dis_datasheet.pdf) (T&H) comes in weather resistant casing, and has decent specs and uses I2C


### Pressure sensors
- BMx280 ([BME280](https://cdn-shop.adafruit.com/datasheets/BST-BME280_DS001-10.pdf), [BMP280](https://cdn-shop.adafruit.com/datasheets/BST-BMP280-DS001-11.pdf)) looks good, has humidity and temp sensor also. But temp will read 1-2C higher bc of self heating. Uses i2c.
- [DPS310](https://www.infineon.com/dgdl/Infineon-DPS310-DS-v01_00-EN.pdf?fileId=5546d462576f34750157750826c42242) only provides temp and pressure reading. Uses i2c.

### ADC chip (rpi has no Analog to Digital Conversion, so there are chips that do that)
- [ADS1015](https://www.ti.com/product/ADS1015) - 12bit resolution, I2C, 4 analog inputs - can be used in lieu of arduino for combining inputs

### Wind speed
- [Adafruit anemometer](https://www.adafruit.com/product/1733#technical-details) - needs higher voltage than the rest of the stuff ~ 9V - maybe use boost converter, will need ADC to read
    
### UV index
- [GUVA-S12SD](https://cdn-shop.adafruit.com/datasheets/1918guva.pdf) - covers most of UVA and UVB (230-370nm), but needs ADC
- [LTR390](https://optoelectronics.liteon.com/upload/download/DS86-2015-0004/LTR-390UV_Final_%20DS_V1%201.pdf) - narrower spectral range (300-350nm), but has integrated ADC and uses I2C

### Visible light
- [phototransistor](https://cdn-shop.adafruit.com/product-files/2831/HW5P-1_2015__1_.pdf)/[photoresistor](http://yourduino.com/docs/Photoresistor-5516-datasheet.pdf) - very cheap, but require voltage divider circuit and ADC
- [Veml7700](https://www.vishay.com/docs/84286/veml7700.pdf) - converts to lux, uses I2C

### PIR (animal/motion sensor)
- [Adafruit PIR sensor](https://www.adafruit.com/product/189) - uses 5v, output is 3.3v HIGH/LOW

***

### Solar Panel Sizing

Each additional sensor should increase power consumption, but optimizations in hw and sw should lower it. We should test more extensively for a better estimate of power requirements.
- Assuming solar panels rated at STC, with irradiance = 1000 W/m^2
- [Irradiation](https://globalsolaratlas.info/map?c=40.519019,-105.218811,11&s=40.571197,-105.067749&m=site) at spot near Fort Collins, CO is about 5.5 kWh/m^2/day, so irradiance of 229.1 W/m^2 on average.
- Using estimate of 4.2W from [ECS tests](https://github.com/wetfish/ecs/wiki/ECS-tests-Raspberry-pi3b) & assuming 30% system losses
- `4.2W / (1-.3) / (229.1W/m^2 / 1000W/m^2) = 26.19 W`
- The panel should be rated at least 26.19W
- [30W Solar Panel with 12V charge controller](https://www.amazon.com/Apowery-Monocrystalline-Maintainer-Controller-Extension/dp/B097J9RXX3/ref=sr_1_4?keywords=30%2Bwatt%2Bsolar%2Bpanel&qid=1647471369&sr=8-4&th=1) - charge controller meant for 12V lead-acid battery, ~14.5% oversized
- [50W Goal Zero Solar Panel](https://www.goalzero.com/shop/solar-panels/boulder-50-solar-panel/) - interfaces nicely with Goalzero Yeti battery, ~90.9% oversized