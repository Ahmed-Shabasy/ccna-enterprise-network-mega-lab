# Enterprise Network Infrastructure – Cisco Packet Tracer Mega Lab

## Overview

A multi-office enterprise network lab based on Jeremy's IT Lab Mega Lab, implemented in Cisco Packet Tracer.

The lab covers the configuration and integration of enterprise networking technologies across two office locations, using a hierarchical three-tier network architecture with centralized core connectivity, redundant distribution switches, and access-layer connectivity.

The implementation focuses on Layer 2 switching, Layer 3 routing, network redundancy, infrastructure services, network security, IPv6, and wireless LAN deployment.

## Network Topology

![Enterprise Network Topology](network-topology.png)

The topology consists of two office locations connected through a redundant core network.

- **Core Layer:** Two multilayer switches (CSW1 and CSW2) providing interconnection between the distribution layer and the edge router.
- **Distribution Layer:** Two multilayer switches per office, providing Layer 3 gateway redundancy and inter-VLAN routing.
- **Access Layer:** Three access switches per office connecting end devices, IP phones, wireless access points, and servers.
- **Edge Connectivity:** An edge router (R1) providing Internet connectivity, routing, DHCP services, and NAT.

## Technologies & Implementation

### 1. Initial Device Configuration

- Device hostnames and local user authentication.
- Enable secret configuration with supported password hashing.
- Console and VTY line access configuration.
- Login authentication, inactivity timeouts, and synchronous logging.

### 2. Layer 2 Switching

- VLAN creation and assignment.
- VTP Version 2 configuration (Server/Client modes).
- 802.1Q trunking and native VLAN configuration.
- DTP negotiation disabled on relevant interfaces.
- Layer 2 EtherChannel using PAgP and LACP.
- Rapid PVST+ configuration.
- STP root bridge placement aligned with HSRP active gateways.
- PortFast and BPDU Guard on end-device ports.

### 3. Layer 3 Switching & Gateway Redundancy

- Inter-VLAN routing using Switch Virtual Interfaces (SVIs).
- Layer 3 EtherChannel using PAgP.
- HSRPv2 gateway redundancy across both offices.
- Active/standby gateway distribution across VLANs.
- IPv4 addressing and subnetting.
- Loopback interface configuration.

### 4. Dynamic & Static Routing

- OSPFv2 configuration (Process ID 1, Area 0).
- Manual OSPF Router ID configuration.
- Passive interface configuration.
- OSPF point-to-point network type on physical inter-router links.
- OSPF default route advertisement.
- Recursive static default routes.
- Floating static routes for Internet link failover.

### 5. Network Services

- Centralized DHCP services on R1.
- DHCP relay configuration using IP helper addresses.
- DHCP address exclusions and pool configuration.
- DNS configuration on SRV1.
- NTP server and client configuration with authentication.
- SNMP read-only community configuration.
- Centralized Syslog logging and local logging buffers.
- FTP-based IOS image transfer.
- SSHv2 remote management with RSA authentication and VTY access restrictions.

### 6. Network Address Translation

- Static NAT for external access to the internal server.
- Dynamic PAT using a defined global address pool.
- Standard ACL-based NAT traffic selection.
- Primary and backup Internet connectivity.
- Internet link failover verification.

### 7. Network Security

- Extended ACLs for inter-office traffic filtering.
- Port Security with sticky MAC address learning.
- DHCP Snooping.
- DHCP Option 82 insertion disabled.
- DHCP rate limiting on untrusted ports.
- Dynamic ARP Inspection (DAI).
- DAI ARP validation checks.
- Trusted and untrusted interface configuration.
- CDP disabled and LLDP enabled for Layer 2 neighbor discovery.

### 8. IPv6

- IPv6 routing enabled on supported devices.
- IPv6 interface addressing.
- EUI-64 interface identifier generation.
- IPv6 enablement on Layer 3 EtherChannel interfaces.
- Recursive IPv6 default route.
- Fully specified floating IPv6 default route.

