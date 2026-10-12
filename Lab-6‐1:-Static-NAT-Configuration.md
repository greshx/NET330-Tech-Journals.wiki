# Overview
Configuring of static NAT is straight forward. In this example, we have a web server connected to Router 1. Our web server is using the Private IP address of 10.0.0.2.

Our goal is to "masquerade" the source IP so we want to use  a static "mapping" of 50.0.0.1 as the public IP address for this server.

Our task is to configure NAT on Router 1 to translate  to the web server's local IP of 10.0.0.2  to a public address of  50.0.0.1.

<img width="630" height="525" alt="Screen Shot 2026-10-12 at 7 26 16 PM" src="https://github.com/user-attachments/assets/3f20d79f-7657-48c5-8979-80f338a32f1e" />

# Setting NAT Interfaces
For NAT to work, the router has to know which interfaces face the private (inside) network and which face the public (outside) network. On R1, FastEthernet 0/0 connects to the web server (10.0.0.2) on the private 10.0.0.0/8 network, so it is the inside interface. Serial 0/0/0 connects toward R0 and the rest of the network, so it is the outside interface. Without these labels, the static NAT rule has no effect because the router doesn’t know which direction to translate.
~~~
router(config)# interface fastethernet 0/0
router(config-if)# ip nat inside
router(config-if)# exit
router(config)# interface serial 0/0/0
router(config-if)# ip nat outside
router(config-if)# exit
~~~
To verify `show ip nat statistics` lists which interfaces are marked inside and outside.

# Commands for Static NAT with Example
Static NAT creates a permanent one-to-one mapping between a private (inside local) address and a public (inside global) address, so outside users can reach an internal server at its public address.

Syntax:
~~~
router(config)# ip nat inside source static <inside-local-IP> <inside-global-IP>
~~~
Example from this lab:
~~~
R1(config)# ip nat inside source static 10.0.0.2 50.0.0.1
~~~
This maps the web server’s private address (10.0.0.2) to the public address 50.0.0.1. After applying it, the PCs on 30.0.0.0/8 could ping 50.0.0.1 and load the web page, which failed before the rule was added.