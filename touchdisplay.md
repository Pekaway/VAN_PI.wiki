# Basic

The Pekaway-Display is based on a Nextion Display with a customized firmware (closed source). It connects via a serial connection to the system. For this we have 
developed a PCB to put the signal and power through an ethernet cable, so we only have to use a single cable for power and signal. The PCB Schematic is open source and can also be used for other serial devices. For example you can connect a GPS-module 
with it. It's basically a kind of PoE (Power over Ethernet) but in a simple 12v version. You have to be careful though: ==The RJ45 display port is connected to Vin, do not connect it to a normal ethernet device. Only use it with our PCB schematic!==

## Connection and Protocol V0.1

The serial connection is set in the Init-Flow of Node-Red.  
Connection type 8N1  BAUD:38400  
RPI GPIO TXD (GPIO 14) and 10, RXD (GPIO 15)  
dev/ttyS0


The communication is started by the display. The Display sends a commandframe with a type information on the first byte and a specific information on the second byte.
We are using the 'Protocol Reparse Mode'. This makes everything a bit complex but atthis point we can implement these protocols with feedback control.  

Typeframes: [byte0]
pageload AA
button pressed BB
slider value CC 

This commandframe is send every 500ms until the VanPi systems sends a specific answer. The commandframe is send on pageload or when a button is pressed. After 5s without an answer the display shows "connection timeout" and stops resending the command. 


Pageload AA : <br>
Menu AA 01 <br>
Battery AA 02 <br>
Switch AA 03 <br>
Slider AA 04 <br>
WifiSwitch AA 05 <br>
Water AA 06  <br> 
Autoterm AA 07 <br>
ChinaHEater AA 08 <br>
LF BROS AA 09 <br>
Webasto AA 0A <br>
BMS AA 11 <br>
Victron AA 0C <br>
UserData AA 0D <br>
WPA Settings AA 0E <br>

button pressed BB:

Switch 1-10 <br>
BB 01 - BB 0A <br>
WifiSwitch 1-4 <br>
BB 0B - BB 0E <br>
WifiSwitch 5-8 <br>
BB 4B - BB 4E <br>
Heater start BB 11 <br>
Heater Stop BB 12 <br>
LF Bros Start BB 13 <br>
LF Bros Stop BB 14  <br>
LF Bros minus BB 15 <br>
LF Bros plus BB 16 <br>
Autoterm Powermode BB 17 <br>
Autoterm Tempmode BB 18 <br>
Reboot BB 19 <br>
shutdown BB 1A <br>
APmode BB 1B <br>

Slider value: 
Slider 1 Byte CC 2 Byte Slidernumber 3-6 Byte Slidervalue <br>
Slider 1-8 <br>
CC01-CC08 <br> 
settemp Slider CC 09 <br>
Autoterm Power Slider CC 0A <br>


Display Answer: 

Complete-Page-Information Frame <br>
Byte 1 Page <br>
Byte 2 FF <br>
from Byte 3 values as a string buffer "/" seperated <br>

Button-Ok Frame <br>
Byte 1 Button <br>
Byte 2 BF <br>
Byte 3 00 <br>
Byte 4 00 <br>


Home Answer: 
01 ff "insidetemp"/"SOC"

Battery Answer:
02 ff "volt"/"amps"/soc

Slider Answer: 
04 ff "dimmer0"/"dimmer1"/....."dimmer7"

Level Answer: 
06 FF "level1"/"level2"/"level3"/"level4"

Autoterm Answer: 
07 FF temp1 + "/" + temp2 + "/" + temp3 + "/" + temp4 + "/" + temp + "/" + fan + "/" + glow + "/" + volt + "/" + status+"/"+settemp






Page Victron AA 0C BMS AA 11 sends the information without Protocol Reparse Mode. 
We are using the normal string commands e.g. msg.payload = "t913.txt=\""+msg.payload+"\""
You can find these informaton on the pekaway display flow. 






DATE sends all 6s on homescreen
DD E6 07 00 00 03 00 00 00 1A 00 00 00 11 00 00 00 38 00 00 00 

(year,month,day, hour, minute)



## PCB RJ45 Serial Power Adapter

This PCB controls the power delivery (converts Vin to stable 5V) and UART communication. It is developed for our display communication but can also work with other uart devices. 

Everything you need to build it on your own is available here, including gerbers, source files etc: 

[Download ZIP](https://odoo15.pekaway.de/docimages/rj45adapter/rj45_serial_power_adapter.zip){ .md-button }

![Schematic](https://odoo15.pekaway.de/docimages/schematics/rj45_Serial_Power_adapter-01.jpg){ align=center loading=lazy }
![Picture](https://odoo15.pekaway.de/docimages/rj45adapter/rj45_smt_adapter_1.png){ align=center loading=lazy }


## Update the display image

To update the display firmware you'll need a MicroSD card. 
All update information and downloads are accessible at [downloads.pekaway.de](https://downloads.pekaway.de){target=_blank}

Download the the latest *.tft file and but it to the root folder of your SD-Card. There may be problems on Apple devices because of the mirror file... Please try a Linux or Windows machine. 
Put the SD-card into the display and power it up. The flashing will start. After this is done, remove the SD-card and turn the Display back on. 
Reminder: Only the latest display firmware will work properly with the latest VANPI OS, so be sure to update both if new versions are available.

## Pekaway vs. Nextion display 
We modified the Nextion display so that you can not flash our firmware on a normal Nextion display. Please understand that programming a proper user interface for that display comes with a lot of work, which we do not want to be released as open source for now.

## Nextion HMI basic file
We are working on an open source-basic display image which you can use with your Nextion Display, planned for October 2022. It will have less features, but it'll be open for you to modify it to your likings.


## 3D Print Data 

![Picture](https://forum.pekaway.de/uploads/default/optimized/1X/b17a1872b260f65196f7677220f7b83819e0afe9_2_1035x436.jpeg){ align=center loading=lazy }


All 3D parts done by the community and by us will be collectively shared on thingiverse:

[Pekaway Thingiverse](https://www.thingiverse.com/pekaway/designs){target=_blank}


## RaspberryPI4 UART overview

(RPI3 and Zero2 can only use UART1)

TXD1 - GPIO14 - Pin8  DISPLAY  
RXD1 - GPIO15 - Pin10 DISPLAY  
TXD2 - GPIO0 - Pin27  
RXD2 - GPIO1 - Pin28  
TXD3 - GPIO5 - Pin29   
RXD3 - GPIO4 - Pin7  
TXD4 - GPIO8 - Pin24 Relayboard breakout  
RXD4 - GPIO9 - Pin21 Relayboard breakout  
TXD5 - GPIO12 - Pin32 Relayboard breakout  
RXD5 - GPIO13 - Pin33 Relayboard breakout + MultiUart 

On our first PCBs (the blue ones) we use UART3 for the Multiuart.