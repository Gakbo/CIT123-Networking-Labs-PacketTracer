# Lab 09 — TFTP Configuration Backup and TCP/HTTP in Simulation Mode

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-8.2.1-1BA0D7?logo=cisco&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-TFTP%20%C2%B7%20TCP%20%C2%B7%20HTTP-8E44AD)

Lab Activity #9 (week 9) for **CIT-123: Introduction to Networking**.

---

## Tasks

| Task | What was done | File |
|:---:|---|---|
| 1 | Configure router **RTRMain** (192.168.1.1/24) and back up its `running-config` to a **TFTP server** (192.168.1.100) | `TFTP.pkt` |
| 2 | Replace the router: a new router **RTRNew** copies the backup from TFTP, then `copy running-config startup-config` | `TFTP.pkt` |
| 3 | **Simulation mode:** ping the broadcast address to fill the ARP tables, then send HTTP from the client to the MultiServer (192.168.1.254) and inspect the TCP and HTTP PDUs (ports, sequence numbers, handshake) | `SimulationTCPHTTP.pkt` |

## Files

| File | What it is |
|---|---|
| `Lab09.docx` | Lab sheet with answers and screenshots (name/ID removed) |
| `TFTP.pkt` | RTRMain / RTRNew and the TFTP server |
| `SimulationTCPHTTP.pkt` | HTTP client, DNS client, client PCs and the MultiServer |

## How to open

Open the `.pkt` files with **Cisco Packet Tracer 8.2.1 or newer**. Click a device, then use the
**Desktop** tab (IP Configuration, Command Prompt, Web Browser), the **Config** tab, or the **CLI** tab.

## Pictures

| Router RTRMain and the TFTP server | The simulation network for TCP/HTTP |
|:---:|:---:|
| <a href="../docs/images/lab09-01-tftp-backup.png"><img src="../docs/images/lab09-01-tftp-backup.png" width="420"></a> | <a href="../docs/images/lab09-02-tcp-http-simulation.png"><img src="../docs/images/lab09-02-tcp-http-simulation.png" width="420"></a> |
