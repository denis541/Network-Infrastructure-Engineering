# Standard ACL: Blocking LAN 10 from LAN 20

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-1BA0D7?style=flat&logo=cisco&logoColor=white)
![Cisco IOS](https://img.shields.io/badge/Cisco%20IOS-1BA0D7?style=flat&logo=cisco&logoColor=white)
![ACL](https://img.shields.io/badge/Security-Standard%20ACL-orange?style=flat)

A Cisco 2901 router (R0) connects two LANs and uses a standard ACL to stop
LAN 10 reaching LAN 20.

## Addressing
| Interface | IP address      | Description    |
|-----------|-----------------|----------------|
| Gi0/0     | 192.168.10.1/24 | LAN_10_Switch0 |
| Gi0/1     | 192.168.20.1/24 | LAN_20_Switch1 |
## topology
![Network Topology](Network_Topology.png)

## What I configured
- **Deny rule:** drops traffic sourced from 192.168.10.0/24.
- **Permit rule:** allows other sources, overriding the implicit deny.
- **Placement:** outbound on Gi0/1, close to the destination.

```
access-list 1 deny 192.168.10.0 0.0.0.255
access-list 1 permit any
interface GigabitEthernet0/1
 ip access-group 1 out
```

## Expected behaviour
- LAN 10 cannot reach hosts in LAN 20.
- LAN 10 can still reach its gateway.
- Pings from LAN 20 to LAN 10 fail because the replies are blocked.

## Test results
TODO: add ping screenshots and `show access-lists` output.

## Limitations
A standard ACL filters by source only, so it cannot allow or block specific
services. An extended ACL would.
