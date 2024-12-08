# Getting Started

This part of the Wiki provides an overview of the architecture of OpenIot and introduces you to its different components. This section will expand as new features are added in the future.

### Architecture

Before we start with the code samples you may want to have a look into the [[OpenIot's architecture|architecture]]


## Code Samples 


To make the above description more tangible, let’s explore some example code. This guide assumes that you are familiar with PlatformIO and have some experience programming ESP32 hardware.

For our example, you will need an ESP32 development kit, an LED, a push button, and two resistors. The components are arranged on a breadboard, as shown in the following image:

![OpenIot-Test_Steckplatine](https://github.com/user-attachments/assets/ed8a87a3-03f5-465c-a685-fff68c3dbbae)

In this setup:

* The LED is connected through a 220 Ohm resistor between GPIO 32 and VDD.
* The push button is connected to VDD, with a pull-up resistor to VCC. It is also connected to GPIO 25.

This simple configuration will help us demonstrate the main features of OpenIot.

Once you have completed the setup, you can proceed to the first example, which is available in the examples directory.

## Examples

### [[01 HelloOpenIot|helloOpenIot]]
### [[02 Logging|logging]]
### [[03 Wifi|wifi]]
### [[04 Mqtt|mqtt]]
### [[05 REST|rest]]
### [[06 Ntp|ntp]
### [[07 Webupdate|webupdate]]
### [[08 MqttStatus|mqttstatus]]
### [[09 SysLogLogger|sysloglogger]]
### [[10 Web Frontend|webfrontend]]

In addition to the code examples, most larger applications require a central server that hosts services such as MQTT, logging, web updates, and more. The installation of such a server is [[described here|serversetup]].

When deploying an application in an existing network, there are several considerations to ensure the application remains secure. These aspects are [[described here|security]].



