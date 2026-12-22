# Standard and Extended ACLs: Blocking LAN 10 from LAN 20

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-1BA0D7?style=flat&logo=cisco&logoColor=white)
![Cisco IOS](https://img.shields.io/badge/Cisco%20IOS-1BA0D7?style=flat&logo=cisco&logoColor=white)
![ACL](https://img.shields.io/badge/Security-Extended%20ACL-orange?style=flat)

A Cisco 2901 router (R0) connects two LANs. I first used a standard ACL to
block LAN 10 from LAN 20, then replaced it with an extended ACL.
## topology 
![Topology](Network_Topology.png)

## Addressing
| Interface | IP address      | Description    |
|-----------|-----------------|----------------|
| Gi0/0     | 192.168.10.1/24 | LAN_10_Switch0 |
| Gi0/1     | 192.168.20.1/24 | LAN_20_Switch1 |

## Stage 1: Standard ACL
Filters by source only, so I applied it outbound, near the destination.
```
access-list 1 deny 192.168.10.0 0.0.0.255
access-list 1 permit any
interface GigabitEthernet0/1
 ip access-group 1 out
```

## Stage 2: Extended ACL
Filters by source and destination, so I applied it inbound, near the source.
```
interface GigabitEthernet0/1
 no ip access-group 1 out
no access-list 1
access-list 100 deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
access-list 100 permit ip any any
interface GigabitEthernet0/0
 ip access-group 100 in
```

## Expected behaviour (extended ACL)
- LAN 10 cannot reach any address in 192.168.20.0/24.
- LAN 10 can still reach its gateway and other permitted destinations.
- Pings from LAN 20 to LAN 10 still fail because the replies are blocked.

## Test results
TODO: add ping screenshots and `show access-lists` output.

## Limitations
ACL 100 matches all IP traffic between the two subnets. It does not yet
filter by port or service.
