# Overview
In this lab, I built a three-site enterprise network in Cisco Packet Tracer representing three hospital locations — West, Central, and East — each with a Clinic and an Admin VLAN. Each site's distribution layer used a multilayer switch (3560) to provide inter-VLAN routing between its two local VLANs, connected down to Layer 2 edge switches over 802.1Q trunks, with each site's PCs statically addressed on their respective VLAN. Since the lab's deliverable required a PC on one site to reach a PC on another, I also added routed backbone links between the three MLS switches (using the reserved VLAN 50 address space) with static routes so traffic could pass between hospital sites, and verified connectivity end-to-end with cross-site pings (e.g. West Admin PC to East Admin PC).

<img width="852" height="626" alt="Screen Shot 2026-09-28 at 2 04 47 PM" src="https://github.com/user-attachments/assets/964c7745-021d-4dec-b122-f7b159a6bae1" />

# Key Configuration Commands

Command | Purpose
-- | --
`hostname [hostname]` | Sets the device's name, shown in the CLI prompt and in show output
`ip routing` | Enables Layer 3 routing on a multilayer switch — required before VLAN interfaces will route traffic between each other
`vlan [xxx]` + `name [vlan name]` | Creates a VLAN and assigns it a descriptive name
`interface vlan [xxx]` + `ip address [ip] [mask]` + `no shutdown` | Creates the SVI (switched virtual interface) that acts as that VLAN's default gateway
`switchport trunk encapsulation dot1q` | Sets 802.1Q tagging on a trunk port; required on the MLS before trunk mode can be set
`switchport mode trunk` | Puts a port into trunk mode so it carries traffic for multiple VLANs to a downstream switch
`switchport mode access` + `switchport access vlan [xxx]` | Assigns a single port to one VLAN, for connecting an end device like a PC
`no switchport` | Converts a physical port on the MLS from a Layer 2 switchport into a routed Layer 3 port, so it can hold a standalone IP address (used for the point-to-point links between MLS switches)
`ip route [network] [mask] [next hop]` | Adds a static route telling the device how to reach a network it isn't directly connected to
`copy running-config startup-config` (`wr`) | Saves the running configuration to NVRAM so it survives a reboot
`show vlan brief` / `show interfaces trunk` / `show ip interface brief` / `show ip route` | Verification commands used throughout to confirm VLANs, trunk status, interface state, and routing table entries

# Troubleshooting
A cross-site ping (West Admin PC to East Admin PC, 192.168.31.10) failed with Destination host unreachable from 192.168.50.2 (central-mls's own backbone IP) meaning the packet reached central-mls but couldn't go any further toward east-mls. show ip interface brief and show ip route on central-mls showed why: FastEthernet0/4 (the link to east-mls) had no IP address assigned, and the static routes to 192.168.30.0/24 and 192.168.31.0/24 were missing entirely. I must have forgotten to assign them. To fix it I gave the port connecting Central to East an IP address and told Central to send East-bound traffic out through it.