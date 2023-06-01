# Relayboard - Hardware

![Pekaway Relayboard](https://github.com/Pekaway/VAN_PI/blob/main/assets/relayboard/relayboard1.png)

## Hardware Facts


DC Input: 8-16V
4x Omron NC/NO Relays
4x Omron NO Relays
4x Water Level Ports
RJ11 Shunt Connector
RJ45 Display Connector
40 Pin Raspberry Header
40 pin Raspberry Zero2 Pads
Wemos d1 footprint connector
DS18B20 Port - with potentiometer pull up
MCP23017 I2C Controller
2x ADS1115 I2C ADC - Waterlevel & Shunt
RF433mhz Module pin header
I2C JST connector
Multiuart JST Connector
i2c & uart breakouts
Dip Switch - Relay bridge switch

## Supported Raspberry Pi

We support all Raspberry Pi 4 and the Raspberry Zero2. (You can solder the Zero2 directly to the board to get a very reliable connection)
If you want to use an older Raspberry Pi 3 it is possible, there is an extra image available, but without some features and no updates.

## Schematic

![Schematic](https://github.com/Pekaway/VAN_PI/blob/main/assets/schematics/Relayboard-01.j.jpg)
![Schematic](https://github.com/Pekaway/VAN_PI/blob/main/assets/schematics/Relayboard-02.jpg)
![Schematic](https://github.com/Pekaway/VAN_PI/blob/main/assets/schematics/Relayboard-03.jpg)
![Schematic](https://github.com/Pekaway/VAN_PI/blob/main/assets/schematics/Relayboard-04.jpg)

[Download PDF](https://github.com/Pekaway/VAN_PI/blob/main/assets/schematics//VanPi_Relayboard_V1.pdf)

## 3D Print Data

You can find our open source 3D printable designs on our <a href="https://www.thingiverse.com/pekaway/designs">thingiverse page</a>.

## Wemos Support

Our software und system is focused on the Raspberry Pi hardware. We also added also a Wemos footprint, so you can use some features with a wemos esp32/8266 too. <br>

([see PekawayMOTA](https://github.com/Pekaway/VAN_PI/wiki/pekawayMOTA))

Features pekawayMota:
- controlling the Relays<br>
- reading temperatures<br>
- reading ads1115 sensor values (waterlevel) <br>

Features planned:
- shunt measurement<br>
- custom webinterface<br>
