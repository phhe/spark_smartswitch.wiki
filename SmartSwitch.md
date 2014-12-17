# SmartSwitch
The SmartSwitch is a input device for (local) network components realized with a [Spark.io Core ](https://www.spark.io/) application.

## Hardware
* [Spark.io Core ](https://www.spark.io/)
  * [Documentation](https://docs.spark.io)
* [MCP23017 SPI I/O Expander](http://www.microchip.com/wwwproducts/Devices.aspx?product=MCP23017)
  * [Datasheet](http://ww1.microchip.com/downloads/en/DeviceDoc/21952b.pdf)
* Pushbuttons and LEDs
  * ButtonPad on the SmartSwitch PCB with WS2812B LEDs 
    * [WS2812B Datasheet] (http://www.adafruit.com/datasheets/WS2812B.pdf)
  * GIRA Buttons (http://katalog.gira.de/de_DE/datenblatt.html?id=571789)
  * own pushbuttons and LEDs

## Functionality
The Button are triggered with single click, double click or holding.

The LEDs can be controled by the [Spark.IO Cloud API](http://docs.spark.io/api/) (currently not working in combination with the HTTP Client)

## Software modules
Initial there are modules for the following network devices:
* SONOS
  * Mute Control
  * Volume Control
* Philips Hue
  * On/Off
  * Dimm
* RaspberryPi/local Webserver
  * send Request to server
  * read Request from server

### Create own Module
It is possible to create a own module to connect the Buttons to.


## Configuration
The configuration of the button count and the functionality is done with the application (python?) which needs to be executed first. 
Secondly the firmware needs to be compiled and flashed to the core described on the frontpage of this repository.


# SmartSwitch PCB
Eagle Files are available at [https://github.com/Trekky12/SmartSwitchPCB](https://github.com/Trekky12/SmartSwitchPCB)
![](https://raw.githubusercontent.com/Trekky12/SmartSwitchPCB/master/SmartSwitch2.png)