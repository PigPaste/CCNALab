# CCNA Lab

A complete network build from scratch in Cisco Packet Tracer, based on Jeremy's IT Lab's [CCNA Mega Lab](https://www.youtube.com/watch?v=2p7-MluKAgE). I completed it while studying for my CCNA, and it's included here with my configs and notes.

## Topology

<img width="871" height="557" alt="1780727993292" src="https://github.com/user-attachments/assets/893ee952-8209-4333-87b0-c54961d815fe" />

## Topics Covered

| Part | Topics |
|------|--------|
| 1. Initial Setup | Hostnames, enable secret, local users, console security |
| 2. VLANs & Etherchannel | PAgP/LACP, trunking, VTP, VLANs, access ports |
| 3. IP Addressing & HSRP | IPv4, L3 EtherChannel, inter-VLAN routing, HSRP |
| 4. Spanning Tree | Rapid PVST+, root bridge, PortFast, BPDU Guard |
| 5. Routing | OSPF, static and default routes |
| 6. Network Services | DHCP, DNS, NTP, SNMP, Syslog, FTP, SSH, NAT/PAT, CDP/LLDP |
| 7. Security | Extended ACLs, port security, DHCP snooping DAI |
| 8. IPv6 | Addressing, static routing |
| 9. Wireless | WLC, dynamic interfaces, WLAN, LWAP |

# Repository Contents (Work in Progress)

- `configs/`: running configs for each device
- `labs/`: notes and key commands for each part
- `topology/`: network diagram

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI

## What I learned

The hardest part was pulling all of the concepts together. Configuring VLANs, OSPF, or HSRP on their own is manageable, but making them work together in one network is a different challenge. I had to go back multiple times to double-check commands and work out how to achieve specific tasks, which taught me to rely on verification commands like `show ip route`, `show vlan brief`, and `show interfaces trunk` instead of assuming a configuration worked.

This lab strengthened my troubleshooting process and showed me how each layer of a network depends on the others. If a trunk is misconfigured, for example, everything built on top of it fails too. It also made me much more comfortable with the IOS command line, and it reinforced the value of documenting my work as I go.

## Credits

Lab design by [Jeremy's IT Lab](https://www.youtube.com/@JeremysITLab). Configurations and notes are my own work.
