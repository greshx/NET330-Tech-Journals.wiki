# Overview
In this lab, I configured OSPF for a small enterprise network with 4 routers.

OSPF (Open Shortest Path First) is a set of rules that lets routers inside a network share information about their connections, so each one can automatically calculate the fastest path for data to travel. It’s important because it adapts on its own: if a cable or router fails, the routers quickly update their maps and reroute traffic without anyone reconfiguring things by hand. It also works across most vendors’ equipment and scales to large networks, which is why it’s so widely used.

Network Diagram:

<img width="689" height="555" alt="image" src="https://github.com/user-attachments/assets/d101e26d-188c-4586-b939-900808d4d60d" />

# OSPF concepts
OSPF (Open Shortest Path First) is a link-state routing protocol: each router tells its neighbors which networks it is directly connected to, and every router uses that shared information to build its own routing table automatically.

| Term | What it means |
| --- | --- |
| Process ID (`router ospf 1`) | A number that identifies the OSPF instance on that one router. It only matters locally, so any number works. I used 1 everywhere. |
| Area 0 | The backbone area. In a small lab, every router goes in area 0. |
| `network` statement | Tells OSPF which interfaces to run on. Any interface whose IP falls inside the range you give runs OSPF, and that interface's network is advertised. |
| Neighbor | A directly connected router running OSPF in the same area. Neighbors must reach state FULL before they exchange routes. |
| Wildcard mask | The inverse of the subnet mask, used in the `network` statement instead of a subnet mask. |
| Route code `O` | A route learned through OSPF, shown in `show ip route`. |

To get a wildcard mask, subtract each octet of the subnet mask from 255. For 255.255.255.252 that gives 0.0.0.3.

# Router Configuration Commands

| Command | What it does |
| --- | --- |
| `interface <port>` | Selects a port. Every indented line after it applies to that port. |
| `ip address IP MASK` | Gives the port its IP address and subnet mask. |
| `no shutdown` | Turns the port on. Router ports start off. |
| `router ospf 1` | Creates OSPF process 1 and enters OSPF config. |
| `network ADDR WILDCARD area 0` | Runs OSPF on any interface inside that range and advertises it in area 0. |

# OSPF Routing Sample Router Configuration
~~~
enable
configure terminal
hostname <hostname>
interface <port>
 ip address <ip> <subnet-mask>
 no shutdown
 exit
router ospf 1
 network <network-address> <wildcard-mask> area 0
end
wr
~~~

## Lab Example: DataCenter-Router3

Three neighbors, so three interface blocks and three network lines.

~~~
enable
configure terminal
hostname miller-datacenterrouter3
interface GigabitEthernet0/2
 ip address 10.19.1.2 255.255.255.248
 no shutdown
 exit
interface GigabitEthernet0/0
 ip address 10.19.1.22 255.255.255.252
 no shutdown
 exit
interface GigabitEthernet0/1
 ip address 10.19.1.33 255.255.255.252
 no shutdown
 exit
router ospf 1
 network 10.19.1.0 0.0.0.7 area 0
 network 10.19.1.20 0.0.0.3 area 0
 network 10.19.1.32 0.0.0.3 area 0
end
wr
~~~

# Setting up OSPF Authentication
## DataCenter-Router3
~~~
enable
configure terminal
interface GigabitEthernet0/2
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 md5pass
 exit
interface GigabitEthernet0/0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 md5pass
 exit
interface GigabitEthernet0/1
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 md5pass
end
wr
~~~
## Border-Router1 + East-Router2 + West-Router4
All three routers are configured exactly the same way.
~~~
enable
configure terminal
interface GigabitEthernet0/0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 md5pass
end
wr
~~~