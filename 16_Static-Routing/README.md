# 04 Static Routing Between Two LANs

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-1BA0D7?style=flat&logo=cisco&logoColor=white)
![Cisco IOS](https://img.shields.io/badge/Cisco%20IOS-1BA0D7?style=flat&logo=cisco&logoColor=white)
![Static Routing](https://img.shields.io/badge/Routing-Static-orange?style=flat)

Two LANs connected through two Cisco 2901 routers using static routes.

## Objective
Enable hosts on network 192.168.10.0/24 and network 192.168.20.0/24 to communicate.
Demonstrate end-to-end reachability between two separate LANs using two Cisco 2901 routers and static routing only. No dynamic routing protocol is used.

## Topology
![Network topology](Network_Topology.png)

## Addressing
| Device  | Interface | IP address      | Connects to     |
|---------|-----------|-----------------|-----------------|
| Router0 | Gi0/0     | 192.168.10.1/24 | Switch1 Fa0/3   |
| Router0 | Gi0/1     | 10.0.0.1/30     | Router1 Gi0/0   |
| Router1 | Gi0/0     | 10.0.0.2/30     | Router0 Gi0/1   |
| Router1 | Gi0/1     | 192.168.20.1/24 | Switch0 Fa0/1   |
| PC0     | Fa0       | 192.168.10.3    | Switch1 Fa0/2   |
| PC1     | Fa0       | 192.168.10.2    | Switch1 Fa0/1   |
| PC2     | Fa0       | 192.168.20.2    | Switch0 Fa0/2   |
| PC3     | Fa0       | 192.168.20.3    | Switch0 Fa0/3   |

## Design decisions
- **Static routes:** simple and predictable for two routers, with no routing
  protocol overhead. They do not adapt to topology changes and become harder
  to maintain as the network grows.
- **/30 transit link:** provides exactly two usable addresses.

## Key configuration
```
! Router0
ip route 192.168.20.0 255.255.255.0 10.0.0.2

! Router1
ip route 192.168.10.0 255.255.255.0 10.0.0.1
```

## Verification
![Successful ping](Sucessful_ping.png)

![interfaces](Show_ip_route.png)

```
! router0 
enable
configure terminal
interface g0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit
interface g0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
 exit
ip route 192.168.20.0 255.255.255.0 10.0.0.2
end
copy running-config startup-config
```
```
! router1
enable
configure terminal
interface g0/0
 ip address 10.0.0.2 255.255.255.252
 no shutdown
 exit
interface g0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown
 exit
ip route 192.168.10.0 255.255.255.0 10.0.0.1
end
copy running-config startup-config
```

## Security notes and limitations
- No enable secret, console password or SSH is configured.
- No ACLs restrict traffic between the LANs.
- A single inter-router link is a single point of failure.
