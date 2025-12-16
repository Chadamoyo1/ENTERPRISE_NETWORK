# Packet Tracer Limitations
Packet Tracer is powerful for learning, but it has several limitations to be aware of:
### ASA Firewall Limitations
* Some ASA features are not supported (e.g., modern NAT syntax)
* Only legacy NAT commands work
* No ASA IPS/IDS features

* Certain VPN features are simulated only
## Router & Switch Limitations
* Limited support for advanced routing (e.g., BGP incomplete)
* No real Layer 3 switching performance
* Some commands are missing or simplified
## PT Cloud Limitations
* Only works with Ethernet adapters (Wi-Fi support is simulated; real bridging may fail on some OS)
* No Layer 2 transparency; no trunking through PT Cloud
* Connectivity depends heavily on OS network drivers
## Virtual Machine Connectivity Limitations
* VirtualBox Bridged mode may fail on some wireless adapters
* DHCP relay between real and simulated networks may not work properly