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
## 01 HelloOpenIot

    /**
     * This is a Hello World example for OpenIot. 
     * 
     * To run this example connect a led to a I/O Pin and a pushbutton to another I/O Pin. The 
     * pushbutton should switch to ground and have a pullup resistor to vcc
     */

    #define SWITCH_PIN 25
    #define LED_PIN    32

    #include <OpenIot.h>
    #include <Connector/DigitalInConnector.h>
    #include <Connector/DigitalOutConnector.h>
    
    void setup() {
        /**
         * Create the Elements and register them to the connectors
         */
        BoolElement *switch1 = new BoolElement("Switch1");
        digitalInConnector->registerElement(switch1, SWITCH_PIN, true);
    
        BoolElement *led1 = new BoolElement("Led1");
        digitalOutConnector->registerElement(led1, LED_PIN);
    
        eventManager.addListener<NewBoolValueEvent>(NewBoolValue, "Switch1", [led1](NewBoolValueEvent *event) {
            led1->setValue(event->newValue);
        });
    
        openIot.setup("HelloOpenIot", 1);
    }
    
    void loop() {
        openIot.loop();
    }

.TBC.







