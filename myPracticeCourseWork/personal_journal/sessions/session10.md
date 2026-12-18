[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md)

# Session 10

## Topics covered

*What topics were covered in this session*

* GNS3: a network emulator for building and testing router and switch topologies before touching real kit
* Running the whole of GNS3 (server and GUI) inside one Ubuntu 24.04 VM built by Vagrant, instead of the usual GNS3 VM plus a Windows client
* Getting to a Linux desktop in a VM over RDP (xrdp)
* Using real Cisco IOS images (c7200, c3725) in GNS3

## Personal Notes and research following this session

*Which class sessions and personal research refers to technology in this proposal. Link to examples.*

* Session notes: [Session 10 Notes](../../../sessions/session10/docs/sessionNotes.md) (the main notes are on SOL week 10)
* Lab project: [gns3-vm](../../../sessions/session10/gns3-vm), modified from [Venoox/gns3-vm](https://github.com/Venoox/gns3-vm)

### References for the commands and extra explanations

* [GNS3 documentation](https://docs.gns3.com/docs/): what GNS3 is and how projects, nodes and links work
* [xrdp](https://www.xrdp.org/): the RDP server that lets Windows Remote Desktop log in to the Linux VM
* [GNS3 2.2.48 "path is not allowed"](https://gns3.com/community/featured/gns3-2-2-48-path-is-not-allowed): the Ubuntu 24.04 bug I hit, and the workaround of stopping the GNS3 server service
* [gns3-gui issue 3604](https://github.com/GNS3/gns3-gui/issues/3604) and [gns3-server issue 2403](https://github.com/GNS3/gns3-server/issues/2403): the bug reports linked from that thread

## Exercises and results

*What exercises did you complete. What results. Screen shots and notes*

### Exercise 10.1: GNS3 VM in Vagrant

#### Building the VM and logging in

* `vagrant up` in `session10\gns3-vm` builds an Ubuntu 24.04 box with 4 GB RAM and installs GNS3, a desktop and xrdp through `provisioning.sh`. Vagrant mounts the project folder at `/vagrant`, the same shared folder every box has used since session 1, which is how I got the router images into the VM later
* The VM has a fixed host-only IP of `192.168.56.10`, the same `192.168.56.x` network the OPNsense box used in session 9. The README says not to use the VirtualBox window (keyboard and mouse don't work), so I logged in with Windows Remote Desktop as `vagrant` / `vagrant` through the xrdp login screen

![xrdp login over Remote Desktop, with vagrant up output behind it](../images/w10-rdp-login.png)

#### Importing the Cisco router images

* Cisco IOS images aren't in git because they're Cisco's licensed software, so I copied the ones from class into the shared folder (`/vagrant/gns3-bins`): a c7200 (`c7200-adventerprisek9-mz.153-3.XB12`) and a c3725 (`c3725-adventerprisek9-mz124-11`)
* The `.bin` files are compressed, so I extracted each one with `unzip -p file.bin > file.image`. unzip warned about "extra bytes at the beginning" but still extracted them. I learned that a `.bin` IOS image is really a self-extracting file with a header in front of a zip
* In GNS3 I installed the Cisco 7200 appliance, which looks for an exact image file name and then uploads it to the GNS3 server

![Extracting the images and uploading the c7200 image into the Cisco 7200 appliance](../images/w10-cisco-image-import.png)

#### Problem: "The path is not allowed"

* After that, GNS3 kept showing **The path is not allowed** and *Connection refused (localhost:3080)*, and wouldn't create a project. Restarting the service with `sudo systemctl stop/start gns3` didn't help

![GNS3 showing The path is not allowed](../images/w10-path-not-allowed.png)

* This is the Ubuntu 24.04 bug the lab README warns about. The provisioning script installs GNS3 as a systemd service that runs the server as its own `gns3` user, and that user isn't allowed to use the project folders in `/home/vagrant`. Restarting the service just started it again as the same user
* The fix, from the GNS3 forum thread, was to stop and disable the service (`sudo systemctl stop gns3`, `sudo systemctl disable gns3`) and start `gns3` from a terminal as `vagrant`. The GUI then starts its own local server as `vagrant`. The project "untitled" opened in `/home/vagrant/GNS3/projects/` and the server showed green in Servers Summary
* I learned that it matters which user a service runs as. Running the server as a separate user is safer, but on this release it breaks the GUI, so in a lab the simpler setup wins

![GNS3 working after running it as the vagrant user](../images/w10-gns3-running.png)

#### Not completed

* I did not build a router topology or open a router console, so no router is shown running

## Summary of learning

*What did you learn through these exercises*

* GNS3 can run completely inside a Vagrant VM, so a network lab is rebuilt from code like every other box this module. A router topology could be tested before real kit is bought or configured
* GNS3 runs real Cisco IOS images, but they have to be supplied by hand because of licensing, so they can't live in the git repo with the rest of the lab
* A Linux service runs as a particular user, and file permissions follow that user. The "path is not allowed" error was really a question of which user owned the GNS3 server process
