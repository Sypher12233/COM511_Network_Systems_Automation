[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 6

## Topics covered

*What topics were covered in this session*

* Docker Compose: defining several containers in one `docker-compose.yaml` file and running them together
* Building an image from a Dockerfile inside Compose vs using a pre-built image from Docker Hub
* Compose vs Kubernetes: Compose is fine for local labs and small production; Kubernetes is used for large cloud systems
* Variables from a `.env` file and mounting a host folder into the container (volumes)
* Multi-container app: WordPress with a MariaDB database and a setup container (wordpress-cli)
* Named volumes and a custom network with fixed IPs
* Load balancing three WordPress containers behind NGINX, with NGINX handling HTTPS (TLS termination)

## Personal Notes and research following this session

*Which class sessions and personal research refers to technology in this proposal. Link to examples.*

* Session notes: [Docker orchestration with docker compose](../../../sessions/session6/docs/sessionNotes.md)
* Example 6-1: [docker-compose-examples/example6-1](../../../sessions/session6/docker-compose-examples/example6-1)
* Example 6-2: [docker-compose-examples/example6-2](../../../sessions/session6/docker-compose-examples/example6-2)
* Example 6-3: [docker-compose-examples/example6-3](../../../sessions/session6/docker-compose-examples/example6-3)
* Example 6-4: [docker-compose-examples/example6-4](../../../sessions/session6/docker-compose-examples/example6-4)
* Docker documentation: [Docker Compose](https://docs.docker.com/compose/)

### References for the commands and extra explanations

* Compose commands:
  * [`docker compose ps`](https://docs.docker.com/reference/cli/docker/compose/ps/): lists only the current project's containers
  * [`docker container ls` / `docker ps -a`](https://docs.docker.com/reference/cli/docker/container/ls/): `-a` includes stopped containers
  * [`docker compose down`](https://docs.docker.com/reference/cli/docker/compose/down/): `-v` also removes named volumes
  * [`docker compose exec`](https://docs.docker.com/reference/cli/docker/compose/exec/): open a shell in a running service
* Compose file:
  * [Variable interpolation and `.env`](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/): `${VAR:-default}` syntax
  * [Services reference](https://docs.docker.com/reference/compose-file/services/): `ports`, `expose`, `depends_on`, `working_dir`
  * [Expose vs ports (Baeldung)](https://www.baeldung.com/ops/docker-compose-expose-vs-ports): easier explanation of the difference
  * [Networking in Compose](https://docs.docker.com/compose/how-tos/networking/): default project network, services reaching each other by name
  * [Volumes](https://docs.docker.com/engine/storage/volumes/) and [bind mounts](https://docs.docker.com/engine/storage/bind-mounts/): named volumes vs mounting a host folder
* Images used:
  * [ubuntu/apache2 on Docker Hub](https://hub.docker.com/r/ubuntu/apache2): Canonical's image, uses Pebble as its entrypoint
  * [Pebble](https://github.com/canonical/pebble): Canonical's lightweight service manager for containers
  * [WordPress official image](https://hub.docker.com/_/wordpress): `WORDPRESS_DB_*` variables and `wp-config-docker.php`
  * [WP-CLI `wp core install`](https://developer.wordpress.org/cli/commands/core/install/): the command the wordpress-cli container runs
  * [MariaDB official image](https://hub.docker.com/_/mariadb): supported architectures
  * [Multi-platform images](https://docs.docker.com/build/building/multi-platform/): how one image tag works on both amd64 and arm64
* NGINX:
  * [Using NGINX as a load balancer](https://nginx.org/en/docs/http/load_balancing.html): round robin, other methods and session persistence
  * [`ssl_protocols`](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_protocols): which TLS versions NGINX accepts
* Security:
  * [OWASP: Testing for Account Enumeration and Guessable User Accounts](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/03-Identity_Management_Testing/04-Testing_for_Account_Enumeration_and_Guessable_User_Account): why different login errors leak valid usernames
  * [WordPress hardening guide](https://developer.wordpress.org/advanced-administration/security/hardening/): securing a WordPress install
* PowerShell: [`Get-Service`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-service): only lists Windows services, which is why `docker-desktop` wasn't found

### `docker run` vs Docker Compose

* In session 5 I started each container with its own long `docker run` command (port, name, image), and had to build the image separately first
* With Compose, both containers, their ports, names and the build step are written once in `docker-compose.yaml`. One `docker compose up -d` starts everything and `docker compose down` stops it all
* Compose also creates a network for the project automatically (`example6-1_default`), so the containers can talk to each other
* For one quick container `docker run` is fine, but for anything with more than one container Compose is easier to repeat and to keep in Git

### Own Dockerfile vs pre-built image

* 6-1 builds its own image from a Dockerfile, 6-2 pulls `ubuntu/apache2` from Docker Hub
* Pre-built: nothing to build or maintain, and the version can be pinned in `.env`. But I don't control what's inside it, and different tags can behave differently (see 6-2 below)
* Own Dockerfile: I know exactly what's installed and can add my own config, but I have to keep it updated myself
* For a standard service like Apache or a database I'd use the official image and pin the version. I'd only write my own Dockerfile when I need something the official image doesn't do

### MariaDB vs MySQL

* 6-3 uses MariaDB. The comment in the compose file says it was picked because the image supports both amd64 and arm64, while MySQL is left commented out as an option
* I use both a Windows laptop (x86) and a Mac (ARM, M3) for this course. Multi-architecture images like MariaDB run on both from the same compose file, whereas the x86 Vagrant boxes from earlier sessions only worked on Windows.

## Exercises and results

*What exercises did you complete. What results. Screen shots and notes*

### Example 6-1: two Apache containers built with Compose

* The compose file defines two services:
  * `apache-1`: builds the `my-apache2` image from the Dockerfile in `container-fs/apache2`, on port 8081
  * `apache-2`: uses the same `my-apache2` image, on port 8082
* The Dockerfile is the same one I wrote in session 5 (`ubuntu:22.04` + Apache, run in the foreground)
* First tried `get-service docker-desktop` in PowerShell to check Docker was running. It failed because Docker Desktop isn't a Windows service with that name. Had to manually open the Docker Desktop app to start the service.

#### Building the image

* Ran `docker compose build` for docker compose to build the image from the Dockerfile.

![docker compose build](../images/w6-docker-build.png)

#### Starting the containers

* My first attempt failed with `unknown shorthand flag: 'u' in -up`. I had pasted part of the prompt into the command by mistake. Re-typed it as `docker compose up -d`
* Compose created the network `example6-1_default` and started `apache-1` and `apache-2`
* `docker ps` and `docker compose ps` both showed the two containers on 8081 and 8082. `docker compose ps` only lists this project's containers and adds a `SERVICE` column. Just wanted to check if they returned different results, but looks like not much difference

![docker compose up and ps](../images/w6-docker-build-up.png)

### Example 6-2: pre-built Apache image with `.env` and a mounted folder

* No Dockerfile here. The compose file pulls `ubuntu/apache2` from Docker Hub
* The `.env` file sets `APACHE_IMAGE_VERSION=2.4-26.04_edge`, and `apache-1` uses it with `${APACHE_IMAGE_VERSION:-latest}` (falls back to `latest` if the variable isn't set)
* `./container-fs/apache2/html` on my laptop is mounted into `/var/www/html` in both containers, so the page is served without building anything

![docker compose up for example 6-2](../images/w6-example6-2-docker-build.png)

* `docker compose ps` showed something I didn't expect: the two containers ran different images and different start commands
  * `apache-1`: `ubuntu/apache2:2.4-26.04_edge`, command `/usr/bin/pebble ...`
  * `apache-2`: `ubuntu/apache2:latest`, command `apache2-foreground`
* Looked at the compose file: only `apache-1` uses the variable, `apache-2` is hard-coded to `latest`. The README says both use the variable, so the file and README don't match
* The edge tag starts Apache through Pebble (Canonical's service manager) instead of running it directly, so two tags of the "same" image can start up differently. This is a good reason to pin the version for every service, not just one
* Result: `http://localhost:8082/examplewebpage.html` showed the mounted page

![Mounted example web page](../images/w6-example-web-page.png)

* Shut it down with `docker compose down`, which removed both containers and the network

### Example 6-3: WordPress with MariaDB

* Three services in one compose file:
  * `db`: MariaDB (version pinned in `.env`)
  * `wordpress1`: WordPress on port 8011, connects to `db:3306` using the service name
  * `wordpress-cli`: waits 20 seconds for the database, then runs `wp core install` to set up the site and admin user, then exits
* `docker compose up -d` pulled the three images and also created a custom network `example6-3_N000` and two named volumes, `wp_data` and `db_data`
* The network uses a fixed subnet (`172.20.0.0/24`) with a fixed IP for each container. The comment in the file says this is so monitoring (OpenNMS) can be configured against known addresses

#### Logging in

* Went to `http://localhost:8011/wordpress/wp-login.php`
* Tried `vagrant` first, which isn't a user on this site, then `admin` with the wrong password

![Wrong username](../images/w6-example6-3-wordpress-login.png)
![Wrong password](../images/w6-example6-3-wordpress.png)

* The login is created by `wordpress-cli` in the compose file: `admin` / `secret`

#### Security note: username enumeration

* The two error messages are different: "username `vagrant` is not registered" vs "password for `admin` is incorrect". So the login page tells anyone whether a username exists
* An attacker can use this to build a list of real usernames, then only has to guess passwords. Here it's worse because the username is the common default `admin` and the password `secret` is written in plain text in the compose file
* Fixes I found: return the same generic error for a wrong username or a wrong password, limit login attempts (e.g. a plugin or fail2ban), avoid `admin` as a username, and keep passwords out of the compose file (`.env` not committed to Git, or Docker secrets)
* Fine for a local lab, but this would matter for a real WordPress site

#### Checking the containers

* `docker compose ps` only showed `db` and `wordpress1`. `wordpress-cli` isn't listed because it exits once the setup is done
* `db` only shows `3306/tcp` with no host port. It uses `expose` instead of `ports`, so only the other containers on the network can reach the database, not my laptop. That's safer for a database
* Opened a shell in WordPress with `docker compose exec wordpress1 bash`. It lands in `/var/www/html/wordpress` (set by `working_dir`) as root
* `wp-config-docker.php` is in the folder, which is how the image builds its config from the `WORDPRESS_DB_*` environment variables in the compose file

![Shell inside wordpress1](../images/w6-example6-3-wordpress1.png)

### Example 6-4: WordPress cluster behind an NGINX load balancer

This was the first lab where I ran several copies of the same app with one entry point in front. Three WordPress containers share one database and one `wp_data` volume, and NGINX takes all the traffic on 80/443 and shares it between them.

#### Containers sharing storage can clash

* The first `docker compose up -d` failed for `wordpress1` with `mkdir ... wp_data/_data/wordpress: file exists`
* All three containers started at once and tried to set up WordPress in the same volume. Running `up -d` again worked because the files were already there
* What I took from this: sharing a volume is what keeps the copies identical, but the first start needs ordering (start one first, or `depends_on`)

![Error on first start, then all six containers running](../images/w6-example6-4-wordpress.png)

#### Seeing the load balancing happen

* With `docker compose logs -f` open for nginx and all three WordPress containers, refreshing the page made the WordPress logs take turns, so round robin was working
* NGINX logged my requests as `HTTP/2.0` but WordPress saw `HTTP/1.0`. That showed me HTTPS only goes as far as NGINX, and traffic inside the Docker network is plain HTTP. One place handles the certificate instead of every server
* I stayed logged in while editing even though my requests hit different servers. That only works because sessions are in the shared database. If each server kept its own sessions, I'd need sticky sessions (the NGINX config comments mention this), which spread load less evenly

![Logs from nginx and the three WordPress containers](../images/w6-example6-4-wordpress-logs.png)

#### Working isn't the same as secure

Reading the config after it worked, I found three things I'd fix before using it for real:

* The WordPress containers are also published on 8011-8013, so anyone can skip NGINX and its HTTPS. Only the proxy should be reachable (`expose` instead of `ports`)
* NGINX still accepts TLSv1 and 1.1, which are outdated
* `/nginx_status` is open to anyone

### Not completed

* Exercise 6.2 (further examples from Docker's awesome-compose repository) was not completed in the time I had alongside other module work

## Summary of learning

*What did you learn through these exercises*

* One compose file can build an image and run several containers from it
* `docker compose up -d` and `down` replace several `docker run`, `stop` and `rm` commands
* Compose creates a default network for each project
* `docker compose ps` shows only the containers in the current project, while `docker ps` shows everything running and `docker ps -a` shows all containers, even stopped ones
* Variables in `.env` keep versions in one place, but only if every service actually uses them
* Different tags of the same image can start differently, so versions should be pinned
* Services find each other by name (`db:3306`), and `expose` keeps a port internal while `ports` publishes it to the host
* Named volumes keep the WordPress files and database after `docker compose down`; `down -v` deletes them
* A one-off setup container (`wordpress-cli`) can configure an app automatically and then exit
* NGINX can sit in front of several containers, handle HTTPS once, and share requests between them with round robin
* Round robin only works if sessions are stored somewhere shared (here the database), otherwise sticky sessions are needed
* Containers sharing one volume can clash if they all try to write to it on first start
* Publishing ports for every container defeats the point of a reverse proxy; only the proxy should be reachable from outside
