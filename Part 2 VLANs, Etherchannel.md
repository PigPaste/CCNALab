# Part 2: VLANs and Layer 2 EtherChannel
 
Builds the Layer 2 foundation on the access and distribution switches: VLANs, trunks, EtherChannel between the distribution pairs, access ports, the wireless controller trunk, and shutting down unused ports.
 
Devices changed in this part: DSW-A1, DSW-A2, DSW-B1, DSW-B2, ASW-A1, ASW-A2, ASW-A3, ASW-B1, ASW-B2, ASW-B3. The router (R1) and core switches (CSW1, CSW2) are unchanged from Part 1.
 
## Objectives
 
- Configure L2 EtherChannel with PAgP (Office A) and LACP (Office B)
- Configure 802.1Q trunks with an unused native VLAN
- Configure VTP
- Create VLANs and assign access ports
- Connect the wireless controller (WLC) over a trunk
- Shut down unused ports
 
## VLAN Plan
 
| VLAN | Purpose | Name |
|------|---------|------|
| 10 | User data (office A and B) | [from `show vlan brief`] |
| 20 | Voice | [from `show vlan brief`] |
| 30 | Office B access port (ASW-B3) | [from `show vlan brief`] |
| 40 | Wireless clients (Office A) | [from `show vlan brief`] |
| 99 | Management (APs and WLC) | [from `show vlan brief`] |
| 1000 | Native VLAN on trunks (unused) | [from `show vlan brief`] |
 
Trunks between switches carry only the VLANs each office needs:
 
- Office A trunks allow VLANs 10, 20, 40, 99
- Office B trunks allow VLANs 10, 20, 30, 99
 
Using VLAN 1000 as the native VLAN, instead of the default VLAN 1, keeps untagged traffic off the user VLANs. Both ends of a trunk must use the same native VLAN.
 
## Topology of This Part
 
| Layer | Devices | Links |
|-------|---------|-------|
| Distribution, Office A | DSW-A1, DSW-A2 | Gi1/0/1-3 trunks to the access layer, Gi1/0/4-5 in Port-channel1 (PAgP) |
| Distribution, Office B | DSW-B1, DSW-B2 | Gi1/0/1-3 trunks to the access layer, Gi1/0/4-5 in Port-channel1 (LACP) |
| Access, Office A | ASW-A1, ASW-A2, ASW-A3 | Gi0/1 and Gi0/2 trunk uplinks |
| Access, Office B | ASW-B1, ASW-B2, ASW-B3 | Gi0/1 and Gi0/2 trunk uplinks |
 
Gi1/1/1 and Gi1/1/2 on the distribution switches are left unconfigured at this stage.
 
## Access Port Assignments
 
| Switch | Port | Configuration |
|--------|------|---------------|
| ASW-A1 | Fa0/1 | Access VLAN 99 (LWAP1) |
| ASW-A1 | Fa0/2 | Trunk, native VLAN 99, allowed VLANs 40 and 99 (WLC1) |
| ASW-A2 | Fa0/1 | Access VLAN 10, voice VLAN 20 |
| ASW-A3 | Fa0/1 | Access VLAN 10, voice VLAN 20 |
| ASW-B1 | Fa0/1 | Access VLAN 99 (AP) |
| ASW-B2 | Fa0/1 | Access VLAN 10, voice VLAN 20 |
| ASW-B3 | Fa0/1 | Access VLAN 30 |
 
All other access-layer and distribution ports are shut down.
 
## Key Commands
 
### Trunks (access switch uplinks)
 
```
interface range GigabitEthernet0/1 - 2
 switchport trunk native vlan 1000
 switchport trunk allowed vlan 10,20,40,99    ! Office A (use 10,20,30,99 in Office B)
 switchport mode trunk
 switchport nonegotiate
```
 
`switchport nonegotiate` turns off DTP so ports never negotiate a trunk on their own.
 
### L2 EtherChannel
 
```
! Office A distribution switches: PAgP (Cisco proprietary)
interface range GigabitEthernet1/0/4 - 5
 switchport trunk native vlan 1000
 switchport trunk allowed vlan 10,20,40,99
 switchport mode trunk
 switchport nonegotiate
 channel-group 1 mode desirable
 
! Office B distribution switches: LACP (open standard)
interface range GigabitEthernet1/0/4 - 5
 switchport trunk native vlan 1000
 switchport trunk allowed vlan 10,20,30,99
 switchport mode trunk
 switchport nonegotiate
 channel-group 1 mode active
```
 
The logical interface (`interface Port-channel1`) carries the same trunk settings as its member ports.
 
### VLANs
 
```
vlan 10
 name PCs
vlan 20
 name Phones
vlan 30
 name Servers
vlan 40
 name Wi-Fi
vlan 99
 name Management
vlan 1000
 name Native
```
 
### VTP
 
```
vtp mode <server|client|transparent>
vtp domain <DOMAIN>
```
 
My VTP settings: [fill in from `show vtp status`]
 
### Access ports
 
```
interface FastEthernet0/1
 switchport access vlan 10
 switchport mode access
 switchport nonegotiate
 switchport voice vlan 20
```
 
### WLC trunk (ASW-A1)
 
```
interface FastEthernet0/2
 switchport trunk native vlan 99
 switchport trunk allowed vlan 40,99
 switchport mode trunk
 switchport nonegotiate
```
 
The WLC management interface is untagged (native VLAN 99), and the wireless client VLAN 40 is tagged.
 
### Disable unused ports
 
```
interface range FastEthernet0/3 - 24
 shutdown
```
 
## Verification
 
```
show vlan brief
show interfaces trunk
show etherchannel summary
show vtp status
show interfaces status
```
 
For EtherChannel, check that `Port-channel1` shows `SU` (Layer 2, in use) and its member ports show `P` (bundled).
 
## My Notes
 
- Devices configured: DSW-A1, DSW-A2, DSW-B1, DSW-B2, ASW-A1, ASW-A2, ASW-A3, ASW-B1, ASW-B2, ASW-B3
- Resulting configs: see the matching files in `configs/`
