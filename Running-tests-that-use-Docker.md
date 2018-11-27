## Tips on running ITs using Docker

## Docker Build Tests

1. If you're not setting up SSL, youu might need to set:  "Expose daemon on tcp://localhost:2375 without TLS” (on Windows right-click icon then **Settings->General**).  Note this can be considered a security exposure.

## Docker Registry Tests (Push/Pull) 

**WARNING: This is another level of security exposure (see [here](https://docs.docker.com/registry/insecure/)).**

1. To do the push, you may need to add to your _Insecure Registries_  localhost:5000 (and I just added 127.0.0.1:5000 too). On Windows right-click icon then **Settings->Daemon**.

2. Be sure to start a registry container (see [here](https://docs.docker.com/registry/deploying/)), eg. `docker run -d -p 5000:5000 --restart=always --name registry registry:2`.

3. On Windows, set DOCKER_HOST :  `export DOCKER_HOST=tcp://localhost:2375`