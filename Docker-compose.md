# Brief

## Compose file

Example

- `compose.yaml`

> [!WARNING]
> different file formats to be specified in CLI v1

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
    depends_on:
      name:
        condition: service_healthy
        restart: true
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

cf
- https://docs.docker.com/reference/compose-file/

## Healthchecks

cf
- https://medium.com/@saklani1408/configuring-healthcheck-in-docker-compose-3fa6439ee280

## Environment variables

- `environment` attribute to set in container environment
Equivalent to `docker compose run -e DEBUG=1`

> [!WARNING]
> if not set, no warning is issued if the variable is not set in shell env either

- `env_file` attribute

## Secrets

- secrets can be provided to services with `secret` attribute

cf
- https://docs.docker.com/reference/compose-file/secrets/

## lifecycle hooks

- `post_start`
- `pre_stop`

## networking

- a defaut container `myapp_default` is created
- `links` defines aliases
- `networks` defines custom networks

## fragments
## extensions

## CLI

- v2 as of 2025

Category | Command | Description
-- | -- | --
Compose | docker compose up | Create and start containers defined in a docker-compose.yml file.
  | docker compose down | Stop and remove containers defined in a docker-compose.yml file.
  | docker compose logs | Show all logs as one.
  | docker compose stop | stop an app if stated with docker compose up -d
  | docker compose rm | removes container that have not stopped
  | docker compose rm -v | same as above + volumes
  | docker compose ps | lists all services with their statuses

## monitoring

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

- merging : specifying multiple compose files with `-f`

- `extends` a compose file

```yaml
    extends:
      file: common-services.yml
      service: webapp
```
- include : top-level element
```yaml
include:
  - my-compose-include.yaml
````

# Sources

https://docs.docker.com/compose/intro/compose-application-model/
https://docs.docker.com/compose/gettingstarted/
https://docs.docker.com/reference/cli/docker/compose/
https://docs.docker.com/compose/how-tos/file-watch/
https://docs.docker.com/compose/how-tos/startup-order/
https://docs.docker.com/compose/how-tos/lifecycle/
https://docs.docker.com/compose/how-tos/environment-variables/
https://docs.docker.com/compose/how-tos/use-secrets/
https://docs.docker.com/compose/how-tos/networking/