# Intro

## Benefits
- one file to define
- configuration cache
- portability
- single host deployment

## Usage
- development environment
- testing enironment

# Concepts
- *service* : what is being run on a same container image
- *network* : IP route between containers
- *volume* : filesystem mount where services store their persistent data
- *config* : filesystem mount to store configuration for the service
- *secret* : specific configuration data that should not be exposed
- *project* : individual deployment of an application specification on a platform

# Compose file

- `compose.yaml`
- NB : different file formats to be specified in CLI v1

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
    env_file: .env
    # restart after crash
    restart: always
    healthcheck:
       test: ["CMD", "curl", "-fk", "https://localhost/"]
       interval: 30s
       timeout: 5s
       retries: 3
       start_period: 10s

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

- v2 as of 2025

- `docker compose up`
- `docker compose down`
- `docker compose logs`
- `docker compose ps` lists all services with their status

# monitoring

```yaml
develop:
 - action:
   path: .
   target: <path>
```

action can be:
- `sync` : any changes to host files are matched with in service container => good for frameworks with hot reload
- `rebuild` : builds and replaces the container => good for compiled languages
- `sync+restart`



## multiple compose files

# Sources

https://docs.docker.com/compose/intro/compose-application-model/
https://docs.docker.com/compose/gettingstarted/
https://docs.docker.com/reference/cli/docker/compose/
https://docs.docker.com/compose/how-tos/file-watch/
