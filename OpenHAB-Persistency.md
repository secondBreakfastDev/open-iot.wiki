# Overview
OpenHAB has support for MQTT persistency, i.e. data received on Items from Thing Channels can be published as MQTT messages on predefined topics. This allows for great flexibility in integrations with external systems as the broker OpenHAB is publishing to can bridge these messages to Open IoT broker, or OpenHAB can publish directly to Open IoT.

# Prerequisites
* mosquitto: `sudo apt install mosquitto`
* MQTT persistency add-on

# Setup
1. Set default persistency to MQTT from OpenHAB configuration page in Paper UI.

2. Enable MQTT connection to local broker: `/etc/openhab2/services/mqtt.cfg`. Configure the following lines to enable local connection (note the broker id, defined in this case as **mosquitto**):
```
# URL to the MQTT broker, e.g. tcp://localhost:1883 or ssl://localhost:8883
mosquitto.url=tcp://127.0.0.1:1883

# Optional. Set the quality of service level for sending messages to this broker.
# Possible values are 0 (Deliver at most once),1 (Deliver at least once) or 2
# (Deliver exactly once). Defaults to 0.
mosquitto.qos=1
```

3. Enable MQTT persistency: `/etc/openhab2/services/mqtt-persistence.cfg`. Configure the following lines to target already configured broker (from previous step), define a topic and message format.
```
# Name of the broker as defined in mqtt.cfg
broker=mosquitto

# The MQTT topic to which the persistence messages should be sent.
topic=home/data

# A string representing the persistence message content.
message={"item":"%1$s","value":"%3$s","time":"%4$s"}
```
The template arguments are as follows:
* $1 - item name
* $2 - item alias
* $3 - item value
* $4 - timestamp

4. Create `/etc/openhab2/persistence/mqtt.persist` file to configure persistence strategies and items data
```
Strategies {
        everyHour : "0 0 * * * ?"
        default = everyChange
}
Items {
        // persist all items every hour and on every change
        * : strategy = everyChange, everyHour
}
```
This will publish a JSON message on `home/data` topic on the local broker on every item change and every hour.