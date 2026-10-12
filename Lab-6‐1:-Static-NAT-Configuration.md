# Overview
Configuring of static NAT is straight forward. In this example, we have a web server connected to Router 1. Our web server is using the Private IP address of 10.0.0.2.

Our goal is to "masquerade" the source IP so we want to use  a static "mapping" of 50.0.0.1 as the public IP address for this server.

Our task is to configure NAT on Router 1 to translate  to the web server's local IP of 10.0.0.2  to a public address of  50.0.0.1.

<img width="630" height="525" alt="Screen Shot 2026-10-12 at 7 26 16 PM" src="https://github.com/user-attachments/assets/3f20d79f-7657-48c5-8979-80f338a32f1e" />

# Setting NAT Interfaces


# Commands for Static NAT with Example