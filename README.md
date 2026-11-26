# My Homelab Setup
---
This repo contains Docker Compose stacks, configuration templates, and technical documentation of apps, running in my homelab. 
Currently my setup consists of one mini PC, one 8 port 1-Gbit switch, simple router and some other devices for testing purposes.
# Table of Contents
---

# Hardware
---
### Compute
|             | HP EliteDesk 800 G5 Desktop Mini     |
| ----------- | ------------------------------------ |
| **OS**      | Ubuntu 24.04.5 LTS                   |
| **Role**    | All self-hosted services             |
| **CPU**     | Intel Core i5-9500 @ 3.00GHz         |
| **RAM**     | 8GiB SODIMM DDR4 Syncronous 2667 MHZ |
| **Storage** | 256GB NVMe SSD                       |
### Networking
| Device                                                                                                 | Description                                                                       |
| ------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------- |
| **[Mikrotik hAP ax2](https://mikrotik.com/product/hap_ax2)**                                           | ARM64 based; Quad-code CPU; PoE-in and out; Wifi 6; Dual-band                     |
| **[TP-Link TL-SG108PE](https://www.tp-link.com/us/business-networking/easy-smart-switch/tl-sg108pe/)** | 8-Port Gigabit Managed Switch with VLAN support and 4-Port PoE+ (64W PoE Budget). |
### Other Devices / Services

- **Raspberry Pi 4B** (Argon ONE V2 Case) - For testing.
- **VPS** ([Oracle Cloud OCI](https://www.oracle.com/cloud/sign-in.html)) - Self-hosted WireGuard VPN.
- **Twingate** ([twingate.com](https://www.twingate.com/)) - Connection to home server.
 