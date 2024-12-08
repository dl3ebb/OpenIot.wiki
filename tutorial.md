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

# [[01 HelloOpenIot|helloOpenIot]]

## 02 Logging 

Log output during development can easily be sent to the serial console. However, once the device is deployed in the field, accessing the log can become challenging. To address this, OpenIot provides a flexible logging interface that can be adapted to the specific environment.

In my case, I use a centralized log server running a syslog service.

The logging interface supports four log levels: `DEBUG`, `INFO`, `WARN`, and `ERROR`. The `DEBUG` level is intended solely for development purposes and is not logged in the production environment.

The following example demonstrates how to configure and use the logging interface.


    /**
     * Demo of Serial Logging
     */
    
    #define SWITCH_PIN 25
    #define LED_PIN    32
    
    #include <OpenIot.h>
    #include <Connector/DigitalInConnector.h>
    #include <Connector/DigitalOutConnector.h>
    #include <Logger/SerialLogger.h>
    
    void setup() {
        serialLogger->setBaudrate(115200);
        openIot.setLogger(serialLogger);
        
        /**
         * Create the Elements and register them to the connectors
         */
        BoolElement *switch1 = new BoolElement("Switch1");
        digitalInConnector->registerElement(switch1, SWITCH_PIN, true);
    
        BoolElement *led1 = new BoolElement("Led1");
        digitalOutConnector->registerElement(led1, LED_PIN);
    
        eventManager.addListener<NewBoolValueEvent>(NewBoolValue, "Switch1", [led1](NewBoolValueEvent *event) {
            led1->setValue(event->newValue);
            logger->info (F("LED new Value : %s"), event->newValue ? "true" : "false");
        });
    
        openIot.setup("OpenIotLogging", 1);
    }
    
    void loop() {
        openIot.loop();
    }

.TBC.

