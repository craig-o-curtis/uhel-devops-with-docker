# DevOps with Docker, Fall 2026

https://courses.mooc.fi/org/uh-cs/courses/devops-with-docker-fall-2026/chapter-1

## Intro

```bash
docker container run hello-world
# Shorthand
docker run hello-world
```

## Images vs. Containers

Image

- ex: recipe and ingredients; blueprint
- never changes
- start with base image, add new layers to it

Example docker file

```
FROM <image>:<tag>

RUN <install some dependencies>

CMD <command that is executed on `docker container run`>
```


Container
- ex: ready meal; the instance
- contain the application and deps; isolated environments , can interact with eachother and the host machine via TCP, UDP

```bash

```


## Commands

```bash
# list all images
docker image ls
# build image
docker image build
# remove image 
docker rmi

# list running containers
docker container ls
# list all containers
docker container ls -a
# shorthand
docker ps
docker ps -a

# run container
docker container run <image>

# remove
docker image rm <image>
docker container rm <container-id>

# remove all stopped 
docker image prune
docker container prune
# DANGER - remove all
docker system prune
# DANGER -= remove all stopped containers and all images without at least 1 container associated to them
docker system prune -a

# Download with pull
docker image pull hello-world
```


<!-- Practice -->

```bash
# T1 run and block
docker run nginx
# T2 confirm
docker container ls


# Run and exit in detached mode
docker run -d nginx (name is kind_lederberg)
# Stop
docker container stop kind_lederberg
docker stop
# force 
docker container rm --force kind_lederberg
docker rm

# execute a command inside the container
docker container exec <container>
docker exec
```


shorthand table
| command | shorthand | desc | 
| docker image ls | docker images | list all images |
| docker image rm <image> | docker rmi <image> | remove image |
| docker image pull <image> | docker pull <image> | pull an image from registry |
| docker container ls -a | docker ps -a | list all containers |
| docker container run <image> | docker run <image> | run a container from an image |
| docker container rm <container> | docker rm <container> | removes a container |
docker container stop <containerr> | docker stop <container> | docker stop <container> | stop a container
| docker container exec <coontainer> | docker exec <container> | execute a command in a container |

To stop, and remove all images one can use a sequence of commands
docker stop $(docker ps -aq)
docker rm $(docker ps -aq)
docker rmi $(docker images -q)
where -a means all, -q means quiet, so the list created by docker ps contains just the ids containers and docker images the list of image ids to be removed.


<!-- Running ubuntu -->

Gets but cannot interact
```bash
$ docker run ubuntu
  Unable to find image 'ubuntu:latest' locally
  latest: Pulling from library/ubuntu
  83ee3a23efb7: Pull complete
  db98fc6f11f0: Pull complete
  f611acd52c6c: Pull complete
  Digest: sha256:703218c0465075f4425e58fac086e09e1de5c340b12976ab9eb8ad26615c3715
  Status: Downloaded newer image for ubuntu:latest
```

In terminal cannot interact
- `-t` is a tty, a shell basically
```bash
$ docker run -t ubuntu
  root@f83969ce2cd1:/#
```

In terminal can interact
- `-i` flag instructs to pass STDIN to the container
```
$ docker run -it ubuntu
  root@2eb70ecf5789:/# ls
  bin  boot  dev  etc  home  lib  lib32  lib64  libx32  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
```

## Chapter 2

```bash
docker run -d -it --name looper ubuntu sh -c 'while true; do date; sleep 1; done'
```
- -d run in detached mode
- -it = -i -t = interact with the container by using command line
- -c tells to read commands inside the quotes
- --name looper = give name to the container

check logs

```bash
$ docker logs -f looper
  Sat Mar  1 15:51:29 UTC 2025
  Sat Mar  1 15:51:30 UTC 2025
  Sat Mar  1 15:51:31 UTC 2025
  ...
```

```bash
docker pause looper
docker unpause looper
# attach a sedond terminal
docker attach looper
# attach but allow to ctrl c and not stop
 docker attach --no-stdin looper
```

docker exec
```bash
docker exec looper ls -la
```

Start bash terminal 
```bash
docker exec -it looper bash
```

```bash
socker kill looper
```

remove automatically after exist
- `--rm` to remove automatically after exited
```bash
docker run -d --rm -it --name looper-it ubuntu sh -c 'while true; do date; sleep 1; done'
```

Exercise 1.3 steps

```bash
# download and start
docker run -d --name tester devopsdockeruh/simple-web-service:ubuntu
# bash into it
docker exec -it tester bash
# 
```

Getting Nano for ubuntu

```bash
docker run -it ubuntu
apt-get update
# apt-get install -y nano
# I hate nano, use micro instead
apt-get install -y micro
cd tmp/
nano tmp_file.txt
```


Exercise 1.4

```text
Start a Ubuntu image in interactive mode with the following script sh -c 'while true; do echo "Input website:"; read website; echo "Searching.."; sleep 1; curl http://$website; done
```

```bash
docker run -it --name website-checker ubuntu sh -c 'while true; do echo "Input website:"; read website; echo "Searching.."; sleep 1; curl http://$website; done'
```

Then we need to install curl in the container
```
apt-get install -y curl
```

SO just simply make an image
then install curl
THen exec run the command

```bash
# T1
docker run -it --name website-checker ubuntu 

# T2

apt-get update && apt-get install -y curl
curl --version
```


## Chapter 2

Searching images
```
docker search <image-name>
```
Can search other registries like Quay - need to pull it first
```
docker pull quay.io/podman/hello
```

### Specific versions
```
docker pull ubuntu:25.10
```

