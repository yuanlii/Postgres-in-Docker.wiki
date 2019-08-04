### Set up Docker on mac
- [official web page](https://hub.docker.com/editions/community/docker-ce-desktop-mac)

### Docker pull
Use pull to fetch image from Docker registry, and saves it to our system:
```
$ docker pull busybox
```
use the docker images command to see a list of all images on your system:
```
$ docker images
```

### Docker run
run image:
```
$ docker run busybox
```

docker ps command shows you all containers that are currently running:
```
$ docker ps
```
can also use below to list all previous usage of container:
```
docker ps -a
```
run more than just one command in a container:
```
$ docker run -it busybox sh
```
Running the run command with the -it flags attaches us to an interactive tty in the container. 

