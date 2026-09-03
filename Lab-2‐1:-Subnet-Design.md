## Overview

Goal: To design a network for a school and build it in packet tracer.
In this lab I created a addressing table for the network subnets without use of external tools for an example school network, and then used packet tracer to design and configure the network using a system of VLANs, trunk ports, and routers.

## Addressing Table

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-65e29d3f-7fff-6722-6f67-a8b77d72962f"><div dir="ltr" style="margin-left:0pt;" align="left">
VLAN | VLAN_NAME | Hosts Needed | Network | Netmask | Router Address
-- | -- | -- | -- | -- | --
1 | Management | 250 | 10.9.14.0/24 | 255.255.255.0 | 10.9.14.1
100 | FacStaff | 200 | 10.9.15.0/24 | 255.255.255.0 | 10.9.15.1
110 | Student | 450 | 10.9.12.0/23 | 255.255.254.0 | 10.9.12.1
130 | StuLab1 | 35 | 10.9.16.128/26 | 255.255.255.192 | 10.9.16.129
140 | StuLab2 | 65 | 10.9.16.0/25 | 255.255.255.128 | 10.9.16.1
200 | StuWireless | 1024 | 10.9.0.0/21 | 255.255.248.0 | 10.9.0.1
210 | FSWireless | 650 | 10.9.8.0/22 | 255.255.252.0 | 10.9.8.1

# Network Build:

## Configure Edge Switches
- Go to CLI tab on desired switch
- Open up config mode:
~~~
enable
configure terminal
~~~
Add a vlan to a switch
-
~~~
vlan xxx <whatever vlan you want to add>
name xxx <whatever name the vlan has>
exit
~~~
Assign ports to a vlan
-
~~~
interface range FastEthernet 0/x-x <whatever ports you need a vlan to be on>
 switchport mode access
 switchport access vlan xxx <whatever vlan you want to assign those ports to>
exit
~~~
- Close and save configs:
~~~
end
copy running-config startup-config
~~~

## Configure End User Devices
- 