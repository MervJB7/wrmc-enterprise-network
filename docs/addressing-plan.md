# Addressing & VLAN Plan

This is the single source of truth for all VLANs, IP subnets, and infrastructure links in the WRMC network. Every device configuration uses these exact values.

## VLAN Table

| VLAN ID | Name | Purpose |
|---------|----------|-----------------------------------------------|
| 10 | CLINICAL | Clinical workstations, nurse-station & physician PCs |
| 20 | MEDICAL | Biomedical devices (monitors, pumps, imaging) — strictest, default-deny zone |
| 30 | VOICE | IP phones (QoS priority) |
| 40 | ADMIN | Billing, HR, scheduling, back-office |
| 50 | SERVER | Data center / server room |
| 60 | GUEST | Patient / visitor Wi-Fi (internet-only, isolated) |
| 99 | MGMT | Device management (SSH/SNMP/Syslog) |
| 999 | NATIVE | Unused native VLAN (no hosts) |

## VLAN IP Addressing

Each user/server VLAN uses a /24 subnet. The HSRP virtual IP (.1) is the default gateway for all hosts. Physical SVIs are .2 (DIST1) and .3 (DIST2).

| VLAN | Subnet | Mask | Usable Range | Broadcast | DIST1 SVI | DIST2 SVI | Gateway (HSRP VIP) |
|------|---------------|-----------------|----------------|----------------|-----------|-----------|--------------------|
| 10 | 10.10.10.0/24 | 255.255.255.0 | .1 – .254 | 10.10.10.255 | 10.10.10.2 | 10.10.10.3 | 10.10.10.1 |
| 20 | 10.10.20.0/24 | 255.255.255.0 | .1 – .254 | 10.10.20.255 | 10.10.20.2 | 10.10.20.3 | 10.10.20.1 |
| 30 | 10.10.30.0/24 | 255.255.255.0 | .1 – .254 | 10.10.30.255 | 10.10.30.2 | 10.10.30.3 | 10.10.30.1 |
| 40 | 10.10.40.0/24 | 255.255.255.0 | .1 – .254 | 10.10.40.255 | 10.10.40.2 | 10.10.40.3 | 10.10.40.1 |
| 50 | 10.10.50.0/24 | 255.255.255.0 | .1 – .254 | 10.10.50.255 | 10.10.50.2 | 10.10.50.3 | 10.10.50.1 |
| 60 | 10.10.60.0/24 | 255.255.255.0 | .1 – .254 | 10.10.60.255 | 10.10.60.2 | 10.10.60.3 | 10.10.60.1 |
| 99 | 10.10.99.0/24 | 255.255.255.0 | .1 – .254 | 10.10.99.255 | 10.10.99.2 | 10.10.99.3 | 10.10.99.1 |

**Subnetting note:** /24 = 255.255.255.0 = 8 host bits = 2^8 − 2 = **254 usable hosts** per VLAN. Network (.0) and broadcast (.255) are reserved; .1 is the HSRP virtual gateway.

**IP assignment convention:**
- `.1` — HSRP virtual IP (default gateway for all hosts)
- `.2` — DIST1 physical SVI
- `.3` — DIST2 physical SVI
- `.10 – .99` — infrastructure / static servers
- `.100 – .254` — DHCP pool for clients (configured in the Core Services phase)

## Infrastructure (Routed) Links

Core-to-distribution and core-to-core links are routed /30 point-to-point links from the dedicated 10.255.0.0/24 block. A /30 provides 2 usable addresses — exactly one per end.

| Link | Subnet | Interface / IP (Core) | Interface / IP (Far end) |
|-------------------|----------------|--------------------------------|--------------------------------|
| CORE1 ↔ DIST1 | 10.255.0.0/30 | CORE1 Fa0/1 = 10.255.0.1 | DIST1 Gi0/1 = 10.255.0.2 |
| CORE1 ↔ DIST2 | 10.255.0.4/30 | CORE1 Fa0/2 = 10.255.0.5 | DIST2 Gi0/1 = 10.255.0.6 |
| CORE2 ↔ DIST1 | 10.255.0.8/30 | CORE2 Fa0/1 = 10.255.0.9 | DIST1 Gi0/2 = 10.255.0.10 |
| CORE2 ↔ DIST2 | 10.255.0.12/30 | CORE2 Fa0/2 = 10.255.0.13 | DIST2 Gi0/2 = 10.255.0.14 |
| CORE1 ↔ CORE2 | 10.255.0.16/30 | CORE1 Gi0/2 = 10.255.0.17 | CORE2 Gi0/2 = 10.255.0.18 |

**Subnetting note:** /30 = 255.255.255.252 = 2 host bits = 2 usable addresses, ideal for point-to-point links with zero waste.

## Hostname Convention

`WRMC-CORE1`, `WRMC-CORE2`, `WRMC-DIST1`, `WRMC-DIST2`, `WRMC-ACC1`, `WRMC-ACC2`, `WRMC-ACC3`

## Physical Wiring (verified via CDP)

| Access Switch | Uplink to DIST1 | Uplink to DIST2 |
|---------------|-------------------|-------------------|
| ACC1 | Gi0/1 → DIST1 Fa0/1 | Gi0/2 → DIST2 Fa0/1 |
| ACC2 | Gi0/1 → DIST1 Fa0/2 | Gi0/2 → DIST2 Fa0/2 |
| ACC3 | Gi0/1 → DIST1 Fa0/3 | Gi0/2 → DIST2 Fa0/3 |
