<div align="center">
 
# Small Business Network Design & Configuration

### A Cisco Packet Tracer networking project by **Kwanele Ngwenya**

[![Cisco Packet Tracer](https://img.shields.io/badge/Simulator-Cisco%20Packet%20Tracer-1BA0D7?style=flat-square)](https://www.netacad.com/cisco-packet-tracer)
[![Networking](https://img.shields.io/badge/Focus-Computer%20Networking-2563EB?style=flat-square)](#technical-skills)
[![Project](https://img.shields.io/badge/Type-Practical%20Project-16A34A?style=flat-square)](#project-overview)

<br />

<img src="screenshots/02-network-topology.png" alt="Cisco Packet Tracer topology showing one router, one switch and six departmental computers" width="820" />

**A simulated small-business network with three departments, VLAN segmentation, DHCP and inter-VLAN routing.**

</div>

---

## Project overview

This project demonstrates the design, configuration and testing of a small-business local area network (LAN) using Cisco Packet Tracer. The network serves three departments: Administration, IT Support and Finance. Each department is assigned its own VLAN and IPv4 subnet.

A Cisco 2911 router provides inter-VLAN routing and DHCP services. A Cisco 2960 switch connects six workstations, with two computers assigned to each department.

> **Project author:** Kwanele Ngwenya  
> **Tool:** Cisco Packet Tracer  
> **Project type:** Independent practical networking project

## At a glance

| Network component | Implementation |
|---|---|
| Router | Cisco 2911 |
| Switch | Cisco 2960 |
| Workstations | 6 PCs, 2 per department |
| Network segmentation | 3 VLANs |
| Inter-VLAN routing | Router-on-a-Stick |
| Trunking | IEEE 802.1Q |
| Automatic addressing | DHCP configured on the router |
| Verification | VLAN, trunk, interface and ICMP ping checks |

## Network architecture

The Cisco 2911 router connects to the Cisco 2960 switch through an 802.1Q trunk. The switch assigns the six workstations to departmental access VLANs. Router subinterfaces provide the default gateway for each VLAN and allow traffic to be routed between the three networks.

### Topology

![Full Packet Tracer network topology](screenshots/02-network-topology.png)

### Departmental network layout

| Department | VLAN | IPv4 network | Default gateway | Switch ports |
|---|---:|---|---|---|
| Administration | 10 | `192.168.10.0/24` | `192.168.10.1` | `Fa0/1–Fa0/2` |
| IT Support | 20 | `192.168.20.0/24` | `192.168.20.1` | `Fa0/3–Fa0/4` |
| Finance | 30 | `192.168.30.0/24` | `192.168.30.1` | `Fa0/5–Fa0/6` |

### Devices and connections

| Device | Role | Connection |
|---|---|---|
| R1 | Cisco 2911 router | `G0/0` to SW1 `G0/1` |
| SW1 | Cisco 2960 switch | Central switch for all six PCs |
| ADMIN-PC1 | Administration workstation | `Fa0/1` |
| ADMIN-PC2 | Administration workstation | `Fa0/2` |
| IT-PC1 | IT Support workstation | `Fa0/3` |
| IT-PC2 | IT Support workstation | `Fa0/4` |
| FINANCE-PC1 | Finance workstation | `Fa0/5` |
| FINANCE-PC2 | Finance workstation | `Fa0/6` |

## Configuration details

### VLANs and switch ports

Three departmental VLANs were created and assigned to the relevant switch access ports. The trunk between the switch and router carries VLANs 10, 20 and 30.

<details>
<summary><strong>View VLAN and trunk verification screenshots</strong></summary>

**VLAN verification**

![VLAN verification output](screenshots/03-vlan-verification.png)

**802.1Q trunk verification**

![Trunk verification output](screenshots/01-trunk-verification.png)

</details>

### Router subinterfaces and inter-VLAN routing

Router-on-a-Stick was implemented by configuring a subinterface for each VLAN on router interface `G0/0`.

| Router subinterface | VLAN | IPv4 address |
|---|---:|---|
| `G0/0.10` | 10 | `192.168.10.1/24` |
| `G0/0.20` | 20 | `192.168.20.1/24` |
| `G0/0.30` | 30 | `192.168.30.1/24` |

<details>
<summary><strong>View router configuration evidence</strong></summary>

**Router subinterface configuration**

![Router subinterface configuration](screenshots/07-router-subinterface-configuration.png)

**Router interface status**

![Router interface verification](screenshots/10-router-interface-verification.png)

</details>

### DHCP and workstation addressing

The router has three DHCP pools: `ADMIN`, `IT_SUPPORT` and `FINANCE`. The project documentation states that the first 20 addresses in each subnet are excluded from dynamic allocation.

The following workstation addresses are recorded in the project report:

| Workstation | Department | VLAN | Assigned IPv4 address |
|---|---|---:|---|
| ADMIN-PC1 | Administration | 10 | `192.168.10.21` |
| ADMIN-PC2 | Administration | 10 | `192.168.10.22` |
| IT-PC1 | IT Support | 20 | `192.168.20.21` |
| IT-PC2 | IT Support | 20 | `192.168.20.22` |
| FINANCE-PC1 | Finance | 30 | `192.168.30.21` |
| FINANCE-PC2 | Finance | 30 | `192.168.30.22` |

<details>
<summary><strong>View DHCP and workstation configuration screenshots</strong></summary>

**Router DHCP configuration**

![Router DHCP configuration](screenshots/08-router-dhcp-configuration.png)

**Administration workstation addresses**

![ADMIN-PC1 IP configuration](screenshots/06-admin-pc-ip-configuration.png)

![ADMIN-PC2 IP configuration](screenshots/11-admin-pc2-ip-configuration.png)

**IT Support workstation address**

![IT-PC1 IP configuration](screenshots/12-it-pc-ip-configuration.png)

**Finance workstation addresses**

![FINANCE-PC1 IP configuration](screenshots/13-finance-pc1-ip-configuration.png)

![FINANCE-PC2 IP configuration](screenshots/14-finance-pc2-ip-configuration.png)

</details>

## Testing and verification

The project report records successful ICMP ping tests from ADMIN-PC1 to:

- Its default gateway, `192.168.10.1`.
- IT-PC1, `192.168.20.21`.
- FINANCE-PC1, `192.168.30.21`.

These tests provide evidence of connectivity between the tested departmental networks.

<details>
<summary><strong>View connectivity test screenshots</strong></summary>

**Administration connectivity test**

![Administration connectivity test](screenshots/04-admin-connectivity-test.png)

**Finance connectivity test**

![Finance connectivity test](screenshots/05-finance-connectivity-test.png)

</details>

## Troubleshooting example

During testing, FINANCE-PC2 initially did not receive an IPv4 address through DHCP. The project report describes the following troubleshooting process:

1. Checked the DHCP pool and confirmed that addresses were available.
2. Inspected the switch port status for FINANCE-PC2.
3. Identified that switch port `FastEthernet0/6` was not connected.
4. Replaced the disconnected cable with a Copper Straight-Through cable and reconnected the workstation.
5. Verified that the port was connected and FINANCE-PC2 received `192.168.30.22` through DHCP.

This demonstrates a practical troubleshooting process involving DHCP checks, switch-port inspection, physical connectivity and address verification.

<details>
<summary><strong>View Finance switch-port status evidence</strong></summary>

![Finance switch port status](screenshots/09-finance-switch-port-status.png)

</details>

## Technical skills

- Network topology design and simulation
- VLAN creation and departmental network segmentation
- Switch access-port assignment
- IEEE 802.1Q trunk configuration
- IPv4 addressing and subnetting
- DHCP pool configuration
- Router-on-a-Stick and inter-VLAN routing
- Cisco IOS command-line configuration and verification
- ICMP connectivity testing
- Basic physical and logical network troubleshooting

## Project files

| Path | Description |
|---|---|
| `Small-Business-Network.pkt` | Original Cisco Packet Tracer simulation |
| `documentation/Small-Business-Network-Documentation.docx` | Project report supplied with the simulation |
| `screenshots/` | Evidence captured from the Packet Tracer project |

### Open the Packet Tracer project

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. Clone or download this repository.
3. Open `Small-Business-Network.pkt` in Cisco Packet Tracer.
4. Explore the topology, device configurations, VLANs, DHCP settings and connectivity tests.

## Scope and limitations

This is a simulated small-business network created for practical learning and portfolio demonstration. The project report records inter-VLAN connectivity tests; it does not document access control lists (ACLs) restricting communication between departments. VLAN separation should therefore not be interpreted as a complete departmental security policy.

The report also does not establish that external internet connectivity or DNS resolution was tested. The successful tests described here are limited to the specific ICMP tests recorded in the project documentation.

## Author

**Kwanele Ngwenya**  
Independent Practical IT Networking Project  
Cisco Packet Tracer

---

<div align="center">

*Designed, configured, tested and documented as a practical demonstration of foundational networking skills.*

</div>
