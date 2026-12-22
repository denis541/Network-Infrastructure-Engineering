![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-1BA0D7?style=flat&logo=cisco&logoColor=white)
![Cisco IOS](https://img.shields.io/badge/Cisco%20IOS-1BA0D7?style=flat&logo=cisco&logoColor=white)
![RIPv2](https://img.shields.io/badge/Protocol-RIPv2-orange?style=flat)
# 02: RIPv2 Dynamic Routing

Three routers connected over serial WAN links, using RIPv2 to share routes
between three LANs. Built in Cisco Packet Tracer.

## Objective
Enable PC1, PC2 and PC3 to communicate across separate subnets without
static routes.

## Topology
```
PC1 - SW - R1 ---serial--- R2 ---serial--- R3 - SW - PC3
                           |
                           SW - PC2
```
R1 is DCE on the R1-R2 link. R2 is DCE on the R2-R3 link.

## Addressing
| Device | Interface | IP address   | Gateway     |
|--------|-----------|--------------|-------------|
| R1     | Fa0/0     | 192.168.1.1  | -           |
| R1     | Se0/0/0   | 192.168.2.1  | -           |
| R2     | Fa0/0     | 192.168.3.1  | -           |
| R2     | Se0/0/0   | 192.168.2.2  | -           |
| R2     | Se0/0/1   | 192.168.4.2  | -           |
| R3     | Fa0/0     | 192.168.5.1  | -           |
| R3     | Se0/0/1   | 192.168.4.1  | -           |
| PC1    | NIC       | 192.168.1.10 | 192.168.1.1 |
| PC2    | NIC       | 192.168.3.10 | 192.168.3.1 |
| PC3    | NIC       | 192.168.5.10 | 192.168.5.1 |

All masks are /24.

## Design decisions
- **RIPv2 over static routes:** routers learn remote networks automatically.
- **RIPv2 over RIPv1:** supports subnet masks and authentication.
- **Limitation:** hop count ignores bandwidth, and 16 hops is unreachable.
  I would use OSPF for a larger network.
- **`no auto-summary`:** good practice, though it has no effect on these
  /24 networks.

## Key configuration (R2)
```
router rip
 version 2
 no auto-summary
 network 192.168.2.0
 network 192.168.3.0
 network 192.168.4.0
```
TODO: add full configs for R1, R2 and R3 in `configs/`.

## Verification
| Test                      | Expected result                  | Evidence |
|---------------------------|----------------------------------|----------|
| `show ip route` on R1     | 192.168.5.0/24 via RIP, [120/2]  | TODO     |
| `show ip protocols` on R1 | RIP version 2 running            | TODO     |
| Ping PC1 to PC3           | Replies received                 | TODO     |

## Troubleshooting
TODO: a problem I hit, how I diagnosed it and what fixed it.

## Security notes
TODO: confirm whether RIP authentication is configured. If not, a rogue
router on a connected segment could inject false routes. LAN interfaces
should also be set as passive to stop RIP updates reaching end devices.

---

## Router Configuration

### R1
```
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# interface fa0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface se0/0/0
R1(config-if)# ip address 192.168.2.1 255.255.255.0
R1(config-if)# clock rate 64000
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# router rip
R1(config-router)# version 2
R1(config-router)# network 192.168.1.0
R1(config-router)# network 192.168.2.0
R1(config-router)# no auto-summary
R1(config-router)# end
```

### R2
```
Router> enable
Router# configure terminal
Router(config)# hostname R2
R2(config)# interface fa0/0
R2(config-if)# ip address 192.168.3.1 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# interface se0/0/0
R2(config-if)# ip address 192.168.2.2 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# interface se0/0/1
R2(config-if)# ip address 192.168.4.2 255.255.255.0
R2(config-if)# clock rate 64000
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# router rip
R2(config-router)# version 2
R2(config-router)# network 192.168.2.0
R2(config-router)# network 192.168.3.0
R2(config-router)# network 192.168.4.0
R2(config-router)# no auto-summary
R2(config-router)# end
```

### R3
```
Router> enable
Router# configure terminal
Router(config)# hostname R3
R3(config)# interface fa0/0
R3(config-if)# ip address 192.168.5.1 255.255.255.0
R3(config-if)# no shutdown
R3(config-if)# exit
R3(config)# interface se0/0/1
R3(config-if)# ip address 192.168.4.1 255.255.255.0
R3(config-if)# no shutdown
R3(config-if)# exit
R3(config)# router rip
R3(config-router)# version 2
R3(config-router)# network 192.168.4.0
R3(config-router)# network 192.168.5.0
R3(config-router)# no auto-summary
R3(config-router)# end
```

### Device hardening (all routers)
```
R1(config)# line console 0
R1(config-line)# password cisco
R1(config-line)# login
R1(config-line)# exit
R1(config)# enable secret cisco
R1(config)# line vty 0 4
R1(config-line)# password cisco
R1(config-line)# login
R1(config-line)# exit
R1(config)# service password-encryption
```

---

## Verification

### show ip route on R1
```
Gateway of last resort is not set

C    192.168.1.0/24 is directly connected, FastEthernet0/0
C    192.168.2.0/24 is directly connected, Serial0/0/0
R    192.168.3.0/24 [120/1] via 192.168.2.2, 00:00:12, Serial0/0/0
R    192.168.4.0/24 [120/1] via 192.168.2.2, 00:00:12, Serial0/0/0
R    192.168.5.0/24 [120/2] via 192.168.2.2, 00:00:12, Serial0/0/0
```

R1 learned three networks via RIP. 192.168.5.0/24 shows a hop count of 2 because it is two routers away — R1 must go through R2 to reach R3.

### show ip route on R3
```
Gateway of last resort is not set

R    192.168.1.0/24 [120/2] via 192.168.4.2, 00:00:11, Serial0/0/1
R    192.168.2.0/24 [120/1] via 192.168.4.2, 00:00:11, Serial0/0/1
R    192.168.3.0/24 [120/1] via 192.168.4.2, 00:00:11, Serial0/0/1
C    192.168.4.0/24 is directly connected, Serial0/0/1
C    192.168.5.0/24 is directly connected, FastEthernet0/0
```

R3 mirrors R1 — it learned R1's LAN as 2 hops away and R2's networks as 1 hop away.

### End-to-end ping — PC1 to PC3
```
Pinging 192.168.5.10 with 32 bytes of data:

Reply from 192.168.5.10: bytes=32 time=10ms TTL=125
Reply from 192.168.5.10: bytes=32 time=16ms TTL=125
Reply from 192.168.5.10: bytes=32 time=15ms TTL=125
Reply from 192.168.5.10: bytes=32 time=15ms TTL=125

Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

---

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI

## Protocols and Commands

- RIPv2
- `router rip` / `version 2` / `network` / `no auto-summary`
- `clock rate` on DCE serial interfaces
- `show ip route` / `show ip interface brief` / `show controllers`
- `enable secret` / `service password-encryption` / `line console` / `line vty`
