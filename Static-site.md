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

# Testing

- check configuration with `lighttpd -t -f /etc/lighttpd/lighttpd.conf`

# Source

https://en.wikipedia.org/wiki/Lighttpd
https://doc.ubuntu-fr.org/lighttpd
https://redmine.lighttpd.net/projects/lighttpd/wiki/tutorialconfiguration
https://redmine.lighttpd.net/projects/lighttpd/repository/14/revisions/master/entry/doc/config/lighttpd.conf
https://redmine.lighttpd.net/projects/lighttpd/wiki/Docs#Modules