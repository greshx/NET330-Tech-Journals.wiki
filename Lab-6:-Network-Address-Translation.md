# Lab 6‐1: Static NAT Configuration
## Overview
Configuring of static NAT is straight forward. In this example, we have a web server connected to Router 1. Our web server is using the Private IP address of 10.0.0.2.

Our goal is to "masquerade" the source IP so we want to use  a static "mapping" of 50.0.0.1 as the public IP address for this server.

Our task is to configure NAT on Router 1 to translate  to the web server's local IP of 10.0.0.2  to a public address of  50.0.0.1.

<img width="630" height="525" alt="Screen Shot 2026-10-12 at 7 26 16 PM" src="https://github.com/user-attachments/assets/3f20d79f-7657-48c5-8979-80f338a32f1e" />

## Setting NAT Interfaces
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

## Commands for Static NAT with Example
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

# Lab 6-2: NAT Configuration - PAT
## Overview
In Dynamic Nat, translations are made IP to IP. So you need as many global IP address as you have inside local address. That's an issue if you have few global IP address and hundreds of inside local address to translate. In such situations, you need to use PAT.

For this lab,  we are going to configure the topology below so that the private address PC's (on the 192.168.0.0/24 network) will all use 30.0.0.120 as their (shared) Public IP address

<img width="400" height="236" alt="Screen Shot 2026-10-12 at 8 03 25 PM" src="https://github.com/user-attachments/assets/520c4f5a-65c5-4b60-99cc-bf4a8181c38e" />

## Useful PAT commands

- `ip nat inside` / `ip nat outside` marks which interface faces the private network and which faces the public one. NAT only translates traffic going between the two.
- `ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0` defines a pool named “test” containing a single public address (start and end are the same).
- `access-list 1 permit 192.168.0.0 0.0.0.255` defines which inside addresses are allowed to be translated (the whole 192.168.0.0/24 network; the wildcard mask is the inverse of the subnet mask).
- `ip nat inside source list 1 pool test overload` ties the ACL to the pool. overload is what makes it PAT, since many inside hosts share one public IP and the router tells them apart by unique port numbers.
- `show ip nat translations` shows the translation table, mapping each inside local address and port to the shared inside global address.