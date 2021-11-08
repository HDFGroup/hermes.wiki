There are three Dockerfiles at the top level of the Hermes repository. Three Docker images built from these Dockerfiles are available on [Docker Hub](https://hub.docker.com/orgs/hdfgroup):
- [hermes](https://hub.docker.com/repository/docker/hdfgroup/hermes)
- [hermes-dev](https://hub.docker.com/repository/docker/hdfgroup/hermes-dev)
- [hermes-deps](https://hub.docker.com/repository/docker/hdfgroup/hermes-deps)


```
docker run --rm -it -v <host mount point>:<container mount point>  --entrypoint bash <container image ID>
```

