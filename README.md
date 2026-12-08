# CIT-123 — Introduction to Networking: Labs and Packet Tracer Work

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-8.2.1-1BA0D7?logo=cisco&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-4.2.3-1679A7?logo=wireshark&logoColor=white)
![Labs](https://img.shields.io/badge/Labs-03%2C%2005%E2%80%9314-2E7D32)
![Packet Tracer files](https://img.shields.io/badge/.pkt%20files-25-6A1B9A)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

The weekly lab activities for **CIT-123: Introduction to Networking**, with the **Cisco Packet
Tracer** networks built in them: static and DHCP addressing, DNS and web servers,
troubleshooting, switch MAC tables, TFTP backups, TCP/HTTP in simulation mode, Wi-Fi with
WPA2-Personal and a RADIUS server, subnetting, VLANs and inter-VLAN routing. Two
non-Packet-Tracer assignments are included too: a **Wireshark** capture and **internet speed tests**.

> 🎓 Dammam Community College · CIT-123 Introduction to Networking · Semester 232 (spring 2024)

**Contents:** [About](#-about) ·
[Labs](#-labs) ·
[Privacy](#-privacy--what-was-changed-before-publishing) ·
[Resources & Links](#-resources--links) ·
[Related Repos](#-related-repos) ·
[Tools & Gadgets](#-tools--gadgets-and-how-they-were-used) ·
[Pictures](#%EF%B8%8F-most-important-pictures) ·
[How to Run](#%EF%B8%8F-how-to-open-the-files) ·
[Repo Structure](#-repo-structure) ·
[Known Notes](#%EF%B8%8F-known-notes) ·
[Course Information](#-course-information)

---

## 📖 About

**CIT-123 Introduction to Networking** covers the basics of networks: IP addressing, the OSI
and TCP/IP models, DHCP and DNS, switches and routers, wireless networks, subnetting and VLANs.
Every week had a lab activity: a Word sheet with tasks, filled in with answers and
screenshots, and usually one or more Packet Tracer files.

This repository collects that lab work in one place. Each lab has its own folder with the
answered lab sheet (`.docx`) and every Packet Tracer network made for it (`.pkt`). Where the
course folder also had the sample file the instructor gave out, or a second saved copy of a
network, it is kept in a `starter/` or `other-versions/` sub-folder.

The two larger Packet Tracer assignments and the course project already have their own
repositories (see [Related Repos](#-related-repos)), so they are not repeated here.

---

## 🧪 Labs

| # | Week | Topic | Packet Tracer files | Folder |
|:---:|:---:|---|---|---|
| **3** | 3 | **IP configuration:** read the PC's own settings, give two PCs **static** addresses, then let a **DHCP server** assign them | `static.pkt`, `LAB03_SAMPLE.pkt` | [`Lab03/`](Lab03/) |
| **5** | 5 | **MAC addresses** (`ipconfig /all`, manufacturer lookup), the **subnet mask** in binary, DHCP from a server and from a home wireless router | `DHCP1.pkt`, `DHCPWireless.pkt` | [`Lab05/`](Lab05/) |
| **6** | 6 | **Host names and DNS:** `nslookup`, public IP, then a **DNS server** and a **web server** in Packet Tracer | `sample_web.pkt` | [`Lab06/`](Lab06/) |
| **7** | 7 | **Troubleshooting** three broken networks: missing IP addresses, DHCP service off, wrong DNS/gateway | `Task1.pkt`, `Task2.pkt`, `Task3.pkt` | [`Lab07/`](Lab07/) |
| **8** | 8 | **Switch MAC address tables** with one and two switches, and the **ARP** table (`arp -a`) | `MAC.pkt` | [`Lab08/`](Lab08/) |
| **9** | 9 | **TFTP:** back up a router's `running-config` and restore it on a new router; **TCP/HTTP** in simulation mode | `TFTP.pkt`, `SimulationTCPHTTP.pkt` | [`Lab09/`](Lab09/) |
| **10** | 10 | **Wi-Fi:** the real connection's details, then a **home wireless network** with WPA2-Personal and three laptops | `Lab10.pkt` | [`Lab10/`](Lab10/) |
| **11** | 11 | **RADIUS server** (AAA) with a WRT300N router and **WPA2-Enterprise** log-in | `Wi-FiWithRAD.pkt` | [`Lab11/`](Lab11/) |
| **12** | 12 | **Subnetting with VLSM:** split `192.168.100.0/24` into three library subnets | `Subnetting.pkt` | [`Lab12/`](Lab12/) |
| **13** | 13 | **Implement the subnets** with a DHCP pool per router interface, then a basic **VLAN** network | `Subnetting2.pkt`, `VLANs.pkt` | [`Lab13/`](Lab13/) |
| **14** | 14 | **Inter-VLAN routing** (router-on-a-stick, `dot1Q` sub-interfaces) and **DHCP pools per VLAN** | `VLAN2.pkt` | [`Lab14/`](Lab14/) |

| Assignment | Topic | Folder |
|:---:|---|---|
| **1** | **Wireshark:** capture traffic, inspect one packet's layers 2–4, look up the MAC manufacturers | [`Assignment1-Wireshark/`](Assignment1-Wireshark/) |
| **4** | **Internet speed tests** at college, at home and on mobile data (speedtest.net, speed.io) | [`Assignment4-Internet-Speed/`](Assignment4-Internet-Speed/) |

Labs 1, 2 and 4 are not here: there were no files for them in the course folder.
[`Extras/`](Extras/) holds `test1.pkt`, a draft of the Assignment 2 network.

---

## 🔒 Privacy — what was changed before publishing

The lab sheets asked for the **student name and number** on the cover, and some screenshots and
one Packet Tracer file contained them. Only the repository copies were cleaned. **The original files
were not changed.**

- **`.docx` files** (12 labs + 2 assignments): the candidate name is now **Gakbo** and the
  number **000000000**. *Last modified by* in the file properties is now `Gakbo`.
- **Screenshots inside the documents**: the student ID is covered with a grey bar in the
  Wireshark start page (capture file name) and in two Lab 10 screenshots (the Wi-Fi name). In
  Assignment 4 the **public IP address** shown by each speed test is covered too.
- **`Lab10/Lab10.pkt`**: the Wi-Fi name (SSID) was `Network_<student ID>`. In this copy it is
  `Network_000000000`. The file was decoded, the SSID changed (8 places) and the file encoded
  again. Decoding the new file gives back exactly the changed network.
- **Checks**: every file, the decoded XML of all 25 `.pkt` files and the text of all 149 images
  (Windows OCR) were searched again for the name, the ID and the public IPs. Nothing was found.
- **Not published:** the Wireshark capture `<student ID>.pcapng` (real traffic of the student's
  own network, with the ID as its file name), and the other files listed under
  [Known Notes](#%EF%B8%8F-known-notes).

---

## 📚 Resources & Links

### Course material (used, not included)

| Material | Used in | Why it is not in the repo |
|---|---|---|
| Lecture slides *Introduction to Networking* Ch01–Ch08 (`.pptx`) | All labs | Course/publisher slides |
| `Project 1 Description.docx`, `Project 2 Description.docx`, *Course Project Template* | The course project | Instructor documents. The project is in its own repo |
| Wireshark tutorial videos given in Assignment 1: [1](https://www.youtube.com/watch?v=aF-eEOR724o), [2](https://www.youtube.com/watch?v=fpeMCuCKgHA), [3](https://www.youtube.com/watch?v=qTaOZrDnMzQ) | Assignment 1 | Links only |

The `starter/` files in Lab06, Lab07, Lab13 and Lab14 are the sample networks given with
those activities (saved with Packet Tracer 8.2.0). The labs say to open them, so they are kept
for anyone who wants to repeat the tasks.

### Official documentation and web sites

| Topic | Link |
|---|---|
| Cisco Packet Tracer (free with a Networking Academy / Skills for All account) | <https://www.netacad.com/cisco-packet-tracer> |
| Wireshark | <https://www.wireshark.org/> |
| Wireshark OUI (MAC manufacturer) lookup | <https://www.wireshark.org/tools/oui-lookup.html> |
| MAC address lookup used in Lab 5 and Assignment 1 | <https://maclookup.app/> |
| Public IP lookup used in Lab 6 | <https://ipinfo.io/what-is-my-ip> |
| Speed tests used in Assignment 4 | <https://www.speedtest.net/>, <https://speed.io/> |
| `ipconfig`, `ping`, `nslookup`, `arp` (Windows commands) | <https://learn.microsoft.com/windows-server/administration/windows-commands/windows-commands> |
| Cisco IOS DHCP server configuration | <https://www.cisco.com/c/en/us/support/docs/ip/dynamic-address-allocation-resolution/27470-100.html> |
| Inter-VLAN routing with `dot1Q` sub-interfaces | <https://www.cisco.com/c/en/us/support/docs/lan-switching/inter-vlan-routing/14976-50.html> |

### Files and file extensions in this repo

| Extension | What it is | Where |
|---|---|---|
| `.pkt` | Cisco Packet Tracer network (topology, device settings, configs). Open with Packet Tracer 8.2.1+ | every `Lab*/` folder, `Extras/` |
| `.docx` | Lab sheets and assignments with the answers and screenshots (cleaned, see Privacy) | `Lab*/Lab*.docx`, `Assignment*/` |
| `.jpg` | Speed-test screenshot from a phone | `Assignment4-Internet-Speed/Pic1-Assignment4.jpg` |
| `.png` | README pictures | `docs/images/` |
| `.pcapng` | Wireshark capture. **Not included** (see Privacy) | — |
| `.pptx` | Lecture slides. **Not included** | — |

---

## 🔗 Related Repos

| Repo | Description |
|---|---|
| [CIT123-NIT-Office-Network-PacketTracer](https://github.com/Gakbo/CIT123-NIT-Office-Network-PacketTracer) | **Assignment 2:** small office network with DHCP/DNS/web servers, a shared printer, WPA2 Wi-Fi and a draw.io design |
| [CIT123-GE-Subnetting-PacketTracer](https://github.com/Gakbo/CIT123-GE-Subnetting-PacketTracer) | **Assignment 3:** two-floor company network, `192.168.1.0/24` split into two /25 subnets, router DHCP |
| [CIT123-Network-Design-PacketTracer](https://github.com/Gakbo/CIT123-Network-Design-PacketTracer) | **Course project:** CIT department network, 5 subnets of `192.168.11.0/24`, servers and WPA2 Wi-Fi per lab |
| [CIT225-Reverse-Shell-TCP-Attack](https://github.com/Gakbo/CIT225-Reverse-Shell-TCP-Attack) | CIT-225 Network Security: a reverse TCP shell lab and how to defend against it |
| [CIT218-Computer-Forensics-and-Investigations](https://github.com/Gakbo/CIT218-Computer-Forensics-and-Investigations) | CIT-218: a network-forensics investigation of a simulated breach |

---

## 🧰 Tools & Gadgets (and how they were used)

| Tool | Labs | Method: what it was used for, and how |
|---|:---:|---|
| **Cisco Packet Tracer 8.2.1** (signed in with a *Skills for All* account) | 3, 5–14 | Built every network: dragged devices (PC-PT, Server-PT, 2960 and PT switches, Router-PT, 1941/ISR routers, Home Router, WRT300N, Access Point, laptops) into the logical workspace and connected them with automatic cables. Set addresses in **Desktop → IP Configuration**, servers in the **Services** tab (DHCP, DNS, HTTP, TFTP, AAA), and routers/switches in the **Config** tab or **CLI** |
| **Packet Tracer simulation mode** | 9 | Filtered the event list to HTTP and TCP and stepped through the PDUs to read ports, sequence numbers and the three-way handshake |
| **Cisco IOS CLI** (inside Packet Tracer) | 8, 9, 13, 14 | `show mac address-table`, `copy running-config tftp`, `copy tftp running-config`, `copy run start`, `ip dhcp pool`, `ip dhcp excluded-address`, `vlan`, `switchport mode access/trunk`, `encapsulation dot1Q`, `show ip interface brief` |
| **Wireless cards in Packet Tracer** (WPC300N) | 10, 11 | Replaced each laptop's wired card with the WPC300N module (laptop powered off), then connected with **PC Wireless** using WPA2-Personal or a WPA2-Enterprise profile |
| **Windows commands** (`ipconfig /all`, `ping`, `nslookup`, `arp -a`) | 3, 5, 6, 8 | Read the real PC's IP, MAC and DNS settings, and tested connectivity and name resolution, on the PC and in the Packet Tracer command prompt |
| **Windows Settings / Network Connections** | 3, 6, 10 | Looked up IPv4 properties, the computer name and workgroup, and the Wi-Fi connection details |
| **Wireshark 4.2.3** | A1 | Captured about 2 seconds of traffic on the Wi-Fi card while browsing, opened one TCP packet and read its Ethernet, IPv4 and TCP headers |
| **maclookup.app / Wireshark OUI lookup** | 5, A1 | Found the manufacturer of a MAC address from its first three bytes |
| **ipinfo.io** | 6 | Showed the public IP address of the network |
| **speedtest.net, speed.io** | A4 | Measured download, upload and ping at college, at home and on mobile data, on a laptop and a phone |
| **Microsoft Word** | all | Filled in the instructor's lab sheets with the answers and pasted the screenshots |
| **Screenshot tool** ([Tool name]) | all | Captured the Packet Tracer windows and Windows output for the sheets |
| **Blackboard** | all | Got the lab sheets and sample `.pkt` files, and submitted the answers |
| **Git / GitHub** (+ GitHub CLI `gh`) | — | Collected the lab files into this repository, cleaned the personal data from the copies, and published them |

---

## 🖼️ Most Important Pictures

All pictures are screenshots from the submitted documents. Click a picture to open it full size.

| Lab 3: DHCP server and two clients | Lab 5: DHCP server network |
|:---:|:---:|
| <a href="docs/images/lab03-01-dhcp-topology.png"><img src="docs/images/lab03-01-dhcp-topology.png" width="300"></a> | <a href="docs/images/lab05-01-dhcp-server-topology.png"><img src="docs/images/lab05-01-dhcp-server-topology.png" width="400"></a> |
| Two PCs on a switch get their addresses from the DHCP server. *Done by: Mohammed Khalil Al Saeed* | A Server-PT gives addresses to three PCs. *Done by: Mohammed Khalil Al Saeed* |

| Lab 6: DNS and web server | Lab 6: web page by name |
|:---:|:---:|
| <a href="docs/images/lab06-01-dns-web-topology.png"><img src="docs/images/lab06-01-dns-web-topology.png" width="400"></a> | <a href="docs/images/lab06-02-browser-cit123-lab.png"><img src="docs/images/lab06-02-browser-cit123-lab.png" width="420"></a> |
| DHCP & DNS server 192.168.1.1 and a web server 192.168.1.2 for three PCs. *Done by: Mohammed Khalil Al Saeed* | A PC opens the server's page "Welcome to CIT123 LAB". *Done by: Mohammed Khalil Al Saeed* |

| Lab 7: troubleshooting Task 3 | Lab 7: fixed |
|:---:|:---:|
| <a href="docs/images/lab07-01-task3-topology.png"><img src="docs/images/lab07-01-task3-topology.png" width="400"></a> | <a href="docs/images/lab07-02-task3-hello-world.png"><img src="docs/images/lab07-02-task3-hello-world.png" width="420"></a> |
| DHCP & DNS server, web server and four PCs that could not open the site. *Done by: Mohammed Khalil Al Saeed* | After the DNS/gateway fix the site opens ("Hello World!"). *Done by: Mohammed Khalil Al Saeed* |

| Lab 8: MAC address table | Lab 9: TCP/HTTP simulation |
|:---:|:---:|
| <a href="docs/images/lab08-02-mac-address-table.png"><img src="docs/images/lab08-02-mac-address-table.png" width="380"></a> | <a href="docs/images/lab09-02-tcp-http-simulation.png"><img src="docs/images/lab09-02-tcp-http-simulation.png" width="400"></a> |
| The switch learned three MAC addresses after the pings. *Done by: Mohammed Khalil Al Saeed* | HTTP client, DNS client and MultiServer used in simulation mode. *Done by: Mohammed Khalil Al Saeed* |

| Lab 10: home wireless network | Lab 11: RADIUS and WPA2-Enterprise |
|:---:|:---:|
| <a href="docs/images/lab10-01-home-wireless-network.png"><img src="docs/images/lab10-01-home-wireless-network.png" width="360"></a> | <a href="docs/images/lab11-01-radius-topology.png"><img src="docs/images/lab11-01-radius-topology.png" width="360"></a> |
| A home router and three laptops on WPA2-Personal. *Done by: Mohammed Khalil Al Saeed* | Laptops log in to `CIT-WiFi` with user names checked by the RADIUS server. *Done by: Mohammed Khalil Al Saeed* |

| Lab 13: three library subnets | Lab 14: inter-VLAN routing |
|:---:|:---:|
| <a href="docs/images/lab13-01-three-subnets.png"><img src="docs/images/lab13-01-three-subnets.png" width="400"></a> | <a href="docs/images/lab14-01-vlan-topology.png"><img src="docs/images/lab14-01-vlan-topology.png" width="420"></a> |
| One router serves the Staff, Patron and Public wireless subnets with DHCP. *Done by: Mohammed Khalil Al Saeed* | VLAN 10 and VLAN 11 across two switches, routed by one router. *Done by: Mohammed Khalil Al Saeed* |

| Assignment 1: Wireshark packet | Assignment 4: home speed test |
|:---:|:---:|
| <a href="docs/images/assignment1-01-wireshark-packet.png"><img src="docs/images/assignment1-01-wireshark-packet.png" width="440"></a> | <a href="docs/images/assignment4-01-home-speedtest.png"><img src="docs/images/assignment4-01-home-speedtest.png" width="420"></a> |
| One TCP packet opened layer by layer. *Done by: Mohammed Khalil Al Saeed* | 189.88 Mbps down and 10.61 Mbps up at home (public IP covered). *Done by: Mohammed Khalil Al Saeed* |

More pictures are in each lab's own README.

---

## ▶️ How to Open the Files

1. Install **Cisco Packet Tracer 8.2.1 or newer**. It is free with a
   [Cisco Networking Academy](https://www.netacad.com/) account.
2. Clone the repository:
   ```bash
   git clone https://github.com/Gakbo/CIT123-Networking-Labs-PacketTracer.git
   ```
3. Open a `.pkt` file from a lab folder (*File → Open*, or double-click it).
4. Try it: click a PC → **Desktop** → **IP Configuration** to see its address, or
   **Command Prompt** → `ping`. On a router or switch, use the **CLI** tab (`enable`,
   `show running-config`, `show ip dhcp binding`, `show vlan brief`).

The `.docx` files open in Microsoft Word or LibreOffice Writer.

---

## 📂 Repo Structure

```
.
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   └── images/                       # README pictures (from the cleaned documents)
├── Lab03/                             # Static IP and DHCP
│   ├── Lab03.docx
│   ├── static.pkt
│   ├── LAB03_SAMPLE.pkt
│   └── other-versions/LAB03_SAMPLE.pkt
├── Lab05/                             # MAC, subnet mask, DHCP
│   ├── Lab05.docx
│   ├── DHCP1.pkt
│   └── DHCPWireless.pkt
├── Lab06/                             # DNS and web server
│   ├── Lab06.docx
│   ├── sample_web.pkt
│   └── starter/sample_web.pkt
├── Lab07/                             # Troubleshooting
│   ├── Lab07.docx
│   ├── Task1.pkt  Task2.pkt  Task3.pkt
│   ├── starter/Task1.pkt
│   └── other-versions/Task2.pkt  Task3.pkt
├── Lab08/                             # MAC address table, ARP
│   ├── Lab08.docx
│   └── MAC.pkt
├── Lab09/                             # TFTP, TCP/HTTP simulation
│   ├── Lab09.docx
│   ├── TFTP.pkt
│   └── SimulationTCPHTTP.pkt
├── Lab10/                             # Home Wi-Fi
│   ├── Lab10.docx
│   └── Lab10.pkt                      # SSID cleaned (see Privacy)
├── Lab11/                             # RADIUS, WPA2-Enterprise
│   ├── Lab11.docx
│   └── Wi-FiWithRAD.pkt
├── Lab12/                             # Subnetting (VLSM)
│   ├── Lab12.docx
│   └── Subnetting.pkt
├── Lab13/                             # Subnets with router DHCP, VLANs
│   ├── Lab13.docx
│   ├── Subnetting2.pkt
│   ├── VLANs.pkt
│   └── starter/Subnetting.pkt
├── Lab14/                             # Inter-VLAN routing, DHCP pools
│   ├── Lab14.docx
│   ├── VLAN2.pkt
│   └── starter/VLAN.pkt
├── Assignment1-Wireshark/
│   └── Assignment1.docx
├── Assignment4-Internet-Speed/
│   ├── Assignment4.docx
│   └── Pic1-Assignment4.jpg
└── Extras/
    └── test1.pkt                      # draft of the Assignment 2 network
```

Every folder has its own `README.md`.

---

## ⚠️ Known Notes

- The files are published **as submitted**. Only the name, ID and public IPs were changed
  (see Privacy).
- `Lab10/Lab10.pkt` was re-encoded after the SSID change. The encoding was checked (the
  original file's checksum verifies, and the new file decodes back exactly), but it was not
  opened in Packet Tracer on this PC because Packet Tracer is not installed here.
- In the `other-versions/` folders it is not known which copy was submitted. Both had the
  same file name in two places of the course folder.
- The lab sheets are the instructor's templates. The lab instructions and questions
  belong to the course.
- **Not included from the course folder** (`W:\CIT-123 NT`):
  - `GE.pkt`, `NIT.pkt`, `NITWithWiFi.pkt`, `HW2/NIT-design.drawio` and the Assignment 2 and 3
    reports: already in their own repos (Related Repos).
  - `Project#1/`: already in CIT123-Network-Design-PacketTracer.
  - `Project#2/`: only the instructor's description, template and sample file. No student work.
  - `P.pkt`, `P (1).pkt` (same file) and `CIT123_Project.docx`: another version of the course
    project, saved on a different PC (document author "HP"). It may be a teammate's work, so
    it was left out.
  - `<student ID>.pcapng`: see Privacy.
  - Lecture slides (`.pptx`), the `*_Backup_2026-12-07` folders, and the root copies of
    `SimulationTCPHTTP.pkt` (same network as the one in `Lab09/`).

---

## 📚 Course Information

| | |
|---|---|
| **Course** | CIT-123: Introduction to Networking |
| **College** | Dammam Community College |
| **Semester** | 232 (spring 2024) |
| **Instructor** | Ahmed Binsahaq |
| **Tool** | Cisco Packet Tracer 8.2.1 |
| **Author** | [Gakbo](https://github.com/Gakbo) |

---

## 📄 License

This project is licensed under the [MIT License](LICENSE). The lab sheets, assignment
questions and sample Packet Tracer files given with the activities belong to the course and
their authors.
