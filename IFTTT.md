# SmartSwitch meets IFTTT

You can use your SmartSwitch to trigger Events on IFTTT and you can turn on and off LEDs or change colors (SmartSwitch Mobile only) based on IFTTT events. This section describes how to setup your SmartSwitch and IFTTT. This feature is based on the spark cloud IFTTT integration, details can be found at [Spark.io IFFTT](https://www.spark.io/ifttt).


# Accessing the LEDs from IFTTT

This section helps you to setup the LEDs and bind them to IFTTT events.

## On your SmartSwitch

As the LEDs are already available from the cloud, there is no need to modify the firmware.


## On IFTTT


The action is either called 'led' or 'ledrgb' depending on your platform (gira / buttonpad)

### Buttonpad

This function gets called whenever there is a matching API request the command string format is <led number>,<Red>,<Green>,<Blue> for example: 1,000,000,000

### GIRA

This function gets called whenever there is a matching API request the command string format is <led number>,<state>
for example: 1,HIGH or 1,LOW or 2,HIGH or 2,LOW


## On IFTTT

Just create a new Action with the settings below

![ifttt action rexample](images/ifttt_action.png)

# Trigger IFTTT Actions

This section guides through the setup of the SmartSwitch as IFTTT trigger.

## On your SmartSwitch

First you have to config your firmware according to the configuraiton section. 

The example below attaches a Spark-Event named 'btn_pressed' with the value '2' to a BTN_SINGLE event.

``"BTN_SINGLE": "Spark.publish(\"btn_pressed\", \"2\");",``

This line has to be part of your SmartSwitchConfig.json.


## On IFTTT

Simply add a new Trigger for Spark with the following settings:

![ifttt trigger rexample](images/ifttt_trigger.png)