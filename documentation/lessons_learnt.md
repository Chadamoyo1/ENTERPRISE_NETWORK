
# Lessons learnt
## 1. Importance of Proper Network Segmentation (VLAN Design)
#### VLANs simplify management, improve security, and reduce broadcast traffic.
#### Inter-VLAN routing must be planned carefully, especially when routing traffic toward a firewall or external networks.
#### Designing VLANs at the Head Office and Branch Office teaches how enterprise networks isolate departments or services logically.

## 2. Layer 3 Switching and SVI Configuration Skills
#### Creating SVIs shows how real enterprise switches handle routing inside a LAN.
#### Understanding default gateways for VLANs becomes essential when testing DHCP and AD connectivity.
#### Shows how a Layer 3 switch offloads routing from the router and increases performance.

## 3. GRE / GRE over IPsec Tunneling Concepts
#### GRE tunnels allow routing protocols to work across a WAN.
#### IPsec adds encryption and authenticity.
#### Even though Packet Tracer has limitations, building a tunnel teaches:
* Encapsulation
* Tunnel protection
* MTU considerations
* Routing across virtual WANs

## 4. ASA Firewall Fundamentals
#### Hands-on experience with ASA interfaces, security levels, ACLs, NAT, and inspection policies.
#### Learning why NAT exemption (no-NAT) is sometimes required—especially when internal networks must appear with real IPs to an AD server.
#### Understanding how firewalls impact domain joins, DHCP relay, and DNS traffic.

## 5. Bridging Virtual and Simulated Environments
#### You learn the challenges of hybrid setups:
#### Bridging VirtualBox to a Wi-Fi adapter through Packet Tracer Cloud.
#### Packet Tracer’s limitations with real Layer 2 trunking.
#### Real NAT and virtualization behavior affecting simulated networks.
#### How latency and dropping packets affect services like AD DS and DNS.
#### This teaches practical troubleshooting, not only theoretical configuration.

## 6. Active Directory Integration in Multi-Network Environments
#### Importance of DNS for AD functionality.
#### Domain join only works if:
* DNS is correct
* Time is synchronized
* Server is reachable across the ASA firewall
#### Teaches how AD, DHCP, and VLAN routing all depend on proper communication paths.

## 7. DHCP Designs for Multi-VLAN Environments
#### Creating six DHCP scopes teaches how networks with several departments are managed.
#### You understand when to use:
* Router DHCP
* Windows DHCP
* DHCP relay (ip helper-address)
#### Testing with Cisco clients ensures scopes are correct and broadcast domains are isolated.

## 8. Group Policy Testing and Troubleshooting
#### Using Virtual Windows clients demonstrates:
#### How GPOs travel over the network
#### Why correct DNS and domain controllers are important
#### How to verify policy application using:
* gpupdate /force
* rsop.msc
* gpresult /h
#### Realistic enterprise operations such as USB blocking, security baselines, firewall rules, and mapped drives.
#### Learnt real system administration skills beyond networking.

## 9. Packet Tracer Limitations and Workarounds
#### Working with this environment reveals important constraints:
#### Not all ASA commands work (no modern NAT syntax).
#### PT Cloud does not pass VLAN tags.
#### Some encryption and GRE/IPsec features are simplified.
#### VirtualBox bridging works inconsistently on some Wi-Fi cards.
#### This teaches adaptability—choosing alternative designs or tools when a platform doesn’t support something.
## 10. Importance of End-to-End Testing
### A major lesson learnt is that configuration alone is not success—end-to-end testing is essential:
#### Test DHCP on each VLAN
#### Verify DNS resolution from clients
#### Test routing between head and branch
#### Test firewall filtering
#### Confirm AD, login speed, and GPO application
#### Test virtual client communication across real/simulated hardware
### This mirrors real enterprise troubleshooting.

## 11. Documentation and Change Tracking
### The project highlights the importance of:
#### Keeping diagrams updated
#### Documenting IP addressing, VLANs, and firewall rules
#### Creating a testing checklist
#### Saving configs for all devices
#### Version-controlling documentation (GitHub)
#### This prepares you to follow real-world IT governance and change control.

## 12. Interoperability Between Multiple Technologies
#### One of the biggest takeaways is learning how different systems interact:
#### Cisco networking
#### ASA security
#### Microsoft Windows Server
#### DHCP
#### DNS
#### VirtualBox
#### Packet Tracer cloud integration
#### Gained an understanding of enterprise architecture, not just isolated technologies.

