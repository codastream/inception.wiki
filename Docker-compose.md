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

Inception:
```yaml
version: "3.8"

services:
    mariadb:
        container_name: mariadb
        build:
        context: requirements/mariadb
        dockerfile: Dockerfile
        env_file: mariadb/.env
        volumes:
        - mariadb:/var/lib/mysql
        networks:
        - inception
        expose:
        - "3306"
        restart: unless-stopped
        healthcheck:
            test: ["CMD", "mysql", "-h", "localhost", "-u", "$$SQL_USER", "-p$$SQL_USER_PASSWORD", "-e", "SELECT 1"]
            interval: 30s
            timeout: 5s
            retries: 3
            start_period: 10s
    wordpress:
        container_name: wordpress
        build:
        context: requirements/wordpress
        dockerfile: Dockerfile
        env_file: requirementwordpress/.env
        volumes:
        - wordpress:/var/www/wordpress
        networks:
        - inception
        depends_on:
        - mariadb
          condition: service_healthy
        restart: unless-stopped
        expose:
        - "9000"
     nginx:
        container_name: nginx
        build:
        context: requirements/nginx
        dockerfile: Dockerfile
        env_file: nginx/.env
        volumes:
        - wordpress:/var/www/wordpress
        networks:
        - inception
        depends_on:
        - wordpress
          condition: service_healthy
        ports:
        - "443:443"
        expose:
        - "443"
        # restart after crash
        restart: unless-stopped
        healthcheck:
            test: ["CMD", "curl", "-fk", "https://localhost/"]
            interval: 30s
            timeout: 5s
            retries: 3
            start_period: 10s
volumes:
    wordpress:
       driver: local
       driver_opts:
               type: 'none'
               o: 'bind'
               device: '/users/fpetit/data/wordpress'
    mariadb:
       driver: local
       driver_opts:
               type: 'none'
               o: 'bind'
               device: '/users/fpetit/data/mariadb'
networks:
    inception:
        driver: bridge
secrets:
    wp_admin_password:
        file: ./secrets/wp_admin_password.txt
    wp_user_password:
        file: ./secrets/wp_user_password.txt
    db_password:
        file: ./secrets/db_password.txt
deploy:
    resources:
        limits:
            cpus: '2'
            memory: 512M

```

# lifecycle hooks
- `post_start`
- `pre_stop`

# use environment variables
- `environment` attribute to set in container environment
Equivalent to `docker compose run -e DEBUG=1`
! if not set, no warning is issued if the variable is not set in shell env either

- `env_file` attribute

# secrets

# networking

- a defaut container `myapp_default` is created
- `links` defines aliases
- `networks` defines custom networks

# fragments
# extensions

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