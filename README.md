# Inter-VLAN Routing (Router-on-a-Stick)

A small enterprise network built in Cisco Packet Tracer. Three VLANs on one switch communicate through a single router link using 802.1Q subinterfaces.

## Topology
![Network topology](images/topology.png)

**Devices:** 1 router (R1), 1 Cisco 2960 switch, 6 PCs

## Addressing

| VLAN | Subnet | Gateway | Switch ports | Hosts |
|------|--------|---------|--------------|-------|
| 10 | 10.0.0.0/26 | 10.0.0.62 | Fa0/1-2 | PC1 (.1), PC2 (.2) |
| 20 | 10.0.0.64/26 | 10.0.0.126 | Fa0/3-4 | PC3 (.65), PC4 (.66) |
| 30 | 10.0.0.128/26 | 10.0.0.190 | Fa0/5-6 | PC5 (.129), PC6 (.130) |

**Trunk:** switch Gi0/1 to R1 Gi0/0, allowed VLANs 10, 20, 30, native VLAN 1001 (unused)

## Configuration

**Switch**

```
interface range f0/1-2
 switchport mode access
 switchport access vlan 10
interface range f0/3-4
 switchport mode access
 switchport access vlan 20
interface range f0/5-6
 switchport mode access
 switchport access vlan 30
interface g0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 switchport trunk native vlan 1001
```

**Router**

```
interface g0/0
 no shutdown
interface g0/0.10
 encapsulation dot1Q 10
 ip address 10.0.0.62 255.255.255.192
interface g0/0.20
 encapsulation dot1Q 20
 ip address 10.0.0.126 255.255.255.192
interface g0/0.30
 encapsulation dot1Q 30
 ip address 10.0.0.190 255.255.255.192
```

## Verification

`show vlan brief` and `show interfaces trunk` confirm the port assignments and trunk.

![show vlan brief](images/vlan-brief.png)
![show interfaces trunk](images/show-trunk.png)

### Router subinterfaces
![show ip interface brief output](images/ip-interface-brief.png)

### Routing table
![show ip route output](images/ip-route.png)

Pings from PC1 (VLAN 10):

| Destination | Result |
|-------------|--------|
| PC3, 10.0.0.65 (VLAN 20) | Success |
| PC6, 10.0.0.130 (VLAN 30) | Success |

## Ping test
![Pings from PC1](images/ping.png)

The first packet of each initial ping timed out while ARP resolved. Repeat pings had 0% loss. TTL=127 shows the traffic passed through one router hop.