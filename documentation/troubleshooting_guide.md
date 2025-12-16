# Troubleshooting Guide
---
### Packet Tracer to VirtualBox Not Communicating
* Ensure VirtualBox NIC = Bridged
* Check firewall on host computer
* Test ICMP both directions
* Ensure ASA outside ACL permits packets
---
### Client Cannot Join Domain
#### Check:
* DNS points to AD server
* AD Server reachable via ping
* Time synchronization within 5 minutes
---
### DHCP Issues
* Only one DHCP server must serve a VLAN
* Check DHCP relay if needed
---
### GPO Not Applying
* DNS misconfiguration
* Client in wrong OU
* Policies not replicated (if multiple DCs)
* Use gpresult /h result.html
---
