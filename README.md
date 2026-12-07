# Enterprise Network Infrastructure Security & Traffic Analysis

Defense-in-Depth enterprise network security simulation and packet-level verification built in **Cisco Packet Tracer** (Group 12 — Class `68MHT1`, Hanoi University of Civil Engineering).

## Defense-in-Depth Architecture

1. **Access Layer (Layer 2 Hardening):** VLAN segmentation, 802.1Q Trunking, Port Security, DHCP Snooping, and Dynamic ARP Inspection (DAI) against Rogue DHCP and ARP Poisoning.
2. **Distribution Layer (Layer 3 Routing & Access Control — Nguyen Quang Vinh):**
   - Configured Cisco router inter-VLAN routing and OSPF / Static routing.
   - Authored **Extended Access Control Lists (ACLs)** isolating HR (`VLAN 10`, `192.168.10.0/24`) from Engineering (`VLAN 20`) and blocking unauthorized ICMP scanning and Telnet management access.
   - Verified enforcement via **PDU / Packet Trace** header analysis (confirming dropped ICMP Echo Requests and `ICMP Type 3 Code 1` Destination Host Unreachable responses).
3. **Edge Layer (Firewall):** Cisco ASA security zones, Security Levels, NAT, and policy inspection.

## Repository Contents

- `topology/enterprise-defense-in-depth.pkt` — Cisco Packet Tracer topology file
- `docs/Network_Security_Report_Group12_68MHT1.docx` — Full technical report & packet trace verification
