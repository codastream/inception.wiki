# Concepts

- proxy : a server that forwards a request. *forward proxy* is client side, and *reverse proxy* is server-side. Nginx can be used as a reverse proxy for load balancing, security (masking the architecture and IP of backend servers), encrypted traffic handling (forwarding decrypted HTTPS requests to the backend), caching, routing or compression purposes.
- virtual host : method to host many sites on a single server machine or IP address. The most common type is "name based" : the server will match the `Host` header provided by the client against its virtual server blocks. Each virtual host block defines :
    - the domain names it responds to - through `server_name` in Nginx
    - the document root
    - the log files
    - SSL certificates
    - specific rules
- TLS protocol
    - https://en.wikipedia.org/wiki/OCSP_stapling
- FastCGI 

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
set $certificate "/etc/nginx/ssl/inception.crt"
set $certificate_key "/etc/nginx/ssl/inception.key"

user                                www;
error_log                           /var/log/nginx/error.log warn;

http {
    include                         /etc/nginx/mime.types;
    default_type                    application/octet-stream;
    sendfile                        on;
    access_log                      /var/log/nginx/access.log;
    keepalive_timeout               65;
    
    # redirection without TLS
    server {
        listen                      80;
        listen                      [::]:80;
        server_name                 localhost;
        return                      301 https://$host$request_uri;
    }

    # configuration with TLS
    server {
        listen                      443 ssl;
        listen                      [::]:443 ssl;
        server_name                 localhost;
        http2                       on;
        ssl_certificate             $certificate;
        ssl_certificate_key         $certificate_key;
        ssl_protocols               TLSv1.2 TLSv1.3;
        ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:DHE-RSA-CHACHA20-POLY1305;
        ssl_prefer_server_ciphers   on;
        ssl_ecdh_curve              X25519:prime256v1:secp384r1;
        add_header Strict-Transport-Security "max-age=63072000" always;
        root                        /var/www/wordpress;
        client_max_body_size        32m;        
        index                       index.html index.htm index.php;
        error_page                  500 502 503 504 /50x.html;
        location / {
            try_files $uri $uri/    /index.php?$args;
        }
        location ~ \.php$ {
            include                 fastcgi_params;
            fastcgi_pass            wordpress:9000;
            fastcgi_param           SCRIPT_FILENAME $document_root$fastcgi_script_name;
            fastcgi_index           index.php;

            include                 snippets/fastcgi-php.conf;
        }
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
- option `-nodes` creates a key without password

```bash
if [ ! -f /etc/nginx/certs/mycert.crt ]; then
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout /etc/nginx/certs/mycert.key \
    -out /etc/nginx/certs/mycert.crt \
    -subj "/CN=FR/ST=NA/L=Angouleme/O=42/OU=42Angouleme/CN=xxx.42.fr/UID=xxx"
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
RUN apk add --no-cache nginx openssl curl vim sudo -y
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
https://ssl-config.mozilla.org/#server=nginx&version=1.27.3&config=intermediate&openssl=3.4.0&guideline=5.7
https://rdr-it.com/nginx-configurer-le-cache-fastcgi-avec-wordpress/
https://korben.info/securiser-facilement-gratuitement-site-https.html 

LLMs