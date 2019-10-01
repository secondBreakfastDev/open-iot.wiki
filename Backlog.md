# Main backlog
* Fork module
* Prometheus module
* SNS module
* Create Application tags (to allow external systems to read metadata)
* Define privileged applications that are allowed to subscribe to a wildcard topics and publish on any topics.
* Create SNS fulfilment
* Create AWS Lambda fulfilment
* Add support for public topics
* Add system topics
* OpenIoT 2 OpenIoT broker bridge
* Republish in the scope of the device (not only application)
* Service discovery endpoints

# Investigation
* Possible Rabbit substitutes
  * https://github.com/vernemq/vernemq - especially because of the persistency and authentications. `Note to self:` how about using Redis as message notification mechanism?
  * https://volantmq.io/ - MQTT5 support! Written in proper language (no Erlang here!)