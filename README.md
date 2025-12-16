
# Real-Life Enterprise Network Simulation (Cisco + Firewall + Active Directory)
This project highlights Networking, Security and Active Directory integration, WAN technologies and real-life enterprise relevance.

It is a full enterprise-grade network simulation built using:
* Cisco Packet Tracer (Routers, ASA Firewall, L3 switches,L2 Switches, VLANs, OSPF)
* Virtual Box (Windows Server 2022 Active Directory Domain Services, DNS, DHCP)
* Cisco ASA Firewall - securing access between internal network (VLANs) and AD server
* VPN – GRE WAN link between Head Office and Branch Office (and theoretical GRE over IPSec) 
* SVIs - on Layer 3 switches for inter-VLAN routing
* Centralized user authentication & management - using Active Directory


## Project Overview
This project simulates a hybrid enterprise network consisting of Packet Tracer, Virtual Box, and real hardware integration. The goal is to design, configure, and test an enterprise grade environment with VLANs, inter site connectivity, OSPF routing, Active Directory services, GPO testing, DHCP, security controls, and client behavior.

## 🖥️ Lab Topology Diagram (Conceptual)gy
```
Packet Tracer VLAN network (from HO-L3 Switch) ↔ 
ASA Firewall (outside interface) ↔
Cloud PT (binds to host Wi-Fi adapter) ↔
Host Wi-Fi card (real hardware) ↔
VirtualBox (Bridged) ↔
Active Directory Server
```


This simulation represents a company with:
## 1. Head Office (HO)
### HO Layer 2 Switch
* Connecting end devices in different VLANs to the network 
### Layer 3 Switch
* Three VLANs (IT support, HR and Staff) and SVIs for Inter-vlan routing.
* DHCP Relay to AD DHCP Server
* Running OSPF
### HO Router
* Running OSPF + GRE tunnel to Branch Office
### Cisco ASA Firewall 
* between LAN and Cloud PT (WAN simulation)
### Cloud PT object
* connecting firewall to VirtualBox network
## 2. Branch Office (BO)

### Branch Layer 2 Switch
* Connecting end devices in different VLANs to the network 
### Branch Layer 3 Switch
* Configured with three VLANs (IT support, HR and Staff) and SVIs for Inter-vlan routing.
* DHCP Relay to AD DHCP Server
* Running OSPF
### Branch router
* Running OSPF + GRE tunnel to Head Office
* Access list filters for WAN traffic
## 3. WAN Infrastructure
* 10.0.0.0/30 network connecting routers
* 172.16.0.0/30 network for GRE tunnel (GRE encapsulate packets) 
* GRE over IPSec (IPsec encryption securing inter-site communication) - Theoretical 
## 4. Virtualized Active Directory Server
* AD DS
* DNS
* DHCP
* Group Policy


## Features & Skills Demonstrated
* Networking (Layer 2/3) - VLANs, trunking,  SVIs, inter-VLAN routing         
* Dynamic Routing - OSPF multi-site deployment
* Security - Cisco ASA firewall, ACLs, VPN        
* Network Management - IP addressing plan, Subnetting, DHCP scopes       
* WAN Connectivity - GRE/GRE over IPSec site-to-site tunnel         
* Virtualization - Running AD DS inside VirtualBox      
* Enterprise Services - Active Directory, DNS, DHCP, GPO                        
* Real-Life Architecture - Mimics modern enterprise WAN + directory services

      


```
## 🛠️ Repository Structure

```
enterprise-network-simulation/
│
├── README.md              
│
├── packet-tracer/
│   ├── enterprise_network.pkt       
│   ├── topology.png            
│   └── configs/
│       ├── head_office_router.txt
│       ├── branch_office_router.txt
│       ├── asa_firewall.tt
│       ├── ho_L3_switch.txt
│       └── bo_L3_switch.txt
│       ├── ho_L2_switch.txt
│       └── bo_L2_switch.txt
│
├── active-directory/
│   ├── windows server and virtualbox setup.md
│   ├── ad_install_steps.md           # AD DS + DNS + DHCP installation
│   ├── organizational unit (ou) tree.
│   ├── ad_dhcp_scopes 
│   ├── creating_sample_users.md               
│   ├── gpo_examples.md               
│   ├── security_groups_and_share_drives.md               
│   ├── creating_computers_and_join_clients_to _domain.md               
│   └── virtualbox_network_setup.md   # How AD connects to Packet Tracer cloud
│
├── security/
│   ├── gre over ipsec_configuration.md
│   ├── asa_access_control_lists.md
│   ├── firewall_design_notes.md
│
├── ip-plan/
│   ├── addressing_sheet.md        # Subnets, VLANs, router interfaces
│   └── dhcp_scopes.md
│
└── documentation/
    ├── packet_tracer_limitations_and_workarounds.md
    ├── troubleshooting_guide.md
    ├── real_world_relevance.md
    └── lessons_learned.md

---

```

## 🚀 How to Use This Repository

### 1. Clone repo

   
   bash
   git clone https://github.com/Chadamoyo1/enterprise-network-simulation.git
   

### 2. Open `.pkt` file 

* **packet_tracer/enterprise_network.pkt**.

### 3. Set up Windows server and AD in virtualbox
Follow the instructions in active-directory/*


### 4 Test:

   * Ping across VLANs
   * Ping head office ↔ branch
   * Join client PCs to Active Directory domain
   * Verify firewall secure access
   * Check IPsec status

```
---

## 📄 License

MIT License — free to use for learning and personal portfolio projects.

---

## 🙌 Contributions

Pull requests and enhancements are welcome.