### 9. Wireless Networking

- Wireless LAN Controller (WLC) initial configuration.
- Dynamic interface configuration for the wireless VLAN.
- WLAN creation and SSID configuration.
- WPA2-Personal security with AES encryption.
- Lightweight Access Point (LWAP) registration and association with the WLC.
- Wireless management and client VLAN separation.

## IP Addressing & VLAN Design

### Office A

| VLAN | Name       | Subnet      | HSRP Virtual IP |
| ---- | ---------- | ----------- | --------------- |
| 10   | PCs        | 10.1.0.0/24 | 10.1.0.1        |
| 20   | Phones     | 10.2.0.0/24 | 10.2.0.1        |
| 40   | Wi-Fi      | 10.6.0.0/24 | 10.6.0.1        |
| 99   | Management | 10.0.0.0/28 | 10.0.0.1        |
| 1000 | Native     | Unused      | —               |

### Office B

| VLAN | Name       | Subnet       | HSRP Virtual IP |
| ---- | ---------- | ------------ | --------------- |
| 10   | PCs        | 10.3.0.0/24  | 10.3.0.1        |
| 20   | Phones     | 10.4.0.0/24  | 10.4.0.1        |
| 30   | Servers    | 10.5.0.0/24  | 10.5.0.1        |
| 99   | Management | 10.0.0.16/28 | 10.0.0.17       |
| 1000 | Native     | Unused       | —               |

### Infrastructure Addressing

Infrastructure point-to-point links use /30 IPv4 subnets.

| Network Segment            | Subnet       |
| -------------------------- | ------------ |
| R1 – CSW1                  | 10.0.0.32/30 |
| R1 – CSW2                  | 10.0.0.36/30 |
| CSW1 – CSW2 (PortChannel1) | 10.0.0.40/30 |
| CSW1 – DSW-A1              | 10.0.0.44/30 |
| CSW1 – DSW-A2              | 10.0.0.48/30 |
| CSW1 – DSW-B1              | 10.0.0.52/30 |
| CSW1 – DSW-B2              | 10.0.0.56/30 |
| CSW2 – DSW-A1              | 10.0.0.60/30 |
| CSW2 – DSW-A2              | 10.0.0.64/30 |
| CSW2 – DSW-B1              | 10.0.0.68/30 |
| CSW2 – DSW-B2              | 10.0.0.72/30 |

## Repository Contents

| File / Directory                       | Description                                                |
| -------------------------------------- | ---------------------------------------------------------- |
| `README.md`                            | Project overview, topology, and implementation details.    |
| `network-topology`                     | Network topology diagram.                                  |
| `Configurations/`                      | Running configuration files for network devices.           |
| `Verifications/`                       | CLI outputs verifying network configuration and operation. |
| `CCNA-Enterprise-Network-Mega-Lab.pka` | Packet Tracer Activity file.                               |

## Lab Environment

- **Platform:** Cisco Packet Tracer
- **Network Devices:** Routers, Multilayer Switches, Layer 2 Switches, Wireless LAN Controller, and Lightweight Access Points.
- **Network Protocols:** IPv4, IPv6, OSPF, HSRP, VTP, STP, LACP, PAgP, LLDP, and DHCP.
- **Infrastructure Services:** DHCP, DNS, NTP, SNMP, Syslog, FTP, and SSH.

## Known Limitations

Some functionality is subject to Cisco Packet Tracer simulation limitations.

In particular, wireless clients may not obtain DHCP addresses from the configured wireless DHCP pool, despite the WLC and lightweight access points being configured for the wireless deployment.

NTP synchronization may also take an extended period in the simulator.

---

**Project Reference:** [Free CCNA v1.1 200-301 | Complete Course 2026 - Jeremy's IT Lab](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) - [CCNA Mega Lab](https://jitl.jp/mega-lab)
