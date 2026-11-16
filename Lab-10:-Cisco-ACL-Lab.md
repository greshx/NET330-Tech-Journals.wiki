# Overview

This lab used a guided Cisco Packet Tracer activity to configure and apply named standard and extended access control lists (ACLs) on a four-router network: ISP, R1, R2, and R3. R1 is the core router. It connects to the ISP, to the server LAN (Mail `192.168.20.200`, Web `192.168.20.201`, File `192.168.20.210`), and to R2 and R3 over serial links. R2 serves the `192.168.10.0/24` and `192.168.11.0/24` PC LANs, and R3 serves `192.168.30.0/24`.

<img width="1108" height="672" alt="1794798115501_image" src="https://github.com/user-attachments/assets/e0a811ff-3172-4764-8caf-01896303c320" />

# Standard ACL Commands

| Command | Purpose |
| --- | --- |
| `enable` | Enter privileged EXEC mode |
| `configure terminal` | Enter global configuration mode |
| `ip access-list standard STND-1` | Create a named standard ACL and enter its config mode |
| `deny 192.168.11.0 0.0.0.255` | Deny packets with a source in `192.168.11.0/24` (wildcard mask) |
| `permit any` | Permit all other traffic, overriding the implicit deny |
| `exit` | Return to global config |
| `interface serial 0/0/0` | Select the interface to filter on |
| `ip access-group STND-1 in` | Apply the ACL to inbound packets |
| `end` | Return to privileged EXEC |
| `show access-lists` | List ACLs with their statements and match counts |
| `show ip interface serial 0/0/0` | Confirm which ACL is applied and in which direction |
| `copy running-config startup-config` | Save the configuration |

# Extended ACL Commands

| Command | Purpose |
| --- | --- |
| `ip access-list extended EXTEND-1` | Create a named extended ACL and enter its config mode |
| `deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1` | Block all IP traffic from `192.168.10.0/24` to the ISP host |
| `permit ip any any` | Permit all other traffic |
| `interface serial 0/0/0` (R2) | Select R2's link toward R1 |
| `ip access-group EXTEND-1 out` | Apply the ACL to outbound packets |
| `ip access-list extended SERVERS` | Create the R1 server-access ACL |
| `permit tcp any host 192.168.20.200 eq 25` | Allow SMTP (TCP 25) to the Mail Server |
| `deny ip any host 192.168.20.200` | Block all other traffic to the Mail Server |
| `permit tcp any host 192.168.20.201 eq 80` | Allow HTTP (TCP 80) to the Web Server |
| `deny ip any host 192.168.20.201` | Block all other traffic to the Web Server |
| `interface fastethernet 0/0` (R1) | Select R1's interface toward the server LAN |
| `ip access-group SERVERS out` | Filter traffic leaving R1 toward the servers |
| `ip access-list extended ISP-BLOCK` | Create the ACL that blocks the ISP from the File Server |
| `deny ip any host 192.168.20.210` | Block all traffic to the File Server |
| `interface serial 0/2/0` (R1) | Select R1's link from the ISP |
| `ip access-group ISP-BLOCK in` | Filter traffic entering R1 from the ISP |

**Notes:**
- IOS displays ports 25 and 80 as `smtp` and `www` in `show running-config`.
- To remove a single ACL line, enter the ACL's config mode again and use `no <sequence number>`. `show access-lists` shows the sequence numbers.