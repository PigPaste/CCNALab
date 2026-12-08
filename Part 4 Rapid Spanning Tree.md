# Part 4: Rapid Spanning Tree Protocol

Controls Layer 2 loops and decides which switches become root bridges. Rapid PVST+ replaces the default PVST mode on every access and distribution switch, root bridges are placed deliberately on the distribution layer, and PortFast with BPDU Guard protects the host-facing access ports.

Devices changed in this part: DSW-A1, DSW-A2, DSW-B1, DSW-B2, ASW-A1, ASW-A2, ASW-A3, ASW-B1, ASW-B2, ASW-B3. R1, CSW1, and CSW2 are unchanged from Part 3.

## Objectives

- Enable Rapid PVST+ on the access and distribution switches
- Set primary and secondary root bridges per VLAN
- Enable PortFast and BPDU Guard on host-facing access ports

## Root Bridge Plan

Each office splits its VLANs between its two distribution switches. One switch is the primary root for its VLANs (priority 0) and the secondary root for the others (priority 4096).

| Office | Switch | Primary root (priority 0) | Secondary root (priority 4096) |
|--------|--------|---------------------------|--------------------------------|
| A | DSW-A1 | VLANs 10, 99 | VLANs 20, 40 |
| A | DSW-A2 | VLANs 20, 40 | VLANs 10, 99 |
| B | DSW-B1 | VLANs 10, 99 | VLANs 20, 30 |
| B | DSW-B2 | VLANs 20, 30 | VLANs 10, 99 |

The root bridge for each VLAN is the same switch that is the preferred HSRP active gateway for that VLAN (see Part 3). That keeps Layer 2 and Layer 3 forwarding paths aligned, so traffic doesn't cross the link between the two distribution switches on its way to the gateway.

Priority 0 is the lowest value possible, and it guarantees the switch wins the root election for those VLANs. The 4096 priority makes the partner switch the backup if the primary fails.

## PortFast and BPDU Guard

| Switch | Port | Setting |
|--------|------|---------|
| ASW-A1 | Fa0/1 (AP port) | `portfast`, `bpduguard enable` |
| ASW-A1 | Fa0/2 (WLC trunk) | `portfast trunk`, `bpduguard enable` |
| ASW-A2 | Fa0/1 | `portfast`, `bpduguard enable` |
| ASW-A3 | Fa0/1 | `portfast`, `bpduguard enable` |
| ASW-B1 | Fa0/1 (AP port) | `portfast`, `bpduguard enable` |
| ASW-B2 | Fa0/1 | `portfast`, `bpduguard enable` |
| ASW-B3 | Fa0/1 | `portfast`, `bpduguard enable` |

PortFast and BPDU Guard are applied only to ports that connect to end devices, access points, or the wireless controller. The uplink trunks between switches use neither, because they must take part in spanning tree.

## Key Commands

### Enable Rapid PVST+ (all access and distribution switches)

```
spanning-tree mode rapid-pvst
```

### Root bridge priorities (DSW-A1 shown)

```
spanning-tree vlan 10,99 priority 0
spanning-tree vlan 20,40 priority 4096
```

DSW-A2 uses the reverse values for the same VLANs. In Office B, the VLAN lists are 10,99 and 20,30.

### PortFast and BPDU Guard on an access port

```
interface FastEthernet0/1
 spanning-tree portfast
 spanning-tree bpduguard enable
```

### PortFast on a trunk to the WLC (ASW-A1)

```
interface FastEthernet0/2
 spanning-tree portfast trunk
 spanning-tree bpduguard enable
```

The `trunk` keyword is required because PortFast only applies to access ports by default.

## Verification

```
show spanning-tree summary
show spanning-tree vlan 10
show spanning-tree interface FastEthernet0/1 detail
show errdisable recovery
```

On the primary root switch for a VLAN, `show spanning-tree vlan <ID>` should report `This bridge is the root`. On an access port with BPDU Guard, a BPDU arriving from another switch would put the port into the err-disabled state.

## My Notes

- Devices configured: DSW-A1, DSW-A2, DSW-B1, DSW-B2, ASW-A1, ASW-A2, ASW-A3, ASW-B1, ASW-B2, ASW-B3
- Resulting configs: see the matching files in `configs/`
