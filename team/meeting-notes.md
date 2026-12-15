# Team and Meeting Notes

## Team Roles

| Member | Role | Owns |
|---|---|---|
| Munawar Ali (@munawarali816) | Network design lead | `network-design/` (topology, IP plan, routing, VLANs) |
| Muhammad Hamza | IoT and wireless | IoT devices, access points, device registration |
| Rehan Tariq | Control center | IoT server, irrigation rules, DNS/Web server |
| Salman Safdar | Security and QA | `security/`, `testing/`, `docs/` |

## Working Agreement

- `main` holds the latest working version.
- The `.pkt` file is binary and **can't be merged**. Only one person edits it at a time. Announce it in the group chat, then `git pull` before and `git push` right after.
- Commit messages describe *what* changed, e.g. `Add WPA2 to Zone C access point`.

## Meeting Log

| Date | Attendees | Discussion | Action Items |
|---|---|---|---|
| 2026-12-14 | Munawar, Hamza, Rehan, Salman | Project kickoff, repository and folder structure created | Each member reviews their area |
| 2026-12-15 | Munawar, Hamza, Rehan, Salman | Topology built in Packet Tracer: routing, VLANs, DHCP, IoT, security | Collect test screenshots, start report |
| | | | |
