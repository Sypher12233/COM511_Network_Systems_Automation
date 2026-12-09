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
* Full tutorial series: [OpenNMS tutorials](https://github.com/gallenc/opennms-tutorials-1)
* [OpenNMS documentation](https://docs.opennms.com/)

### References for the commands and extra explanations

* [`docker compose ps`](https://docs.docker.com/reference/cli/docker/compose/ps/): `-a` also shows stopped containers, which is how I saw horizon had exited
* [Docker Desktop settings: Resources](https://docs.docker.com/desktop/settings-and-maintenance/settings/): memory limit for the VM Docker runs in
* [Compose `deploy.resources`](https://docs.docker.com/reference/compose-file/deploy/#resources): per-container CPU and memory limits
* [Compose healthcheck](https://docs.docker.com/reference/compose-file/services/#healthcheck): how the `healthy` / `unhealthy` status is worked out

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

#### Still to do

* Check the netsnmp servers appear in the Node List once discovery has run
* Website monitoring
* Exercise 7.2: Semaphore UI with Ansible

## Summary of learning

*What did you learn through these exercises*

* OpenNMS and all its test servers can be started with one `docker compose up -d`
* `docker compose ps` hides containers that have stopped, so `ps -a` is needed to see a crashed one
* Exit code 137 means a container was killed, usually because it ran out of memory
* The memory limits in a compose file don't help if Docker Desktop itself doesn't have that much memory to give
* Java apps like OpenNMS need a lot more memory than the containers from sessions 5 and 6
* A container can be running but still marked `unhealthy` if its health check fails
* Start order matters: the Minion stays `unhealthy` until Horizon is up and it can register
* A Minion lets one central OpenNMS monitor devices in other networks, which fits Sirius's regional offices
* OpenNMS discovery is configured by IP ranges, and the web UI changes are stored in XML config files
