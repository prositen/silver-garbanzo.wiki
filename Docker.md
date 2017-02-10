# Docker
[Docker docs](https://docs.docker.com/) | [Command line reference](https://docs.docker.com/engine/reference/commandline/)

## Accessing private repositories

### Ubuntu 14.04
Add --insecure-registry <repo name> to DOCKER_OPTS in your /etc/default/docker[.io] and restart docker

### Ubuntu 15.04 and later using systemd

Edit /etc/systemd/system/multi-user.target.wants/docker.service

    ExecStart=/usr/bin/docker daemon -H fd:// --insecure-registry=<repo name>

Reload docker

    sudo systemctl daemon-reload
    sudo service docker restart

### OS X / Windows

Add `--insecure-registry <repo name>` to the virtual machine's profile file, then restart the machine.

    $ docker-machine ssh default
    $ sudo vi /var/lib/boot2docker/profile
  
    EXTRA_ARGS='
    --label provider=virtualbox --insecure-registry <repo name> 
    '
 
    $ exit
    $ docker-machine restart


## Login to registry

    docker login <repo name>

This saves your credentials in ~/.docker/config.json 

## Build an image

    docker build -t [<repo name>/]<image name> -f path/to/Dockerfile .

Skip the -f parameter to use the Dockerfile in the current directory. Repo name is only needed if you're uploading to a private repository.

## Run container

[Reference: run](https://docs.docker.com/engine/reference/commandline/run/) | `man docker-run`

    docker run <image name>

Creates a new instance of your image and starts it.  This corresponds to running docker create followed by docker start.

### Interesting parameters

| Parameter | What |
| --- | ---|
| -p hostPort:containerPort | Maps ports in the container to ports on the host |
| --cidfile="/path/to/file"| Write the container ID to a file |
| --rm | Remove container on exit |
| -d | Run container in background. Can't be combined with --rm |
| --name | Assign a name to the container |
| -v /host/directory:/container/directory | Mount a host directory on the container |


## Show running containers
    docker ps [-a]

With the -a switch, show also the exited containers.

## Stop/restart a container
    docker stop <image name>

This will not delete the image. You can start it again with `docker start <image name>`

## Run bash in running container
docker exec -ti <image or container name> /bin/bash

## Delete container
    docker rm <container name>

## Cleanup 
[docker-cleanup.bash](../blob/master/docker/docker-cleanup.bash)

Delete all exited containers

    docker ps -q -f status=exited | xargs --no-run-if-empty docker rm

Delete image

    docker rmi <image name>

Delete dangling images

    docker images --quiet --filter=dangling=true | xargs --no-run-if-empty docker rmi

