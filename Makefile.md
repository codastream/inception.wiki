- create directories
    - /var/www/fpetit.42.fr/html
- set the ownership to the document root to nginx
    `chown -R nginx: /var/www/fpetit.42.fr`
- build docker images
    `cd nginx && docker build -t nginx .`