**### Welcome to the ccnp-encor wiki! Notes on the first module will be focused on Enterprise Architecture. **

Three-Tier Architecture  - a network topology divided into the Access, Distribution, and Core layers.

Hybrid Topology - When a network topology contains elements of multiple topology types (star, partial mesh, full mesh, bus).

When you have a single building, you will consolidate those distribution and core layers into a COLLAPSED CORE ARCHITECTURE, that makes Two-Tier Architecture.

When you work in the Data Center, you will often see Spine-Leaf design. Those leaf switches might connect to the servers. Redundancy will be used. Each server will connect to more than one of the leaf switches.

TOR Switch (Top-of-Rack) is used to interconnect all switches within that rack, which is also called a spine switch. LOGICALLY, ONE SWITCH.

On-premise - all equipment, HVAC, power, and operations in the same location, which is managed by the internal company. 

Cloud Provider - All equipment, HVAC, and power are operated by cloud providers like Amazon, Microsoft, Google and the company can operate on their equipment without have to worry about the additional costs.

Migration from on-premise to cloud, the company can send their data securely over the UNTRUSTED Internet if they use Virtual Private Network (VPN) tunnels or set up a private WAN like MPLS or Metro Ethernet.

Benefits of using the cloud service providers: No physical hardware maintenance, pay for resource usage.
Benefits of using the on-premise design: Easier to meet compliance requirements, and maintain a good user experience.

The 5 Nines of Availability = 99.999% Uptime

Fault Tolerance - The ability of a device to continue operation if one of its components fails.

Server using NIC Teaming will have multiple network interface cards connected to the switch for redundancy.
Switch using Port Aggregation (Etherchannel/Port Channel) will have multiple network links connected to the switch for redundancy.

Full Backups - Back up all data. 
Differential Backups - Back up changes since the last full backup. Restore full backup first then restore overlay differential backup. 
Incremental Backups - Back up all changes since the last full, differential, or incremental backup. Restore all back ups (full, diff, increm)
Snapshot Backups - Back up the entire server, including state information (Virtual Machine). Restore requires an entire snapshot to restore.

Redundant Design regarding disaster recovery
- Cold Site: Power, HVAC, Floor Space
- Warm Site: Power, HVAC, Floor Space, Server Hardware/Equipment
- Hot Site: Power HVAC, Floor Space, Server Hardware/Equipment, SYNCHRONIZED data

Service Level Agreement (SLA) - The promise you make to your users about how long a system will be down in the event of a disaster.

Metric:
 - Recovery Time Objective (RTO): The maximum amount of time a system will be offline after a disaster.
 - Recovery Point Objective (RPO): The maximum amount of data that can be lost due to a disaster.
 - Mean Time Between Failures (MTBF): The average amount of time before a product fails.
 - Mean Time To Repair (MTTR): The average amount of time required to repair a failed product.

First Hop Redundancy Protocols
- Hot Standby Router Protocol (HSRP) [Cisco Proprietary Protocol] (Active/Standby) - Virtual IP, R1, R2 different IPs
- Virtual Router Redundancy Protocol (VRRP) [Non-Cisco Proprietary Protocol] (Master/Backup) - Virtual IP can be the same as R1 or R2
- Global Load Balancing Protocol (GLBP) using Active Virtual Gateway (AVG)
     - AVG: responds to ARP queries asking for the MAC Address of a default gateway
     - AVF (Active Virtual Forwarder): Forwards traffic off of the local subnet
     - You can only have up to 4 Routers using GLBP
     - Load Balancing: Robin-Round (Default), Host-Dependent, Weighted (60/40)

**## The exam only covers the configuration of HSRP and VRRP, not GLBP. But if you go after the CCIE Enterprise Infrastructure Lab, you will need to know GLBP configuration.**

Stateful Switch Over (SSO) - sync in configuration and state information with another route processor (backup).
Nonstop Forwarding (NSF) - makes the routing information maintained by Cisco Express Forwarding (CEF) available to the backup route processor.
Conjuncted using SSO and NSF will instantly keep the neighborship without dropping the packet or resetting the neighborship.

Wireless LAN 
 - Autonomous AP
 - Lightweight AP
     - Lightweight Access Point Protocol (LWAPP)
     - A protocol between the lightweight AP and the Wireless LAN Controller (WLC)
 - Control and Provisioning of Wireless Access Points (CAPWAP)