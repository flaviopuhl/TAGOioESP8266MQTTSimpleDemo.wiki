Welcome to the TAGOioESP8266MQTTSimpleDemo wiki!

# The Project
The idea of this project is to document the steps for integration of ESP8266 and ESP32 devices to an Dashboard on Tago.io by mean of MQTT communication.   
Tago.io looks like a powerful IoT tool to provide data dashboards, data storage, user interface, with several native resource and easy integration.  But it lacks documentation regarding MQTT integration. 

This wiki will be split in two pages, one dedicated to the code example and another to the Tago.io configuration and tricks.

Enjoy

# Code Example for ESP8266
The code is uploaded on this git repository.  I developed it on VSCode + Plataformio, but for sure can be easily uploaded on other IDEs, i.e. Arduino IDE.

To avoid any useless information, I will focus on what is really necessary for you start up and first tryout.  Further questions could be dismissed by studying the raw code.  


## Constants

Here is the first step.  

Fix you wifi network name and password:

    `const char *ssid                              = "HereYourNetworkID";

    const char *password                          = "HereYourNetworkPass";`

Fix the broker data