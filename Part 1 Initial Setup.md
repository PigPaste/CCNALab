# Part 1: Initial Setup

Baseline configuration applied to every router and switch before anything else.

## Objectives

- Set hostnames
- Secure privileged EXEC mode
- Create a local user account
- Secure console access

## Key Commands

```
enable
configure terminal
hostname <HOSTNAME>

! Privileged EXEC password (stored as a type 5 hash)
enable secret <PASSWORD>

! Local user account
username <USERNAME> secret <PASSWORD>

! Console line
line console 0
 login local
 logging synchronous
 exec-timeout 30 0
 exit
```

## Verification

```
show running-config | section line
show running-config | include secret
```

## Resulting Configs

Every device ends this part with the same baseline, differing only by hostname. See the files in `configs/`.

## My Notes

- Devices configured: R1, CSW1, CSW2, DSW-A1, DSW-A2, DSW-B1, DSW-B2, ASW-A1, ASW-A2, ASW-A3, ASW-B1, ASW-B2, ASW-B3
