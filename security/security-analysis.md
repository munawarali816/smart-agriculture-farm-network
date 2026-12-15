# Security Analysis

The Smart Farm Network carries sensor data and irrigation commands. If an attacker could read or change that traffic, they could **waste water, destroy crops or take over equipment**. This document lists the threats we identified and the controls we put in place.

---

## 1. Threat Model

| # | Threat | Example Attack | Impact |
|---|---|---|---|
| T1 | Wireless eavesdropping | Attacker near the field sniffs sensor traffic | Data leakage |
| T2 | Rogue wireless device | Unauthorized device joins field Wi-Fi | Network access, fake readings |
| T3 | Lateral movement | Compromised sensor attacks the Admin-PC | Control center compromise |
| T4 | Credential sniffing | Telnet password captured on the wire | Router takeover |
| T5 | Unauthorized console access | Someone plugs into a router console | Full device control |
| T6 | Rogue wired device | Laptop plugged into a spare switch port | Network access |
| T7 | MAC flooding | Flood the switch CAM table | Switch acts as hub, traffic leak |
| T8 | Routing manipulation | Fake OSPF neighbor on a LAN segment | Traffic hijack / black hole |

---

## 2. Controls Implemented

| Threat | Control | Configuration | Location |
|---|---|---|---|
| T1 | **WPA2-PSK with AES-CCMP encryption** | Unique passphrase for each zone | AP-Zone-A/B/C, all IoT devices |
| T2 | **Pre-shared key authentication** | Devices without the key can't associate | AP-Zone-A/B/C |
| T3 | **Extended ACL 110** (least privilege) | Field `10.1.0.0/16` → only `.10` and `.11` | Control-Center-R Gig0/2 out |
| T3 | **VLAN segmentation** | Separate VLAN for each zone (10/20/30) | Farm-Switch, Farm-Router |
| T4 | **SSH v2 only**, Telnet disabled | `transport input ssh`, `ip ssh version 2` | All routers |
| T4 | **Local user authentication** | `username admin secret …`, `login local` | All routers |
| T5 | **Console passwords** | `line console 0` / `password` / `login` | All routers, Farm-Switch |
| T5 | **Hashed enable password** | `enable secret` (MD5 hash, not `enable password`) | All routers, Farm-Switch |
| T6 | **Unused ports shut down** | Moved to VLAN 99 and `shutdown` | Farm-Switch |
| T7 | **Port security** | `maximum 10`, `violation restrict` | Farm-Switch Fa0/1, 0/3, 0/5 |
| T8 | **OSPF passive interfaces** | No hellos sent toward end-device networks | All routers |
| All | **Login banner (MOTD)** | Legal warning for unauthorized users | All routers, Farm-Switch |

---

## 3. Defense in Depth

```
 Layer 1 – Physical   : Console passwords, unused ports shut down
 Layer 2 – Data Link  : WPA2-AES, VLAN segmentation, port security
 Layer 3 – Network    : Extended ACL, OSPF passive interfaces
 Layer 7 – Management : SSH v2, local AAA, hashed secrets, banners
```

An attacker has to get past several independent layers, not just one.

---

## 4. Verification

How to prove each control works during the demo (see [`testing/results.md`](../testing/results.md)):

| Test | Expected Result |
|---|---|
| Admin-PC `ping 10.1.10.11` (field device) | ❌ Timed out: the ACL blocks field replies toward the Admin-PC |
| Field devices register to IoT-Server `192.168.20.10` | ✅ Permitted by ACL |
| `show access-lists` on Control-Center-R | Match counters increase on permit/deny lines |
| `ssh -l admin 192.168.20.1` from Admin-PC | ✅ Encrypted SSH session |
| `telnet 192.168.20.1` | ❌ Refused (SSH only) |
| IoT device with a wrong WPA2 key | ❌ Can't associate with the AP |

---

## 5. Residual Risks and Recommendations

| Risk | Recommendation |
|---|---|
| WAN traffic (field ↔ control center) is not encrypted at Layer 3 | Deploy an **IPsec site-to-site VPN** between Farm-Router and Control-Center-R |
| WPA2-PSK uses one shared key for each zone | Use **WPA2/WPA3-Enterprise** with a RADIUS server for per-device credentials |
| IoT dashboard uses plain HTTP | Enable **HTTPS** on the IoT server |
| No centralized logging | Add **Syslog** and **NTP** servers for audit trails |
| Lab passwords are simple and documented | Use strong, unique passwords in any real deployment |
