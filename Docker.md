# installation (on Debian based distribution)

1. install dependencies

- `ca-certificates` 
- `curl` command line tool for various protocols (HTTP, FTP...) (alternative to wget for downloading)
- `gnupg` (GNU privacy guard) to verify software signatures, encrypt or decrypt data (alternative to pgp)
- `lsb-release` to display Linux Standard Base versioning info. Otherwise we can read `/etc/*relase` files manually

2. create directory for apt keys and setting its permissions.

`$ sudo install -m 0755 -d /etc/apt/keyrings/`

3. store the repository gpg keys

```bash
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

4. adding the Docker repository to the list of trusted ones

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```

5. download Docker packages

` sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y`

[Docker Install doc](https://docs.docker.com/engine/install/debian/)

## Docker volumes
- create
- run a container with a volume
```bash
docker run -d --name container -v <machine directory>:<docker volume> <image>
```

# [[Docker files]]

⚠️ Docker creates a layer with each RUN instruction -> strive to minimize RUN

everything runs as root inside Docker builds

## Source
https://docs.docker.com/build/building/variables/

# [[Docker CLI]]

# Containerd

# [[Secrets]]

# [[Docker compose]]

```yml
version: "1"

    services:
    nginx:
        build: requirements/
        env_file: .env
        container_name: nginx
        ports:
        - "443:443"
        # restart after crash
        restart: always
        healthcheck:
            test: ["CMD", "curl", "-fk", "https://localhost/"]
            interval: 30s
            timeout: 5s
            retries: 3
            start_period: 10s
    mariadb:
        container_name: mariadb
        restart: always
    wordpress:
        conainer_name: wordpress
        restart: always
```

## Monitoring

```bash
# check MEM usage
docker stats --no-stream <container>
```