### Tagging local images for convenience
```
docker tag ubuntu:52.10 ubuntu:local_testing
```

### Building Images

Create a file
```bash
cat << 'EOF' > hello.sh
#!/bin/sh
echo "Hello, docker!"
EOF
```

Make it executable so it can be run directly

```bash
chmod +x hello.sh
```

Run
```bash
bash hello.sh
# OR
./hello.sh
```

Create DockerFile - see src/chapter-2

Build image
```bash
docker build -t hello-docker .
```

Run
```bash
docker run -it --name helloo hello-docker
# OR simply
docker run -it hello-docker sh
# OR in T1
docker run -it hello-docker sh
# in T2, find name (blissful_mendeleev)
docker ps
# T2 you can copy files from local into the container
docker cp ./example.txt blissful_mendeleev:/usr/src/app/
# T2 Check diff
docker diff blissful_mendeleev
```

Example diff

- C = Changed
- A = Added
- D = Deleted

```bash
 docker diff blissful_mendeleev
C /root
A /root/.ash_history
C /usr
C /usr/src
C /usr/src/app
A /usr/src/app/additional.txt
```

save changes to a NEW image
```bash
docker commit blissful_mendeleev hello-docker-additional
```
NOTE - it's better to change the DockerFile, and NOT use docker diff docker commit commands
Just a simple version-controlled Dockerfile

<!-- Now in Dockerfile just add the `RUN touch additional.txt` (in this latest commit) -->
Then rerun a build, with version 
```bash
docker build -t hello-docker:v2
```

We can build from different docker files
```bash
docker build -t tester -f Dockerfile.testing .
```


## CH2_4 yt-dip

- a program that downloads YouTube and Imgru videos
- install [https://github.com/yt-dlp/yt-dlp/wiki/Installation](https://github.com/yt-dlp/yt-dlp/wiki/Installation)
so on linux `curl -L https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp -o /usr/local/bin/yt-dlp`
- need curl, need python3, need ffmpeg

example docker file

```Dockerfile

# Start
FROM ubuntu:24.04

WORKDIR /mydir

# Installs - curl, yt-dlp, ffmpeg, and python3-pip
RUN apt-get update && apt-get install -y curl ffmpeg python3
# -L is for following redirects, -o is for output file
RUN curl -L https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp -o /usr/local/bin/yt-dlp

# a+rx is for all users to have read and execute permissions
RUN chmod a+rx /usr/local/bin/yt-dlp

CMD ["/usr/local/bin/yt-dlp"]
```

build with `docker build -t yt-dlp .`
run with `run yt-dlp`
But then `docker run yt-dlp https://www.youtube.com/watch?v=uTZSILGTsk` fails

Fix with using `ENTRYPOINT` instead of `CMD`, so `ENTRYPOINT ["/usr/local/bin/yt-dlp"]`

test with `docker run yt-dlp https://www.youtube.com/watch?v=uTZSILGTskA`

- the above is the exec form, but shell form can be used when using envvar like $MYSQL_PASSWORD etc

Example table:
| Dockerfile	| Resulting command |
| ENTRYPOINT /bin/ping -c 3 | /bin/sh -c '/bin/ping -c 3' /bin/sh -c |
| CMD localhost | localhost |
| ENTRYPOINT ["/bin/ping","-c","3"] | /bin/ping -c 3 /bin/sh -c localhost |
| CMD localhost | |
| ENTRYPOINT /bin/ping -c 3 | /bin/sh -c '/bin/ping -c 3' localhost |
| CMD ["localhost"] | |
| ENTRYPOINT ["/bin/ping","-c","3"] | /bin/ping -c 3 localhost |
| CMD ["localhost"]| |

* Mostly we can ignore ENTRYPOINT when building images, only use CMD

NOTE 1_07 v1 vs v2
- V1 - start with `docker run -it curler`, then enter website
- V2 - `docker run -it curler-v2` but pass arg so `docker run curler-v2 helsinki.fi`



## Docker Volumes

- Store to host machine
- Outside container's ephemeral storage

- can use `-v` option in ducker run for `volume`, to connect to host machine - a shared dir between host machine and container
- volumes also for file sharing between containers
- `docker run -v "$(pwd):/mydir" yt-dlp https://www.youtube.com/watch?v=saEpkcVi1d4`
- or can use `mount` option
- `docker run --mount type=bind,src=$(pwd),dst=/mydir yt-dlp https://www.youtube.com/watch?v=saEpkcVi1d4`

- can also point to a single file for ex `-v "$(pwd)/material.md:/mydir/material.md"`


## Review
- Start a container, give a name `docker run --name my-container ubuntu`
- Stop `docker stop my-container`
- restart `docker start my-container` 
- restart interactively `docker start my-container -a`

## 1_11 notes

- `docker build . -t java-spring && docker run --rm -p 127.0.0.1:8080:8080 java-spring`
- `--rm` removes container after it stops
- `-t java-spring`  tags the image with the name `java-spring` 



## Publishing to Docker Hub

### build image

```bash
docker build -t <image-name> .
```

### login

```bash
docker login
```

### publish

```bash
docker push <user-name>/<image-name>:latest
```

### subsequent updates
```bash
docker build -t <user-name>/<image-name>:1.1 -t <user-name>/<image-name>:latest .
docker push <user-name>/<image-name>:1.1
docker push <user-name>/<image-name>:latest
```

1_15
Project at [https://hub.docker.com/repository/docker/craigocurtis/hello-docker](https://hub.docker.com/repository/docker/craigocurtis/hello-docker)