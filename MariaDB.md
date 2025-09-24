# Features

# Installing on Alpine

```bash
```

## SQL syntax

- `var` for identifiers (db name, ...)
- 'var' for string literals (password,...)


## initializing

```bash
/etc/init.d/mariadb setup
# start
rc-service mariadb start
# start service on boot time
rc-update add mariadb default

mariadb-secure-installation

```
## mysql CLI

`mysql -e` : execute SQL commands in the command line

## configuration

```conf
[mysqld]
datadir =/var/lib/mysql
socket = /run/mysqld/mysqld.sock
bind_address = *
port = 3306
user = mysql
```
## Dockerfile

```Docker
FROM alpine:3.21

# install server client
# shadow for user management ontop of Alpine busybox adduser / addgroup
# vim and sudo for debug
RUN apk add --no-cache\
    mariadb \
    mariadb-client \
    vim sudo

# -S option for system groups and users
RUN addgroup -S mysql && adduser -S mysql -G mysql \
  && mkdir -p /var/lib/mysql /run/mysqld \
  && chown -R mysql:mysql /var/lib/mysql /run/mysql

COPY conf/50-server.cnf /etc/mysql/mariqdb.conf.d/50-server.cnf

# indicates where to persist data on container
VOLUME /var/lib/mysql

EXPOSE 3306

ENTRYPOINT ["/setup.sh"]

CMD ["mysqld_safe"]
```

### setup

```bash
#!/bin/bash

# -e stop if a command fail
# -u unset variables as errors
# -o pipefail error if an intermediate command fails in a pipe
set -euo pipefail

# start in background
mysqld_safe --skip-networking & pid="$!"

# wait
until mysqladmin ping >/dev/null 2>&1; do
    echo "Waiting for MariaDB to start..."
    sleep 2
done

# create DB
mysql -uroot <<-EOSQL
  CREATE DATABASE IF NOT EXISTS \`${SQL_DATABASE}\` CHARACTER SET utf8 COLLATE utf8_general_ci;

  CREATE USER IF NOT EXISTS \`${SQL_USER}\`@'localhost' IDENTIFIED BY '${SQL_PASSWORD}';

  GRANT ALL PRIVILEGES ON \`${SQL_DATABASE}\`.* TO \`${SQL_USER}\`@'%' IDENTIFIED BY '${SQL_PASSWORD}';

  ALTER USER 'root'@'localhost' IDENTIFIED BY '${SQL_ROOT_PASSWORD}';

  FLUSH PRIVILEGES;
EOSQL

# refresh
mysqladmin -uroot -p'${SQL_ROOT_PASSWORD}' shutdown

exec "$@"

```

## usage

```sql
show databases;
```

# Sources

https://www.ubuntumint.com/install-mariadb-alpine-linux/
https://wiki.alpinelinux.org/wiki/MySQL
