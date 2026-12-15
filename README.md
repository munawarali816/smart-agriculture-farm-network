<div align="center">

# 🌾 Smart Agriculture and Farm Monitoring Network

**Real-time farm monitoring, IoT sensor connectivity, wireless field-to-control-center communication, automated irrigation and secure data transmission. Designed and simulated in Cisco Packet Tracer.**

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-9.0.1-1BA0D7?logo=cisco&logoColor=white)
![Routing](https://img.shields.io/badge/Routing-OSPF-blue)
![Switching](https://img.shields.io/badge/Switching-VLANs%20%2B%20802.1Q-blue)
![IoT](https://img.shields.io/badge/IoT-Automated%20Irrigation-2ea44f)
![Security](https://img.shields.io/badge/Security-WPA2%20%7C%20ACL%20%7C%20SSH-red)
![License](https://img.shields.io/badge/License-MIT-yellow)

*Semester Project: Computer Networks*

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Network Architecture](#-network-architecture)
- [Devices Used](#-devices-used)
- [IP Addressing Plan](#-ip-addressing-plan)
- [Protocols and Technologies](#-protocols-and-technologies)
- [IoT and Automated Irrigation](#-iot-and-automated-irrigation)
- [Security Implementation](#-security-implementation)
- [How to Run the Project](#-how-to-run-the-project)
- [Testing and Verification](#-testing-and-verification)
- [Repository Structure](#-repository-structure)
- [Team](#-team)
- [Future Work](#-future-work)
- [License](#-license)

---

## 📖 Overview

Farms are large, spread out and hard to monitor by hand. This project designs a **complete farm network** that connects IoT sensors in the fields to a **central control center** over a WAN link.

Sensors in three field zones measure **temperature, humidity and water-tank level** and send their readings over **WPA2-secured Wi-Fi**. A central **IoT server** collects the data and **switches the sprinklers on or off automatically** based on humidity. The whole network is protected with access control lists, encrypted wireless, SSH-only management and switch-port security.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 📡 **Real-time monitoring** | Live sensor readings on a web dashboard at the control center |
| 🌐 **IoT sensor connectivity** | 7 smart devices registered to a central IoT Registration Server |
| 📶 **Wireless field network** | 3 Wi-Fi zones on non-overlapping channels (1, 6, 11) |
| 💧 **Automated irrigation** | Sprinklers turn ON/OFF automatically from humidity thresholds |
| 🛣️ **Dynamic routing** | OSPF (Area 0) between Farm, ISP and Control Center routers |
| 🧩 **Network segmentation** | One VLAN per field zone with router-on-a-stick inter-VLAN routing |
| ⚙️ **Automatic addressing** | DHCP for all field devices, DNS for name resolution |
| 🔒 **Secure transmission** | WPA2-AES, extended ACL, SSH v2, port security, encrypted passwords |

---

## 🏗️ Network Architecture

```mermaid
flowchart LR
    subgraph FARM["🌾 FARM SITE (Field Network)"]
        direction TB
        FR["Farm-Router<br/>Cisco 2911"]
        FS["Farm-Switch<br/>Cisco 2960"]
        FR ---|"802.1Q Trunk"| FS
        subgraph ZA["Zone A · VLAN 10"]
            APA(("AP-Zone-A<br/>Ch 1"))
            SA["Sprinkler-A"]
            HA["Humiture-A"]
            APA -.-> SA
            APA -.-> HA
        end
        subgraph ZB["Zone B · VLAN 20"]
            APB(("AP-Zone-B<br/>Ch 6"))
            SB["Sprinkler-B"]
            HB["Humiture-B"]
            WT["Water-Tank"]
            APB -.-> SB
            APB -.-> HB
            APB -.-> WT
        end
        subgraph ZC["Zone C · VLAN 30"]
            APC(("AP-Zone-C<br/>Ch 11"))
            SC["Sprinkler-C"]
            HC["Humiture-C"]
            APC -.-> SC
            APC -.-> HC
        end
        FS --- APA
        FS --- APB
        FS --- APC
    end

    ISP["☁️ ISP-Router<br/>Cisco 2911"]

    subgraph CC["🏢 CONTROL CENTER (Monitoring)"]
        direction TB
        CR["Control-Center-R<br/>Cisco 2911"]
        CS["Control-Center-SW<br/>Cisco 2960"]
        IOT["IoT-Server<br/>192.168.20.10"]
        DNS["DNS-Web-Server<br/>192.168.20.11"]
        PC["Admin-PC<br/>192.168.20.20"]
        CR --- CS
        CS --- IOT
        CS --- DNS
        CS --- PC
    end

    FR ===|"WAN 172.16.0.0/30"| ISP
    ISP ===|"WAN 172.16.0.4/30"| CR
```

> Dotted lines are WPA2-encrypted wireless links. The Packet Tracer file is at [`network-design/topology/smart-farm-network.pkt`](network-design/topology/smart-farm-network.pkt).

---

## 🖥️ Devices Used

| Device | Model | Location | Role |
|---|---|---|---|
| **Farm-Router** | Cisco 2911 | Farm | Inter-VLAN routing, DHCP server, OSPF |
| **ISP-Router** | Cisco 2911 | WAN | Connects the farm to the control center |
| **Control-Center-R** | Cisco 2911 | Control Center | OSPF, ACL security filtering |
| **Farm-Switch** | Cisco 2960 | Farm | VLANs, trunk, port security |
| **Control-Center-SW** | Cisco 2960 | Control Center | Server and admin LAN |
| **AP-Zone-A / B / C** | AccessPoint-PT | Field zones | WPA2 Wi-Fi for each zone |
| **IoT-Server** | Server-PT | Control Center | IoT registration, dashboard, automation rules |
| **DNS-Web-Server** | Server-PT | Control Center | DNS (`iot.farm.local`, `www.farm.local`) and web |
| **Admin-PC** | PC-PT | Control Center | Farm manager's monitoring station |
| **Sprinkler-A / B / C** | Lawn Sprinkler (IoT) | Field zones | Irrigation actuator |
| **Humiture-A / B / C** | Humiture Monitor (IoT) | Field zones | Temperature and humidity sensor |
| **Water-Tank** | Water Level Monitor (IoT) | Zone B | Water tank level sensor |

---

## 🗺️ IP Addressing Plan

| Network | VLAN | Subnet | Gateway | Assignment |
|---|---|---|---|---|
| Field Zone A | 10 | `10.1.10.0/24` | `10.1.10.1` | DHCP (`.10` – `.254`) |
| Field Zone B | 20 | `10.1.20.0/24` | `10.1.20.1` | DHCP (`.10` – `.254`) |
| Field Zone C | 30 | `10.1.30.0/24` | `10.1.30.1` | DHCP (`.10` – `.254`) |
| WAN: Farm ↔ ISP | — | `172.16.0.0/30` | — | Static |
| WAN: ISP ↔ Control Center | — | `172.16.0.4/30` | — | Static |
| Control Center LAN | 1 | `192.168.20.0/24` | `192.168.20.1` | Static |

📄 The full interface-by-interface plan is in [`network-design/ip-addressing/ip-addressing-plan.md`](network-design/ip-addressing/ip-addressing-plan.md).

---

## 🔧 Protocols and Technologies

| Layer | Technology | Purpose |
|---|---|---|
| Application | **HTTP**, **DNS**, **SSH v2** | IoT dashboard, name resolution, secure management |
| Application | **DHCP** | Automatic IP addressing for field devices |
| Network | **OSPF v2 (Area 0)** | Dynamic routing between all sites |
| Network | **Extended ACL (110)** | Traffic filtering for the control center |
| Data Link | **IEEE 802.1Q VLANs** | Separate broadcast domain for each zone |
| Data Link | **IEEE 802.11 + WPA2-PSK (AES)** | Encrypted wireless for sensors |
| Physical | Gigabit / Fast Ethernet | Wired backbone and WAN links |

📄 The explanation of each protocol is in [`network-design/protocols.md`](network-design/protocols.md).

---

## 💧 IoT and Automated Irrigation

All seven IoT devices register with the central **IoT-Server** (`192.168.20.10`) across the WAN. The server runs six automation rules:

| Rule | Condition | Action |
|---|---|---|
| `Irrigate-Zone-A` | Humiture-A humidity **< 60** | Sprinkler-A → **ON** |
| `Stop-Zone-A` | Humiture-A humidity **≥ 60** | Sprinkler-A → **OFF** |
| `Irrigate-Zone-B` | Humiture-B humidity **< 60** | Sprinkler-B → **ON** |
| `Stop-Zone-B` | Humiture-B humidity **≥ 60** | Sprinkler-B → **OFF** |
| `Irrigate-Zone-C` | Humiture-C humidity **< 60** | Sprinkler-C → **ON** |
| `Stop-Zone-C` | Humiture-C humidity **≥ 60** | Sprinkler-C → **OFF** |

**Data flow:** Sensor → Wi-Fi (WPA2) → Access point → Farm-Switch (VLAN) → Farm-Router → OSPF over WAN → Control-Center-R (ACL) → IoT-Server → rule evaluated → command sent back to the sprinkler.

---

## 🔒 Security Implementation

| Control | Where | What it protects against |
|---|---|---|
| **WPA2-PSK (AES)** | All 3 access points | Eavesdropping and unauthorized sensors joining the field Wi-Fi |
| **Extended ACL 110** | Control-Center-R Gig0/2 (out) | Field devices can reach **only** the IoT and DNS servers, never the Admin-PC |
| **SSH v2 only** | All routers | Telnet disabled; management traffic is encrypted |
| **Local AAA login** | All routers | Named admin account for VTY access |
| **`enable secret`** | All routers and Farm-Switch | Privileged-mode passwords are hashed |
| **Console passwords** | All routers and Farm-Switch | Physical console access is protected |
| **Port security** | Farm-Switch Fa0/1, Fa0/3, Fa0/5 | Limits MAC addresses per port (violation: restrict) |
| **Unused ports shut down** | Farm-Switch (moved to VLAN 99) | Rogue devices can't be plugged into unused ports |
| **Login banners (MOTD)** | All routers and Farm-Switch | Legal warning to unauthorized users |
| **OSPF passive interfaces** | LAN-facing interfaces | No routing updates are leaked to end-device networks |

📄 The threat analysis is in [`security/security-analysis.md`](security/security-analysis.md).

---

## ▶️ How to Run the Project

**Requirement:** Cisco Packet Tracer **9.0.1 or newer**.

```bash
git clone https://github.com/munawarali816/smart-agriculture-farm-network.git
```

1. Open `network-design/topology/smart-farm-network.pkt` in Packet Tracer.
2. Stay in **Realtime** mode and wait about 30 seconds for the links and OSPF to converge.
3. Check that all links are **green** and the sprinklers are **spraying**.
4. Open **Admin-PC → Desktop → Web Browser**, go to `iot.farm.local` and log in with the lab account (see [Lab Credentials](#-lab-credentials)).

### 🔑 Lab Credentials

> ⚠️ These credentials exist **only inside the Packet Tracer simulation**, for marking and demonstration. Never reuse them on real equipment.

| Access | Username | Password |
|---|---|---|
| IoT dashboard | `farmadmin` | `Farm@2026` |
| Router SSH | `admin` | `admin@123` |
| Console (all devices) | — | `console@123` |
| Enable: Farm-Router / Farm-Switch | — | `farm@123` |
| Enable: ISP-Router | — | `isp@123` |
| Enable: Control-Center-R | — | `cc@123` |
| Wi-Fi Zone A / B / C | SSID `FarmZone-A/B/C` | `FarmZoneA@2026` / `FarmZoneB@2026` / `FarmZoneC@2026` |

---

## ✅ Testing and Verification

| # | Test | Command / Action | Expected Result |
|---|---|---|---|
| 1 | Control center to IoT server | `ping 192.168.20.10` (Admin-PC) | Reply |
| 2 | Control center to farm WAN | `ping 172.16.0.1` (Admin-PC) | Reply |
| 3 | DNS resolution | Browse to `iot.farm.local` | IoT login page opens |
| 4 | ACL blocks field → Admin-PC | `ping 10.1.10.11` (Admin-PC) | Request timed out (blocked) |
| 5 | SSH management | `ssh -l admin 192.168.20.1` | Login prompt |
| 6 | OSPF adjacency | `show ip ospf neighbor` | State FULL |
| 7 | DHCP leases | `show ip dhcp binding` (Farm-Router) | Sensors leased |
| 8 | IoT registration | IoT dashboard | 7/7 devices online |
| 9 | Automated irrigation | Humidity 54 < 60 | Sprinklers ON |

📄 Detailed test cases are in [`testing/results.md`](testing/results.md).

---

## 📁 Repository Structure

```
smart-agriculture-farm-network/
├── README.md                      ← You are here
├── LICENSE
├── docs/                          Proposal, report, presentation, diagrams
├── network-design/
│   ├── topology/
│   │   └── smart-farm-network.pkt ← Packet Tracer project file
│   ├── ip-addressing/
│   │   └── ip-addressing-plan.md
│   ├── configs/                   Full running configs of every device
│   │   ├── Farm-Router.txt
│   │   ├── ISP-Router.txt
│   │   ├── Control-Center-R.txt
│   │   └── Farm-Switch.txt
│   └── protocols.md
├── security/
│   └── security-analysis.md
├── testing/
│   └── results.md
├── team/
│   └── meeting-notes.md
├── iot-sensors/  gateway/  control-center/   Reserved for hardware or extension work
```

---

## 👥 Team

| Member | Responsibility |
|---|---|
| **Munawar Ali** ([@munawarali816](https://github.com/munawarali816)) | Network design, topology, routing and switching |
| **Muhammad Hamza** | IoT devices, wireless field zones |
| **Rehan Tariq** | Control center: IoT server, irrigation rules, DNS/Web |
| **Salman Safdar** | Security, testing and documentation |

**Course:** Computer Networks · **Institution:** Namal University

---

## 🚀 Future Work

- 🔐 **IPsec site-to-site VPN** between the Farm-Router and Control-Center-R to encrypt all WAN traffic
- 🔁 **Redundant WAN link** with HSRP or a backup route for high availability
- 📊 **Syslog and NTP servers** for centralized logging and time-synchronized events
- 🔌 **Real hardware prototype** with ESP32 + soil-moisture sensors over MQTT/TLS (folders already reserved)
- 📡 **LoRaWAN** for long-range, low-power sensors in remote fields

---

## 📜 License

This project is licensed under the **MIT License**. See [`LICENSE`](LICENSE) for details.
