# Overview

The goal of this lab was to configure only the Foster 202 Co. network (AS 3033) so that every internal network can reach every other one. The ISPs and remote sites were left for part 2.

<img width="977" height="530" alt="image" src="https://github.com/user-attachments/assets/58d525b7-cfc4-43a9-a270-3608004381e8" />

The network has two sites:
- **Burlington (BTV):** a router, plus a multilayer (layer 3) switch that hosts the Users and Data Center VLANs.
- **Montreal (MTL):** a router and a layer 2 switch. The switch needs no configuration.

The two routers are joined by a serial link. OSPF handles all routing, so no static routes are needed in this lab.

What I did:
1. Configured the interfaces on both routers and verified that adjacent interfaces could ping each other.
2. Created VLANs 5, 6, and 10 on the BTV multilayer switch, gave each VLAN an IP address, and assigned ports to the correct VLANs.
3. Turned on IP routing on the multilayer switch.
4. Configured OSPF on the BTV router, the MTL router, and the multilayer switch.
5. Pinged between the BTV-User, BTV-DC, and MTL laptops.

### Addressing

| Device | Interface | IP address | Notes |
|---|---|---|---|
| BTV router | Fa0/0 | 172.16.10.1/24 | Link to the multilayer switch (BTV Core) |
| BTV router | Se0/1/0 | 172.16.0.1/30 | Link to Montreal |
| MTL router | Se0/1/0 | 172.16.0.2/30 | Link to Burlington |
| MTL router | Fa0/0 | 172.16.20.1/24 | Montreal LAN gateway |
| BTV multilayer switch | VLAN 10 | 172.16.10.2/24 | Core |
| BTV multilayer switch | VLAN 5 | 172.16.5.1/24 | Users gateway |
| BTV multilayer switch | VLAN 6 | 172.16.6.1/24 | Data Center gateway |

### Configuration

#### MTL router
```
enable
configure terminal
hostname MTL-Router

interface FastEthernet0/0
 ip address 172.16.20.1 255.255.255.0
 no shutdown
 exit

interface Serial0/1/0
 ip address 172.16.0.2 255.255.255.252
 clock rate 64000
 no shutdown
 exit
end
```

#### BTV router
```
enable
configure terminal
hostname BTV-Router

interface FastEthernet0/0
 ip address 172.16.10.1 255.255.255.0
 no shutdown
 exit

interface Serial0/1/0
 ip address 172.16.0.1 255.255.255.252
 no shutdown
 exit
end
```

#### BTV multilayer switch
```
enable
configure terminal
hostname BTV-Dist-SW

ip routing

vlan 5
 name Users
vlan 6
 name DataCenter
vlan 10
 name Core
 exit

interface vlan 5
 ip address 172.16.5.1 255.255.255.0
 no shutdown
interface vlan 6
 ip address 172.16.6.1 255.255.255.0
 no shutdown
interface vlan 10
 ip address 172.16.10.2 255.255.255.0
 no shutdown
 exit

interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 no shutdown
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 5
 no shutdown
interface FastEthernet0/6
 switchport mode access
 switchport access vlan 6
 no shutdown
 exit
end
```

#### OSPF
OSPF uses wildcard masks, which are the inverse of the subnet mask (/24 is `0.0.0.255`, /30 is `0.0.0.3`). A `network` statement tells OSPF which interfaces to run on and which networks to advertise. The steps are: enable routing (multilayer switch only), create the OSPF process, then advertise every directly connected network.

**BTV router**
```
router ospf 1
 router-id 1.1.1.1
 network 172.16.0.0 0.0.0.3 area 0
 network 172.16.10.0 0.0.0.255 area 0
```

**MTL router**
```
router ospf 1
 router-id 2.2.2.2
 network 172.16.0.0 0.0.0.3 area 0
 network 172.16.20.0 0.0.0.255 area 0
```

**BTV multilayer switch**
```
router ospf 1
 router-id 3.3.3.3
 network 172.16.5.0 0.0.0.255 area 0
 network 172.16.6.0 0.0.0.255 area 0
 network 172.16.10.0 0.0.0.255 area 0
```

#### Save (all three devices)
```
wr
```

### Notes

- On a multilayer switch, the IP address goes on the VLAN interface (SVI), not on the physical port. Ports are only assigned to VLANs.
- `ip routing` must be enabled on the multilayer switch, or it will not route between VLANs.
- A VLAN interface stays down until at least one active port is in that VLAN.
- Serial links can take about 30 seconds to come up.
- OSPF router IDs are arbitrary as long as each one is unique.