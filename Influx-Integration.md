This articles guides you in creating a companion InfluxDB deployment to handle data persistency and easy data retrieval.

# Setup named default network for deployment
Ensure you have defined a default named bridge network in your open-iot `docker-compose.yml` (must be compose v2.1+):

```yaml
# top-level network property
# ref: https://docs.docker.com/compose/compose-file/compose-file-v2/#network-configuration-reference
networks:
    default:
        driver: bridge
        name: openiot

```

When you launch the Open IoT service with `docker-compose up -d` a new named network `openiot` will be created and all of the containers in the service configuration will join it under their `hostname` property (or service name if no hostname is specified)

You can check the network is created by running `docker network ls -f name=openiot`. The output should include the new network:

```fish
docker network ls -f name=openiot
NETWORK ID          NAME                DRIVER              SCOPE
c3c9b2f69c02        openiot             bridge              local
```

# Create InfluxDB deployment
Create a new docker-compose.yml file that configures your InfluxDB service:

```yaml
version: '2.1'

services:

    chronograf:
        image: chronograf:latest
        hostname: chronograf
        ports:
            - "8888:8888"
        volumes:
            - ./chronograf:/var/lib/chronograf # this will persist the data over lifecycle

    influxdb:
        image: influxdb:1.7.5-alpine
        environment:
            INFLUXDB_HTTP_AUTH_ENABLED: 'true'
            INFLUXDB_DATA_TRACE_LOGGING_ENABLED: 'true'
            INFLUXDB_DATA_QUERY_LOG_ENABLED: 'true'
            INFLUXDB_LOGGING_LEVEL: 'debug'
            # admin user and pass
            INFLUXDB_ADMIN_USER: openiot
            INFLUXDB_ADMIN_PASSWORD: openiot
            # CLI user and pass
            INFLUX_USERNAME: openiot
            INFLUX_PASSWORD: openiot
        restart: always
        volumes:
            - ./influxdb:/var/lib/influxdb # this will persist the data over lifecycle

networks:
    default:
        external:
            name: openiot # this must be the name of your named default network
```

# Integrate with influx

Use Open [IoT Influx module](https://github.com/pvorotnikov/open-iot-influx) to push data to the influx instance you just created.