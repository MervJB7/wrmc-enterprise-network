# Troubleshooting Log

Real faults encountered while building the network, and how they were diagnosed and resolved. Each entry follows a symptom → cause → diagnosis → fix format.

---

## 1. Native VLAN Mismatch on Trunks

**Symptom:**
```
%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on FastEthernet0/1 (999), with Switch GigabitEthernet0/1 (1).
%SPANTREE-2-RECV_PVID_ERR: Received BPDU with inconsistent peer vlan id 1 on FastEthernet0/1 VLAN999.
%SPANTREE-2-BLOCK_PVID_LOCAL: Blocking FastEthernet0/1 on VLAN0999. Inconsistent local vlan.
```
Trunk ports were up at Layers 1–2 but spanning-tree had error-blocked them.

**Cause:** The two ends of the trunk disagreed on the native VLAN — one end was set to 999, the other was still the default VLAN 1. Rapid PVST+ blocks the port to prevent a bridging loop / VLAN leak.

**Diagnosis:**
```
show interfaces trunk        ! compared the "Native vlan" column on both ends
```

**Fix:** Set both ends to the same native VLAN:
```
interface <trunk>
 switchport trunk native vlan 999
```
Ports returned to forwarding within seconds and the CDP warnings stopped.

**Lesson:** Configure the native VLAN as part of the trunk definition (mode, encapsulation, native, allowed) as one change, so a trunk never comes up half-configured. On a link later converted to a routed (Layer 3) port, a lingering native-VLAN mismatch message becomes cosmetic — routed interfaces have no native VLAN.

---

## 2. "no switchport" IP Applied to Wrong Interface

**Symptom:**
```
% 10.255.0.0 overlaps with GigabitEthernet0/1
```
when trying to assign a routed-link IP.

**Cause:** An IP from the 10.255.0.0/24 infrastructure block had already been placed on the wrong interface, so the switch refused the overlapping subnet. CDP showed the actual cabled ports were different from where the IPs had been assigned.

**Diagnosis:**
```
show cdp neighbors           ! confirmed which physical port connects to which neighbor
show ip interface brief      ! saw the misplaced IP and a down/down port
```

**Fix:** Cleared the misassigned IPs and reapplied them to the CDP-confirmed interfaces:
```
interface <wrong-port>
 no ip address
interface <correct-port>
 no switchport
 ip address <ip> 255.255.255.252
 no shutdown
```

**Lesson:** Always confirm physical wiring with `show cdp neighbors` before assigning IPs. Cabling rarely matches the port numbers you assume — verify first (pre-change verification).

---

## 3. Trunk "allowed and active" VLANs Showing "none"

**Symptom:** `show interfaces trunk` listed the correct allowed VLANs, but the "Vlans allowed and active in management domain" column read `none`, and `show interfaces ... switchport` showed the native VLAN as `999 (Inactive)`.

**Cause:** The VLANs were named in the trunk's allowed list but had not been **created** in the switch's VLAN database. A trunk only carries a VLAN that is both allowed *and* defined locally.

**Diagnosis:**
```
show interfaces trunk                          ! "allowed and active" = none
show interfaces fa0/1 switchport | include Native   ! Native VLAN 999 (Inactive)
```

**Fix:** Created all VLANs on the distribution and access switches:
```
vlan 10
 name CLINICAL
... (through 999)
```
After creation, the "allowed and active" column populated with all VLANs and the native VLAN dropped the "(Inactive)" flag.

**Lesson:** A trunk's allowed-VLAN list can reference VLANs the switch doesn't actually have. `show interfaces trunk` proves the truth — "allowed and active" shows only VLANs that are allowed AND locally defined AND up.

---

## 4. Multilayer Switch Not Routing Between Routed Ports

**Symptom:** Routed interfaces came up (up/up with IPs) but the switch would not forward between them.

**Cause:** IP routing is disabled by default on the 3560 multilayer switch.

**Fix:**
```
ip routing
```
After enabling, the connected /30 subnets appeared in `show ip route` and end-to-end pings across the routed core succeeded.

**Lesson:** On a multilayer switch, `no switchport` makes an interface routable, but `ip routing` must be globally enabled for the box to actually forward between them.

---

## Verification Notes

- **First-ping drop is normal:** the first ICMP packet across a fresh link is often lost to ARP resolution (`.!!!!` = 80%). Re-pinging shows 100%. This is not a fault.
- Routed core fully verified: all four core-to-distribution links plus the core-to-core link ping at 100% from both directions.
