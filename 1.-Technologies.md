This page provides information about the technologies used in the project. 
## Microcontroller
A microcontroller is a small integrated circuit, which allows a user to write custom software and run it directly on the microcontroller hardware. Some microcontrollers have WiFi and Bluetooth radios onboard which we can write software for.

In this project, the microcontroller is the device that communicates with the Kilovault batteries via Bluetooth, calculates the data and sends it to Home Assistant.

**Microcontroller used for this project:** ESP-32.

**Microcontroller that has been tested:**
|Name             | Manufacturer | Devkit            |
| --------------- | -------------| ------------------|
| esp32-wroom-32u | ExpressIF    | [ESP32-DEVKITC-32U](https://www.amazon.com/dp/B0B64TWJQX) |

Links to vendors are NOT affiliate links.

[[https://github.com/KalebTheMaker/Kilovault-hlx-bluetooth-BMS-monitor/blob/main/github/esp32.jpg|alt=ESP32]]

## ESPHome
[ESPHome](HTTP://esphome.io) is a system that controls microcontrollers such as the ESP32 using simple yet powerful configuration files and remotely through Home Automation Systems. 

ESPHome will generate the code required to run on the microcontroller and upload it to the microcontroller.

## Home Assistant
[Home Assistant](https://www.home-assistant.io) is a very powerful and configurable open source home automation system that can be run at home without the need of cloud services.

In this project, Home Assistant will be the endpoint where you view the data collected by the ESP32/ESPHome device.

Home Assistant can run on hardware obtained from [Home Assistant](https://www.home-assistant.io/installation/) or on a low-cost Raspberry Pi mini computer.

* [Home Assistant Green](https://www.home-assistant.io/green) is a good choice if you are looking to get Home Assistant up and running as easy and fast as possible. 
* [Raspberry Pi](https://www.raspberrypi.com/) Is a good choice if you want to have plenty of flexibility and are comfortable tinkering with a device. 
* [Home Assistant Yellow](https://www.home-assistant.io/yellow) Is a good choice if you are experienced with Raspberry Pi architecture and want to have the ultimate setup for Home Assistant. 

Either Home Assistant Green, or the Raspberry PI are great starting points if you have never used Home Assistant and want to get it up and running. For the instructions in this repository, I will follow the path of **Raspberry PI**. 

