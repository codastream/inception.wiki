# Concepts
- *service* : what is being run on a same container image
- *network* : IP route between containers
- *volume* : filesystem mount where services store their persistent data
- *config* : filesystem mount to store configuration for the service
- *secret* : specific configuration data that should not be exposed
- *project* : individual deployment of an application specification on a platform

# Compose file

- `compose.yaml`

```yaml
services:
  service-name:
    image:
    volumes:
     - <name>:<machine path>
    ports:
     - "<machine>:<container>"
    networks:
    configs:
    secrets:
     - <secret-name>

volumes:
  name:
    driver:
    driver_opts:
      size: "10GiB"

configs:
 name:
  external:true

secrets:
 name:
  external: true

networks:
 name: {}

```

### fragments
### extensions

# CLI

- `docker compose up`
- `docker compose down`
- `docker compose logs`
- `docker compose ps` lists all services with their status

## multiple compose files

# Sources

https://docs.docker.com/compose/intro/compose-application-model/
https://docs.docker.com/compose/gettingstarted/
https://docs.docker.com/reference/cli/docker/compose/
