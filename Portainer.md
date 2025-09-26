# Presentation

Portainer is an opensource, graphical Docker and Kubernetes management

Features:
- container management (launch, stop, restart, delete, ) and log visualization
- image management
- networks and volumes management
- user management (RBAC), integration with LDAP and OAuth for authentication
- monitoring (CPU, memory and disk usage) 

Architecture 
- server and agent

Alternatives
- Docker Swarm
- Rancher (integration with DevOps tools)
- OpenShift : Kubernetes platform
- Lens : Kubernetes IDE
- Shipyard : https://shipyard-project.com/
- Ctop : 
  - terminal run
  - https://github.com/bcicen/ctop

# Setup

```bash
docker volume create portainer_data
docker run -d -p 8000:8000 -p 9443:9443 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce:lts

```

# Dockerfile

```Docker

FROM alpine

RUN

CMD
```

# Sources

https://docs.portainer.io/
https://docs.portainer.io/start/install-ce/server/docker/linux