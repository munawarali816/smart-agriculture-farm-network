# Protocols and Technologies Used

This document explains **which** protocols the Smart Farm Network uses, **where** they run, and **why** each was chosen.

---

## 1. OSPF v2 (Open Shortest Path First): Dynamic Routing

| Item | Value |
|---|---|
| Process ID | 1 |
| Area | 0 (backbone) |
| Router IDs | Farm-Router `1.1.1.1`, ISP-Router `2.2.2.2`, Control-Center-R `3.3.3.3` |
| Passive interfaces | All LAN/sub-interfaces facing end devices |

**Why OSPF?**
- It's a **link-state** protocol: every router builds a full map of the network and computes the shortest path with Dijkstra's SPF algorithm.
- It **converges fast** and needs no manual route updates when new field zones are added. Adding a zone means one `network` statement.
- It's an open standard and **classless** (supports VLSM, e.g. `/30` WAN links next to `/24` LANs).
- **Passive interfaces** stop OSPF hello packets from being sent to sensors, which reduces overhead and prevents rogue routing adjacencies.

**Why not static routing?** With three sites and several subnets, static routes would have to be maintained by hand on every router and wouldn't react to link failures.
**Why not RIP?** RIP uses hop count only, converges slowly and is limited to 15 hops.

---

## 2. IEEE 802.1Q VLANs and Router-on-a-Stick: Network Segmentation

| VLAN | Name | Purpose |
|---|---|---|
| 10 | FIELD-ZONE-A | Zone A sensors and sprinkler |
| 20 | FIELD-ZONE-B | Zone B sensors, sprinkler and water tank |
| 30 | FIELD-ZONE-C | Zone C sensors and sprinkler |
| 99 | UNUSED-BLACKHOLE | Parking VLAN for disabled ports |

- Each zone is its **own broadcast domain**. A broadcast storm or a fault in one field doesn't affect the others.
- The Farm-Switch sends all three VLANs to the router over **one trunk link** (Gig0/1), tagging frames with **802.1Q** headers.
- The Farm-Router uses **sub-interfaces** (`Gig0/2.10`, `.20`, `.30`) as the gateway of each VLAN. This is *router-on-a-stick* inter-VLAN routing, and it saves physical router ports.

---

## 3. DHCP (Dynamic Host Configuration Protocol): Automatic Addressing

- The Farm-Router is the DHCP server for all three zones (pools `ZONE-A`, `ZONE-B`, `ZONE-C`).
- Each lease gives the device an **IP address, subnet mask, default gateway and DNS server** (`192.168.20.11`).
- Addresses `.1` – `.9` are **excluded** for infrastructure.
- **Why:** farms can have hundreds of sensors. Configuring each one by hand is slow and error-prone, and DHCP makes adding a sensor plug-and-play.
- **DORA process:** Discover → Offer → Request → Acknowledge.

---

## 4. DNS (Domain Name System): Name Resolution

| Record | Address |
|---|---|
| `iot.farm.local` | 192.168.20.10 |
| `www.farm.local` | 192.168.20.11 |

Operators open the dashboard by name (`iot.farm.local`) rather than memorising IP addresses. If the server's IP ever changes, only the DNS record needs updating.

---

## 5. IEEE 802.11 Wi-Fi with WPA2-PSK (AES): Wireless Field Connectivity

| AP | SSID | Channel | Security |
|---|---|---|---|
| AP-Zone-A | FarmZone-A | 1 | WPA2-PSK / AES-CCMP |
| AP-Zone-B | FarmZone-B | 6 | WPA2-PSK / AES-CCMP |
| AP-Zone-C | FarmZone-C | 11 | WPA2-PSK / AES-CCMP |

- Wireless avoids running cables across open farmland.
- **Channels 1, 6 and 11** are the only non-overlapping 2.4 GHz channels, so adjacent zones don't interfere.
- **WPA2 with AES** encrypts every frame and requires a pre-shared key, so unauthorized devices can't join or sniff sensor data.

---

## 6. HTTP and the IoT Registration Service: Monitoring and Control

- The **IoT-Server** runs Packet Tracer's IoT Registration Server.
- Smart devices register with it over the network using the `farmadmin` account.
- Operators view live readings and manage **automation rules** in a web dashboard (HTTP).
- The server evaluates rules such as *IF Humiture-A < 60 THEN Sprinkler-A ON* and sends commands back to the actuators.

---

## 7. SSH v2 (Secure Shell): Secure Remote Management

- All routers accept remote management **only over SSH v2** (`transport input ssh`). Telnet, which sends passwords in clear text, is disabled.
- RSA 1024-bit keys are generated on every router, and logins use a local user database (`login local`).

---

## 8. Extended Access Control List (ACL 110): Traffic Filtering

Applied **outbound** on Control-Center-R `Gig0/2`:

```
permit ip 10.1.0.0 0.0.255.255 host 192.168.20.10   ! field → IoT server
permit ip 10.1.0.0 0.0.255.255 host 192.168.20.11   ! field → DNS/Web
deny   ip 10.1.0.0 0.0.255.255 192.168.20.0 0.0.0.255   ! field → everything else in CC
permit ip any any
```

This follows the **principle of least privilege**: a compromised sensor can talk only to the services it needs.

---

## OSI Model Mapping

| OSI Layer | Protocols / Technologies in this project |
|---|---|
| 7 Application | HTTP (IoT dashboard), DNS, DHCP, SSH |
| 4 Transport | TCP (HTTP, SSH), UDP (DNS, DHCP) |
| 3 Network | IPv4, OSPF, ACL filtering |
| 2 Data Link | Ethernet, 802.1Q VLAN tagging, 802.11 Wi-Fi, WPA2 |
| 1 Physical | Copper Ethernet (straight-through, cross-over), 2.4 GHz radio |
