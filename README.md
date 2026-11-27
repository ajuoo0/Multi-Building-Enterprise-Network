# Multi-Building Enterprise Network Design

## Project Overview
Designed and implemented a multi-building enterprise network using Cisco Packet Tracer. The project connects two buildings with multiple departments and dedicated server networks, providing VLAN segmentation, inter-VLAN routing, dynamic routing, gateway redundancy, centralized DHCP services, and network security.

## Network Architecture
- Two interconnected buildings
- Four Multilayer Switches (MLSW1–MLSW4)
- Six Access Switches
- Six departmental VLANs
- Two dedicated server VLANs

## VLAN Configuration

| VLAN ID | Department / Purpose |
|---|---|
| 10 | Finance |
| 20 | Accounts |
| 30 | Sales |
| 40 | Editing |
| 50 | Marketing |
| 60 | HR & Administration |
| 500 | Company Server 1 – Building 1 |
| 600 | Company Server 2 – Building 2 |

## Technologies & Protocols Implemented

### Layer 2 Switching
- VLAN Configuration and Segmentation
- IEEE 802.1Q Trunking
- EtherChannel (LACP)
- Rapid PVST+ (Spanning Tree Protocol)
- Switch Port Security
- CDP (Cisco Discovery Protocol)
- LLDP (Link Layer Discovery Protocol)

### Layer 3 Switching & Routing
- Inter-VLAN Routing
- OSPF Dynamic Routing
- HSRP Gateway Redundancy

### Network Services
- Centralized DHCP Server Configuration
- Multiple DHCP Pools
- DHCP Relay using `ip helper-address`

### Network Security
- DHCP Snooping
- Access Control Lists (ACLs)
- SSH Secure Remote Management
- ACL-based SSH access restriction (only VLAN 60 is permitted to access switches through SSH)
- Switch Port Security on designated VLAN 60 PC access ports

## Key Implementations
- Designed a multi-building enterprise network with departmental VLAN segmentation.
- Configured Layer 3 switching for inter-VLAN communication.
- Implemented OSPF for dynamic routing between buildings.
- Configured HSRP for gateway redundancy.
- Implemented EtherChannel using LACP for link aggregation.
- Configured centralized DHCP services with multiple DHCP pools.
- Implemented DHCP Relay for communication with centralized DHCP servers.
- Enabled DHCP Snooping to protect against rogue DHCP servers.
- Configured Rapid PVST+ to prevent Layer 2 switching loops.
- Implemented Switch Port Security on designated access ports.
- Configured SSH for secure remote switch management.
- Applied ACLs to restrict SSH access exclusively to VLAN 60.
- Used CDP and LLDP for network device neighbor discovery and topology identification.

## Tools Used
- Cisco Packet Tracer
- Cisco IOS Command-Line Interface (CLI)

## Project Files
- Complete Network Topology Diagram
- Cisco Packet Tracer Project File (.pkt)
- Multilayer Switch Configurations
- Verification Screenshots

## Learning Outcomes
Gained practical hands-on experience in enterprise network design, VLAN segmentation, Layer 2 and Layer 3 switching, dynamic routing, gateway redundancy, DHCP services, network discovery protocols, secure remote management, and network security.

---

**Project Type:** Enterprise Networking Lab  
**Platform:** Cisco Packet Tracer  
**Status:** Completed
