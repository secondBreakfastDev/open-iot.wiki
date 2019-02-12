# Overview
MQTT bridges are very useful integration pattern that can link two or more separate systems. Essentially, by configuring a broker to be a bridge, it becomes a client to a second broker and relays communication published on the bridge to the second broker and vice versa, depending on rules. The following guide explains how to set up a local Mosquitto bridge to external Open IoT deployment.

# Prerequisites
* mosquitto: `sudo apt install mosquitto`
* Running Open IoT deployment

# Setup
1. Create `/etc/mosquitto/conf.d/bridge.conf` that will contain the bridge configuration. This file will be automatically included as part of the Mosquitto configuration.

2. Enter the following information replacing the placeholders with actual keys and values:

```
# =================================================================
# Bridge to Open IoT Broker
# =================================================================
connection openiot

# =================================================================
# Endpoint
# =================================================================
address <hostname>:<mqtts port>

# =================================================================
# Protocol
# =================================================================
bridge_protocol_version mqttv311
bridge_insecure false

# =================================================================
# Bridge connection name and MQTT client Id,
# enabling the connection automatically when the broker starts.
# =================================================================
try_private false # this is not supported by RabbitMQ
cleansession true
clientid mosquittobridge
start_type automatic
notifications false
log_type all

# =================================================================
# Certificate based SSL/TLS support and credentials
# =================================================================
remote_username <key>
remote_password <secret>
bridge_capath /etc/ssl/certs/

# =================================================================
# Topics mapping
# =================================================================
topic home/data out 1 "" <applicationId>/<gatewayId>/
```

This will republish all messages that are published to the local broker on topic `home/data` to the Open IoT broker with QOS=1 prefixing the topic with the provided **applicationId** and **gatewayId**. The payload will be preserved. The outbound topic will be `<applicationId>/<gatewayId>/home/data` so make sure you have registered `home/data` as integration or rule in Open IoT.