# Westside Regional Medical Center — Enterprise Hospital Network

A three-tier enterprise network designed and built in Cisco Packet Tracer for a simulated 250-bed acute-care hospital. This project demonstrates hands-on Cisco IOS configuration, redundant network design, and structured troubleshooting to CCNA 200-301 standards.

**Status:** In progress — Layers 1–3 complete (physical, switching, routing & redundancy).

> Note: Westside Regional Medical Center is a fictional academic/portfolio reference design inspired by a general hospital facility profile. It is not the actual network of any real facility.

## Project Goals

- Design a scalable, redundant hospital network segmented for clinical, medical-device, voice, administrative, guest, management, and data-center traffic.
- Prioritize availability and low latency for patient-safety-critical systems such as imaging modalities, patient monitors, and clinical voice.
- Practice enterprise network design, configuration, and troubleshooting using Cisco IOS.

## Network Design

- **Three-tier hierarchy:** 2 core, 2 distribution, and 3 access switches (Cisco Catalyst 3560 multilayer switches), with access switches dual-homed to both distribution switches for redundancy.
- **Routed Layer 3 core:** core-to-distribution links are routed /30 point-to-point links rather than Layer 2 trunks. This contains the spanning-tree domain to each access block, lets both uplinks forward traffic, and speeds convergence.
- **8 VLANs** with least-privilege segmentation (see [docs/addressing-plan.md](docs/addressing-plan.md)).
- **First-hop redundancy:** HSRP across 7 VLAN gateways, load-balanced across both distribution switches, with each HSRP active router aligned to its Rapid PVST+ root bridge to prevent traffic hair-pinning and deliver sub-second gateway failover.
- **Layer 2 hardening:** dedicated non-default native VLAN (999), static 802.1Q trunks with DTP negotiation disabled to reduce VLAN-hopping risk.

## Technologies Used

Cisco IOS CLI · VLANs · 802.1Q trunking · Rapid PVST+ · inter-VLAN routing (SVIs) · HSRP · routed Layer 3 links · IPv4 subnetting (VLSM) · SSH · CDP / LLDP

## Repository Contents

- [`docs/`](docs/) — design decisions, addressing plan, and troubleshooting log
- [`configs/`](configs/) — running-configurations for each device
- [`diagrams/`](diagrams/) — topology and logical diagrams
- `WRMC.pkt` — the Cisco Packet Tracer project file

## Roadmap

- [x] **Layer 1 — Physical & Baseline:** three-tier topology, hostnames, `no ip domain-lookup`, console/enable/VTY passwords, SSH, banner, CDP/LLDP verification
- [x] **Layer 2 — Switching:** VLANs, 802.1Q trunking with explicit native VLAN, Rapid PVST+ with root bridge placement
- [x] **Layer 3 — Routing & Redundancy:** routed Layer 3 core (/30 links), inter-VLAN routing via SVIs, HSRP with STP-root alignment
- [ ] **Dynamic Routing:** OSPFv2 + IPv6 dual-stack (static + OSPFv3)
- [ ] **Core Services:** DHCP, DNS, NTP, SNMP, Syslog
- [ ] **Wireless + QoS:** WLC/APs, SSID-to-VLAN mapping, voice QoS
- [ ] **Edge:** dual-ISP, NAT/PAT, default & floating-static routing, failover
- [ ] **Security Hardening:** ACLs, port security, DHCP snooping, DAI, AAA
- [ ] **Automation Pass:** Cisco Catalyst Center concepts and controller-based workflows

## About

Built by Mervyn Jean-Baptiste as an independent portfolio project alongside CCNA 200-301 study.
Bachelor of Applied Science, Information Technology (Network Systems Analyst).
