[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 1

## Topics covered
*What topics were covered in this session*

* Git and GitHub
* Operating System Architecture
* Virtualisation and Hypervisors: 
  * Type 1 and Type 2 Hypervisors
  * VirtualBox/Vmware Fusion installation and configuration
* Vagrant


## Personal Notes and research following this session
*Which class sessions and personal research refers to technology in this proposal. Link to examples.*
Research on vagrant using the official documentation pages.

### References for the commands and extra explanations

* Vagrant:
  * [Vagrant tutorial library](https://developer.hashicorp.com/tutorials/library?product=vagrant): the official getting started tutorials
  * [`vagrant box`](https://developer.hashicorp.com/vagrant/docs/cli/box): adding, listing and removing base boxes
  * [Set up a Vagrant project](https://developer.hashicorp.com/vagrant/tutorials/get-started/setup-project): `vagrant init` and what goes in a Vagrantfile
  * [Vagrant explained (video)](https://youtu.be/czMCO1w-xQU): short overview of why Vagrant is used
* GitHub:
  * [Generating and adding SSH keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent): the key I use to push my fork
  * [The August 17 outage and the work ahead](https://github.blog/news-insights/company-news/the-august-17-outage-and-the-work-ahead/): GitHub's own write-up of the outage below
* Hardware:
  * [Oracle VirtualBox 7.1 release notes](https://docs.oracle.com/en/virtualization/virtualbox/7.1/relnotes/relnotes-rn-features.html): x86_64 VMs are not supported on an Arm host, which is why my M1 Mac could not run the class VMs

### Virtual Machines and Vagrant
VMs give us isolated environments where we can test operating systems and apps without worrying about damaging our own machine. Setting them up by hand needs disk space, network adapters, users and permissions, which is prone to human error. Vagrant puts all of this in one file, the Vagrantfile, so every machine built from it gets the same configuration.

### GitHub Infrastructure Incident – 17 August 2026
I researched [GitHub's major outage on 17 August 2026](https://github.blog/news-insights/company-news/the-august-17-outage-and-the-work-ahead/). A critical infrastructure component failed to scale when traffic reached a new peak, affecting GitHub Actions, APIs, authentication, Issues and Pull Requests. It showed me why scalability, monitoring, redundancy and automated recovery matter, and made me ask what backups protect a team that relies on one hosted repository.


## Exercises and results
*What exercises did you complete. What results. Screen shots and notes*

### Exercise 1.1: Git, GitHub and SSH keys
* Forked the module repository to my own GitHub account and set up an SSH key and a personal access token. All my later work is in this repository

### Exercise 1.3: Vagrant boxes
* After reading the [HashiCorp tutorial library](https://developer.hashicorp.com/tutorials/library?product=vagrant) I initialised a new Vagrant box on my Mac (VMware provider)
* Compared the generated Vagrantfile with this week's Ubuntu Vagrantfile, and they are the same. The first week's boxes are plain Bento boxes

![Comparing the Vagrantfile](images/w1%20comparing%20session%201%20vagrantfile.png)
![Comparing the vagrant up output](images/w1%20comparing%20vagrant%20up%20output.png)
![vagrant ssh into the box](images/w1%20sshed%20into%20vagrant%20box.png)

### Not completed
* Exercise 1.2 (a VM installed from an ISO), the manual Apache install in 1.3, Exercise 1.4 (Apache provisioned by Vagrant) and Exercise 1.5 (Apache on Rocky Linux) were not completed, so there is no evidence for them here. I started the module on my Apple silicon (M1) Mac, and the labs are written for x86 Windows machines. [VirtualBox does not run x86 VMs on an Arm host](https://docs.oracle.com/en/virtualization/virtualbox/7.1/relnotes/relnotes-rn-features.html), so every early week I spent extra time just getting the setups to start, and these exercises were not finished



## Summary of learning
*What did you learn through these exercises*

* Git records who changed what and when, which is what makes infrastructure as code auditable
* A Vagrantfile describes the whole machine, so an environment can be rebuilt the same way every time