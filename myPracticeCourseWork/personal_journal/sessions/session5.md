[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 5

## Topics covered

*What topics were covered in this session*

* Why containers: they start faster and use fewer resources than full VMs because they share the host's kernel
* Images vs containers: an image is the template, a container is a running copy of it
* Docker Desktop and running Docker commands from PowerShell/terminal
* Running containers interactively (`-it`) and in the background (`-d`)
* Port mapping (`-p 8081:80`) and naming containers (`--name`)
* Installing software inside a running container by hand
* Writing a Dockerfile and building my own image with `docker build`
* Running more than one container from the same image
* Docker in an Ubuntu VM using Vagrant

## Personal Notes and research following this session

*Which class sessions and personal research refers to technology in this proposal. Link to examples.*

* Session notes: [Installing and using Docker Desktop](../../../sessions/session5/docs/InstalingAndUsingDockerDesktop.md)
* Docker Desktop Learning center walkthrough: "How do I run a container?"

### References for the commands and extra explanations

* [welcome-to-docker](https://github.com/docker/welcome-to-docker): Docker's sample app used in the lab
* [Dockerfile reference](https://docs.docker.com/reference/dockerfile/): `FROM`, `RUN`, `EXPOSE` and `CMD` used in my Dockerfile
* [Build cache](https://docs.docker.com/build/cache/): why rebuilding the image was quick after the first time
* PowerShell commands I used to create and edit the Dockerfile while also familiarizing myself with PowerShell's aliases:
  * `ni` (New-Item): create the file
  * `gc` (Get-Content): show the file contents
  * `ac` (Add-Content): add a line to the end of the file
  * `sc` (Set-Content): overwrite the whole file

### Installing Apache by hand vs using a Dockerfile

* By hand: I had to `exec` into the container, run `apt update`, install Apache and start it myself. Anything I install is lost if the container is deleted, and I would have to repeat every step for each new container
* Dockerfile: the steps are written down once, so every container built from the image is the same. The build is also quick after the first time because Docker caches layers
* I would use the Dockerfile for anything that needs to be repeated. The manual way was only useful for exploring and testing

## Exercises and results

*What exercises did you complete. What results. Screen shots and notes*

### Docker Desktop walkthroughs (Mac)

* Installed Docker Desktop on my MacBook and used its built-in terminal
* Walkthrough 1: ran the `welcome-to-docker` container, with the container's port 80 mapped to port 8088 on my laptop

![Docker Desktop containers list](../images/w5-docker-desktop.png)

* Walkthrough 2: cloned the sample app with `git clone`. The repo already has a Dockerfile, which starts from `node:18-alpine` and creates an `/app` folder
* Built the image with `docker build -t img .` and ran it on port 8089
* Result: `http://localhost:8089` showed the "You ran your first container" page

![First container in the browser](../images/w5-first-container.png)

### Exercise 5.1: Docker Desktop on Windows

#### Exploring an Ubuntu container

* Ran an `ubuntu:22.04` container
* `ifconfig` was not installed, so I installed `net-tools` with `apt`
* Container's `eth0` had the IP `172.17.0.2` on Docker's default network (`172.17.0.0/16`)

![ifconfig inside the container](../images/w5-ifconfig.png)

#### Installing Apache by hand

* Started a container in the background with port 8081 on my laptop mapped to port 80 in the container:
  * `docker run -t -d -p 8081:80 --name ubuntu1 ubuntu:22.04`
* `docker ps` showed it running with `0.0.0.0:8081->80/tcp`
* My first `docker exec ubuntu1 bash` returned straight to the prompt without opening a shell. I had missed `-it`. `docker exec -it ubuntu1 bash` worked and I was in as root
* Ran `apt update`

![Starting the container and apt update](../images/w5-docker-installing-apache2.png)

* Installed Apache with `apt install apache2 -y`

![Installing apache2](../images/w5-installing-apache2.png)

* Containers don't have systemd, so I used the older `service` command:
  * `service apache2 status` said it was already running
  * `service apache2 start`

![Apache status](../images/w5-apache2-status.png)

* Result: `http://localhost:8081` showed the Apache2 Ubuntu Default Page

![Apache default page](../images/w5-apache-webpage.png)

#### Building my own image with a Dockerfile

* Made the Dockerfile in a new folder `docker-apache2`
* Created an empty file with `ni`, tested writing to it with `ac 'hello'` and `gc`, then overwrote it with the real contents using `sc`:

```bash
FROM ubuntu:22.04

RUN apt-get update && apt-get install -y apache2

EXPOSE 80

CMD ["apachectl", "-D", "FOREGROUND"]
```

* Built the image with `docker build -t my-apache .`
* The build took 0.8 seconds. The `RUN apt-get ...` step showed `CACHED`, so Docker reused that layer from an earlier build instead of downloading Apache again

![Creating the Dockerfile and building my-apache](../images/w5-myapache-install.png)

#### Running two containers from my image

* `docker images` showed both images:
  * `ubuntu:22.04`: 120 MB on disk
  * `my-apache:latest`: 408 MB on disk (Ubuntu plus the Apache layer)
* Ran two containers from the same image on different ports:
  * `docker run -d -p 8081:80 --name apache-1 my-apache`
  * `docker run -d -p 8082:80 --name apache-2 my-apache`
* `docker ps` showed both running

![Creating both containers](../images/w5-myapache-container-creation.png)

* Result: Apache default page on both `localhost:8081` and `localhost:8082`

![Both Apache containers in the browser](../images/w5-running-both-apache-containers.png)

### Not completed

* Exercise 5.2 (Docker on an Ubuntu VM built with Vagrant, running the same `my-apache` image) was not completed in the time I had alongside other module work, so I have not compared running it in a VM with Docker Desktop

## Summary of learning

*What did you learn through these exercises*

* An image is the template and a container is a running copy. One image can run many containers, each on its own port
* `-it` is needed for an interactive shell; without it `docker exec` just returns
* Base images are very small, so even tools like `ifconfig` have to be installed
* Containers don't run systemd, so services are started with `service` or run in the foreground (`CMD ["apachectl", "-D", "FOREGROUND"]`)
* A Dockerfile makes the setup repeatable, and Docker caches each step as a layer so rebuilds are fast
* Each layer adds to the image size: `my-apache` is about 290 MB bigger than the Ubuntu base
