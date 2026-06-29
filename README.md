🎓 University Campus Network Design | Cisco Packet Tracer

📖 Overview

This project is a simulation of a secure and scalable "University
Campus Network" built using "Cisco Packet Tracer". The topology
consists of a "Main Campus" and a "2nd Campus" connected through
routers with an edge connection to an ISP.

The project demonstrates practical enterprise networking concepts
including VLAN segmentation, VLSM subnetting, DHCP, inter-VLAN routing
using SVIs, OSPF dynamic routing, ACLs, Port Security, and default
static routing.

------------------------------------------------------------------------

 🏗️ Network Topology

 Main Campus

-   Admin (VLAN 10)
-   Finance (VLAN 20)
-   HR (VLAN 30)
-   Business (VLAN 40)
-   Engineering (VLAN 50)
-   Arts (VLAN 60)
-   Student Labs (VLAN 70)
-   IT (VLAN 80)

 2nd Campus

-   Staff (VLAN 90)
-   Lab1 (VLAN 100)

------------------------------------------------------------------------

 🌐 IP Addressing Plan (VLSM)

  VLAN   Department     Network           Prefix
  ------ -------------- ----------------- --------
  10     Admin          192.168.100.0     /27
  20     Finance        192.168.100.32    /27
  30     HR             192.168.100.64    /27
  40     Business       192.168.100.96    /27
  50     Engineering    192.168.100.128   /27
  60     Arts           192.168.100.160   /27
  70     Student Labs   192.168.100.192   /26
  80     IT             192.168.101.0     /27
  90     Staff          192.168.101.32    /27
  100    Lab1           192.168.101.64    /26

------------------------------------------------------------------------

 🚀 Features

 ✅ VLAN Segmentation

-   Created separate VLANs for each university department.
-   Configured trunk links between switches.

 ✅ VLSM Subnetting

-   Designed an efficient IP addressing scheme using VLSM based on
    department host requirements.

 ✅ DHCP

-   Configured a centralized DHCP Server in the IT department.
-   Used **DHCP Relay (ip helper-address)** so clients in different
    VLANs automatically receive IP addresses.

 ✅ Inter-VLAN Routing

-   Configured **Switch Virtual Interfaces (SVIs)** on the Layer 3
    Switch.

 ✅ OSPF Dynamic Routing

-   Configured OSPF on both routers and the Layer 3 switch.
-   Automatically exchanged routes between both campuses.

 ✅ Default Static Routing

-   Configured default static routes to forward unknown traffic to the
    ISP router.

 ✅ Access Control Lists (ACLs)

-   Restricted **VLAN 70 (Student Labs)** from communicating with:
    -   Admin
    -   Finance
    -   HR

 ✅ Port Security

Configured Port Security in the IT department: - Sticky MAC Address -
Maximum 1 MAC Address - Shutdown Violation Mode

 ✅ Network Verification

-   Verified DHCP address assignment.
-   Verified VLAN communication.
-   Tested inter-campus connectivity using ping.
-   Verified OSPF routing tables.

------------------------------------------------------------------------

 🛠 Technologies Used

-   Cisco Packet Tracer
-   Cisco IOS CLI
-   VLAN Configuration
-   VLAN Trunking
-   VLSM (Variable Length Subnet Masking)
-   DHCP Server
-   DHCP Relay (IP Helper Address)
-   Layer 3 Switching (SVIs)
-   Inter-VLAN Routing
-   OSPF Routing Protocol
-   Static Default Routing
-   Access Control Lists (ACLs)
-   Port Security
-   IP Addressing & Subnetting
-   Network Troubleshooting

------------------------------------------------------------------------

 🎯 Skills Demonstrated

-   Enterprise Campus Network Design
-   VLAN Planning & Configuration
-   Layer 2 & Layer 3 Switching
-   VLSM Address Planning
-   DHCP & DHCP Relay
-   Inter-VLAN Routing
-   OSPF Dynamic Routing
-   Static Routing
-   ACL Configuration
-   Port Security
-   Cisco IOS Configuration
-   Network Troubleshooting

------------------------------------------------------------------------

 📌 Project Outcome

This project helped me gain practical experience in designing and
configuring a multi-campus enterprise network using Cisco technologies.
It strengthened my understanding of VLANs, routing, switching,
subnetting, DHCP, ACLs, Port Security, and enterprise network
troubleshooting.
