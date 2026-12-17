# Hybrid-Cloud-Network-Architecture-Cisco-Packet-Tracer
Enterprise Hybrid Cloud Network Architecture in Cisco Packet Tracer featuring Site-to-Site IPsec VPN, eBGP routing, Cloud VPC subnet segmentation (VLANs), and Extended ACL security.


🌐 Hybrid Cloud Network Architecture (On-Premises to Cloud VPC)




📌 Project Overview

This project simulates a real-world Enterprise Hybrid Cloud Network Architecture built in Cisco Packet Tracer. It demonstrates how an on-premises corporate office securely connects to a cloud environment (simulating an AWS VPC) over an untrusted public ISP network using Site-to-Site IPsec VPN and eBGP dynamic routing.

🏗️ Network Architecture & Topology

(Tip: Upload your topology screenshot to your repository as topology.png so it displays automatically below)

Key Components:

1. On-Premises Corporate LAN (AS 65001):
	• Devices: Office-R1 (Customer Gateway), Office-SW1, PC 1, PC 2.
	• Subnet: 192.168.10.0/24
2. Public Internet Simulation:
	• Device: ISP-Router connecting On-Premises (200.1.1.0/30) and Cloud (200.2.2.0/30).
3. Simulated Cloud VPC (AS 65002):
	• Devices: Cloud-VPC-R1 (Virtual Private Gateway), Cloud-SW1.
	• Public Subnet (VLAN 10): 10.0.1.0/24 — Hosts the Web-Server (10.0.1.10).
	• Private Subnet (VLAN 20): 10.0.2.0/24 — Hosts the DB-Server (10.0.2.10).

⚙️ Core Technologies Implemented


Feature	Packet Tracer Implementation	Cloud Equivalent (AWS)
Encrypted Tunnel
	Site-to-Site IPsec VPN (ISAKMP Phase 1 & IPsec Phase 2)	AWS Site-to-Site VPN
Dynamic Routing
	eBGP (AS 65001 ↔ AS 65002 with ebgp-multihop)	Dynamic Routing over VPN / Direct Connect
Network Segmentation
	802.1Q VLANs & Router-on-a-Stick (VLAN 10 & VLAN 20)	VPC Public & Private Subnets
Access Control
	Extended ACLs restricting traffic to DB-Server	Security Groups & Network ACLs (NACLs)


📊 IP Addressing Plan


Device	Interface	IP Address	Subnet Mask	Description
Office-R1
	Gig0/0	192.168.10.1	255.255.255.0	Office LAN Gateway
Office-R1
	Gig0/1	200.1.1.2	255.255.255.252	WAN Link to ISP
ISP-Router
	Gig0/0	200.1.1.1	255.255.255.252	Link to Office-R1
ISP-Router
	Gig0/1	200.2.2.1	255.255.255.252	Link to Cloud-VPC-R1
Cloud-VPC-R1
	Gig0/0	200.2.2.2	255.255.255.252	Cloud WAN Link
Cloud-VPC-R1
	Gig0/1.10	10.0.1.1	255.255.255.0	Cloud Public Subnet Gateway
Cloud-VPC-R1
	Gig0/1.20	10.0.2.1	255.255.255.0	Cloud Private Subnet Gateway
PC 1 / PC 2
	NIC	192.168.10.10 / .20	255.255.255.0	On-Premises Workstations
Web-Server
	NIC	10.0.1.10	255.255.255.0	Cloud Web Server (Public)
DB-Server
	NIC	10.0.2.10	255.255.255.0	Cloud Database Server (Private)


✅ Verification & Testing

• End-to-End Connectivity: Verified ICMP reachability from On-Premises (192.168.10.10) to Cloud Web Server (10.0.1.10) and DB Server (10.0.2.10).
• VPN Tunnel Verification: Verified QM_IDLE state via show crypto isakmp sa and encrypted packet counters (pkts encaps / pkts decaps) via show crypto ipsec sa.
• BGP Route Exchange: Verified learned cloud and on-premises routes via show ip bgp and show ip route bgp.

🚀 How to Run

1. Download the .pkt file from this repository.
2. Open it in Cisco Packet Tracer (v8.0 or higher).
3. Ensure the securityk9 license package is active on Office-R1 and Cloud-VPC-R1.
4. Open Command Prompt on PC 1 and run ping 10.0.1.10 to trigger the IPsec VPN tunnel.
