# Lab 03: Router-on-a-Stick Inter-VLAN Routing

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-1BA0D7?style=flat&logo=cisco&logoColor=white)
![Cisco IOS](https://img.shields.io/badge/Cisco%20IOS-1BA0D7?style=flat&logo=cisco&logoColor=white)
![802.1Q](https://img.shields.io/badge/Protocol-802.1Q-orange?style=flat)

Routing between two VLANs over one trunk link, using subinterfaces on an
ISR4331 and a 2960 switch.

## Objective
Allow Sales (VLAN 10) and IT (VLAN 20) to communicate through a Layer 3
device while staying in separate broadcast domains.

## Topology
![Topology](Network-Topology.png)

## Addressing
| Device  | Interface   | IP address      | Gateway      |
|---------|-------------|-----------------|--------------|
| Router0 | Gi0/0/0.10  | 192.168.10.1/24 | -            |
| Router0 | Gi0/0/0.20  | 192.168.20.1/24 | -            |
| PC0     | Fa0         | 192.168.10.2/24 | 192.168.10.1 |
| PC1     | Fa0         | 192.168.10.3/24 | 192.168.10.1 |
| PC2     | Fa0         | 192.168.20.2/24 | 192.168.20.1 |
| PC3     | Fa0         | 192.168.20.3/24 | 192.168.20.1 |

## Design decisions
- **Router-on-a-stick:** uses one router port for both VLANs. The trade-off
  is a shared bottleneck and single point of failure.
- **Layer 2 switch:** the router is the only gateway.

## Key configuration
```
! Switch0
vlan 10
 name Sales
vlan 20
 name IT
interface range fa0/1 - 2
 switchport mode access
 switchport access vlan 10
interface range fa0/3 - 4
 switchport mode access
 switchport access vlan 20
interface fa0/5
 switchport mode trunk

! Router0
interface g0/0/0
 no shutdown
interface g0/0/0.10
 encapsulation dot1q 10
 ip address 192.168.10.1 255.255.255.0
interface g0/0/0.20
 encapsulation dot1q 20
 ip address 192.168.20.1 255.255.255.0
```
[full configurations in](Configs)
## Verification
Checked with `show ip interface brief`, `show ip route`, `show vlan brief`
and `show interfaces fa0/5 switchport`.

| Test                      | Result |
|---------------------------|--------|
| PC0 to PC1 (same VLAN)    | Pass   |
| PC2 to PC3 (same VLAN)    | Pass   |
| PC0 to PC2 (inter-VLAN)   | Pass   |
| PC1 to PC3 (inter-VLAN)   | Pass   |

TODO: add actual command output or screenshots.

## Troubleshooting
**Symptom:** inter-VLAN pings failed although the router looked correct.

**Cause:** SVIs for VLANs 10 and 20 had been configured on the switch,
conflicting with the router's gateway role.
TODO: record the SVI IP addresses.

**Fix:** removed them with `no interface vlan 10` and
`no interface vlan 20`. Inter-VLAN pings then succeeded.

## Security notes
No ACLs are configured, so the two VLANs can reach each other freely.
