# Lab 03 — IP Configuration: Static and Dynamic (DHCP) Addressing

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-8.2.1-1BA0D7?logo=cisco&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Static%20IP%20%C2%B7%20DHCP-8E44AD)

Lab Activity #3 (week 3) for **CIT-123: Introduction to Networking**.

---

## Tasks

| Task | What was done | File |
|:---:|---|---|
| 1 | Look up the PC's own IP configuration (Network Connections → IPv4 properties, `ipconfig /all`) and fill Table 1 for this PC and a partner PC | Lab03.docx |
| 2 | Build two PCs + a switch in Packet Tracer and give them **static** addresses (192.168.1.4 / .5, mask /24, gateway .1, DNS .2), then `ping` | `static.pkt` |
| 4 | Open `LAB03_SAMPLE.pkt` (has a DHCP server), add two PCs and a switch, set both PCs to **DHCP** and ping between them | `LAB03_SAMPLE.pkt` |

## Files

| File | What it is |
|---|---|
| `Lab03.docx` | The lab sheet with the answers and screenshots (name/ID removed) |
| `static.pkt` | Task 2: two PCs with static IPs on one switch |
| `LAB03_SAMPLE.pkt` | Task 4: the sample network with a DHCP server, plus the two DHCP clients |
| `other-versions/LAB03_SAMPLE.pkt` | A second saved copy of the Task 4 file found in the course folder (different PC addresses); which copy was submitted is not known |

## How to open

Open the `.pkt` files with **Cisco Packet Tracer 8.2.1 or newer**. Click a device, then use the
**Desktop** tab (IP Configuration, Command Prompt, Web Browser), the **Config** tab, or the **CLI** tab.

## Pictures

| DHCP server, switch and two PCs (Task 4) | PC1 pings PC2 with static addresses (Task 2) |
|:---:|:---:|
| <a href="../docs/images/lab03-01-dhcp-topology.png"><img src="../docs/images/lab03-01-dhcp-topology.png" width="420"></a> | <a href="../docs/images/lab03-02-static-ping.png"><img src="../docs/images/lab03-02-static-ping.png" width="420"></a> |
