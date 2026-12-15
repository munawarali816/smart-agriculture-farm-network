# Testing and Verification Results

**Environment:** Cisco Packet Tracer 9.0.1 · File: `network-design/topology/smart-farm-network.pkt`
**Mode:** Realtime (wait about 30 s after opening for OSPF convergence)

---

## Summary

✅ = verified while building the network · ⬜ = run during the demo and add a screenshot

| Category | Tests | Verified |
|---|---|---|
| Connectivity and Routing | 4 | 2 ✅ · 2 ⬜ |
| Network Services | 3 | 2 ✅ · 1 ⬜ |
| IoT and Automation | 3 | 2 ✅ · 1 ⬜ |
| Security | 4 | 2 ✅ · 2 ⬜ |
| **Total** | **14** | **8 ✅ · 6 ⬜** |

---

## 1. Connectivity and Routing

| ID | Test | Where | Command | Expected | Result |
|---|---|---|---|---|---|
| C1 | Control Center LAN | Admin-PC | `ping 192.168.20.10` | Replies from IoT-Server | ⬜ |
| C2 | End-to-end WAN reachability | Admin-PC | `ping 172.16.0.1` | Replies from Farm-Router | ⬜ |
| C3 | OSPF adjacencies | Control-Center-R | `show ip ospf neighbor` | ISP-Router `2.2.2.2` in **FULL** state | ✅ Pass |
| C4 | Routes to field zones | Control-Center-R | `show ip route ospf` | `O 10.1.10.0/24`, `10.1.20.0/24`, `10.1.30.0/24` via 172.16.0.5 | ✅ Pass |

## 2. Network Services

| ID | Test | Where | Command / Action | Expected | Result |
|---|---|---|---|---|---|
| S1 | DHCP leases | Farm-Router | `show ip dhcp binding` | Sensors leased in 10.1.x.0 pools | ⬜ |
| S2 | DHCP on IoT devices | Sprinkler-A → Config → Wireless0 | — | IP `10.1.10.11`, GW `10.1.10.1` | ✅ Pass |
| S3 | DNS resolution | Admin-PC | `nslookup iot.farm.local` | `192.168.20.10` | ✅ Pass |

## 3. IoT and Automation

| ID | Test | Where | Action | Expected | Result |
|---|---|---|---|---|---|
| I1 | IoT registration | Admin-PC → Browser → `iot.farm.local` | Log in as `farmadmin` | 7 of 7 devices online (green) | ✅ Pass |
| I2 | Automatic irrigation ON | Workspace | Humidity = 54 (< 60) | All 3 sprinklers spraying | ✅ Pass |
| I3 | Automatic irrigation OFF | IoT dashboard → Conditions | Change Zone A thresholds to 40 | Sprinkler-A stops (54 ≥ 40) | ⬜ |

## 4. Security

| ID | Test | Where | Command / Action | Expected | Result |
|---|---|---|---|---|---|
| X1 | ACL isolates field from Admin-PC | Admin-PC | `ping 10.1.10.11` | Request timed out (blocked) | ⬜ |
| X2 | ACL permits IoT traffic | IoT dashboard | — | All sensors still online | ✅ Pass |
| X3 | SSH management | Admin-PC | `ssh -l admin 192.168.20.1` | Encrypted login, `CC-Router#` | ⬜ |
| X4 | WPA2 wireless | Sprinkler-A → Wireless0 | — | Authentication WPA2-PSK, Encryption AES | ✅ Pass |

---

## Useful Verification Commands

```
! Routing
show ip route
show ip ospf neighbor
show ip interface brief

! Switching
show vlan brief
show interfaces trunk
show port-security

! Services
show ip dhcp binding
show ip dhcp pool

! Security
show access-lists
show ip ssh
```

---

## Screenshots

Save screenshots of each test in this folder with the test ID in the file name, for example:

```
testing/C1-ping-iot-server.png
testing/I1-iot-dashboard.png
testing/X1-acl-blocked.png
```
