# STP and Router-on-a-Stick

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-1BA0D7?style=flat&logo=cisco&logoColor=white)
![Cisco IOS](https://img.shields.io/badge/Cisco%20IOS-1BA0D7?style=flat&logo=cisco&logoColor=white)
![Rapid PVST+](https://img.shields.io/badge/STP-Rapid%20PVST%2B-orange?style=flat)

A four-department network with VLAN segmentation, inter-VLAN routing and
redundant switch links, built with four 2960 switches and one 2911 router.

## Objective
Separate departments into VLANs, route between them through R1, and keep
redundant switch links loop-free with STP.

## Topology
![Topology](screenshots/topology.png)

- R1 Gi0/0 connects to SW1 Fa0/24
- SW1 (core) connects to SW2, SW3 and SW4; PC-Sales connects to SW1
- Redundant links: SW2 Fa0/2 to SW3 Fa0/2, SW3 Fa0/3 to SW4 Fa0/2,
  SW2 Fa0/3 to SW4 Fa0/3

## VLAN design
| VLAN | Department | Access switch | Subnet          | Gateway      |
|------|------------|---------------|-----------------|--------------|
| 10   | Sales      | SW1           | 192.168.10.0/24 | 192.168.10.1 |
| 20   | HR         | SW2           | 192.168.20.0/24 | 192.168.20.1 |
| 30   | Finance    | SW3           | 192.168.30.0/24 | 192.168.30.1 |
| 40   | IT         | SW4           | 192.168.40.0/24 | 192.168.40.1 |

## Design decisions
- **Router-on-a-stick:** one trunk serves all four VLANs. The trade-off is
  that R1 and that link are a bottleneck and single point of failure.
- **SW1 as root bridge:** keeps the STP tree centred on the core switch.
- **Rapid PVST+:** faster convergence than PVST+.
- **PortFast and BPDU Guard:** PC ports come up quickly and shut down if
  they receive a BPDU.

## Key configuration
```
! R1 (repeat the subinterface for VLANs 20, 30 and 40)
interface GigabitEthernet0/0
 no shutdown
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

! SW1
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30,40 root primary
interface FastEthernet0/24
 switchport mode trunk
```
Full configurations are in [`configs/`](configs/).

## Verification
| Check                                  | Command or evidence            |
|----------------------------------------|--------------------------------|
| VLANs and access ports                 | `show vlan brief`              |
| Trunks operational                     | `show interfaces trunk`        |
| Root bridge and blocked ports          | `show spanning-tree vlan 10`   |
| Router subinterfaces up                | `show ip interface brief`      |
| Cross-VLAN connectivity                | Pings from PC-Sales            |

![Spanning tree](screenshots/spanning-tree.png)
![Ping results](screenshots/ping-verification.png)

## Troubleshooting
**Problem:** PCs could not ping their default gateways despite correct IP
settings.

**Diagnosis:** `show interfaces fa0/24 switchport` on SW1 showed
`Operational Mode: static access`. The router uplink was not trunking, so
tagged VLAN traffic could not reach R1.

**Fix:** I set `switchport mode trunk` on Fa0/24. PCs could then reach
their gateways and each other.

**Lesson:** I now check trunk status with `show interfaces trunk` after
configuring any uplink.

## Security notes
TODO: state whether unused ports are shut down and whether the native VLAN
was changed. No ACLs are described, so departments can reach each other.

## Author
Denis Onduso | denisonyancha71@gmail.com
