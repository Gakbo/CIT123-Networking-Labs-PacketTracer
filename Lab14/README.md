# Lab 14 — Inter-VLAN Routing and DHCP Pools on the Router

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-8.2.1-1BA0D7?logo=cisco&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Router-on-a-stick%20%C2%B7%20DHCP-8E44AD)

Lab Activity #14 (week 14) for **CIT-123: Introduction to Networking**.

---

## Tasks

| Task | What was done | File |
|:---:|---|---|
| 1 | Sub-interfaces `FastEthernet0/0.10` and `0/0.11` with `encapsulation dot1Q` and the addresses 192.168.43.1/25 and 192.168.43.129/25 | `VLAN2.pkt` |
| 2 | One **DHCP pool per VLAN** on the router (network, mask, `default-router`) | `VLAN2.pkt` |
| 3 | Test: every PC gets an address from its VLAN's pool, and PCs ping each other within and across VLANs | `VLAN2.pkt` |

## Files

| File | What it is |
|---|---|
| `Lab14.docx` | Lab sheet with answers and screenshots (name/ID removed) |
| `VLAN2.pkt` | The finished network: router-on-a-stick and DHCP |
| `starter/VLAN.pkt` | The sample `VLAN.pkt` given with the activity (Packet Tracer 8.2.0) |

## How to open

Open the `.pkt` files with **Cisco Packet Tracer 8.2.1 or newer**. Click a device, then use the
**Desktop** tab (IP Configuration, Command Prompt, Web Browser), the **Config** tab, or the **CLI** tab.

## Pictures

| One router, two switches, VLAN 10 and VLAN 11 | Router CLI: the sub-interfaces and the DHCP pools |
|:---:|:---:|
| <a href="../docs/images/lab14-01-vlan-topology.png"><img src="../docs/images/lab14-01-vlan-topology.png" width="420"></a> | <a href="../docs/images/lab14-02-dhcp-pools.png"><img src="../docs/images/lab14-02-dhcp-pools.png" width="420"></a> |
