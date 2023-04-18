## November 28, 2022 - April 13, 2023

Weather station SD card instability lead to some of this time period not represented in the data log. While 136 days passed, only 126.3 were recorded. 7% of this time period went unrecorded.

---

### Power Usage  
<img width="1281" alt="power_11-28_to_4-13" src="https://user-images.githubusercontent.com/101291273/232900606-185745fb-1811-4786-9e3c-c6e5c1e1b958.png">  
The power plot shows large spikes during daylight hours. The INA219 sensor should be able to differentiate current flow direction, but this seems to not be the case. Power consumption and power input are both reported as positive values. 

</p>
<img width="1262" alt="power_ZOOMED11-28_to_4-13" src="https://user-images.githubusercontent.com/101291273/232900612-1498c42a-8fcc-4460-ae32-8b3730e773fe.png">  
By ignoring the daylight spikes, we get a better representation of the steady state power consumption of the device. The blue plot represents the total power draw, while the orange plot includes the microcontroller and all of the sensors, but not the solar charge controller.

---

### Battery Voltage  
<img width="1280" alt="voltage_temp_11-28_to_4-13" src="https://user-images.githubusercontent.com/101291273/232905523-3305a4a6-47b3-404b-b53f-4d23203b1e10.png">  
Battery performance suffers with lower temperatures. The lowest voltages also correspont to low temperatures in this plot. The battery remained at quite high voltage except a few occasions when temperature was low. It may be worth housing the MCU with the battery in the future, since the MCU's enclosure is typically a few degrees higher than that of the battery.

</p>
<img width="1281" alt="voltage_light_11-28_to_4-13" src="https://user-images.githubusercontent.com/101291273/232900641-e8e3b74c-2e58-4656-a2de-139a5fc1586e.png">  
This plot shows how voltage varies with light level. The battery is charged by solar energy, so this in unsurprising.

---

### Temperatures
<img width="1254" alt="temps_11-28_to_4-13" src="https://user-images.githubusercontent.com/101291273/232900634-1fd8a895-4666-488d-ba14-27f21deb75fb.png">  
The BME280 sensor is protected by a radiation shield so that it hopefully most accurately measures the air temperature. The other sensors are located in a plastic enclosure with either the battery or the electrronics. This is why the BME280 air temperature sensor consistently reads lower than the other two. As we saw from the power consumption plots, the electronics consume about 730mW. Most of this power ends up heating the enclosure, and is why the MCU's temperature remains higher than the battery's. The battery could benefit from this extra heat during cold nights in the winter.

---

### Wind Speed, Relative Humidity, and Barometric Pressure

Note that the anemometer that measures wind speed needs calibration. The weather station's location gets very windy, probably more like 100mph max rather than 15. The wind speed plots should be considered as relative measurements.
<img width="1271" alt="rh_ws_11-28_to_4-13" src="https://user-images.githubusercontent.com/101291273/232900627-7ca138ff-0633-4754-b469-d6efee634aa9.png">  
It may have been useful to see a relationship between wind and humidity, but the humidity sensor was apparently in an error state for the whole time, reading 0% relative humiduty.

</p>
<img width="1279" alt="ws_p_11-28_to_4-13" src="https://user-images.githubusercontent.com/101291273/232900654-0e2c9b44-9a4d-4569-bb52-5b86379eaef6.png">  
