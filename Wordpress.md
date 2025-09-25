# Presentation

# Internal APIs
- REST
- Options
- Plugins
- Theme

# CLI

- `wp admin`
- `wp db create|drop|reset|query|...`
- `wp core check-update|update|download|verify-checksums|install|...`
- `wp user list|create|update|delete|...`


# Features
## plugins
## hooks
## shortcodes
## blocks (Gutenberg)

# Config

## PHP
```
clear_env=no
listen=wordpress:9000
```


## WP

```
```

```bash
#!/bin/sh

@echo "===Configurating Wordpress==="
wp config create \
  --allow-root \
  --dbname=$SQL_DATABASE \
  --dbuser=$SQL_USER \
  --dbpass=$SQL_PASSWORD \
  --dbhost=mariadb:3306 \
  --path='/var/www/wordpress'

wp core install \
  --url=$WP_URL \
  --title="Inception"\
  --admin_user=$WP_ADMIN \
  --admin_password=$WP_ADMIN_PASSWORD \
  --admin_email=$WP_ADMIN_EMAIL \
  --skip-email

wp user create \
  $WP_USER_LOGIN \
  $WP_USER_EMAIL \
  --user_pass=$WP_USER_PASSWORD

```

# Dockerfile

```Docker
FROM alpine:3.21

ARG WP_ARCHIVE=wordpress-6.8.2-fr_FR.tar.gz

RUN apk add --no-cache php84\
  php84-fpm \ # fastCGI process manager
  php84-mysqlnd \ # mysql native driver
  php84-opcache \ # storing precompiled bytecode in memory
  php84-pdo \ # php data objects
  php84-pdo_mysql \
  php84-json \ # required for REST API
  php-mbstring \ # multibyte string functions - for UTF-8
  php84-curl \ # for updates and API calls
  php84-gd \ # graphic library
  php84-zip \ # zip archive support
  mariadb-client

# -P for destination
RUN wget https://fr.wordpress.org/wordpress-6.8.2-fr_FR.tar.gz -P /var/www \
  && cd /var/www
  && tar -xzf $(WP_ARCHIVE)
  && rm $(WP_ARCHIVE)
  && chown -R root:root /var/www/wordpress
  
RUN wget https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar -P /usr/local/bin/wp \
  && chmod +x /usr/local/bin/wp/wp-cli.phar

ENTRYPOINT /setup.sh

CMD ["/usr/sbin/php-fpm8.4", "-F;"]

```

# Sources

https://make.wordpress.org/cli/handbook/
