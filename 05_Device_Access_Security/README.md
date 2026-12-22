# Cisco STP, Inter-VLAN Routing and Device Hardening

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-1BA0D7?style=flat&logo=cisco&logoColor=white)
![Cisco IOS](https://img.shields.io/badge/Cisco%20IOS-1BA0D7?style=flat&logo=cisco&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-Network%20Security-orange?style=flat)

Two Packet Tracer labs on one topology. In the first, I build a four-department
network with VLANs, inter-VLAN routing and Spanning Tree. In the second, I set
passwords and local user accounts, enable SSH and disable Telnet, shut down
unused ports, limit MAC addresses with port security, add warning banners and
disable CDP on untrusted interfaces

## Base topology
![network topology](Network_topology.png)
SW2, SW3 and SW4 also have redundant links between them for STP.

## VLAN design
| VLAN | Department | Subnet          | Gateway      |
|------|------------|-----------------|--------------|
| 10   | Sales      | 192.168.10.0/24 | 192.168.10.1 |
| 20   | HR         | 192.168.20.0/24 | 192.168.20.1 |
| 30   | Finance    | 192.168.30.0/24 | 192.168.30.1 |
| 40   | IT         | 192.168.40.0/24 | 192.168.40.1 |

## Author
Denis O. Onduso | Denis.Onduso@outlook.com
Aspiring SOC Analyst / Cloud Security Engineer
