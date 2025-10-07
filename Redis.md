# Presentation

REmote DIctionary Server is an open-source, in-memory database storing data as key-value pairs. It is quick, simple and polyvalent

- in-memory : RAM storage allows quick access (usecs)
- persistence : can store data on hard drive to avoid losses
- rich datasets : strings, lists, sets, sorted sets, hashes, streams, ...
- replication 
- high avaibility through Redis Sentinel
- atomicity

Redis can be used for : 
- caching
- session storage
- message broker through Redis Pub/Sub
- leaderboards
- task queue

Which objects will be cached for Wordpress ?
- query results

Can be used alongside Nginx microcaching
It can be completed with a page cache

Which objects should we not cache ?
- sessions

# Commands

- `SET` key value
- `GET` key
- `DEL` key
- `INCR` key
- `LPUSH`list elem : adds an element at the start of a list
- `INFO`
- `MONITOR`
- `MEMORY STATS`

# Dockerfile

```Docker
FROM debian:

RUN apt-get install lsb-release \
  curl \
  gpg \
  && curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg \
  && chmod 644 /usr/share/keyrings/redis-archive-keyring.gpg \
  && echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list \
  && apt-get update \
  && apt-get install redis=6.7.4.3-1r11~jammy1

CMD [""]

```

## Configuration
### Redis server

> [!NOTE]
> protect rebuilds with spaced TTL and locks to avoid Thundering Herd : when a cache content expires and many simultaneous request rebuild it

Metrics
- TTFB : time to first build
- First contentful paint
- server response time
- Keyspace hits/misses ?
- evicted keys
- expired keys : if too many, TTL is too short
- used_memory
- mem_fragmentation_ratio
- connected_clients
- blocked_clients

Help identify bottlenecks

in `/etc/redis/redis.conf`
```
// redis.conf 
maxmemory 256mb
maxmemory-policy allkeys-lru
requirepass Mot de passe secret123
```

### Wordpress

in `/var/www/wordpress/wp-config.php` or using CLI

eviction policy
```php
// wp-config.php
// 1 day
define('WP_REDIS_MAXTTL', '86400') ;
```

sockets conf
```php
// wp-config.php
define('WP_REDIS_SCHEME', 'unix') ;
define('WP_REDIS_PATH', '/tmp/redis.sock') ;
```

```php
// wp-config.php
define('WP_REDIS_PASSWORD', 'strong') ;
```


# Checking installation

- in WP container `wp redis status --allow-root`
- in Redis container : tail logs or run `redis-cli ping`

# Source

https://redis.io/docs/latest/
https://redis.io/docs/latest/operate/oss_and_stack/install/install-stack/apt/
https://redis.io/docs/latest/commands/

https://www.youtube.com/watch?v=G1rOthIU-uo
https://www.youtube.com/watch?v=XCsS_NVAa1g
https://www.manning.com/books/redis-in-action
https://medium.com/@deepakkumar21158/how-redis-works-and-what-makes-it-so-fast-5f749770fe68
https://webhosting.de/fr/configuration-de-la-mise-en-cache-wordpress-redis-accelerer-les-performances-9324/

