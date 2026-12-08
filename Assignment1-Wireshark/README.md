# Assignment 1 — Tracing Network Traffic with Wireshark (OSI Layers 2–4)

![Wireshark](https://img.shields.io/badge/Wireshark-4.2.3-1679A7?logo=wireshark&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-OSI%20layers%202%E2%80%934-8E44AD)

Assignment #1 for **CIT-123: Introduction to Networking** (2.5 marks).

---

## Tasks

| Marks | What was done |
|:---:|---|
| 0.5 | Install **Wireshark** and show the list of network interfaces it detects |
| 0.5 | Capture about 2 seconds of traffic while browsing, select one packet and show its encapsulated layers (Ethernet → IP → TCP) |
| 0.5 | Fill the table from that packet: time, source/destination MAC, source/destination IP, protocol (TCP) and ports (52213 → 631) |
| 0.5 | Look up the manufacturers of both MAC addresses (maclookup.app / Wireshark OUI lookup) |
| 0.5 | Upload the capture file `<ID>.pcapng` |

## Files

| File | What it is |
|---|---|
| `Assignment1.docx` | The answers with screenshots (name/ID removed; the ID in the capture's file name is covered) |

The capture file itself (`<student ID>.pcapng`) is **not included**: it is a recording of real
traffic from the student's own network, and its file name is the student ID.

## Picture

<a href="../docs/images/assignment1-01-wireshark-packet.png"><img src="../docs/images/assignment1-01-wireshark-packet.png" width="760"></a>

One captured TCP packet with its Ethernet, IPv4 and TCP layers.
