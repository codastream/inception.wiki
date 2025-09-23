# Concepts

- proxy : a server that forwards a request. *forward proxy* is client side, and *reverse proxy* is server-side. Nginx can be used as a reverse proxy for load balancing, security (masking the architecture and IP of backend servers), encrypted traffic handling (forwarding decrypted HTTPS requests to the backend), caching, routing or compression purposes.
- virtual host : method to host many sites on a single server machine or IP address. The most common type is "name based" : the server will match the `Host` header provided by the client against its virtual server blocks. Each virtual host block defines :
    - the domain names it responds to - through `server_name` in Nginx
    - the document root
    - the log files
    - SSL certificates
    - specific rules

# Nginx configuration

- Nginx has its own format
    - can use predefined variables : 
        - `$host` : hostname from request header
        - `$uri` : current URI
        - `$request_uri` : full original request with arguments
        - `$document_root` : root directory for current request
        - `$remote_addr` : client IP address
        ...
    - can use custom variables : `set $my_var "value"`
    - can make variable value depend on others
- configuration file is made of
    - global context : worker processes, logs, ...
    - http context
    - server blocks representing virtual hosts
    - location blocks : rules for matching URI within a server
- hierarchy of contexts : main > events | [ http > server > location ]

```
    map $http_user_agent $is_mobile {
        default "false";
        "~(iPhone|Android)" "true";
    }
```

```
# redirect when not connected with https
set $domain "fpetit.42.fr"

user                                www;
error_log                           /var/log/nginx/error.log warn;

http {
    include                         /etc/nginx/mime.types;
    default_type                    application/octet-stream;
    sendfile                        on;
    access_log                      /var/log/nginx/access.log;
    keepalive_timeout               3000;
    
    # redirection without TLS
    server {
        listen                      80;
        listen                      [::]:80;
        server_name                 $domain www.$domain;
        return                      301 https://$host$request_uri;
    }

    # configuration with TLS
    server {
        listen                      443 ssl;
        listen                      [::]:443 ssl;
        server_name                 $domain www.$domain;
        root                        /var/www/html;
        client_max_body_size        32m;        
        index                       index.html index.htm index.php;
        error_page                  500 502 503 504 /50x.html;
        location = /50x.html {
            root                    /var/lib/nginx/html;
        }
    }
}
```

# Usage

## nginx start script

```bash
service nginx start
service nginx status
```

## manual checks

```bash
# check that the configuration is ok
nginx -t
# check the port nginx is listening to
netstat -tulpn | grep :443
```

# Certificate generation

### self-signed

- option `x509` creates a self-signed certificate, not verified by a Certification Authority

```bash
if [ ! -f /etc/nginx/certs/mycert.crt ]; then
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout /etc/nginx/certs/mycert.key \
    -out /etc/nginx/certs/mycert.crt \
    -subj "/CN=FR/ST=NA/L=Angouleme/O=42/OU=42Angouleme/CN=localhost"
fi

# execute final CMD
exec "$@"
```

how not to regenerate a different certificate at build time, and keep a constant identity ?

⚠️ security-wise the cert is inside the image

https://github.com/FiloSottile/mkcert : install a local Certificate Authority - but available through brew or from sources - requires `nss-tools`

# Dockerfile

```Dockerfile
ARG SETUP="setup_nginx.sh"

FROM alpine:3.17

# create user and group www
# create directory for html files
# creates directory /run/nginx for PID files and UNIX sockets used by fastCGI
RUN apk add --no-cache nginx openssl curl vim sudo
    && adduser -D -g 'www' www
    && mkdir -p /www /run/nginx
    && chown -R www:www /var/lib/nginx /www /run/nginx

COPY conf/nginx.conf /etc/nginx/nginx.conf
COPY scripts/${SETUP} ${SETUP}

RUN chmod +x /${SETUP}

EXPOSE 443

# prevents container to run as root
USER www

# -k for SSL
HEALTHCHECK --interval=30s --timeout=5s --retries=3 CMD curl -fk http://localhost/ || exit 1

ENTRYPOINT ["/${SETUP}"]

CMD ["nginx", "-g", "daemon off";]

```

# Sources
https://wiki.alpinelinux.org/wiki/Nginx
https://nginx.org/en/docs/beginners_guide.html
https://nginx.org/en/docs/varindex.html
https://www.ubuntumint.com/install-nginx-alpine-linux/
https://rdr-it.com/nginx-configurer-le-cache-fastcgi-avec-wordpress/
LLMs