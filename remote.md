# Remote Access

In case you would like to have remote access to your system, there several ways to do this. 

## IoT-Bridge by Pekaway

Our IoT-Bridge is built on top of the LILYGO TTGO T-Call SIM 800 board. It connects to the VanPi system via wifi and bridges it to the gsm/edge network. 
It requests needed data via the built in HTTP-API and transmits it to a server hosted by us (located in Germany), which then redirects it to your mobile device.

To download the app for your smartphone: (These mobile apps are not open source!)

<a href="https://play.google.com/store/apps/details?id=eu.vanpi.pekaway.twelve_solutions" target="_blank">Google PlayStore</a><br>
<a href="https://apps.apple.com/de/app/van-pi-iot-bridge/id1623392958" target="_blank">Apple AppStore</a>


The C++ code used by the bridge is closed source for now (you may be able to use it with your own simcard and custom setup in the future). To use it with a custom built setup you will need an available MQTT-Broker (e.g. installed on a VPS).

We do offer a ready to use version of the bridge in [our shop](https://pekaway.de/collections/alle-produkte/products/pekaway-iot-bridge-2g-version-inkl-2-jahre-laufzeit). Including the hardware and an IoT-SimCard. 


## Remote-RED

Remote-RED is a nice tool to tunnel your dashboard directly to your smartphone. This app costs about 10$ per year, including push notifactions.
It is easy to setup and use.

see [Remote-RED Website](https://www.remote-red.com/en/home-en/)

## VPN

Of course you can also use an VPN to connect your system. Quite often there may be problems with shared ip-adresses on LTE connections, which makes it not that easy to connect your VPN. Please also keep in mind to secure your system accordingly when using VPN. ^^Only do this when you know what you are doing!^^

Instructions [DE](https://github.com/Pekaway/VAN_PI/blob/6869ff27c67b412fc6be6f3da0981f7743720a25/Manual/VPN/VPN_DE.pdf) [ENG](https://github.com/Pekaway/VAN_PI/blob/6869ff27c67b412fc6be6f3da0981f7743720a25/Manual/VPN/VPN_ENG.pdf)