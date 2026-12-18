[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 2

## Topics covered
*What topics were covered in this session*

* Provisioning Ubuntu and Rocky Linux machines with Vagrant
* Password-less SSH with keys
* Ansible inventories, ad hoc commands, playbooks and roles


## Personal Notes and research following this session
*Which class sessions and personal research refers to technology in this proposal. Link to examples.*

### References for the commands and extra explanations

* Ansible:
  * [Building an inventory](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html): the `inventory.ini` host groups
  * [`ping` module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/ping_module.html): checks Ansible can log in and run Python on each host, it is not an ICMP ping
  * [Roles](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html): how the `installApache` role is laid out
  * [Ansible configuration settings](https://docs.ansible.com/ansible/latest/reference_appendices/config.html): explains why `ansible.cfg` is ignored in a world-writable folder like `/vagrant`
* Hardware:
  * [Oracle VirtualBox 7.1 release notes](https://docs.oracle.com/en/virtualization/virtualbox/7.1/relnotes/relnotes-rn-features.html): x86_64 VMs are not supported on an Arm host, which is why my M1 Mac could not run the class VMs



## Exercises and results
*What exercises did you complete. What results. Screen shots and notes*

I started the module on my Apple silicon (M1) Mac, and the labs are written for x86 Windows machines. [VirtualBox does not run x86 VMs on an Arm host](https://docs.oracle.com/en/virtualization/virtualbox/7.1/relnotes/relnotes-rn-features.html), so I did not finish these exercises in week 2. I ran them later (18 December) on my Windows laptop with VirtualBox.

### Exercise 2.1: Rocky Linux machine (example 2-1)
* Brought up the `rockylinux-9.6` machine from `example2-1` with `vagrant up`; `vagrant status` shows it running
* I did not test the Ubuntu machine or the web page for this example

![Rocky machine running](../images/w2-1-rocky-vagrant-status.png)

### Exercise 2.2: three machines with shared keys (example 2-2)
* `vagrant up` in `example2-2` built `ansible_controller` (192.168.56.10), `ubuntu_1` (.20) and `rocky_1` (.30). The provisioning output shows the script copying the same `id_rsa` key pair from `/vagrant/.ssh-ansible` into every machine
* `vagrant ssh` on its own fails in a multi-machine project; I had to name the machine (`vagrant ssh ansible_controller`)

![Provisioning and logging in to the controller](../images/w2-vagrant-up-and-ssh.png)

* As the `ansible` user on the controller, `ssh 192.168.56.30` logged me in to `rocky_1` with no password, because the key is shared. SSH still asked me to accept the host key the first time
* This works, but it also shows the problem: one private key opens every machine, so if one machine is compromised all of them are

![SSH from the controller to rocky_1 with the shared key](../images/w2-ssh-key-login.png)

### Exercise 2.3: inventory and ad hoc ping (project-ansible2-1)
* `ansible -i inventory.ini all -m ping -e "ansible_ssh_common_args='-o StrictHostKeyChecking=no'"` returned `SUCCESS` and `pong` from all three hosts
* Ansible found Python 3.12 on the Ubuntu machines and Python 3.9 on Rocky, and warned that this could change later
* Ansible also warned it was ignoring `ansible.cfg` because `/vagrant` is world writable. The shared folder from Windows has open permissions, so any settings in that file are silently not used
* The extra `-e` option turns off host-key checking, which is easy in a lab but means a fake host would not be noticed

![Ansible ping, part 1](../images/w2-ansible-ping-1.png)
![Ansible ping, part 2](../images/w2-ansible-ping-2.png)

### Exercise 2.4: playbook and the installApache role (project-ansible2-2)
* `ansible-playbook playbook-all-apache.yml -i inventory.ini` ran the `installApache` role on all three hosts. The debug task printed the OS family, so the role loaded `Debian.yml` for the two Ubuntu machines and the Red Hat tasks for Rocky

![Role choosing tasks by OS family](../images/w2-playbook-os-family.png)

* First run: `changed` on every host (Apache installed and the web page copied)

![First run](../images/w2-playbook-first-run.png)

* Second run of the same command: `changed=0` on every host. Nothing was changed because everything was already in the right state, which is what idempotent means

![Second run](../images/w2-playbook-second-run.png)

* The Apache default page loaded on `ubuntu_1` (192.168.56.20) and the Rocky test page on `rocky_1` (192.168.56.30)
* The playbook targets all hosts, so Apache was also installed on the controller, which a real controller would not need

![Apache on both hosts](../images/w2-apache-both-hosts.png)

### Not completed
* Example 2-1 on Ubuntu and its web page, and the other playbooks in project-ansible2-2 (facts and debug, Ubuntu only, Rocky only)

## Summary of learning
*What did you learn through these exercises*

* Ansible only needs SSH and Python on the target, so the same keys used to log in are also how automation reaches the machines
* An inventory lists the hosts; a role can pick different tasks per OS family, so one playbook covers Ubuntu and Rocky
* Running a playbook twice and getting `changed=0` shows it is idempotent
* A shared key and turned-off host-key checking make the lab easy but are the opposite of zero trust
* Warnings matter: the world-writable `/vagrant` folder meant `ansible.cfg` was ignored without failing