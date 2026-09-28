# Overview

Goal: To design a network for a school and build it in packet tracer.
In this lab I created a addressing table for the network subnets without use of external tools for an example school network, and then used packet tracer to design and configure the network using a system of VLANs, trunk ports, and routers.

# Network Build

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

## Network Design
<img width="1150" height="501" alt="Screen Shot 2026-09-28 at 1 59 59 PM" src="https://github.com/user-attachments/assets/19373102-e92b-41e9-bc2c-7544568b960a" />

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
^^^you can also just do 'wr' which does the same thing
~~~
- This should be done after making any configurations on any switch.

## Configure End User Devices
- For each device: click it > Desktop tab > IP Configuration > enter Static IP, Subnet Mask, and Default Gateway.
- Map each end device to the related switch (taking care to assign each FastEthernet port correctly).

## Configure Trunking
East-Core-Switch-01
~~~
enable
configure terminal

vlan 100
 name FacStaff
vlan 110
 name Student
vlan 130
 name StuLab1
vlan 140
 name StuLab2

interface FastEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 100,110

interface FastEthernet0/2
 switchport mode trunk
 switchport trunk allowed vlan 100,110,130
exit

end
wr
~~~
- Add the same vlans to the west-core switch and map the allowed ports the same way.

Add a trunk to a switch:
-
~~~
interface FastEthernet0/x
 switchport mode trunk
switchport trunk allowed vlan xxx,xxx,xxx
exit
~~~

## Configure Edge Switch Trunks
- Each edge switch just needs Fa0/1 set as a trunk carrying its own VLANs.
Example (East-Edge-01):
~~~
enable
configure terminal
interface FastEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 100,110 > change these to the correct vlans for each switch
exit
end
wr
~~~
- Connect all the edge switches to the core switches using copper cross-over cable (Take care to set all ports correctly)

## Enable Routing
On East-Core-Switch-01 only (since this is what the lab asks us to use for routing):
~~~
enable
configure terminal

ip routing

interface vlan 100
 ip address 10.9.15.1 255.255.255.0
 no shutdown

interface vlan 110
 ip address 10.9.12.1 255.255.254.0
 no shutdown

interface vlan 130
 ip address 10.9.16.129 255.255.255.192
 no shutdown

interface vlan 140
 ip address 10.9.16.1 255.255.255.128
 no shutdown
exit

end
wr
~~~

## Configure Core Trunks
Open interface GigabitEthernet0/1 on both core switches and assign them vlans using:
~~~
switchport mode trunk
switchport trunk allowed vlan 100,110,130,140
~~~