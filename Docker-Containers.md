There are three Dockerfiles at the top level of the Hermes repository. Three Docker images built from these Dockerfiles are available on [Docker Hub](https://hub.docker.com/orgs/hdfgroup):
- [`hdfgroup/hermes:latest`](https://hub.docker.com/repository/docker/hdfgroup/hermes) - Hermes pre-built & ready to go
- [`hdfgroup/hermes-dev:latest`](https://hub.docker.com/repository/docker/hdfgroup/hermes-dev) - For Hermes developers
- [`hdfgroup/hermes-deps:latest`](https://hub.docker.com/repository/docker/hdfgroup/hermes-deps) - For testers

Running one of these docker containers usually involves mounting volumes or directories of the host system in the docker container via the `-v` option of the `docker run` command, for example:
```
docker run --rm -it -v <host mount point1>:<container mount point1> \
                    -v <host mount point2>:<container mount point2> \
                    ... \
           --entrypoint bash <container image ID>
```


