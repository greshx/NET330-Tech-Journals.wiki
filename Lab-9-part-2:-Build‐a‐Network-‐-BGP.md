# Overview

This lab is an extension from Challenge 1.  The goal was to use BGP to extend network connectivity to a Partner Network and a Customer Network.

<img width="940" height="547" alt="image" src="https://github.com/user-attachments/assets/247165fd-beb6-4676-9985-16393e2dbf16" />

| Network | AS number |
|---|---|
| Vermont ISP | 1010 |
| Pacific ISP | 2054 |
| Partner Company | 34908 |
| Customer Company | 5132 |
| Foster 202 Co. | 3033 |

The path from Foster 202 to the outside is BTV, then Vermont ISP, then Pacific ISP, which connects to Partner and to Customer. OSPF is still used inside Foster 202. BGP is used between the autonomous systems. The only static route allowed is the default route on the BTV router.

What I did:
1. Configured interfaces on the Vermont ISP, Pacific ISP, Partner, and Customer routers, and added Fa0/1 on the BTV router.
2. Added a default route on BTV pointing to Vermont ISP and had BTV send that default into OSPF.
3. Configured BGP on all five routers.
4. Verified the BGP sessions and routing tables and pinged end to end.

### Addressing

| Device | Interface | IP address | Notes |
|---|---|---|---|
| Vermont ISP | Fa0/0 | 192.168.1.1/30 | Link to Pacific ISP |
| Vermont ISP | Fa0/1 | 192.168.2.1/30 | Link to BTV |
| Pacific ISP | Fa0/0 | 192.168.1.2/30 | Link to Vermont ISP |
| Pacific ISP | Fa0/1 | 192.168.3.1/30 | Link to Partner |
| Pacific ISP | Se0/1/0 | 192.168.4.1/30 | Link to Customer |
| Partner | Fa0/0 | 192.168.3.2/30 | Link to Pacific ISP |
| Partner | Fa0/1 | 10.15.6.1/24 | Partner LAN |
| Customer | Se0/1/0 | 192.168.4.2/30 | Link to Pacific ISP |
| Customer | Fa0/0 | 10.200.24.1/24 | Customer LAN |
| BTV router | Fa0/1 | 192.168.2.2/30 | Link to Vermont ISP |

### Configuration

**Vermont ISP**
```
hostname Vermont-ISP
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.252
 no shutdown
interface FastEthernet0/1
 ip address 192.168.2.1 255.255.255.252
 no shutdown
```

**Pacific ISP**
```
hostname Pacific-ISP
interface FastEthernet0/0
 ip address 192.168.1.2 255.255.255.252
 no shutdown
interface FastEthernet0/1
 ip address 192.168.3.1 255.255.255.252
 no shutdown
interface Serial0/1/0
 ip address 192.168.4.1 255.255.255.252
 clock rate 64000
 no shutdown
```

**Partner**
```
hostname Partner
interface FastEthernet0/0
 ip address 192.168.3.2 255.255.255.252
 no shutdown
interface FastEthernet0/1
 ip address 10.15.6.1 255.255.255.0
 no shutdown
```

**Customer**
```
hostname Customer
interface Serial0/1/0
 ip address 192.168.4.2 255.255.255.252
 no shutdown
interface FastEthernet0/0
 ip address 10.200.24.1 255.255.255.0
 no shutdown
```

**BTV router**
```
interface FastEthernet0/1
 ip address 192.168.2.2 255.255.255.252
 no shutdown
```

Before moving on, I pinged each adjacent link (BTV to 192.168.2.1, Vermont to 192.168.1.2, Pacific to 192.168.3.2 and 192.168.4.2).

#### BTV default route and OSPF default origination
BTV is the edge router. It sends all unknown traffic to the ISP and tells the rest of Foster 202 to do the same.

```
ip route 0.0.0.0 0.0.0.0 192.168.2.1

router ospf 1
 default-information originate
```

### BGP

**Vermont ISP (AS 1010)**
```
router bgp 1010
 neighbor 192.168.1.2 remote-as 2054
 neighbor 192.168.2.2 remote-as 3033
 network 192.168.1.0 mask 255.255.255.252
 network 192.168.2.0 mask 255.255.255.252
```

