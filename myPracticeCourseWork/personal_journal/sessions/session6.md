[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 6

## Topics covered
*What topics were covered in this session*
* Docker Compose: defining several containers in one `docker-compose.yaml` file and running them together
* Building an image from a Dockerfile inside Compose vs using a pre-built image from Docker Hub
* Injecting files and folders from the host into a container with volumes
* Using environment variables (`.env` file) in a compose file
* Multi-container apps: WordPress with a MariaDB database
* Load balancing several WordPress containers behind NGINX with HTTPS (TLS termination)
* Compose vs Kubernetes: Compose is fine for local labs and small production; Kubernetes is used for large cloud systems

## Personal Notes and research following this session
*Which class sessions and personal research refers to technology in this proposal. Link to examples.*
* Session notes: [Docker orchestration with docker compose](../../../sessions/session6/docs/sessionNotes.md)
* Example 6-1: [docker-compose-examples/example6-1](../../../sessions/session6/docker-compose-examples/example6-1)
* Docker documentation: [Docker Compose](https://docs.docker.com/compose/)

### `docker run` vs Docker Compose
* In session 5 I started each container with its own long `docker run` command (port, name, image), and had to build the image separately first
* With Compose, both containers, their ports, names and the build step are written once in `docker-compose.yaml`. One `docker compose up -d` starts everything and `docker compose down` stops it all
* Compose also creates a network for the project automatically (`example6-1_default`), so the containers can talk to each other
* For one quick container `docker run` is fine, but for anything with more than one container Compose is easier to repeat and to keep in Git

## Exercises and results
*What exercises did you complete. What results. Screen shots and notes*

### Example 6-1: two Apache containers built with Compose
* The compose file defines two services:
  * `apache-1`: builds the `my-apache2` image from the Dockerfile in `container-fs/apache2`, on port 8081
  * `apache-2`: uses the same `my-apache2` image, on port 8082
* The Dockerfile is the same one I wrote in session 5 (`ubuntu:22.04` + Apache, run in the foreground)
* First tried `get-service docker-desktop` in PowerShell to check Docker was running. It failed because Docker Desktop isn't a Windows service with that name. The Docker Desktop window showed "Engine running", so that was enough

#### Building the image
* Ran `docker compose build`
* Took 16.2 seconds. This time the `RUN apt-get update && apt-get install -y apache2` step was not cached, so it downloaded and installed Apache (10.7 s)

![docker compose build](../images/w6-docker-build.png)

#### Starting the containers
* My first attempt failed with `unknown shorthand flag: 'u' in -up`. I had pasted part of the prompt into the command by mistake. Re-typed it as `docker compose up -d`
* Compose created the network `example6-1_default` and started `apache-1` and `apache-2`
* `docker ps` and `docker compose ps` both showed the two containers on 8081 and 8082. `docker compose ps` only lists this project's containers and adds a `SERVICE` column

![docker compose up and ps](../images/w6-docker-build-up.png)

### Still to do
* Example 6-1: check both pages in the browser, look at the logs with `docker compose logs -f apache-1`, then shut down with `docker compose down`
* Example 6-2: pre-built `ubuntu/apache2` image, `.env` variable and a mounted HTML folder
* Example 6-3: WordPress with MariaDB and the wordpress-cli setup container
* Example 6-4: three WordPress containers behind an NGINX load balancer with HTTPS, and test the round-robin with the logs
* Exercise 6.2: run one or two examples from Docker's [awesome-compose](https://github.com/docker/awesome-compose) repo and explain how they work

## Summary of learning
*What did you learn through these exercises*
* One compose file can build an image and run several containers from it
* `docker compose up -d` and `down` replace several `docker run`, `stop` and `rm` commands
* Compose creates a default network for each project
* `docker compose ps` shows only the containers in the current project, while `docker ps` shows everything running
