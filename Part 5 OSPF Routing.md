# Part 5: Static and Dynamic Routing
 
Connects the whole network with OSPF and sends traffic that leaves the network toward the edge through a default route on R1, which is then advertised to every other router and Layer 3 switch.
 
Devices changed in this part: R1, CSW1, CSW2, DSW-A1, DSW-A2, DSW-B1, DSW-B2. The access switches are unchanged from Part 4.
 
## Objectives
 
- Configure OSPF across the router, core switches, and distribution switches
- Configure static default routes on R1
- Advertise the default route into OSPF
 
## OSPF Design
 
- Single process (`router ospf 1`) with every interface in area 0
- Each router ID matches the device's loopback address
- Every routed link uses the point-to-point network type, so there is no DR/BDR election on those links
- Loopback0 is passive on every device
 
| Device | Router ID |
|--------|-----------|
| R1 | 10.0.0.76 |
| CSW1 | 10.0.0.77 |
| CSW2 | 10.0.0.78 |
| DSW-A1 | 10.0.0.79 |
| DSW-A2 | 10.0.0.80 |
| DSW-B1 | 10.0.0.81 |
| DSW-B2 | 10.0.0.82 |
 
### How interfaces join OSPF
 
- **R1** enables OSPF on the interface itself (`ip ospf 1 area 0`) on Loopback0, Gi0/0, and Gi0/1. Its two DHCP-addressed interfaces (Gi0/0/0 and Gi0/1/0) do not run OSPF.
- **Core and distribution switches** use `network` statements with a `0.0.0.0` wildcard mask. Each statement names one exact interface address, so OSPF runs only on that interface. This covers the routed links, the loopback, and (on the distribution switches) the VLAN interfaces.
 
### Passive interfaces
 
| Device | Passive interfaces |
|--------|--------------------|
| R1, CSW1, CSW2 | Loopback0 |
| DSW-A1, DSW-A2 | Loopback0, Vlan10, Vlan20, Vlan40 |
| DSW-B1, DSW-B2 | Loopback0, Vlan10, Vlan20, Vlan30 |
 
The user VLANs are advertised into OSPF but send no OSPF hellos, since no other router sits on them. VLAN 99 is not set passive on the distribution switches.
 
## Default Routing
 
R1 has two static default routes:
 
| Route | Next hop | Administrative distance |
|-------|----------|-------------------------|
| Primary | 203.0.113.1 | 1 (default) |
| Backup | 203.0.113.5 | 2 |
 
The backup route has a higher administrative distance, so it is only used if the primary route is withdrawn (a floating static route).
 
R1 then advertises its default route to the rest of the network with `default-information originate`. Without the `always` keyword, R1 only advertises it while it has a default route of its own in the routing table.
 
## Key Commands
 
### OSPF on a switch (CSW1 shown)
 
```
router ospf 1
 router-id 10.0.0.77
 log-adjacency-changes
 passive-interface Loopback0
 network 10.0.0.34 0.0.0.0 area 0
 network 10.0.0.41 0.0.0.0 area 0
 network 10.0.0.45 0.0.0.0 area 0
 network 10.0.0.49 0.0.0.0 area 0
 network 10.0.0.53 0.0.0.0 area 0
 network 10.0.0.57 0.0.0.0 area 0
 network 10.0.0.77 0.0.0.0 area 0
 
interface GigabitEthernet1/0/1
 ip ospf network point-to-point
 ip ospf priority 1
```
 
### Passive user VLANs (DSW-A1 shown)
 
```
router ospf 1
 passive-interface Loopback0
 passive-interface Vlan10
 passive-interface Vlan20
 passive-interface Vlan40
```
 
### OSPF on R1 (interface method)
 
```
router ospf 1
 router-id 10.0.0.76
 log-adjacency-changes
 passive-interface Loopback0
 
interface GigabitEthernet0/0
 ip ospf network point-to-point
 ip ospf priority 1
 ip ospf 1 area 0
```
 
### Static default routes (R1)
 
```
ip route 0.0.0.0 0.0.0.0 203.0.113.1
ip route 0.0.0.0 0.0.0.0 203.0.113.5 2
```
 
### Advertise the default route into OSPF (R1)
 
```
router ospf 1
 default-information originate
```
 
## Verification
 
```
show ip ospf neighbor
show ip ospf interface brief
show ip route ospf
show ip route static
show ip protocols
```
 
On every device except R1, the default route should appear in `show ip route ospf` as an OSPF external route (`O*E2`). On R1, `show ip route static` should list the primary default route.
 
## My Notes
 
- Devices configured: R1, CSW1, CSW2, DSW-A1, DSW-A2, DSW-B1, DSW-B2
- Resulting configs: see the matching files in `configs/`
