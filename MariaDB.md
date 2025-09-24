# Features

# Installing on Alpine

```bash
```

## initializing

```bash
/etc/init.d/mariadb setup
# start
rc-service mariadb start
# start service on boot time
rc-update add mariadb default

mariadb-secure-installation

```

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
RUN addgroup -S mysql && adduser -S mysql -G mysql

COPY conf/50-server.cnf /etc/mysql/mariqdb.conf.d/50-server.cnf

# indicates where to persist data on container
VOLUME /var/lib/mysql

EXPOSE 3306

ENTRYPOINT ["/setup.sh"]

CMD ["mysqld" "--user=mysql" "--console;"]
```



## usage

```sql
show databases;
```

# Sources

https://www.ubuntumint.com/install-mariadb-alpine-linux/