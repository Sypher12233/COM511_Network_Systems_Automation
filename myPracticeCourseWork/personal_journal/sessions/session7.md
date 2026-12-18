[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md)

# Session 7

## Topics covered

*What topics were covered in this session*

* OpenNMS: open source network monitoring, run with Docker Compose
* What the example compose file starts: OpenNMS Horizon, its PostgreSQL database, a Minion, and 6 net-snmp test servers on two subnets
* Memory limits in Docker Desktop vs the limits set for each container in the compose file

## Personal Notes and research following this session

*Which class sessions and personal research refers to technology in this proposal. Link to examples.*

* Session notes: [Session 7 Notes](../../../sessions/session7/docs/sessionNotes.md)
* Example 7-1: [docker-compose-examples/example7-1](../../../sessions/session7/docker-compose-examples/example7-1)
* Example 7-2: [docker-compose-examples/example7-2](../../../sessions/session7/docker-compose-examples/example7-2)
* Full tutorial series: [OpenNMS tutorials](https://github.com/gallenc/opennms-tutorials-1)
* [OpenNMS documentation](https://docs.opennms.com/)

### References for the commands and extra explanations

* [`docker compose ps`](https://docs.docker.com/reference/cli/docker/compose/ps/): `-a` also shows stopped containers, which is how I saw horizon had exited
* [Docker Desktop settings: Resources](https://docs.docker.com/desktop/settings-and-maintenance/settings/): memory limit for the VM Docker runs in
* [Compose `deploy.resources`](https://docs.docker.com/reference/compose-file/deploy/#resources): per-container CPU and memory limits
* [Compose healthcheck](https://docs.docker.com/reference/compose-file/services/#healthcheck): how the `healthy` / `unhealthy` status is worked out
* [Example 7-2 README](../../../sessions/session7/docker-compose-examples/example7-2/ansible-semaphore-example/README.md): explains the systemd test containers and how the SSH keys and secrets are set up
* [Semaphore UI: Docker install](https://semaphoreui.com/docs/admin-guide/installation/docker): how the Semaphore container is configured, including the admin login variables
* [Ansible: Installing collections](https://docs.ansible.com/projects/ansible/latest/collections_guide/collections_installing.html): `requirements.yml`, which Semaphore installs before running the playbook
* [Ansible: Conditionals](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_conditionals.html): using the OS family fact to run different tasks on Ubuntu and RHEL
* [`ssh-add`](https://linux.die.net/man/1/ssh-add): unlocks an SSH key with its passphrase once and holds it in the agent; `-D` removes all keys
* [Docker Compose secrets](https://docs.docker.com/compose/how-tos/use-secrets/): passing passwords into a container without writing them in the compose file
* [systemd](https://systemd.io/): the service manager the test containers have and normal containers don't

### Monitoring alternatives

* The session notes list Prometheus, ELK (Elasticsearch, Logstash, Kibana) and Zabbix as alternatives to OpenNMS
* Prometheus: collects metrics from exporters, usually paired with Grafana for dashboards
* ELK: built around collecting and searching logs rather than polling devices
* Zabbix: agent-based and SNMP monitoring, similar idea to OpenNMS
* OpenNMS: free, self-hosted, discovers and polls devices over SNMP, and the Minion can sit in a remote network and report back to the core

## Exercises and results

*What exercises did you complete. What results. Screen shots and notes*

### Exercise 7.1: OpenNMS with Docker Compose

* Copied `session7` into `myPracticeCourseWork` and ran it from `example7-1/minimal-minion-activemq`
* `docker compose up -d` created the two networks (`N000` 172.20.0.0/24, `N001` 172.20.2.0/24) and started 7 containers
* Fixed IP addresses are set for every container in the compose file, so OpenNMS can be pointed at known addresses

![docker compose up](../images/w7-docker-up.png)

* Docker Desktop showed the containers using 1.14 GB of the 1.87 GB memory it had available, straight after starting

#### Horizon kept crashing

* After about 1 minute, OpenNMS came up and showed the page asking me to change the admin password

![OpenNMS change password page](../images/w7-docker-ps.png)

* Soon after, `localhost:8980` refused to connect. `docker compose ps` no longer listed `horizon`, and `docker compose ps -a` showed it as `Exited (137)`

![horizon missing from docker compose ps](../images/w7-docker-compose-ps.png)

![Horizon exited with code 137](../images/w7-horizon-oom.png)

* Exit code 137 = 128 + 9, meaning the process was killed with SIGKILL. Here it was killed for running out of memory
* Docker Desktop only had about 1.9 GB of memory to share between all the containers, but the compose file lets `horizon` use up to 4 GB and `minion1` up to 2.5 GB
* It happened again after restarting horizon (exited again at 25 minutes, see the terminal in the next screenshot)

#### Fix: more memory for Docker Desktop

* Docker Desktop > Settings > Resources: raised the memory limit to 8 GB, then Apply & Restart Engine

![Docker Desktop memory limit](../images/w7-docker-memory-update.png)

* After restarting, `database` and `horizon` both showed as `healthy` and the web UI stayed up
* Logged in at `http://localhost:8980/opennms` and got the home page with the status overview, alarms, outages and availability

![OpenNMS running after the memory change](../images/w7-memory-update-success.png)

* `minion1` still showed as `unhealthy` at first

#### Minion healthy

* The Minion was unhealthy because it started before Horizon was ready and couldn't register with it yet. Once Horizon had finished starting, `docker compose ps` showed `database`, `horizon` and `minion1` all `healthy`, plus the 4 netsnmp containers up

![All containers up, minion1 healthy](../images/w7-minion1-up.png)

* The Minion is OpenNMS's remote collector. It sits in a remote network, polls the local devices over SNMP and forwards the results to the central Horizon server. For Sirius this would mean one Minion in each regional office reporting back to one Horizon at head office

#### Checking the test servers can be reached

* `docker compose exec horizon bash`, then `ping netsnmp_1_1`: Horizon reaches `172.20.0.101` on the `N000` network
* `docker compose exec minion1 bash`, then `ping netsnmp_2_1`: the Minion reaches `172.20.2.101` on the `N001` network, 0% packet loss on both
* The OpenNMS Node List only showed 2 nodes so far: `localhost` (Horizon monitoring itself) and `minion-01`. The netsnmp servers had not been discovered yet

![Pinging netsnmp containers and the Node List](../images/w7-ping-netsnmp-node-list.png)

#### Discovery

* Admin > Discovery > Modify Configuration: added two include ranges, `172.20.0.1-172.20.0.254` and `172.20.2.1-172.20.2.254`, so OpenNMS scans both test subnets

![Discovery include ranges](../images/w7-discovery-include-ranges.png)

* After **Save and Restart Discovery**, checked the config file inside the container (`docker compose exec horizon bash`, `cd etc`, `cat discovery-configuration.xml`). Before saving it only had `127.0.0.1` (selfmonitor) and a commented-out example; now it has both `include-range` entries
* This also shows the GUI is just editing an XML file, so the same config could be kept in git and mounted into the container instead of clicking through the UI

![discovery-configuration.xml with the new ranges](../images/w7-discovery-config-xml.png)

#### Not completed

* The netsnmp servers had not appeared in the Node List when I finished the lab, so discovery of the test servers is not shown
* Website monitoring was not set up

### Exercise 7.2: Semaphore UI with Ansible

* Started the example with `docker compose up -d` in `example7-2/ansible-semaphore-example` and logged in at `http://localhost:3000` (`admin` / `changeme`). The compose file starts Semaphore, its database and two test servers, `almasd1` (AlmaLinux) and `ubuntusd1` (Ubuntu)

#### Semaphore is a front end for Ansible, not a replacement

* In session 2 I ran `ansible-playbook` by hand from a VM, with my own `inventory.ini`, SSH keys and playbook files. Semaphore uses exactly the same Ansible underneath. What changed is where the pieces live: the inventory is in **Inventory**, the SSH keys are in **Key Store**, the Git repo is in **Repositories**, and a **Task Template** joins them together
* Seeing the same parts in a web page helped me understand the session 2 setup better, because each file I had made by hand now has its own page

![Running install-apache in Semaphore](../images/w7-2-running-apache-script-semaphore-UI.png)

#### Git really is the source of the config

* The log shows Semaphore cloning the repository and reading the current commit hash *before* it runs anything. So it never uses a local copy of the playbook: every run uses whatever is on the branch at that moment
* The history saves the commit message beside every run. My run says `added router-images folder`, which has nothing to do with Apache. It was just the newest commit on the branch. This showed me that one bad commit would go out on the next run
* Next it installed the Galaxy collections listed in `collections/requirements.yml` (`community.general`). I learned that dependencies can be declared inside the repo, so the runner doesn't need anything set up first

![Semaphore task history](../images/w7-2-semaphore-UI.png)

#### Containers that act like servers

* In session 5 I found that containers have no systemd, so I had to start Apache with `service`. The test containers here are built with systemd and `sshd`, so Ansible can connect over SSH and manage services just like on a full VM
* This means a cheap container can be used to test a playbook before it is run on real hardware, which would save time

#### One playbook for two operating systems

* The `install-apache2` role uses `ansible_os_family` to pick `Debian.yml` or `Rhel.yml`, so one template works on both Ubuntu and AlmaLinux
* I hadn't thought about this before: the package name and service name are different on each OS (`apache2` vs `httpd`), and the role hides that from whoever runs it

#### Keys and passwords

* The playbook unlocks the passphrase-protected SSH key once with `ssh-add` at the start, then removes it from the agent with `ssh-add -D` at the end, so the key isn't left unlocked
* Passwords and passphrases are passed into the Semaphore container with Docker Compose secrets instead of being written in the compose file. The admin login, however, is still plain text in `docker-compose.yml`, so it would have to be changed and moved into a secret before using this for real

#### Result

* `http://localhost:8085` (mapped to `ubuntusd1`) shows the Apache2 Ubuntu Default Page, so the playbook worked end to end

![Apache installed on ubuntusd1](../images/w7-2-successful-installation-of-apache.png)

* Not checked: `http://localhost:8084` for `almasd1`, so I have not confirmed the RHEL half of the role

## Summary of learning

*What did you learn through these exercises*

* OpenNMS and all its test servers can be started with one `docker compose up -d`
* `docker compose ps` hides containers that have stopped, so `ps -a` is needed to see a crashed one
* Exit code 137 means a container was killed, usually because it ran out of memory
* The memory limits in a compose file don't help if Docker Desktop itself doesn't have that much memory to give
* Java apps like OpenNMS need a lot more memory than the containers from sessions 5 and 6
* A container can be running but still marked `unhealthy` if its health check fails
* Start order matters: the Minion stays `unhealthy` until Horizon is up and it can register
* A Minion lets one central OpenNMS monitor devices in other networks
* OpenNMS discovery is configured by IP ranges, and the web UI changes are stored in XML config files
* Semaphore doesn't change how Ansible works. It moves the inventory, keys and repo into one web UI and records every run against a Git commit
* Running straight from Git is powerful but risky: whatever is on the branch gets deployed, so reviewing changes matters
* Containers with systemd and SSH make a quick test bed for playbooks before using them on real servers
* A role can hide OS differences, so one template can manage a mix of Ubuntu and RHEL-family machines
