# IP Addressing Plan

## Subnet Summary

| Network | VLAN | Network Address | Mask | Usable Range | Gateway | Hosts |
|---|---|---|---|---|---|---|
| Field Zone A | 10 | 10.1.10.0 | /24 (255.255.255.0) | 10.1.10.1 – 10.1.10.254 | 10.1.10.1 | 254 |
| Field Zone B | 20 | 10.1.20.0 | /24 (255.255.255.0) | 10.1.20.1 – 10.1.20.254 | 10.1.20.1 | 254 |
| Field Zone C | 30 | 10.1.30.0 | /24 (255.255.255.0) | 10.1.30.1 – 10.1.30.254 | 10.1.30.1 | 254 |
| WAN 1: Farm ↔ ISP | — | 172.16.0.0 | /30 (255.255.255.252) | 172.16.0.1 – 172.16.0.2 | — | 2 |
| WAN 2: ISP ↔ Control Center | — | 172.16.0.4 | /30 (255.255.255.252) | 172.16.0.5 – 172.16.0.6 | — | 2 |
| Control Center LAN | 1 | 192.168.20.0 | /24 (255.255.255.0) | 192.168.20.1 – 192.168.20.254 | 192.168.20.1 | 254 |

**Design choices**
- `/30` on point-to-point WAN links wastes no addresses, since exactly 2 hosts are needed.
- The field zones share the `10.1.0.0/16` block, so the ACL can match every field device with a single wildcard (`10.1.0.0 0.0.255.255`).
- The `.1` – `.9` addresses in each zone are **excluded from DHCP** and reserved for infrastructure.

## Interface Table

| Device | Interface | IP Address | Mask | Connected To |
|---|---|---|---|---|
| Farm-Router | Gig0/0 | 172.16.0.1 | /30 | ISP-Router Gig0/0 |
| Farm-Router | Gig0/2 | — (trunk) | — | Farm-Switch Gig0/1 |
| Farm-Router | Gig0/2.10 | 10.1.10.1 | /24 | VLAN 10 (Zone A) |
| Farm-Router | Gig0/2.20 | 10.1.20.1 | /24 | VLAN 20 (Zone B) |
| Farm-Router | Gig0/2.30 | 10.1.30.1 | /24 | VLAN 30 (Zone C) |
| ISP-Router | Gig0/0 | 172.16.0.2 | /30 | Farm-Router Gig0/0 |
| ISP-Router | Gig0/2 | 172.16.0.5 | /30 | Control-Center-R Gig0/0 |
| Control-Center-R | Gig0/0 | 172.16.0.6 | /30 | ISP-Router Gig0/2 |
| Control-Center-R | Gig0/2 | 192.168.20.1 | /24 | Control-Center-SW Gig0/1 |
| IoT-Server | Fa0 | 192.168.20.10 | /24 | Control-Center-SW Fa0/1 |
| DNS-Web-Server | Fa0 | 192.168.20.11 | /24 | Control-Center-SW Fa0/3 |
| Admin-PC | Fa0 | 192.168.20.20 | /24 | Control-Center-SW Fa0/5 |

## Farm-Switch Port Assignment

| Port | Mode | VLAN | Connected Device |
|---|---|---|---|
| Fa0/1 | Access | 10 | AP-Zone-A |
| Fa0/3 | Access | 20 | AP-Zone-B |
| Fa0/5 | Access | 30 | AP-Zone-C |
| Gig0/1 | Trunk (10, 20, 30) | — | Farm-Router Gig0/2 |
| All other ports | Access, **shutdown** | 99 (unused) | — |

## Wireless Zones

| Access Point | SSID | Security | Channel | VLAN |
|---|---|---|---|---|
| AP-Zone-A | FarmZone-A | WPA2-PSK (AES) | 1 | 10 |
| AP-Zone-B | FarmZone-B | WPA2-PSK (AES) | 6 | 20 |
| AP-Zone-C | FarmZone-C | WPA2-PSK (AES) | 11 | 30 |

Channels 1, 6 and 11 are the only **non-overlapping** 2.4 GHz channels, so neighbouring zones don't interfere.

## IoT Devices (DHCP)

| Device | Zone / SSID | Example Lease |
|---|---|---|
| Sprinkler-A | FarmZone-A | 10.1.10.11 |
| Humiture-A | FarmZone-A | 10.1.10.x |
| Sprinkler-B | FarmZone-B | 10.1.20.11 |
| Humiture-B | FarmZone-B | 10.1.20.x |
| Water-Tank | FarmZone-B | 10.1.20.x |
| Sprinkler-C | FarmZone-C | 10.1.30.x |
| Humiture-C | FarmZone-C | 10.1.30.x |

## DNS Records (DNS-Web-Server)

| Name | Type | Address |
|---|---|---|
| iot.farm.local | A | 192.168.20.10 |
| www.farm.local | A | 192.168.20.11 |
