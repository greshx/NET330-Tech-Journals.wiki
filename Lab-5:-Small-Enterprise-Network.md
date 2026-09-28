# Overview
In this lab I designed and built a small enterprise network (in Packet Tracer) for a community healthcare facility.

# PART 1: Design

## Pre-Lab: Auto Save
- Open Packet Tracer and go to - Options - Preferences - Miscellaneous
- Set Auto File Backup Interval to 1 minute
- Save your workspace as NET-330-Lab-5-1-name
  - Need to save the file before auto backup starts working

## Subnet Table
10.20.0.0/16 base network

| Network address | netmask | CIDR | VLAN ID | Host ranges | Default gateway | DHCP pool range |
|---|---|---|---|---|---|---|
| 10.20.0.0 | 255.255.255.0 | /24 | VLAN 1 | 10.20.0.2 - 10.20.0.11 | 10.20.0.1 | 10.20.0.12 - 10.20.0.254 |
| 10.20.1.0 | 255.255.255.0 | /24 | Counseling | 10.20.1.2 - 10.20.1.11 | 10.20.1.1 | 10.20.1.12 - 10.20.1.254 |
| 10.20.2.0 | 255.255.254.0 | /23 | Clinic | 10.20.2.2 - 10.20.2.11 | 10.20.2.1 | 10.20.2.12 - 10.20.3.254 |
| 10.20.4.0 | 255.255.254.0 | /23 | Office | 10.20.4.2 - 10.20.4.11 | 10.20.4.1 | 10.20.4.12 - 10.20.5.254 |
| 10.20.6.0 | 255.255.254.0 | /23 | Visitor | 10.20.6.2 - 10.20.6.11 | 10.20.6.1 | 10.20.6.12 - 10.20.7.254 |

## Network Design 
- Create Border/Distribution, Core, and Edge boundaries:
  - Use the line feature in Packet Tracer
  - Note: we will be using 1 Distribution area in this lab for simplicity, and the single Distribution Switch/Router is also the Border Router
- Edge:
  - North Wing switch, South Wing switch, and Counseling Center switch (South Wing)
  - Use 2960's switches
- Core:
  - North-Core, South-Core, and Data-Center-Core switches
  - Use 2960's switches
  - Add 2 servers to the core - one will be for DNS and one for DHCP
- Border/Distribution:
  - Hospital Router (Use 3560 Multilayer Switch)
<img width="813" height="493" alt="Screen Shot 2026-09-28 at 1 21 57 PM" src="https://github.com/user-attachments/assets/ad4e3ff0-19ed-4058-b493-d4e8337c9ac2" />

# Part 2: Configuration

## Wiring plan
| Cable Type | Device A | Port A | Device B | Port B |
|---|---|---|---|---|
| Copper Straight-Through | Hospital-Router | Gi1/0/1 | North-Core | Fa0/1 |
| Copper Straight-Through | Hospital-Router | Gi1/0/2 | South-Core | Fa0/1 |
| Copper Straight-Through | Hospital-Router | Gi1/0/3 | Data-Center-Core | Fa0/1 |
| Copper Straight-Through | North-Core | Fa0/2 | North-Wing-Edge | Fa0/24 |
| Copper Straight-Through | South-Core | Fa0/2 | South-Wing-Edge | Fa0/24 |
| Copper Straight-Through | South-Core | Fa0/3 | Counseling-Edge | Fa0/24 |
| Copper Straight-Through | Data-Center-Core | Fa0/2 | DHCP-Server | Fa0 |
| Copper Straight-Through | Data-Center-Core | Fa0/3 | DNS-Server | Fa0 |
| Copper Straight-Through | North-Wing-Edge | Fa0/1 | PC1 | Fa0/1 |
| Copper Straight-Through | South-Wing-Edge | Fa0/1 | PC2 | Fa0/7 |

## Hospital Router (3650)
~~~
enable
configure terminal
hostname Hospital-Router

ip routing

vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
vlan 40
 name Counseling
exit

interface vlan 1
 ip address 10.20.0.1 255.255.255.0
 no shutdown

interface vlan 10
 ip address 10.20.2.1 255.255.254.0
 no shutdown

interface vlan 20
 ip address 10.20.4.1 255.255.254.0
 no shutdown

interface vlan 30
 ip address 10.20.6.1 255.255.254.0
 no shutdown

