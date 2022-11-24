Welcome to the TAGOioESP8266MQTTSimpleDemo wiki!

# The Project
The idea of this project is to document the steps for integration of ESP8266 and ESP32 devices to an Dashboard on Tago.io by mean of MQTT communication.   
Tago.io looks like a powerful IoT tool to provide data dashboards, data storage, user interface, with several native resource and easy integration.  But it lacks documentation regarding MQTT integration. 

This wiki will be split in two pages, one dedicated to the code example and another to the Tago.io configuration and tricks.

Enjoy

# Code Example for ESP8266
The code is uploaded on this git repository.  I developed it on VSCode + Plataformio, but for sure can be easily uploaded on other IDEs, i.e. Arduino IDE.

## Libraries
`
/*+--------------------------------------------------------------------------------------+
 *| Libraries                                                                            |
 *+--------------------------------------------------------------------------------------+ */

#include <Arduino.h>

#include <ESP8266WiFi.h>

#include <PubSubClient.h>                // MQTT
#include <ArduinoJson.h>                 // MQTT
`
Those are the minimum required libraries to run this example.

## Constants
`
/*+--------------------------------------------------------------------------------------+
 *| Constants declaration                                                                |
 *+--------------------------------------------------------------------------------------+ */
 
 // Insert here the wifi network credentials
const char *ssid                              = "CasaDoTheodoro1";                       // name of your WiFi network
const char *password                          = "09012011";                              // password of the WiFi network

const char *ID                                = "ThisIsMyDeviceID";                      // Name of our device, must be unique
const char* BROKER_MQTT                       = "mqtt.tago.io";                          // MQTT Cloud Broker URL
unsigned int PORT                             = 8883;
const char *TOKEN                             = "52d29bd4-58e4-4abc-849c-dcd69c6d962b";
const char *USER                              = "MQTTTuser";


// Insert here topics that the device will publish to broker
const char *TopicsToPublish[]                 = { 
                                                "data",
                                                "info"
                                              };

String DeviceName                             = "TAGOioESP8266MQTT";
String FirmWareVersion                        = "TAGOioESP8266MQTT_001";

unsigned long previousMillis = 0; 
` 




