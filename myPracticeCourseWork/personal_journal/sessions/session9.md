[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md)

# Session 9

## Topics covered

*What topics were covered in this session*

* VPNs: what they are, and the difference between remote access (road warrior) and site-to-site (peer-to-peer) VPNs
* OPNsense: an open-source firewall and router built on FreeBSD, forked from pfSense
* Running OPNsense in Vagrant on a FreeBSD base box
* Certificates (PKI): building a root and intermediate CA in OPNsense, which VPNs like OpenVPN rely on
* Firewall topics listed in the notes: iptables, nftables, UFW, NAT and SSH tunnels

## Personal Notes and research following this session

*Which class sessions and personal research refers to technology in this proposal. Link to examples.*

* Session notes: [Session 9 Notes](../../../sessions/session9/docs/sessionNotes.md)
* Lab project: [vagrant-opnsense](../../../sessions/session9/vagrant-opnsense), forked from [punktDe/vagrant-opnsense](https://github.com/punktDe/vagrant-opnsense)
* Ansible collection for OPNsense: [O-X-L/ansible-opnsense](https://github.com/O-X-L/ansible-opnsense)

### References for the commands and extra explanations

* [OPNsense VPN documentation](https://docs.opnsense.org/manual/vpnet.html): the VPN types OPNsense supports (IPsec, OpenVPN, WireGuard)
* [OpenVPN road warrior setup](https://docs.opnsense.org/manual/how-tos/sslvpn_client.html): the how-to I followed, a remote user connecting into the firewall with 2FA
* [Two-factor authentication](https://docs.opnsense.org/manual/two_factor.html): the Local + TOTP access server used for the VPN login
* [Setup self-signed certificate chains](https://docs.opnsense.org/manual/how-tos/self-signed-chain.html): making a root CA, intermediate CA and leaf certificate in OPNsense
* [WireGuard site-to-site setup](https://docs.opnsense.org/manual/how-tos/wireguard-s2s.html): joining two networks through two firewalls
* [OPNsense firewall rules](https://docs.opnsense.org/manual/firewall.html): rules are set per interface and the first match wins
* [Chrome requires SAN](https://chromestatus.com/feature/4981025180483584): why browsers ignore the CN and check the Subject Alternative Name

## Exercises and results

*What exercises did you complete. What results. Screen shots and notes*

### Exercise 9.1: OPNsense in Vagrant

#### Building the box

* OPNsense runs on FreeBSD, not Linux, so the Vagrantfile starts from a FreeBSD box (`punktde/freebsd-141-ufs`) and runs the OPNsense bootstrap script on it. Every lab box so far has been Ubuntu or Rocky, so this was the first time the base OS had a different kernel
* The provision script edits `/usr/local/etc/config.xml` with `sed` to set the LAN IP to `192.168.56.56`, turn on SSH and add the vagrant user, then shuts the box down, so it needs a second `vagrant up`. I learned that the whole OPNsense setup lives in that one XML file, which is why it can be scripted. It is like the OpenNMS discovery settings in session 7 ending up in an XML file
* After logging in at `https://192.168.56.56/` as `root`, the dashboard showed OPNsense 24.7 on FreeBSD 14.1. The WAN gateway is `10.0.2.2`, which is VirtualBox's NAT, the same NAT every Vagrant box from session 1 uses for its first adapter. So the "internet" side of my firewall is really VirtualBox, and the LAN side is the host-only network my PC is on

#### Road warrior VPN

A road warrior is a single remote user, like a laptop at home or in a hotel, connecting into the office network through the firewall. I followed the OPNsense OpenVPN (SSL VPN) road warrior how-to:

* **Unblock private networks on WAN.** OPNsense blocks private and bogon addresses on WAN by default, because on a real internet link nothing should arrive from `10.x` or `192.168.x`. In my lab the WAN itself is a private address, so I unticked **Block private networks** under Interfaces > WAN, as the how-to says. This showed me the firewall is safe by default and a lab has to loosen it on purpose

![Unticking Block private networks on WAN, next to the road warrior how-to](../images/w9-wan-block-private-networks.png)

* **Add a TOTP access server.** Under System > Access > Servers I made a "TOTP VPN Access Server" of type Local + Timebased One Time Password, with a 6-digit token to match Google Authenticator. Users then log in to the VPN with their password plus a code from their phone, so a stolen password alone isn't enough

![TOTP VPN access server](../images/w9-totp-access-server.png)

* **Certificates.** OpenVPN needs a CA so the client can check it is talking to the real server. The how-to links to the certificate chain guide, which I did next (see below)
* **The rest of the setup**, from the how-to: add a user with a TOTP secret and a user certificate, create the OpenVPN server instance (UDP 1194, a tunnel network such as `10.10.0.0/24`, the local network to give access to, and the TOTP server for authentication), add a WAN rule to allow UDP 1194 and a rule on the OpenVPN interface to allow traffic into the LAN, then use **Client Export** to give the user a ready-made config file
* The Vagrantfile already forwards UDP 1194 from my PC to the box (`forwarded_port, guest: 1194`). I didn't understand why at first, but it is because the WAN sits behind VirtualBox NAT, so a client can only reach the OpenVPN port through that forward

* I did not finish the rest of the setup (user certificate, OpenVPN server instance, firewall rules, client export and a test connection), so the VPN itself is not shown working

#### Peer-to-peer (site-to-site) VPN

* A site-to-site VPN joins two whole networks, for example a head office and a branch office, each with its own firewall. The tunnel is set up once between the two firewalls, and users on either side don't run any VPN software
* With WireGuard on OPNsense, each firewall gets an **instance** (its own key pair, listen port and tunnel address) and a **peer** for the other site (the other firewall's public key, its public IP and port, and the remote LAN in Allowed IPs). Each side then needs a WAN rule for the WireGuard port, a rule on the WireGuard interface to let the other site's traffic in, and a route to the remote LAN
* The main difference from a road warrior: a road warrior is one user to a network and needs user logins (and here, 2FA). Site-to-site is network to network, always on, and both ends are firewalls I control. Doing it for real would need a second OPNsense box, which I haven't built

#### Extra: replacing the self-signed certificate with my own CA chain

The GUI started with a default self-signed certificate, so the browser warned every time. The OpenVPN how-to needed a CA anyway, so I followed the certificate chain guide and used it to make the browser trust the GUI too.

* In System > Trust > Authorities I made a **Root CA** (self-signed, RSA-2048, SHA256) and an **Intermediate CA** signed by the root. The Windows store later showed the root as "solent"

![Root CA settings](../images/w9-root-ca-settings.png)

![Root CA and Intermediate CA, with the intermediate issued by the root](../images/w9-ca-chain-authorities.png)

* In System > Trust > Certificates I made a **server (leaf) certificate** signed by the Intermediate CA, with a 397-day lifetime, and chose it under System > Settings > Administration > SSL Certificate

**Problems and what they taught me**

* After switching, the browser showed `NET::ERR_CERT_AUTHORITY_INVALID`. OPNsense was now using my certificate, but Windows had never heard of my root CA, so it had no reason to trust it

![ERR_CERT_AUTHORITY_INVALID after switching certificate](../images/w9-cert-authority-invalid.png)

* I downloaded only the root CA certificate (no private key) and imported it the normal way, by opening the file and using the Certificate Import Wizard to place it in **Trusted Root Certification Authorities**. The import worked first time, but at first I couldn't find the certificate in "Manage computer certificates" because I was looking in **Personal**. A root CA lives in Trusted Root, not Personal, and Windows keeps separate stores for each user and for the machine, a bit like user and system config on Linux in session 1

![solent root CA in the Local Computer Trusted Root store](../images/w9-root-ca-in-windows-trusted-store.png)

* The browser still warned, but now with `NET::ERR_CERT_COMMON_NAME_INVALID`. The certificate viewer showed the full chain (solent > intermediate > leaf), so trust was fixed. My first leaf had no Common Name and no **Subject Alternative Name** (SAN) for the IP I use. Browsers ignore the CN and only check the SAN. I made a new leaf, `opensense-gui`, with `CN=192.168.56.56` and an IP SAN of `192.168.56.56`, and selected it for the GUI

![New leaf certificate with the IP as CN and SAN](../images/w9-leaf-cn-and-ip-san.png)

![Selecting the new certificate for the web GUI](../images/w9-select-gui-certificate.png)

* The "Not secure" label stayed in Brave even though the certificate was valid, because Brave remembered my earlier "Proceed anyway" click. A full restart of Brave clears it, but I didn't want to close all my tabs, so I opened the GUI in Edge instead. Edge had no remembered click and loaded it straight away with a padlock and no warning. Edge uses the same Windows certificate store, so this also showed the root CA import works for the whole machine, not just one browser

![Dashboard loading securely in Edge with the new certificate](../images/w9-dashboard-secure.png)

**What I learned**

* Each error code pointed at a different layer: `AUTHORITY_INVALID` is a trust problem, `COMMON_NAME_INVALID` is a name problem. Reading the exact error stopped me guessing, the same as reading exit code 137 in session 7
* Clients only need to trust the root. The server sends the leaf and intermediate during the TLS handshake, so a new device only needs the root CA imported
* The intermediate means the root's key is used once and can be kept safe. If the intermediate is compromised it can be revoked without replacing the root on every device
* The how-to itself skips the intermediate and signs the leaf straight from the root. For one lab firewall that is fine, but I wanted to see how a real chain works
* Certificates expire (the leaf in about a year), so renewing them is something that would need automating on a real network

#### What OPNsense adds

* **One box, one GUI, many services.** Firewall, NAT, DHCP, DNS (Unbound), three VPN types (IPsec, OpenVPN, WireGuard), its own certificate authority and 2FA. In earlier sessions I set up DNS and DHCP in session 3 and Apache in sessions 1 and 2 as separate pieces. OPNsense packages the network edge in one place
* **Safe defaults.** WAN blocks everything coming in, and private networks and bogons are blocked until you choose otherwise
* **Built-in PKI and 2FA.** I didn't need OpenSSL commands or a separate CA server to make a full certificate chain, and VPN logins can need a phone code
* **Can be automated.** The whole setup is one `config.xml` that can be backed up and versioned, and there is a REST API and an [Ansible collection](https://github.com/O-X-L/ansible-opnsense), so firewall and VPN changes could be made with playbooks like the ones from session 2 instead of clicking
* **Open source.** It has most features of commercial firewalls without licence costs, and it was forked from pfSense when Netgate restricted pfSense's licence

## Summary of learning

*What did you learn through these exercises*

* OPNsense runs on FreeBSD, and the Vagrant box builds it from a FreeBSD base box by running the bootstrap script
* OPNsense keeps its whole setup in one `config.xml`, so it can be scripted and backed up
* In this lab, WAN is behind VirtualBox NAT (`10.0.2.2`), so private networks must be unblocked on WAN and the VPN port has to be forwarded (UDP 1194)
* A road warrior VPN is one user to a network and needs user logins. 2FA with TOTP means a password alone isn't enough
* A site-to-site VPN joins two networks through two firewalls and is always on
* OpenVPN needs a certificate authority, and OPNsense can be its own CA
* A browser only needs to trust the root CA. The server sends the rest of the chain
* Browsers match the hostname or IP against the SAN, not the CN
* `AUTHORITY_INVALID` means trust is wrong, `COMMON_NAME_INVALID` means the name is wrong
* Windows has separate certificate stores, and root CAs go in Trusted Root Certification Authorities, not Personal
* Browsers can remember a "Proceed anyway" click, so restart the browser (or test in another one) after fixing a certificate
