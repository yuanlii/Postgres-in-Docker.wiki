Mainly reference from [Docker curriculum](https://docker-curriculum.com/);
More learning materials or Q&A can be seen in [official documentation](https://docs.docker.com/docker-for-mac/install/) and [documentation here](https://docs.docker.com/get-started/)

### Set up Docker on mac
- [official web page](https://hub.docker.com/editions/community/docker-ce-desktop-mac)

### Docker pull
Use docker pull to fetch image from Docker registry, and saves it to our system:
```
$ docker pull busybox
```
Can think of as downloading image. 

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
$ docker ps -a
```
run more than just one command in a container:
```
$ docker run -it busybox sh
```
Running the run command with the -it flags attaches us to an interactive tty in the container. Now we can run as many commands in the container as we want.

*Docker creates a new container every time when you restart it

more about docker run function, can use the following:
```
docker run --help
```

### Docker remove

Use docker rm function to remove containers each time finished; otherwise, the containers will eat up disk space. Copy the container IDs and can remove them directly using the following:
```
$ docker rm 305297d7a235 ff0a5c3750b9
```
Can also remove all containers that have a status of exited:
```
$ docker rm $(docker ps -a -q -f status=exited)
```
- -q flag, only returns the numeric IDs
- -f filters output based on conditions provided
- --rm flag that can be passed to docker run which automatically deletes the container once it's exited from

Similar functions can be achieved using docker container prune, to remove all stopped containers:
```
$ docker container prune
```

use docker rmi => delete images that you no longer need by running:
```
$ docker rmi
```

### Understand Terms
* Image - is like a blueprint that forms the basis of container. Use __docker pull__ to download
* Containers 
  - Created from Docker images and run the actual application
  - create a container using __docker run__
* Docker Daemon - The background service running on the host that manages building, running and distributing Docker containers. 
* Docker Client - The command line tool that allows the user to interact with the daemon. 

*More can be seen in [official documentation](https://docker-curriculum.com/)

### Web apps with Docker 
```
$ docker run -d -P --name static-site prakhar1989/static-site
```
- -d will detach our terminal
- -P will publish all exposed ports to random ports; can also specify a customized port, see below
- --name corresponds to a name we want to give. 

We can see the ports by running the command:
```
$ docker port [CONTAINER] 
```
e.g.,
```
$ docker port static-site
```
The result shows as below:
```
Yuanlii:~ liyuan$ docker port static-site
443/tcp -> 0.0.0.0:32768
80/tcp -> 0.0.0.0:32769
```
Now can go to http://localhost:32769/ to check the result --> Viola! Successfully host a web app directly downloaded from docker image.

Can also specify a customized port:
```
$ docker run -p 8888:80 prakhar1989/static-site
```

run docker stop by giving the container ID to stop a detached container:
```
$ docker stop static-site
```

### Docker Images
workflow: build our own image => use that image to run our application locally => finally deploy on AWS to share 
*Can think of an image akin to a git repository - images can be committed with changes and have multiple versions. I

Two ways of getting a new Docker image:
* get it from a registry (such as the Docker Hub)
* create your own

can also search for images directly from the command line using 
```
$ docker search [OPTIONS] TERM
```
__Different types of images__:
- Base images - images that have no parent image, usually images with an OS like ubuntu, busybox or debian.
- Child images - images that build on base images and add additional functionality.
- Official images - images that are officially maintained and supported by the folks at Docker. 
- User images - images created and shared by users like you and me. Typically formatted as user/image-name. All user images are based on a base image. 

### Create an Image
__Step 1: Git clone a web app from github__, for example:
```
$ git clone https://github.com/prakhar1989/docker-curriculum.git
$ cd docker-curriculum/flask-app
```
__step 2: Create an image with the web app__
Need to build upon base image, using Python image:
```
python:3-onbuild
```
(the onbuild version handles requirements.txt and pip install)

__step 3: Dockerfile__
A Dockerfile is a simple text file that contains a list of commands that the Docker client calls while creating an image. 

Create an empty Dockerfile in app level, for example:
```
Yuanlii:flask-app liyuan$ touch Dockerfile
```
open Dockerfile:
```
Yuanlii:flask-app liyuan$ open Dockerfile
```
So far 小结：three components needed to build an image:
- a web app - 需要deploy的内容
- base image setp - 相当于准备好环境, handle requirements.txt
- Dockerfile - specify commands that is going to run

### Docker build 
Used to creating a Docker image from a Dockerfile
```
Yuanlii:flask-app liyuan$ docker build -t yuanlii/catnip .
```
The terminal output shows as below:
```
Yuanlii:flask-app liyuan$ docker run -p 8888:5000 yuanlii/catnip
 * Running on http://0.0.0.0:5000/ (Press CTRL+C to quit)
```
(*make sure to use your username registered in Docker as the prefix, i.e.,user_name/image_name)

Notice: The output means using port 5000 for the server inside the container, and exposed this externally on port 8888. Need to open localhost:8888 can see the web app.

### Docker on AWS
TODO: - [tutorial](https://docker-curriculum.com/)


### MISC
Linux command: use touch to create an empty file
```
$ touch XX
```
More can be seen in this [post](https://www.tecmint.com/8-pratical-examples-of-linux-touch-command/)