# Design Decisions

This document explains the *why* behind the major design choices in the WRMC network, not just the configuration.

## 1. Routed Layer 3 Core (instead of Layer 2 trunks)

**Decision:** Core-to-distribution links are routed /30 point-to-point links, not 802.1Q trunks. No host VLANs exist on the core switches.

**Why:**
- **Contained spanning-tree:** Trunking VLANs up to the core would extend the spanning-tree domain across the whole network, so one loop or flapping link could ripple everywhere. Routed links keep STP scoped to each access block.
- **Both uplinks forward:** With routed links, both core uplinks carry traffic and load-balance. With Layer 2 trunks, spanning-tree blocks one path, leaving an expensive link idle until failure.
- **Faster convergence & cleaner troubleshooting:** Each link is its own subnet, so `show ip route` and `traceroute` pinpoint failures directly. No native-VLAN or VLAN-hopping concerns on the core.
- This is the textbook Cisco three-tier design and mirrors how modern fabric underlays are built.

**Trade-off:** A single VLAN cannot span two different distribution blocks. For a single-building hospital this is acceptable and actually desirable (segments stay contained).

## 2. HSRP Active Aligned to Spanning-Tree Root

**Decision:** For each VLAN, the distribution switch that is HSRP **active** is also configured as the Rapid PVST+ **root bridge**.

**Why:** If the HSRP active gateway and the STP root were on different switches, traffic would hair-pin — cross a trunk to reach the root, then cross again to reach the gateway. Aligning them keeps the forwarding path direct.

**Load balancing:** VLANs are split across the two distribution switches so both actively forward:
- **DIST1** = HSRP active + STP root for VLANs 10, 30, 50, 99
- **DIST2** = HSRP active + STP root for VLANs 20, 40, 60

`preempt` is enabled so a recovered switch reclaims its active role.

## 3. Dual-Homed Access Switches

**Decision:** Every access switch connects to **both** distribution switches.

**Why:** Eliminates a single point of failure at the access-to-distribution layer. If one distribution switch or uplink fails, the access switch still reaches the network through the other. Spanning-tree blocks the redundant path per VLAN until it's needed.

## 4. Dedicated Non-Default Native VLAN (999)

**Decision:** Trunks use VLAN 999 as the native VLAN, and VLAN 999 carries no hosts.

**Why:** Using the default native VLAN 1 is a known VLAN-hopping risk. A dedicated, unused native VLAN reduces that attack surface and follows security best practice.

## 5. Static Trunks with DTP Disabled

**Decision:** Inter-switch links are hardcoded as trunks (`switchport mode trunk` + `switchport nonegotiate`) rather than left to DTP negotiation.

**Why:** DTP-negotiated trunks are a VLAN-hopping vector and can flap. Static trunks are more predictable and more secure — the approach preferred both on the exam and in production.

## 6. Least-Privilege VLAN Segmentation

**Decision:** Traffic is separated into eight VLANs, with the medical-device VLAN (20) planned as the strictest, default-deny zone.

**Why:** In a hospital, biomedical devices are often legacy/unpatched and must not be reachable from general user segments. Segmentation also lets QoS and redundancy be prioritized for patient-safety-critical traffic (imaging, monitors, clinical voice). ACL enforcement of the default-deny posture is implemented in the Security Hardening phase.
