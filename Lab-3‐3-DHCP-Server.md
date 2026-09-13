## Overview: 
In this lab, I added a DHCP server to the Management VLAN on the East-Core-Switch and created DHCP pools for each VLAN (FacStaff, Student, Lab1, Lab2). I configured IP helper addresses so DHCP requests from other VLANs could reach the server, then switched all client devices from static IPs to DHCP.

## How to Create Pools
On the server, go to the Services tab and turn DHCP on. Click Add to make a new pool, then fill in the gateway (router IP for that VLAN), start IP address, subnet mask, and max users. Leave DNS and TFTP at 0.0.0.0 since they aren't used in this lab. Save the pool and repeat for each VLAN.

## Working with serverPool
serverPool is the default pool that comes built in and can't be deleted, so instead of ignoring it, I used it for the Management VLAN (VLAN 1) - the same VLAN the server itself is on. This made it easy to test DHCP locally before adding the more complex cross-VLAN setup.

## Assigning IP Helper Addresses
DHCP requests are broadcasts, and broadcasts can't cross a router into another VLAN on their own. The ip helper-address command fixes this by telling the router to forward those requests straight to the DHCP server. I added this command inside each VLAN's interface config on the East-Core-Switch, pointing to the DHCP server's IP address, and repeated it for every VLAN that needed DHCP.