This articles guides you in creating a companion InfluxDB deployment to handle data persistency and easy data retrieval.

# Setup named network for deployment
Ensure you have defined a named bridge network in your open-iot `docker-compose.yml` (must be compose v2.1+):

```yaml
# top-level network property
# ref: https://docs.docker.com/compose/compose-file/compose-file-v2/#network-configuration-reference
networks:
    openiot:
        driver: bridge
        name: openiot

```

Also make sure the services attach to this network when they are run:
```yaml
# network property of each service
networks:
    - openiot
```

When you launch the Open IoT service with `docker-compose up -d` a new named network `openiot` will be created and all of the containers in the service configuration will join it under their `hostname` property (or service name if no hostname is specified)

You can check the network is created by running `docker network ls -f name=openiot`. The output should include the new network:

```fish
docker network ls -f name=openiot
NETWORK ID          NAME                DRIVER              SCOPE
c3c9b2f69c02        openiot             bridge              local
```