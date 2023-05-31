# Relayboard - Hardware

![Pekaway Relayboard](https://odoo15.pekaway.de/docimages/relayboard/relayboard1.png){ align=center loading=lazy }

## Hardware Facts


DC Input: 8-16V <br>
4x Omron NC/NO Relays <br>
4x Omron NO Relays <br>
4x Water Level Ports <br>
RJ11 Shunt Connector <br>
RJ45 Display Connector <br>
40 Pin Raspberry Header <br>
40 pin Raspberry Zero2 Pads <br>
Wemos d1 footprint connector <br>
DS18B20 Port - with potentiometer pull up  <br>
MCP23017 I2C Controller <br>
2x ADS1115 I2C ADC - Waterlevel & Shunt <br>
RF433mhz Module pin header <br>
I2C JST connector <br>
Multiuart JST Connector <br>
i2c & uart breakouts <br>
Dip Switch - Relay bridge switch <br>





## Supported Raspberrys

We support all Raspberry 4 and the Raspberry Zero2. (You can solder the Zero2 directly to the board to get a extrem reliable connection) 
If you want to use an older Raspberry 3 is these possible we had a special image for that but without some features and no updates. 


## Schematic 


![Schematic](https://odoo15.pekaway.de/docimages/schematics/Relayboard-01.jpg){ align=center loading=lazy }
![Schematic](https://odoo15.pekaway.de/docimages/schematics/Relayboard-02.jpg){ align=center loading=lazy }
![Schematic](https://odoo15.pekaway.de/docimages/schematics/Relayboard-03.jpg){ align=center loading=lazy }
![Schematic](https://odoo15.pekaway.de/docimages/schematics/Relayboard-04.jpg){ align=center loading=lazy }

[Download PDF](https://odoo15.pekaway.de/docimages/schematics/VanPi_Relayboard_V1.pdf){ .md-button }

## 3D Print Data 


## Wemos Support

Our software und system is focused on the raspberry hardware. But we had add also a wemos footprint. So you can use some features als with a wemos esp32/8266. <br>
[see PekawayMOTA](pekawayMOTA.md)

For now we have only the tasmota based firmeware PekaMota for the wemos. <br>

features pekaMota: 

controlling the Relays<br>
reading temperature<br>
reading ads1115 sensor values (waterlevel) <br>


features planed: 
shunt measurement<br>
custom webinterface<br>




 


