# Lab 05 — MAC Addresses, IP Addresses and Subnet Masks, DHCP

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-8.2.1-1BA0D7?logo=cisco&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-MAC%20%C2%B7%20Subnet%20mask%20%C2%B7%20DHCP-8E44AD)

Lab Activity #5 (week 5) for **CIT-123: Introduction to Networking**.

---

## Tasks

| Task | What was done | File |
|:---:|---|---|
| 1 | Read the network card's **MAC address** with `ipconfig /all` and look up its manufacturer on maclookup.app | Lab05.docx |
| 2 | Use the **subnet mask** (converted to binary) to decide whether two IP addresses are on the same network | Lab05.docx |
| 3 | Packet Tracer: PCs get their addresses from a **DHCP server** | `DHCP1.pkt` |
| 4 | Packet Tracer: devices get their addresses from a **home wireless router** acting as DHCP server | `DHCPWireless.pkt` |

## Files

| File | What it is |
|---|---|
| `Lab05.docx` | Lab sheet with answers and screenshots (name/ID removed) |
| `DHCP1.pkt` | Server-PT with the DHCP service on, a switch and three PCs |
| `DHCPWireless.pkt` | Home router with smartphones, a tablet and a laptop on Wi-Fi |

## How to open

Open the `.pkt` files with **Cisco Packet Tracer 8.2.1 or newer**. Click a device, then use the
**Desktop** tab (IP Configuration, Command Prompt, Web Browser), the **Config** tab, or the **CLI** tab.

## Pictures

| DHCP server (192.168.1.2) with three PCs | Wireless clients of the home router |
|:---:|:---:|
| <a href="../docs/images/lab05-01-dhcp-server-topology.png"><img src="../docs/images/lab05-01-dhcp-server-topology.png" width="420"></a> | <a href="../docs/images/lab05-02-home-router-wireless.png"><img src="../docs/images/lab05-02-home-router-wireless.png" width="420"></a> |
