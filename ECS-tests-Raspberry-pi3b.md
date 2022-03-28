## Battery Life and Temp Logging Tests

the tests were conducting using simpleLogger.py file for 24 hours. first test was checking the battery life. each subsequent test will be data taken for 24 hours. all tests were conducted with a goalzero yeti 150 using lead acid chemistry at 14ah(168wh); tests were conducted inside of a shielded 55gallon drum to protect the pi3b+ and sensor from direct moisture, debris and wind. and placed on a wooden porch. some variation and outliers in the data set are due to me bringing the battery, pi3, and sensor combo inside to switch sensors and start and stop the simple logger program again for each test. 

**battery duration test:**
[battery-duration-dht22.csv](https://github.com/wetfish/ecs/files/8064749/battery-duration-dht22.csv)<p>battery lasted about 40 hours which was much larger than expected, the pi3 and dht22 drew roughly 4.2watts per hour if 168wh/40h = 4.2 </p>


**dht11 sensor 24 hour test:**
[24hour-test-dht11.csv](https://github.com/wetfish/ecs/files/8075767/24hour-test-dht11.csv) 

<p>battery was unable to run hdmi display so the 5v usb battery output was turned off, resulting in a hard shutdown for the pi3 and dht11. no noticeable damage. the hdmi display not running after being replugged in maybe due to a configuration in boot settings </p>
dht11 1 min sample rate

[24hour-dht11-1minSamplerate.csv](https://github.com/wetfish/ecs/files/8310788/24hour-dht11-1minSamplerate.csv)
![dht11-24hour-test1min](https://user-images.githubusercontent.com/13123926/160057082-4030d057-1dae-4ffd-bcf6-f03231752f91.png)



**dht22 sensor 24 hour test:**
[24hour-dht22-test.csv](https://github.com/wetfish/ecs/files/8168610/24hour-dht22-test.csv)
<p>went with minimal problems, board received some water but data was ok.</p>

dht22 sensor 1minSamplerate 
[24hourTest-dht22-1minSampleRate.csv](https://github.com/wetfish/ecs/files/8308311/24hourTest-dht22-1minSampleRate.csv)
![dht22-24hourtest1min](https://user-images.githubusercontent.com/13123926/160057113-283ed686-b1a0-4665-9406-7c5ebcf7facb.png)



<p>same sensor same amount of time, sampling at 1 minute intervals, 2 hours of data cut off for an unknown reason, will need to be repeated with hdmi cord settings set up to detect screen plugin</p>

**ds18b20 sensor 24 hour test:**
[24hour-test-ds18b20.csv](https://github.com/wetfish/ecs/files/8139012/24hour-test-ds18b20.csv)
<p>several difficulties in taking the test but the temperature sensor when wired properly and when the settings on the pi are configured properly work well. </p>

ds18b20 24hour test 1min sample rate

[24hour-ds18b20-1minSamplerate.csv](https://github.com/wetfish/ecs/files/8322892/24hour-ds18b20-1minSamplerate.csv)

![ds18b20-24hourtest1min](https://user-images.githubusercontent.com/13123926/160057151-bf22bd6e-9b5b-4fb1-a13d-f2a7c2e30270.png)

verified the boot times in journalctl for the pi which confirms there is some sort of bug or python failure that happens within 24 hours in the code. boot times are 24 hours apart while the minute sample rate cuts short 3 hours.

***

## Power Consumption Tests

Tests were done using an AT34 USB Power Meter, Raspberry Pi 3B, and DHT11 sensor. Raspberry Pi was connected to wifi network, but no USB or HDMI devices connected. Each set of conditions was run for an hour to find cumulative power consumption over that hour.

- Rpi running logger at 700Mhz clock speed: 1487mWh => 1.49W
- Rpi idling at 700Mhz clock speed: 1475mWh => 1.48W
- Rpi running logger at 100Mhz clock speed: 1458mWh => 1.46W
- Rpi idling at 100Mhz clock speed: 1465mWh => 1.47W
- Arduino Uno (16Mhz) running logger: 265mWh => .265W

Very small variations in power usage recorded. It seems like it will be difficult to reduce the power usage by a meaningful amount using clock speed or sensorlogger code optimization. 
To get more precise and timely results, a custom power meter can be constructed to log data.
