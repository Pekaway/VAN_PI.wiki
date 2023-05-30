# Mosfetboard - "Dimmy"


Seven channel mosfet board based on d4184 mosfet - 6x5a 1x15a continuous 

You can connect dimmable lights, pwm controlled devices like fans and DS18B20 temperature sensors to the board. They will be availible to the system via MQTT. 
It is controlled with a Wemos D1 Mini (ESP8266) and the preconfigured [pekawayMOTA firmware](mosfetboard.md#firmware-pekawaymota).

## Hardware

![Schematic](https://pekaway.de/docimages/schematics/7_channel_mosfet_module-01.jpg){ align=center loading=lazy }
![Schematic](https://pekaway.de/docimages/schematics/7_channel_mosfet_module-02.jpg){ align=center loading=lazy }
![Schematic](https://pekaway.de/docimages/schematics/7_channel_mosfet_module-03.jpg){ align=center loading=lazy }
![Schematic](https://pekaway.de/docimages/schematics/7_channel_mosfet_module-04.jpg){ align=center loading=lazy }

[Download PDF](https://pekaway.de/docimages/schematics/mosfet_schematics.pdf){ .md-button }

## Usages example

Control LED spotlights and one fan/blower.
![Schematic](https://pekaway.de/docimages/example/mosfet.jpg){ align=center loading=lazy }

## Fusing example 

Fuse the board with max 30a. That means you can use max. 30a current on all channels combined (4mm2/AWG11 recommended). 
Usually the wire cross-section on the ouput is reduced, so it is important to fuse these wires with exta fuses (channel 1-6 with 5a and channel 7 with 20a).


## Firmware pekawayMOTA

We compiled a custom version of [Tasmota.io](https://tasmota.github.io/docs){ target="_blank" }, to add the support for the PCA9685 PWM Controller.

You can flash the firmware with the onboard flasher using the VanPi system or you can use our Webinstaller. 
More: <br>
[see PekawayMOTA](pekawayMOTA.md)

Alternatively you can download the firmware here:<br>
[Download ZIP](https://pekaway.de/docimages/rj45adapter/rj45_serial_power_adapter.zip){ .md-button }