**Pacific ISP (AS 2054)**
```
router bgp 2054
 neighbor 192.168.1.1 remote-as 1010
 neighbor 192.168.3.2 remote-as 34908
 neighbor 192.168.4.2 remote-as 5132
 network 192.168.3.0 mask 255.255.255.252
 network 192.168.4.0 mask 255.255.255.252
```

**Partner (AS 34908)**
```
router bgp 34908
 neighbor 192.168.3.1 remote-as 2054
 network 10.15.6.0 mask 255.255.255.0
```

**Customer (AS 5132)**
```
router bgp 5132
 neighbor 192.168.4.1 remote-as 2054
 network 10.200.24.0 mask 255.255.255.0
```

**BTV router (AS 3033)**
```
router bgp 3033
 neighbor 192.168.2.1 remote-as 1010
 redistribute ospf 1
```
`redistribute ospf 1` is how the Foster 202 networks learned through OSPF get advertised into BGP.

#### Save (all routers)
```
wr
```

### Verification and results

```
show ip bgp summary
show ip bgp
show ip route
```

---

## Reference: How to Configure BGP

1. **Plan.** List every AS number and every link between routers, and note which networks each AS owns.
2. **Configure the interfaces** on every router and `no shutdown` them. Ping each directly connected neighbor and don't continue until all of those pings work.
3. **Start the BGP process** with that router's own AS number:
   ```
   router bgp <my AS>
   ```
4. **Define each peer** using the neighbor's IP on the shared link and the neighbor's AS:
   ```
   neighbor <peer IP> remote-as <peer AS>
   ```
5. **Advertise networks** the AS owns (exact network and mask):
   ```
   network <network address> mask <subnet mask>
   ```
   For an edge router that has an IGP inside, use `redistribute ospf <process id>` instead of, or in addition to, `network` lines.
6. **Configure the other routers** the same way, using their own AS number and their own neighbors.
7. **Verify, then save** with `copy running-config startup-config`.

### Template

```
router bgp <MY_AS>
 neighbor <PEER_1_IP> remote-as <PEER_1_AS>
 neighbor <PEER_2_IP> remote-as <PEER_2_AS>
 network <NETWORK_1> mask <MASK_1>
 network <NETWORK_2> mask <MASK_2>
```

### Verification commands

| Command | What to look for |
|---|---|
| `show ip bgp summary` | The header `local AS number` is correct. Each neighbor shows a number in the last column (prefixes received). `Idle` or `Active` means the session is down. |
| `show ip bgp` | The BGP table: every prefix learned and advertised. |
| `show ip route bgp` | `B` routes in the routing table. |
| `show running-config \| section router bgp` | The BGP config as actually entered. |
| `clear ip bgp *` | Resets all sessions. Use it after fixing a config error. |

BGP can take a minute or two to converge, so wait before assuming something is broken.

---

## Quick Command Reference

| Task | Command |
|---|---|
| Set an interface IP | `ip address <ip> <mask>` |
| Bring an interface up | `no shutdown` |
| Set the clock on the serial DCE end | `clock rate 64000` |
| Create a VLAN | `vlan <id>` then `name <name>` |
| Put a port in a VLAN | `switchport mode access` then `switchport access vlan <id>` |
| Give a VLAN an IP (multilayer switch) | `interface vlan <id>` then `ip address <ip> <mask>` |
| Enable routing on a multilayer switch | `ip routing` |
| Start OSPF | `router ospf <id>` |
| Advertise a network in OSPF | `network <network> <wildcard mask> area 0` |
| Send a default route into OSPF | `default-information originate` |
| Static default route | `ip route 0.0.0.0 0.0.0.0 <next hop>` |
| Start BGP | `router bgp <AS>` |
| Define a BGP peer | `neighbor <ip> remote-as <AS>` |
| Advertise a network in BGP | `network <network> mask <mask>` |
| Redistribute OSPF into BGP | `redistribute ospf <id>` |
| Check OSPF neighbors | `show ip ospf neighbor` |
| Check BGP neighbors | `show ip bgp summary` |
| Check routes | `show ip route` |
| Save the config | `wr` |