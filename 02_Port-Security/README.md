# Inter-VLAN Routing (Router-on-a-Stick) with Layer 2 Port Security
 
A segmented network built in Cisco Packet Tracer: three VLANs, routed over a single 802.1Q trunk, with access ports locked down against unauthorised devices. Connectivity and security controls were both tested.
 
**Skills:** VLAN segmentation · 802.1Q trunking · Inter-VLAN routing · Port security · IPv4 addressing · Cisco IOS · Verification and troubleshooting
 
<!-- Add a topology screenshot as topology.png, then remove these comment markers:
![Network topology](topology.png)
-->
 
## Topology
![Network topology](images/Network-Topology.png)
 
**Devices:** Cisco ISR 4321 router, Cisco 2960-24TT switch, 3 PCs

 More evidence: [router config](images/Router-configuration.png) · [running config](images/Running-configurations.png) · [trunk](images/Trunk-verification.png) · [VLANs](images/Vlan-and-port-assignment.png) · [second ping](images/successful-ping-PC1-to-PC2.png)
 
| Switch port | Connects to | Mode | VLAN | Host IP | Gateway |
|---|---|---|---|---|---|
| Fa0/1 | PC0 | Access | 10 | 192.168.10.2/24 | 192.168.10.1 |
| Fa0/2 | PC1 | Access | 20 | 192.168.20.2/24 | 192.168.20.1 |
| Fa0/3 | PC2 | Access | 30 | 192.168.30.2/24 | 192.168.30.1 |
| Fa0/4 | Router G0/0/0 | Trunk | 10, 20, 30 | n/a | n/a |
 
## Key Configuration
 
**Access port with port security** (Fa0/1 shown; Fa0/2 and Fa0/3 follow the same pattern)
 
```
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
```
 
**Trunk to the router**
 
```
interface FastEthernet0/4
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
```
 
**Router subinterfaces**
 
```
interface GigabitEthernet0/0/0
 no shutdown
interface GigabitEthernet0/0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface GigabitEthernet0/0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface GigabitEthernet0/0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
```
 
## Security Decisions
 
- **One MAC address per access port**, learned with sticky MAC, so a swapped-in device cannot pass traffic.
- **Restrict mode instead of shutdown:** unauthorised frames are dropped and logged, while the port stays up for the legitimate host.
- **No port security on the trunk:** it was scoped to the end-host ports, where unknown devices would be plugged in.
- **Trunk limited to VLANs 10, 20 and 30**, so no other VLAN is carried to the router.
 
## Verification
 
| Test | Command / method | Result |
|---|---|---|
| VLAN assignment | `show vlan brief` | Fa0/1–3 in VLANs 10, 20, 30 |
| Trunk status | `show interfaces trunk` | Fa0/4 trunking VLANs 10, 20, 30 |
| Subinterfaces | `show ip interface brief` | All three up/up |
| Routing table | `show ip route` | Three connected /24 networks |
| Inter-VLAN connectivity | Ping between all three hosts | Successful |
| Port security state | `show port-security interface Fa0/1` | Secure-up, restrict mode |
| Learned MACs | `show port-security address` | Sticky MACs bound to access ports |
| **Attack simulation** | Connected an unauthorised device | `%PORT_SECURITY-2-PSECURE_VIOLATION` logged, violation counter increased, port stayed up |
 
## Troubleshooting
 
| Problem | Fix |
|---|---|
| Inter-VLAN pings failed initially | Checked that the switch uplink was in trunk mode and the router's physical interface was enabled |
| Sticky MAC addresses not yet learned | Generated traffic from each PC so the switch could learn and bind them |
 
