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


