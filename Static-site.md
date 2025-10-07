# Lighttpd

- open source
- written in C by [Jan Kneschke](https://jan.kneschke.de/)
- first released in 2003

## Features
- lightweight : < 1MB
- speed (metrics ?)
- single process with several threads
- authentication against LDAP or DBI
- virtual hosting
- WebDAV
- WebSocket
- TLS
- HTTP compression
- supports PHP, Perl, Ruby, Python via FastCGI
- Lua scripts via mod_magnet
...

## Cons
- does not support `.htaccess`
- no HTTP/3 support

# Dockerfile

```Docker
FROM alpine:stable

RUN apk update && apk add --no-cache lighttpd

RUN mkdir -p /var/www/html

# copy site and extract archive
ADD site.tar /var/www/html

COPY conf/lighttpd.conf /etc/lighttpd.conf

EXPOSE 80

# -f foreground
CMD [ "lighttpd", "-f", "/etc/lighttpd/lighttpd.conf" ]

```

# Configuration

```
server.document-root = "/var/www/html"
server.port = 80
# will switch to www after port acquisition
server.username = "www"
server.groupname = "www"
static-file.exclude-extensions = ( ".fcgi", ".php" )
index-file.names = ( "index.html" )
mimetype.assign = (
  ".html" => "text/html",
  ".css" => "text/css",
  ".js" => "application/javascript",
  ".jpg" => "image/jpeg",
  ".png" => "image/png"
)

```

# Setup

- check configuration with `lighttpd -t -f /etc/lighttpd/lighttpd.conf`
- restart `sudo service lighttpd restart`

# Source

https://en.wikipedia.org/wiki/Lighttpd
https://doc.ubuntu-fr.org/lighttpd
https://redmine.lighttpd.net/projects/lighttpd/wiki/tutorialconfiguration
https://redmine.lighttpd.net/projects/lighttpd/repository/14/revisions/master/entry/doc/config/lighttpd.conf
https://redmine.lighttpd.net/projects/lighttpd/wiki/Docs#Modules