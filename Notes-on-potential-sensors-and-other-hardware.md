### Temperature sensors
- [DHT11’s](https://www.mouser.com/datasheet/2/758/DHT11-Technical-Data-Sheet-Translated-Version-1143054.pdf) range, accuracy, and resolution seem insufficient
- [DHT22](https://www.sparkfun.com/datasheets/Sensors/Temperature/DHT22.pdf) looks good, and also has humidity sensor integrated
- [DS18B20](https://datasheets.maximintegrated.com/en/ds/DS18B20.pdf) also good, comes in waterproof casing, but no humidity
- [Comparison of these, plus a few other sensors](https://randomnerdtutorials.com/dht11-vs-dht22-vs-lm35-vs-ds18b20-vs-bme280-vs-bmp180/)
- [SHT30](https://docs.wemos.cc/en/latest/_static/files/sht30-dis_datasheet.pdf) (T&H) comes in weather resistant casing, and has decent specs and uses I2C


### Pressure sensors
- BMx280 looks good, has humidity and temp sensor also. But temp will read 1-2C higher bc of self heating. Uses i2c.
- DPS310 only provides pressure reading, so good to combo with T/H sensors. Uses i2c.

### ADC chip (rpi has no Analog to Digital Conversion, so there are chips that do that)
- ADS1015 - 12bit resolution, I2C, 4 analog inputs - can be used in lieu of arduino for combining inputs

### Wind speed
- Adafruit anemometer - needs higher voltage than the rest of the stuff ~ 9V - maybe use boost converter, will need ADC to read
    
### UV index
- GUVA-S12SD - covers most of UVA and UVB (230-370nm), but needs ADC
- LTR390 - narrower spectral range (300-350nm), but has integrated ADC and uses I2C

### Visible light
- photodiode/photoresistor - very cheap, but require voltage divider circuit and ADC
- Veml7700 - converts to lux, uses I2C

### PIR (animal/motion sensor)
- Adafruit PIR sensor - uses 5v, output is 3.3v HIGH/LOW
