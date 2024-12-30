# BMS Monitor for Kilovault HLX+ Batteries using ESPHome

This repository is for monitoring the Kilovault HLX+ Battery Management System via Bluetooth. These batteries have only the Android and IOS app to monitor them, and now that Kilovault has gone out of business the apps are disabled on the Google Play store and the IOS app store. There are quite a few people who have purchased these batteries, and we need a way to monitor the BMS. This method allows us to use [ESPHome](https://esphome.io/) and [Home Assistant](https://www.home-assistant.io/) to view data from the batteries in near real time.

If you are not technical and do not understand what all of this is, but would like to utilize this project, I will do my best to provide information and instruction on how to get it up and running. 

This project runs on an ESP32 microcontroller by [ExpressIF](https://www.espressif.com/). The code running on the microcontroller is generated and managed by ESPHome. The microcontroller gathers data from the Kilovault Batteries and sends it to Home Assistant for collection and visualization. 
![Diagram of System](https://github.com/KalebTheMaker/Kilovault-hlx-bluetooth-BMS-monitor/blob/main/github/diagram00.jpg)

![Home Assistant Demo](https://github.com/KalebTheMaker/Kilovault-hlx-bluetooth-BMS-monitor/blob/main/github/hassdemo00.jpg)
