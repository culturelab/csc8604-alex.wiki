This page describes the hardware inside Alex and key features. 

***

**The Battery and Wireless Charging Module**

In order to keep Alex healthy and charged, we need a battery. The one that we chose is the [Petiisntoy 50000mAh External Power Bank Backup Dual USB Charger for iPhone iPad HTC PSP](http://www.amazon.co.uk/Petiisntoy-50000mAh-External-Backup-Charger/dp/B00NOPXZTG/). Along with the [Wireless Charging Module](https://www.coolcomponents.co.uk/wireless-charging-module-5v-1a.html) we were able to ensure that the toys would be ready to go at all times by allowing them to charge without being plugged in. It is made up of a transmitter and insulation coil with an output of up to 5v and 1A when there is a 5v input. 

![](http://ecx.images-amazon.com/images/I/31QwBlG23HL._SX300_.jpg)

Cost: £14.99 (battery) + £6.79 (charging module)       
Weight: 249g
***

**The Raspberry Pi**

We chose the [Raspberry Pi 2 Model B](http://uk.rs-online.com/web/p/processor-microcontroller-development-kits/8326274/) as the core of Alex. This tiny computer board is an upgrade of the previous Pi B+ board. It runs on an ARM Cortex-A7 processor, which allows it to run all ARM GNU/Linux distributions (eg. Snappy Ubuntu Core and Microsoft Windows 10). This means, that it runs at 900 MHz with the BCM2836 SoC (which means that it has more Internet of Things capability and connectivity than its forerunner). Also, it has six times the processing power of its predecessor which means it's quicker to start-up. 
![](http://cdn.shopify.com/s/files/1/0176/3274/products/100437_2_e7a28df2-0ef5-4423-94f3-7f04ebd9e6c1_1024x1024.jpg?v=1422867596)

Cost: £26.60          
Weight: 59g
***

**The Memory Card**

The [Verbatim Micro SDHC Card 16GB Class 10](http://uk.rs-online.com/web/p/secure-digital-cards/7504792/) is a MicroSDHC Card with a Speed Class Rating of 10. It has a capacity of 16GB which should be more than enough to store the text and picture input data, as well as all the software that is needed for Alex to keep the learning going. 

![](http://ecx.images-amazon.com/images/I/41BU-F%2BzVkL._SX300_.jpg)

Cost: £6.90        
Weight: 1g
***

**Interactive Display**

We chose the [5 inch HDMI TFT LCD Touch Screen Shield (800 x 480)](http://eud.dx.com/product/5-inch-hdmi-tft-lcd-touch-screen-shield-800-x-480-for-raspberry-pi-2-model-b-b-a-b-844384212#.VWxwxlxVhHz) for Alexs interactive display, compatible with [Raspberry Pi 2 Model B](http://uk.rs-online.com/web/p/processor-microcontroller-development-kits/8326274/). 
![](http://img.dxcdn.com/productimages/sku_384212_2.jpg)

Key features of the display include:
* 800 x 480 resolution
* Resistive screen
* Backlight control switch
* Working voltage DC 5V / 2A
* Suitable for Raspberry Pi series and also supported by Banana Pi, pcDuino or Cubieboard etc.( but the touch function is unavailable)

Cost: £33.84     
Weight: 118g
***

**Camera and Camera Trigger (including resistors)**

To facilitate the capturing of tasks, Alex is fitted with an [ArduCAM-M-2MP camera](http://www.uctronics.com/arducam-mini-module-camera-shield-w-2-mp-ov2640-for-arduino-uno-mega2560-board.html). The camera is an optimised version of ArduCAM shield Rev.C, and is a high definition 2MP SPI camera, reducing the complexity of the camera control interface.

![](http://www.uctronics.com/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/a/r/arduino_mini_2mp_1.jpg)
Key features of the camera include:
* 2MP image sensor OV2640 
* M12 mount or CS mount lens holder with changeable lens options 
* IR sensitive with proper lens combination 
* I2C interface for the sensor configuration 
* SPI interface for camera commands and data stream 
* All IO ports are 5V/3.3V tolerant 
* Support JPEG compression mode, single and multiple shoot mode, one time capture multiple read operation, burst read operation, low power mode and etc. 
* Well mated with standard Arduino boards Provide open source code library for Arduino, STM32, Chipkit, Raspberry Pi, BeagleBone Black 

The [Capacitive Touch Switch](http://proto-pic.co.uk/capacitive-touch-switch-2-channel/) is used as the camera trigger for Alex and Sam. The device contains 2 capacitive sensor input pins and supports enhanced functionality including proximity-sensing and power-on touch detection. A 1M OHM 1/4 watt resistor is used also (no photo displayed). 

![](http://cdn2.bigcommerce.com/server500/810ec/products/5765/images/26814/8dipPackageGeneric__50930.1427967034.168.168.jpg?c=2)


Cost: £23.91 (camera) + £2.40 (camera trigger) + £0.25 (resistor)     
Weight: 20g (camera) + 1g  (camera trigger)  + 1g (resistor)
***

**RFID and RFID Antenna**

The [RFID](http://electronics.howstuffworks.com/gadgets/high-tech-gadgets/rfid.htm) (Radio Frequency Identification) is used to control the moderation of task submissions before being uploaded to the website. The moderation is carried out by teachers or parent/guardian. 

![](https://cdn.sparkfun.com//assets/parts/4/3/8/9/10126-01.jpg)

Key features of the RFID include:
* UART interface up to 115200bps
* I2C interface up to 400 KHz
* Complete read/write module excluding antenna
* 5V supply
* 2 general purpose outputs
* 2 general purpose inputs

The RFID needs to be connected to an antenna (see below image) to work. 

![](https://cdn.sparkfun.com//assets/parts/4/8/7/6/10406-01.jpg)

Cost: £25.91 (RFID) + £15.46 (antenna)      
Weight: 9g (RFID) + 23g (antenna)

***

**Internet**

The internet is supplied to the bear using a mini [3G WiFi Mobile Router](http://www.amazon.co.uk/eSynic-150Mbps-Wireless-Hotspot-1800mAh/dp/B00ISPHN4U/)

![](http://ecx.images-amazon.com/images/I/51Jm%2B5jegfL._SL1000_.jpg)

Key features of the 3G WiFi Mobile Router include:
* 1800mAh of li-polymer battery, continuous working of 4 hours, with the status Power Indicator 
* Work as Wifi Hotspot, sharing the flow of iphone for multi-devices
* Support shut down/boot-strap to charge these series of products, like ipad, iphone, itouch, etc
* Connect 3G Card, works as 3G Wifi Routerbr> Automatic recognize for ADSL, CATV broadband and switch for the port of WAN/LAN
* System Compatibility: Windows 2000/XP/Vista/Win 7, MAC OS, Linux

Cost: £7.99     
Weight: 60g     

***

**Cables**

Four cables were used to connect the hardware; 2 [Generic Micro USB Data Cable Charger Lead](http://www.amazon.co.uk/Generic-Charger-Galaxy-Samsung-Blackberry/dp/B00D177YM6/) and 2 [Hama USB 2.0 Cable USB mini USB-B Plug (B 5Pin), 1.8 m](http://www.amazon.co.uk/Hama-USB-Cable-USB--Plug/dp/B0009V8WZA/)

Cost: £1.80