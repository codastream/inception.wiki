# FTP server

## protocol
## networking
modes
- active : client tells server which port to connect back : can cause issue with client firewalls
- passive : server tells client which port to connect = most common for containerized FTP servers
port
- 21 for control
- but we need to map a passive port range (ex 20000-20009:20000-20009)
## persistency
- will use wordpress volume
## security

> [!NOTE]
> user name and password are transmitted unencrypted in FTP
> if using an account with sudo rights with ftp, do it over ssh or an other secure protocol (POPs)

- server should chroot users to their home directory
- FTPS configuration (over SSL/TLS)
- strong password policies
- firewall rules : only trusted IPs

# Options
## vstpfd
Very Secure FTP Daemon
## Pure-FTPd
## ProFTPD
more flexible but complex to configure

# Image
```Docker
FROM alpine:stable

RUN apk update && apk add --no-cache vsftpd \
  && mkdir -p /home/vsftpd \
  && mkdir -p /var/log/vsftpd \
  && mkdir -p /etc/vsftpd \
  && chown -R ftp:ftp /home/vstftpd

#  sudo openssl req -new -x509 -days 365 -nodes -out /etc/ssl/private/vsftpd.cert.pem -keyout /etc/ssl/private/vsftpd.key.pem 

COPY conf/vastpd.conf /etc/vsftpd.conf
COPY tools/setup.sh /usr/sbin/
RUN chmod +x /usr/sbin/setup.sh

ENTRYPOINT [ "/usr/sbin/setup.sh" ]

CMD [ "/usr/sbin/vsftpd", "/etc/vsftpd/vsftpd.conf" ]
```

# Setup

```bash
#!/bin/sh

FTP_USR=$FTP_USR
FTP_PASSWORD=$(cat /run/secrets/ftp_password)

# configure user - choose UID matching host user
# /bin/false prevents shell login
adduser -u 1000 -D -G $FTP_USER -h /home/vsftpd/$FTP_USER -s /bin/false $FTP_USER
echo "$FTP_USER:$FTP_PASS" | /usr/sbin/chpasswd
chown -R $FTP_USER:$FTP_USER /home/vsftpd/$FTP_USER

# configure access to wp
chown -R $FTP_USER:$FTP_USER /var/www/wordpress
chmod -R 775 /var/www/wordpress
chmod -R 775 /var/www/wordpress/wp-content
chmod 775 /var/www/wordpress/wp-content/uploads

exec "$@"

```


# Configuration
env variables
- FTP_USR
- FTP_PORT_RANGE
secrets
- FTP_PASSWORD

Default vsftps config is very restrictive
- only anonymous account can log in in read-only

```conf
ftpd_banner=Welcome to inception ftp server

# allow anonymous connection
anonymous_enable=YES
anon_upload_enable=NO
anon_mkdir_write_enable=NO
anon_other_write_enable=NO
anon_world_readable_only=YES
anon_root=<Path_du_répertoire_anonyme>

# permissions for local users (necessary ?)
local_enable=YES
write_enable=YES
local_umask=022

# load users list
userlist_enable=YES

# No need to be root
chroot_local_user=NO
# Users will be chroot
chroot_list_enable=YES
chroot_list_file=/etc/vsftpd.chroot_list
allow_writeable_chroot=YES

# Monitoring
setproctitle_enable=YES

# SSL opts
ssl_enable=YES
allow_anon_ssl=NO
force_local_data_ssl=NO
force_local_logins_ssl=YES
ssl_tlsv1=YES
ssl_sslv2=YES
ssl_sslv3=YES

rsa_cert_file=/etc/ssl/private/vsftpd.cert.pem
rsa_private_key_file=/etc/ssl/private/vsftpd.key.pem

```

`/etc/vsftpd/chroot.list` (to be created with admin rights)
```
wpadmin
```

relaunch server after modifs `sudo service vsftpd reload`

## SSL

# Testing
- check connected users `ps -aef | grep vsftpd`
- logs `sudo tail -f /var/log/vsftpd.log`
## clients
FileZilla
ftp CLI
## logs
## netstat - lsof to check ports the FTP is listening on

# Sources
Gemini
https://doc.ubuntu-fr.org/vsftpd
https://www.digitalocean.com/community/tutorials/how-to-set-up-vsftpd-for-a-user-s-directory-on-debian-10