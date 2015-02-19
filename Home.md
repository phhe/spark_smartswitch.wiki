# SmartSwitch
The SmartSwitch is a input device for (local) network components realized with a [Spark.io Core ](https://www.spark.io/) application.

The figure below illustrates the basic concept. The SmartSwitch is connected to the local area network (LAN) through 802.11 wireless LAN (WLAN). It can control devices on the local network such as SONOS speakers or bascially every connected device that can be controlled by HTTP requests. In addition it is possible to connect to [IFTTT](http://ifttt.com) a popular internet automation platform (Configuration of IFTTT see: [[IFTTT Setup|IFTTT]]). This enables the SmartSwitch to trigger a wide range of actions on the internet or even on internet connected devices in your home. It is also possible to make the SmarSwitch to react on events sent to/by IFTTT, eg. new Tweet, Post, E-Mail, Events on social media channels or the weather by switching LEDs on and off or (SmartSwitch mobile only) changing colors.

![smartswitch control flow](wiki/images/control.png)


## Hardware

We created two hardware versions. The SmartSwitch MOBILE, which comes in a custom made laser cut case with four soft buttons and RGB LEDs. The SmartSwitch WALL is basically a modification of a GIRA System 55 compatible actuator usually used in KNX/EIB based home automation installations. 

![smartswitch hardware](wiki/images/hardware.png) 
![smartswitch control flow](wiki/images/smartswitch_images.png) 

### Components

* 1 × [Spark.io Core ](https://www.spark.io/)
  * [Documentation](https://docs.spark.io)
* 1 × [MCP23017 I2C I/0 Expander](http://www.microchip.com/wwwproducts/Devices.aspx?product=MCP23017)
  * [Datasheet](http://ww1.microchip.com/downloads/en/DeviceDoc/21952b.pdf)
* 2 × 4,7K Ohm Resistor
  * I2C Pullup on Spark
* For the SmartSwitch with the Button Pad
  * 1 ×	[Button Pad Silicon Rubber](https://www.sparkfun.com/products/7836)
  * 4 ×	WS2812B LEDs
    * [Datasheet] (http://www.adafruit.com/datasheets/WS2812B.pdf)
* Gira Buttons
  * [GIRA Buttons Panel](http://katalog.gira.de/de_DE/datenblatt.html?id=571789)
  * 6 ×	3K Ohm Resistor
    * for the LEDs    

## Functionality

Four button events are implemented for now: Single click, Double click, Hold click and Hold.

Hold fires the event continously if the button is hold down longer than a defined threshold. Hold click in contrast only fires the event once if button is hold down for a defined threshold.

The LEDs can be controlled by the [Spark.IO Cloud API](http://docs.spark.io/api/):

* WS2812B LEDs:

        curl https://api.spark.io/v1/devices/<device_id>/ledrgb -d access_token=<access_token> -d "args=<LEDNumber>,<RED Value>,<GREEN Value>,<BLUE Value>"
        
        curl https://api.spark.io/v1/devices/<device_id>/ledrgball -d access_token=<access_token> -d "args=<LED1_Red>,<LED1_Green>,<LED1_Blue>,<LED2_Red>,<LED2_Green>,<LED2_Blue>,<LED3_Red>,<LED3_Green>,<LED3_Blue>,<LED4_Red>,<LED4_Green>,<LED4_Blue>"
* normal LEDs: 

        curl https://api.spark.io/v1/devices/<device_id>/led -d access_token=<access_token> -d "args=<LEDNumber>,<HIGH or LOW>"

## Software modules
Initial there are modules for the following network devices:
* SONOS
  * Mute Control
  * Volume Control
* RaspberryPi/local Webserver
  * send Request to server
  * read Request from server
 
In progress:

* Philips Hue (already possible through IFTTT, planned as local client)
  * On/Off
  * Dimm  

### Create own Module
It is possible to create a own clients implementation for a local network device. For connecting a own client to the Buttons see [[Configuration|Configuration]].

## Configuration

The configuration of the SmartSwitch is done right within the firmware. Settings are made in a JSON based configuration file which is compiled into C code when the make command is called. The compiled firmware and new configuration can be uploaded to the SmartSwitch through the spark cloud over the air or via USB. For details on how to configure your SmartSwitch see [[Configuration|Configuration]].

# SmartSwitch PCB and Case
Eagle Files for the PCB and svg files for the case are available at [https://github.com/Trekky12/SmartSwitchPCB](https://github.com/Trekky12/SmartSwitchPCB)
![](https://raw.githubusercontent.com/Trekky12/SmartSwitchPCB/master/SmartSwitch.png)