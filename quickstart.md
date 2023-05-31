# Quickstart Guide

**You will be ready to go in no time!**

(Please refer to <a href="https://microcontrollerslab.com/raspberry-pi-4-pinout-description-features-peripherals-applications/">this page</a> for Raspberry Pi basics!)

## Step 1

![Burn img to SD](https://github.com/Pekaway/VAN_PI/blob/main/assets/quickstart/quickstart_img_burnSD.png)

Burn the image to your SD-card. You can find the latest releases at <a href="https://vanpi.de/pages/downloads" target="_blank">vanpi.de/pages/downloads</a>.

To burn the image to the SD-card we recommend using <a href="https://www.balena.io/etcher/" target="_blank">balenaEtcher</a>. We highly recommend to use only high-quality SD-cards!

## Step 2

![Insert SD into RPI](https://github.com/Pekaway/VAN_PI/blob/main/assets/quickstart/quickstart_img_SDintoRPI.png)

Put you SD-card into the Raspberry Pi.

## Step 3

![Put HAT on RPI](https://github.com/Pekaway/VAN_PI/blob/main/assets/quickstart/quickstart_img_HATontoRPI.png)

Connect the Raspberry Pi to the Pekaway hat or the Pekaway relayboard.

## Step 4

If you like 3d-printed cases, you can download the needed files at <a href="https://vanpi.de/pages/downloads" target="_blank">vanpi.de/pages/downloads</a>.

![3d-case for RPI](https://github.com/Pekaway/VAN_PI/blob/main/assets/quickstart/quickstart_img_3DCase.png)

You can now add your peripherals like temperature sensors, measuring shunt, display, etc.

## Step 5

![Connect battery](https://github.com/Pekaway/VAN_PI/blob/main/assets/quickstart/quickstart_img_connectBatt.png)

Now, connect your battery to the Pekaway hat/relayboard. The Raspberry Pi will boot up.

## Step 6

![Connect Hotspot](https://github.com/Pekaway/VAN_PI/blob/main/assets/quickstart/quickstart_img_connectHotspot.png)

The Raspberry Pi will automatically open a Wifi Access Point to which you can connect to. The SSID is "VanPiCTRL_xxx" and the password is "pekawayfetzt".
You can then reach the web interface at `http://peka.way`. If it doesn't show up, make sure you're connected to the hotspot and try to type in the whole URL (including http://).
Alternatively, the GUI can be reached at `http://192.168.4.1:1880/ui`.
