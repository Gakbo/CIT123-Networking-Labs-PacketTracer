# Lab 13 — Implementing the Subnets, and VLANs

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-8.2.1-1BA0D7?logo=cisco&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Subnets%20%C2%B7%20Router%20DHCP%20%C2%B7%20VLANs-8E44AD)

Lab Activity #13 (week 13) for **CIT-123: Introduction to Networking**.

---

## Tasks

| Task | What was done | File |
|:---:|---|---|
| Part 1 | Implement the three library subnets: router GigabitEthernet interfaces with the first address of each subnet, and a **DHCP pool per subnet** on the router with excluded addresses | `Subnetting2.pkt` |
| Part 2 | Build a basic **VLAN** network: VLAN 10 *Accounting* and VLAN 11 *Sales* on two switches, access ports for the PCs, a trunk to the router, and inter-VLAN routing | `VLANs.pkt` |

## Files

| File | What it is |
|---|---|
| `Lab13.docx` | Lab sheet with answers and screenshots (name/ID removed) |
| `Subnetting2.pkt` | Part 1: the three subnets with router DHCP |
| `VLANs.pkt` | Part 2: two switches with VLANs 10 and 11 |
| `starter/Subnetting.pkt` | The sample file given with the activity (Packet Tracer 8.2.0) |

## How to open

Open the `.pkt` files with **Cisco Packet Tracer 8.2.1 or newer**. Click a device, then use the
**Desktop** tab (IP Configuration, Command Prompt, Web Browser), the **Config** tab, or the **CLI** tab.

## Pictures

| Part 1: router with the three subnets | Part 2: VLANs created on a switch (`show vlan brief`) |
|:---:|:---:|
| <a href="../docs/images/lab13-01-three-subnets.png"><img src="../docs/images/lab13-01-three-subnets.png" width="420"></a> | <a href="../docs/images/lab13-02-vlans.png"><img src="../docs/images/lab13-02-vlans.png" width="420"></a> |
