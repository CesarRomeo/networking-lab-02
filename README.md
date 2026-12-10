
# Networking Lab 02 – IPv4 & IPv6 Static Routing

![Cisco](https://img.shields.io/badge/Cisco-IOS-049FD9)
![IPv4](https://img.shields.io/badge/Protocol-IPv4-blue)
![IPv6](https://img.shields.io/badge/Protocol-IPv6-orange)
![Routing](https://img.shields.io/badge/Routing-Static-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## 1. Project Overview

This project implements and validates a dual-stack IPv4/IPv6 network using Cisco Packet Tracer and Cisco IOS.

The main objective is to understand static routing, default routing, forwarding decisions and alternative path selection in a network with multiple physical paths between routers.

The original IPv4 routing exercise was extended with IPv6 loopback interfaces, IPv6 static routes and Neighbor Discovery verification.

## 2. Technologies & Protocols

- Cisco IOS
- Cisco Packet Tracer
- IPv4 & IPv6 Dual Stack
- Static Routing
- Default Routing
- Longest Prefix Match
- Loopback Interfaces
- ARP (Address Resolution Protocol)
- NDP (Neighbor Discovery Protocol)
- ICMP & ICMPv6
- MAC Address Learning
- Spanning Tree Protocol (PVST)
- Interface Administration
- Failover & Path Recovery
- Network Troubleshooting

## 3. Network Topology

![Network Topology](diagrams/topology.png)

The network consists of:

- 2 Cisco 2911 routers
- 2 Cisco Catalyst 2960-24TT switches
- 1 end-user workstation
- 1 shared LAN
- 1 dedicated inter-router connection
- 4 dual-stack loopback interfaces

Two physical paths are available between the routers:

- A shared LAN through S1 and S2.
- A direct point-to-point Ethernet connection.

These paths allow different routing decisions to be implemented and tested.

## 4. IP Addressing Plan

### Device Addressing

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
| S1 | 192.168.1.1 | Not manually configured |
| S2 | 192.168.1.1 | Not manually configured |

### Network Segmentation

| Network | IPv4 Prefix | IPv6 Prefix |
|---|---|---|
| Shared LAN | 192.168.1.0/24 | 2001:DB8:ACAD:1::/64 |
| Inter-router Link | 172.16.1.0/24 | 2001:DB8:ACAD:2::/64 |
| R1 Loopback1 | 10.1.0.0/24 | 2001:DB8:ACAD:10::/64 |
| R1 Loopback2 | 209.165.200.224/27 | 2001:DB8:ACAD:11::/64 |
| R2 Loopback1 | 10.2.0.0/24 | 2001:DB8:ACAD:20::/64 |
| R2 Loopback2 | 209.165.200.192/27 | 2001:DB8:ACAD:21::/64 |

## 5. Device Configurations

The Cisco IOS configurations are available in the following files:

| Device | Configuration |
|---|---|
| S1 | [Switch S1 Configuration](configs/s1.txt) |
| S2 | [Switch S2 Configuration](configs/s2.txt) |
| R1 | [Router R1 Configuration](configs/r1.txt) |
| R2 | [Router R2 Configuration](configs/r2.txt) |

The configurations include:

- IPv4 and IPv6 addressing
- Interface descriptions
- Loopback interfaces
- Static and default routes
- Basic administrative access
- Login banners
- Disabled unused interfaces
- Dual-stack SDM templates on the switches

Passwords, credential hashes and unnecessary device-specific information have been removed from the documented configurations.

The files are annotated configuration extracts rather than complete deployment scripts.

## 6. IPv4 Static & Default Routing

### R1 Routing Configuration

| Destination | Next Hop | Route Type |
|---|---|---|
| 10.2.0.0/24 | 192.168.1.2 | Static |
| 209.165.200.192/27 | 172.16.1.2 | Static |
| 0.0.0.0/0 | 172.16.1.2 | Default |

### R2 Routing Configuration

| Destination | Next Hop | Route Type |
|---|---|---|
| 0.0.0.0/0 | 172.16.1.1 | Default |

R1 uses specific static routes to reach different remote networks through different physical paths.

R2 uses a default route to reach remote IPv4 destinations.

This configuration demonstrates longest prefix matching, default route behavior and asymmetric routing.

## 7. IPv6 Static Routing

IPv6 routing was implemented as an additional extension to the original laboratory exercise.

### R1 Routing Configuration

| Destination | Next Hop |
|---|---|
| 2001:DB8:ACAD:20::/64 | 2001:DB8:ACAD:1::2 |
| 2001:DB8:ACAD:21::/64 | 2001:DB8:ACAD:2::2 |

### R2 Routing Configuration

| Destination | Next Hop |
|---|---|
| 2001:DB8:ACAD:10::/64 | 2001:DB8:ACAD:1::1 |
| 2001:DB8:ACAD:11::/64 | 2001:DB8:ACAD:2::1 |

Both routers use explicit IPv6 static routes.

IPv6 connectivity and path selection were verified independently of the IPv4 routing configuration.

## 8. Failover & Path Recovery

An interface failure was simulated on R1 to evaluate the behavior of the IPv4 routing table.

### Normal Operation

Traffic from R1 to 10.2.0.1 follows the specific static route through the shared LAN.

Next hop: `192.168.1.2`

### Simulated Interface Failure

GigabitEthernet0/1 on R1 was administratively disabled.

As a result, the specific static route through the shared LAN became unavailable and was removed from the active routing table.

The default route provided an alternative path.

Next hop: `172.16.1.2`

![IPv4 Failover](screenshots/07a-ipv4-failover.png)

### Primary Path Recovery

After reactivating GigabitEthernet0/1 and allowing connectivity to stabilize, the original static route became available again.

Traffic returned to the more specific route through the shared LAN.

![Primary Path Recovery](screenshots/07b-ipv4-path-recovery.png)

### Test Results

| Scenario | Next Hop | Result |
|---|---|---|
| Normal operation | 192.168.1.2 | Successful |
| Interface failure | 172.16.1.2 | Successful |
| Interface recovery | 192.168.1.2 | Successful |

The test demonstrates route removal, fallback to a default route and restoration of the preferred forwarding path.

## 9. Network Verification

All verification procedures were performed using Cisco IOS commands and the Packet Tracer workstation command prompt.

### IPv4 Connectivity

Connectivity between the workstation, switches, gateway and loopback interfaces was verified using ICMP.

- [IPv4 LAN Connectivity](screenshots/01a-ipv4-lan-connectivity.png)
- [IPv4 Loopback Connectivity](screenshots/01b-ipv4-loopback-connectivity.png)

### IPv6 Connectivity

IPv6 reachability was verified using ICMPv6.

- [IPv6 Connectivity – Part 1](screenshots/02a-ipv6-connectivity.png)
- [IPv6 Connectivity – Part 2](screenshots/02b-ipv6-connectivity.png)

### Routing Tables

The IPv4 and IPv6 routing tables were inspected on both routers to verify connected, local, static and, where configured, default routes.

- [R1 IPv4 Routing Table](screenshots/03-ipv4-routing-table-r1.png)
- [R2 IPv4 Routing Table](screenshots/03b-ipv4-routing-table-r2.png)
- [R1 IPv6 Routing Table](screenshots/04-ipv6-routing-table-r1.png)
- [R2 IPv6 Routing Table](screenshots/04b-ipv6-routing-table-r2.png)

### Path Verification

Traceroute was used to verify the selected next hops and forwarding paths for both protocols.

- [R1 IPv4 Traceroute](screenshots/05a-ipv4-traceroute.png)
- [R2 IPv4 Traceroute](screenshots/05b-ipv4-traceroute-r2.png)
- [R1 IPv6 Traceroute](screenshots/06a-ipv6-traceroute.png)
- [R2 IPv6 Traceroute](screenshots/06b-ipv6-traceroute-r2.png)

### ARP & MAC Address Learning

ARP and MAC address tables were inspected to understand the relationship between Layer 2 and Layer 3 forwarding.

- [Workstation ARP Table](screenshots/08a-arp-table.png)
- [S1 MAC Address Table](screenshots/08b-mac-address-table-s1.png)
- [S2 MAC Address Table](screenshots/08c-mac-address-table-s2.png)

### IPv6 Neighbor Discovery

IPv6 neighbor tables were inspected on both routers to verify IPv6-to-MAC address resolution.

- [R1 IPv6 Neighbor Table](screenshots/09a-ipv6-neighbors-r1.png)
- [R2 IPv6 Neighbor Table](screenshots/09b-ipv6-neighbors-r2.png)

## 10. Troubleshooting & Diagnostic Commands

| Command | Purpose |
|---|---|
| `ping` | Verify destination reachability |
| `traceroute` | Identify IPv4 forwarding paths |
| `traceroute ipv6` | Identify IPv6 forwarding paths |
| `show ip route` | Inspect the IPv4 routing table |
| `show ipv6 route` | Inspect the IPv6 routing table |
| `show ip interface brief` | Verify interface addressing and status |
| `show ipv6 interface brief` | Verify IPv6 interface configuration |
| `show running-config` | Inspect active device configuration |
| `arp -a` | Inspect the workstation ARP cache |
| `show mac address-table` | Inspect switch MAC address learning |
| `show ipv6 neighbors` | Inspect IPv6 neighbor discovery |
| `shutdown` | Simulate an interface failure |
| `no shutdown` | Restore interface operation |

During testing, transient timeouts were observed immediately after interface restoration. Connectivity was successfully verified again after stabilization.

Dynamic ARP and IPv6 neighbor entries were also regenerated by initiating network traffic.

## 11. Technical Limitations

This project represents a controlled educational network rather than a production-ready infrastructure.

- Reciprocal IPv4 default routes may cause routing loops for unknown destinations.
- The failover test demonstrates alternative routing from R1, not complete end-user or default gateway redundancy.
- IPv6 static routing was implemented, but IPv6 failover was not configured.
- Dynamic routing protocols are not implemented.
- Convergence time was not quantitatively measured.
- Administrative access settings are intended for an isolated laboratory environment.
- Public IPv4 addresses are used exclusively within the simulated network.

Potential future improvements include floating static routes, dynamic routing protocols, first-hop redundancy and secure remote administration.

## 12. Repository Structure

    networking-lab-02/
    ├── configs/
    │   ├── s1.txt
    │   ├── s2.txt
    │   ├── r1.txt
    │   └── r2.txt
    ├── diagrams/
    │   └── topology.png
    ├── screenshots/
    │   ├── 01a-ipv4-lan-connectivity.png
    │   ├── 01b-ipv4-loopback-connectivity.png
    │   ├── 02a-ipv6-connectivity.png
    │   ├── 02b-ipv6-connectivity.png
    │   ├── 03-ipv4-routing-table-r1.png
    │   ├── 03b-ipv4-routing-table-r2.png
    │   ├── 04-ipv6-routing-table-r1.png
    │   ├── 04b-ipv6-routing-table-r2.png
    │   ├── 05a-ipv4-traceroute.png
    │   ├── 05b-ipv4-traceroute-r2.png
    │   ├── 06a-ipv6-traceroute.png
    │   ├── 06b-ipv6-traceroute-r2.png
    │   ├── 07a-ipv4-failover.png
    │   ├── 07b-ipv4-path-recovery.png
    │   ├── 08a-arp-table.png
    │   ├── 08b-mac-address-table-s1.png
    │   ├── 08c-mac-address-table-s2.png
    │   ├── 09a-ipv6-neighbors-r1.png
    │   └── 09b-ipv6-neighbors-r2.png
    ├── ipv4-ipv6-static-routing-lab.pkt
    └── README.md

## 13. Packet Tracer Simulation

The complete network implementation can be opened and tested using Cisco Packet Tracer.

[Download Packet Tracer Lab](ipv4-ipv6-static-routing-lab.pkt)

The simulation includes the configured devices, physical topology, dual-stack addressing and static routing implementation.

## 14. Key Learning Outcomes

Through this project, I developed practical skills in:

- Designing and implementing dual-stack networks.
- Configuring Cisco routers and switches using IOS.
- Implementing IPv4 and IPv6 static routing.
- Understanding default routes and longest prefix matching.
- Controlling forwarding paths through routing configuration.
- Simulating network failures and verifying alternative paths.
- Troubleshooting Layer 2 and Layer 3 connectivity.
- Understanding ARP and IPv6 Neighbor Discovery.
- Analyzing routing and forwarding tables.
- Producing structured technical network documentation.

## 15. Author

**César Romeo**

Computer Science Student | Network Engineering & IT Infrastructure

This project is part of my practical networking portfolio focused on Cisco technologies, network infrastructure and network troubleshooting.

### Previous Project

[Networking Lab 01 – Cisco Switching Fundamentals](https://github.com/CesarRomeo/networking-lab-01)