interface vlan 40
 ip address 10.20.1.1 255.255.255.0
 no shutdown

interface vlan 10
 ip helper-address 10.20.0.2
interface vlan 20
 ip helper-address 10.20.0.2
interface vlan 30
 ip helper-address 10.20.0.2
interface vlan 40
 ip helper-address 10.20.0.2

interface range GigabitEthernet1/0/1 - 2
 switchport mode trunk
 no shutdown

interface GigabitEthernet1/0/3
 switchport mode access
 switchport access vlan 1
 no shutdown

end
copy running-config startup-config
Note: `copy running-config startup-config` can also be done with:
wr
~~~

## North-Core Switch
~~~
enable
configure terminal
hostname North-Core

vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
vlan 40
 name Counseling
exit

interface range FastEthernet0/1 - 3
 switchport mode trunk
 no shutdown

end
wr
~~~

## South-Core Switch
- Identical to North-Core switch, just with different hostname: `South-Core`

## Data-Center-Core Switch
Only VLAN 1 is used here, so no VLANs to create
~~~
enable
configure terminal
hostname Data-Center-Core
end
wr
~~~

## North-Wing-Edge Switch
~~~
enable
configure terminal
hostname North-Wing-Edge

vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
exit

interface range FastEthernet0/1 - 6
 switchport mode access
 switchport access vlan 10
 no shutdown

interface range FastEthernet0/7 - 10
 switchport mode access
 switchport access vlan 20
 no shutdown

interface range FastEthernet0/11 - 16
 switchport mode access
 switchport access vlan 30
 no shutdown

interface FastEthernet0/24
 switchport mode trunk
 no shutdown

end
wr
~~~

## South-Wing-Edge Switch
- Identical to North-Wing-Edge switch, just with different hostname: `South-Wing-Edge`

## Counseling-Center-Edge Switch
~~~
enable
configure terminal
hostname Counseling-Edge

vlan 40
 name Counseling
exit

interface range FastEthernet0/1 - 20
 switchport mode access
 switchport access vlan 40
 no shutdown

interface FastEthernet0/24
 switchport mode trunk
 no shutdown

end
wr
~~~

## DHCP Server
- Config tab > FastEthernet:
  - IP Address: 10.20.0.2
  - Subnet Mask: 255.255.255.0
  - Gateway: 10.20.0.1

- Services tab > DHCP: flip On, then create one pool per VLAN:

| Pool name | Default Gateway | DNS Server | Start IP | Subnet Mask | Max Users |
|---|---|---|---|---|---|
| Clinic | 10.20.2.1 | 10.20.0.3 | 10.20.2.12 | 255.255.254.0 | 500 |
| Visitor | 10.20.4.1 | 10.20.0.3 | 10.20.4.12 | 255.255.254.0 | 500 |
| Office | 10.20.6.1 | 10.20.0.3 | 10.20.6.12 | 255.255.254.0 | 500 |
| Counseling | 10.20.1.1 | 10.20.0.3 | 10.20.1.12 | 255.255.255.0 | 240 |

## DNS Server
- Config tab > FastEthernet:
  - IP Address: 10.20.0.3
  - Subnet Mask: 255.255.255.0
  - Gateway: 10.20.0.1

- Services tab → DNS: flip On, add A records:
  - ns.station-##-word.com > 10.20.0.3
  - dhcp.station-##-word.com > 10.20.0.2

## PCs
- Desktop tab > IP Configuration > select DHCP
  - Make sure both PCs are on different subnets

## Deliverables
<img width="320" height="249" alt="Screen Shot 2026-09-28 at 1 52 43 PM" src="https://github.com/user-attachments/assets/b7bbf430-7fa5-4d0d-833d-735d382c391a" />

SUBMISSION: Screenshot of a PC with proper DHCP address (config page in PT)

<img width="541" height="414" alt="Screen Shot 2026-09-28 at 1 53 32 PM" src="https://github.com/user-attachments/assets/75d81ed2-4b14-4dc5-bc21-25efeb520df3" />

SUBMISSION: Screenshot of PC's on different subnets pinging one another

<img width="469" height="294" alt="Screen Shot 2026-09-28 at 1 54 43 PM" src="https://github.com/user-attachments/assets/d46e5f58-a6e0-441f-b36e-e8c675c476d0" />

SUBMISSION: Screenshot of successful DNS resolution