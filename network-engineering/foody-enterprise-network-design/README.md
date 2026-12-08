# Foody Company Enterprise Network Design Report

> **[Open Full Network Design Report (PDF)](./Foody_Enterprise_Network_Design_Report.pdf)** *(5 pages — cleaned subnetting tables, logical & Packet Tracer topologies, IOS CLI configs, and SSH hardening notes)*

## Overview
Simulated three-floor enterprise campus network design and Cisco IOS configuration case study prepared by **Al-Baraa Ghurab** for **Foody Company** (logistics and food-services model), implementing department-level VLAN segmentation, Router-on-a-Stick inter-VLAN routing, OSPFv2 dynamic routing, and DHCP services.

## Objectives
- Isolate traffic across eight corporate departments (`Reception`, `Store`, `Marketing`, `Finance`, `HR`, `Sales`, `Admin`, `IT`) spanning three headquarters floors.
- Design a structured `/26` subnetting plan alongside a dedicated management VLAN subnetting scheme and verify multi-router reachability via OSPFv2 (`Area 0`).
- Automate endpoint IP allocation in department pools (e.g., `Marketing`) and evaluate remote switch administration security.

## Tools & Technologies
- `Cisco Packet Tracer` (Simulated multi-floor campus topology: switches `SW1`–`SW3`, routers `R1`–`R3`)
- Networking Protocols & Services: `IEEE 802.1Q VLANs` (`10`–`80`, Management `VLAN 1`), `Router-on-a-Stick`, `OSPFv2`, `DHCP`, `VTY` management

## Key Outcomes & Security Notes
- **Segmented Architecture:** Separated all eight departments into distinct `/26` subnets (`203.30.20.0/26`–`203.30.21.192/26`) interconnected across trunk links and OSPF-routed `/30` core links (`10.10.10.0/30`–`10.10.10.8/30`).
- **Telnet Correction & SSH Hardening Recommendation:** While the simulated lab demonstrated basic VTY reachability via `Telnet`, this portfolio edition removes the erroneous characterization of Telnet as "secure" and explicitly recommends migrating production administration to **SSHv2** (`transport input ssh`, RSA/ECDSA keys, non-default passwords, ACL restrictions, and a non-default management VLAN) — clearly noting that SSH was not implemented in the original simulation.
