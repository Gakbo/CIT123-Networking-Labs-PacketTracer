# Lab 07 — Network Troubleshooting

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-8.2.1-1BA0D7?logo=cisco&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Troubleshooting%20%C2%B7%20ping%20%C2%B7%20DHCP%20%C2%B7%20DNS-8E44AD)

Lab Activity #7 (week 7) for **CIT-123: Introduction to Networking**.

---

## Tasks

| Task | What was done | File |
|:---:|---|---|
| 1 | **Testing communication:** the PCs and the server had no IP addresses and the server was not connected. Fixed by giving each device the address written in its name and connecting the server; tested with `ping` | `Task1.pkt` |
| 2 | **Website access / DHCP:** the PCs got no address. Fixed by turning the DHCP service **on** on the server and setting *Maximum Users* | `Task2.pkt` |
| 3 | **DNS and gateway:** the DHCP pool handed out a wrong DNS server and gateway. Fixed the pool, refreshed the PCs, then opened the web site in the browser | `Task3.pkt` |

## Files

| File | What it is |
|---|---|
| `Lab07.docx` | Lab sheet with answers and screenshots (name/ID removed) |
| `Task1.pkt`, `Task2.pkt`, `Task3.pkt` | The three troubleshooting networks after the fixes |
| `starter/Task1.pkt` | Task 1 as given with the activity (Packet Tracer 8.2.0), before the fixes |
| `other-versions/Task2.pkt`, `Task3.pkt` | Second saved copies of Tasks 2 and 3 found in the course folder; which copies were submitted is not known |

## How to open

Open the `.pkt` files with **Cisco Packet Tracer 8.2.1 or newer**. Click a device, then use the
**Desktop** tab (IP Configuration, Command Prompt, Web Browser), the **Config** tab, or the **CLI** tab.

## Pictures

| Task 3: DHCP & DNS server, web server 192.168.100.10 and four PCs | Task 3 fixed: the web site opens ("Hello World!") |
|:---:|:---:|
| <a href="../docs/images/lab07-01-task3-topology.png"><img src="../docs/images/lab07-01-task3-topology.png" width="420"></a> | <a href="../docs/images/lab07-02-task3-hello-world.png"><img src="../docs/images/lab07-02-task3-hello-world.png" width="420"></a> |
