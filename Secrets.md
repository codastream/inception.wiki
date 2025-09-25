- not exposed as environment variables
- accessed from memory-only filesystem at /run/secrets
  - one file per secret
- only services granted access can read them

## Standalone container

- mount a folder with secrets
`docker run -d -v $(pwd)/secrets:/run/secrets <image>`

## Docker Swarm
- create
`echo "<secret>" | docker secret create <secret_name> -`
- deploy a service using the secret
`docker service create --name <name> --secret <secret_name> <Mimage>
- access the secret
`cat /run/secrets/<secret_name>`