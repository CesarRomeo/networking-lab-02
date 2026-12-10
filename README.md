
# IPv4 & IPv6 Static Routing Lab

## Network Topology

![Network Topology](diagrams/topology.png)

## IP Addressing Table

| Device | Interface | IPv4 Address | IPv6 Address | Link-Local |
|---|---|---|---|---|
| PC1 | Fa0 | 192.168.1.10/24 | 2001:DB8:ACAD:1::10/64 | FE80::3 |
| S1 | VLAN 1 | 192.168.1.4/24 | 2001:DB8:ACAD:1::4/64 | FE80::4 |
| S2 | VLAN 1 | 192.168.1.5/24 | 2001:DB8:ACAD:1::5/64 | FE80::5 |
| R1 | Gi0/0 | 172.16.1.1/24 | 2001:DB8:ACAD:2::1/64 | FE80::1 |
| R1 | Gi0/1 | 192.168.1.1/24 | 2001:DB8:ACAD:1::1/64 | FE80::1 |
| R1 | Lo1 | 10.1.0.1/24 | 2001:DB8:ACAD:10::1/64 | Auto |
| R1 | Lo2 | 209.165.200.225/27 | 2001:DB8:ACAD:11::1/64 | Auto |
| R2 | Gi0/0 | 172.16.1.2/24 | 2001:DB8:ACAD:2::2/64 | FE80::2 |
| R2 | Gi0/1 | 192.168.1.2/24 | 2001:DB8:ACAD:1::2/64 | FE80::2 |
| R2 | Lo1 | 10.2.0.1/24 | 2001:DB8:ACAD:20::1/64 | Auto |
| R2 | Lo2 | 209.165.200.193/27 | 2001:DB8:ACAD:21::1/64 | Auto |

### Default Gateways

| Device | IPv4 Gateway | IPv6 Gateway |
|---|---|---|
| PC1 | 192.168.1.1 | FE80::1 |
| S1 | 192.168.1.1 | Not configured manually |
| S2 | 192.168.1.1 | Not configured manually |

### Network Segmentation

| Network | IPv4 Prefix | IPv6 Prefix |
|---|---|---|
| Shared LAN | 192.168.1.0/24 | 2001:DB8:ACAD:1::/64 |
| Inter-router Link | 172.16.1.0/24 | 2001:DB8:ACAD:2::/64 |
| R1 Loopback 1 | 10.1.0.0/24 | 2001:DB8:ACAD:10::/64 |
| R1 Loopback 2 | 209.165.200.224/27 | 2001:DB8:ACAD:11::/64 |
| R2 Loopback 1 | 10.2.0.0/24 | 2001:DB8:ACAD:20::/64 |
| R2 Loopback 2 | 209.165.200.192/27 | 2001:DB8:ACAD:21::/64 |
