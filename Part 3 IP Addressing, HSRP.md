# Part 3: IP Addressing, Layer 3 EtherChannel, and HSRP

Adds IPv4 addressing across the network: routed point-to-point links from the router to the core and distribution layers, a Layer 3 EtherChannel between the core switches, SVIs for inter-VLAN routing, management addresses on the access switches, and HSRP gateway redundancy for both offices.

All 13 devices changed in this part.

## Objectives

- Address the router and its loopback
- Enable IP routing on the core and distribution switches
- Configure a Layer 3 EtherChannel between the core switches
- Address the routed links between R1, the core, and the distribution layer
- Configure SVIs for inter-VLAN routing on the distribution switches
- Set management IP addresses on the access switches
- Configure HSRP for both offices

## Loopback Addresses

| Device | Loopback0 |
|--------|-----------|
| R1 | 10.0.0.76/32 |
| CSW1 | 10.0.0.77/32 |
| CSW2 | 10.0.0.78/32 |
| DSW-A1 | 10.0.0.79/32 |
| DSW-A2 | 10.0.0.80/32 |
| DSW-B1 | 10.0.0.81/32 |
| DSW-B2 | 10.0.0.82/32 |

R1's loopback (10.0.0.76) is also the DHCP server address entered on the WLC in Part 9.

## Routed Point-to-Point Links (/30)

| Link | First address | Second address |
|------|---------------|----------------|
| R1 Gi0/0 to CSW1 Gi1/0/1 | 10.0.0.33 | 10.0.0.34 |
| R1 Gi0/1 to CSW2 Gi1/0/1 | 10.0.0.37 | 10.0.0.38 |
| CSW1 to CSW2, Port-channel1 (Gi1/0/2-3) | 10.0.0.41 | 10.0.0.42 |
| CSW1 Gi1/1/1 to DSW-A1 Gi1/1/1 | 10.0.0.45 | 10.0.0.46 |
| CSW1 Gi1/1/2 to DSW-A2 Gi1/1/1 | 10.0.0.49 | 10.0.0.50 |
| CSW1 Gi1/1/3 to DSW-B1 Gi1/1/1 | 10.0.0.53 | 10.0.0.54 |
| CSW1 Gi1/1/4 to DSW-B2 Gi1/1/1 | 10.0.0.57 | 10.0.0.58 |
| CSW2 Gi1/1/1 to DSW-A1 Gi1/1/2 | 10.0.0.61 | 10.0.0.62 |
| CSW2 Gi1/1/2 to DSW-A2 Gi1/1/2 | 10.0.0.65 | 10.0.0.66 |
| CSW2 Gi1/1/3 to DSW-B1 Gi1/1/2 | 10.0.0.69 | 10.0.0.70 |
| CSW2 Gi1/1/4 to DSW-B2 Gi1/1/2 | 10.0.0.73 | 10.0.0.74 |

R1's Gi0/0/0 and Gi0/1/0 are set to obtain an address by DHCP.

## VLAN Subnets and HSRP

### Office A (DSW-A1 and DSW-A2)

| VLAN | Subnet | DSW-A1 | DSW-A2 | HSRP group | Virtual IP | Preferred active |
|------|--------|--------|--------|------------|------------|------------------|
| 99 (management) | 10.0.0.0/28 | 10.0.0.2 | 10.0.0.3 | 1 | 10.0.0.1 | DSW-A1 |
| 10 (data) | 10.1.0.0/24 | 10.1.0.2 | 10.1.0.3 | 2 | 10.1.0.1 | DSW-A1 |
| 20 (voice) | 10.2.0.0/24 | 10.2.0.2 | 10.2.0.3 | 3 | 10.2.0.1 | DSW-A2 |
| 40 (wireless) | 10.6.0.0/24 | 10.6.0.2 | 10.6.0.3 | 4 | 10.6.0.1 | DSW-A2 |

### Office B (DSW-B1 and DSW-B2)

| VLAN | Subnet | DSW-B1 | DSW-B2 | HSRP group | Virtual IP | Preferred active |
|------|--------|--------|--------|------------|------------|------------------|
| 99 (management) | 10.0.0.16/28 | 10.0.0.18 | 10.0.0.19 | 1 | 10.0.0.17 | DSW-B1 |
| 10 (data) | 10.3.0.0/24 | 10.3.0.2 | 10.3.0.3 | 2 | 10.3.0.1 | DSW-B1 |
| 20 (voice) | 10.4.0.0/24 | 10.4.0.2 | 10.4.0.3 | 3 | 10.4.0.1 | DSW-B2 |
| 30 | 10.5.0.0/24 | 10.5.0.2 | 10.5.0.3 | 4 | 10.5.0.1 | DSW-B2 |

The preferred active switch for each VLAN has HSRP priority 105 with preempt. The other switch keeps the default priority of 100. Splitting the VLANs between the two switches spreads gateway traffic across both.

## Access Switch Management Addresses (VLAN 99, /28)

| Switch | Address |
|--------|---------|
| ASW-A1 | 10.0.0.4 |
| ASW-A2 | 10.0.0.5 |
| ASW-A3 | 10.0.0.6 |
| ASW-B1 | 10.0.0.20 |
| ASW-B2 | 10.0.0.21 |
| ASW-B3 | 10.0.0.22 |

## SRV1

SRV1 IP settings: [fill in the address, mask, and gateway from the server's Config tab]

## Key Commands

### Router interfaces

```
interface Loopback0
 ip address 10.0.0.76 255.255.255.255

interface GigabitEthernet0/0
 ip address 10.0.0.33 255.255.255.252
 no shutdown
```

### Enable routing on a Layer 3 switch

```
ip routing
```

### Layer 3 EtherChannel (CSW1 shown, PAgP)

```
interface range GigabitEthernet1/0/2 - 3
 no switchport
 channel-group 1 mode desirable

interface Port-channel1
 no switchport
 ip address 10.0.0.41 255.255.255.252     ! CSW2 uses 10.0.0.42
```

### Routed ports to the distribution layer (CSW1 shown)

```
interface GigabitEthernet1/1/1
 no switchport
 ip address 10.0.0.45 255.255.255.252
```

### SVI with HSRP (DSW-A1, VLAN 10 shown)

```
interface Vlan10
 ip address 10.1.0.2 255.255.255.0
 standby version 2
 standby 2 ip 10.1.0.1
 standby 2 priority 105
 standby 2 preempt
```

On the standby switch for a VLAN, the same configuration is used with its own address and no `priority` or `preempt` lines.

### Access switch management address

```
interface Vlan99
 ip address 10.0.0.4 255.255.255.240
```

## Verification

```
show ip interface brief
show etherchannel summary
show standby brief
show ip route connected
ping <ADDRESS>
```

In `show standby brief`, the preferred active switch for each group should show `Active` and its partner `Standby`.

## My Notes

- Devices configured: R1, CSW1, CSW2, DSW-A1, DSW-A2, DSW-B1, DSW-B2, ASW-A1, ASW-A2, ASW-A3, ASW-B1, ASW-B2, ASW-B3
- Resulting configs: see the matching files in `configs/`
- Issues I ran into: [add here]
