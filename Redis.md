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

# Commands

- `SET` key value
- `GET` key
- `DEL` key
- `INCR` key
- `LPUSH`list elem : adds an element at the start of a list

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

# Source

https://redis.io/docs/latest/
https://redis.io/docs/latest/operate/oss_and_stack/install/install-stack/apt/
https://redis.io/docs/latest/commands/

https://www.youtube.com/watch?v=G1rOthIU-uo
https://www.youtube.com/watch?v=XCsS_NVAa1g
https://www.manning.com/books/redis-in-action
https://medium.com/@deepakkumar21158/how-redis-works-and-what-makes-it-so-fast-5f749770fe68