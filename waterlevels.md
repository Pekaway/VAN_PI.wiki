## Water Level Measuring

# Hardware

ADS1115 at adress 0x48 on I2C


## Votronic sensors (capacitve)

directly connected to ads1115 measured 0-2,5v
remove follwing jumpers:

- jp1 - adc2 <br>
- jp2 - adc1 <br>
- jp3 - adc4 <br>
- jp4 - adc3 <br>

[Buy in our Shop](https://pekaway.de/collections/alle-produkte/products/votronic-tankelektrode-15-50k-5545)


## Resistance sensors

3.3v -> Voltage divider with fixed 1k and the sensor value

set follwing jumpers:

- jp1 - adc2 <br>
- jp2 - adc1 <br>
- jp3 - adc4 <br>
- jp4 - adc3 <br>

[Buy in our Shop](https://pekaway.de/collections/alle-produkte/products/van-pi-tankgeber-treibstoff-wasser-0-190-ohm)


## Flow-Sensors
### In Progress…
In the meantime, you can read [this tutorial](https://pekaway.de/blogs/tutorials/flowsensoren-in-van-pi-einbinden-filter-durchfluss-messen?_pos=1&_sid=3d7301791&_ss=r)

 
# Software

To read the values a Python3 script and Bottle webserver is served to transfer the data into Node-RED. Main reason for this is that we can use all cpu cores with it, while Node-RED itself uses only one core for now, as NodeJS is a single-core application.
The measuring is time critical, so we had to care about the cpu usage. Of course you can call this data from other software too, the webserver uses port 8080. Check the "Pekaway Shunt + WaterLevel Python" flow in the Node-RED backend for further details.
The script itself is located at ~/pekaway/ads_py/web1.py (with interpreter python3)

get requests on localhost:8080 <br>
-> gives level1 to level4 ADC values

In Node-RED the ADC values are scaled from 0-100. To configure the scaling we implemted two ways:

*Method 1* -> set ohms <br>
You know the correct ohm values of your sensor. Set it up to each channel. We then calculate then the approximate values (Only works for resistance sensors).

*Method 2* -> full/empty <br>
Works on capacative and resistance sensors

Example:<br>
1. Choose the value you want to set (e.g. level1full), fill up your tank. Press the calibrate button "set full" <br>
2. Choose the value you want to set (e.g. level1empty), empty your tank. Press the calibrate button "set empty"