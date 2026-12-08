# Lab 08 — Switch MAC Address Tables and ARP

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-8.2.1-1BA0D7?logo=cisco&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-MAC%20table%20%C2%B7%20ARP-8E44AD)

Lab Activity #8 (week 8) for **CIT-123: Introduction to Networking**.

---

## Tasks

| Task | What was done | File |
|:---:|---|---|
| 1 | One switch: open the CLI (`enable`, `show mac address-table`), add two PCs, ping, and watch the table fill in | `MAC.pkt` |
| 2 | Two switches: add a second switch and a third PC and see several MAC addresses learned on one port | `MAC.pkt` |
| 3 | Look up the ARP table inside a PC with `arp -a` before and after a ping | `MAC.pkt` |

## Files

| File | What it is |
|---|---|
| `Lab08.docx` | Lab sheet with answers and screenshots (name/ID removed) |
| `MAC.pkt` | Two switches and three PCs |

## How to open

Open the `.pkt` files with **Cisco Packet Tracer 8.2.1 or newer**. Click a device, then use the
**Desktop** tab (IP Configuration, Command Prompt, Web Browser), the **Config** tab, or the **CLI** tab.

## Pictures

| Task 2: two switches with three PCs | `show mac address-table` with three learned addresses |
|:---:|:---:|
| <a href="../docs/images/lab08-01-two-switches.png"><img src="../docs/images/lab08-01-two-switches.png" width="420"></a> | <a href="../docs/images/lab08-02-mac-address-table.png"><img src="../docs/images/lab08-02-mac-address-table.png" width="420"></a> |
