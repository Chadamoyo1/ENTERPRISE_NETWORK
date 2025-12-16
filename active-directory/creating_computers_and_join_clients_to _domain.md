# Creating Computers and join clients to domain

## Create sample Computers for each department under the Computers OU. 
* Open Active Directory Users and Computers 
* Select domain (mydomain.local) 
* Click  HR OU
* Right click on Computers OU 
* Select New 
* Select Computer
•	Type in the computer name.
•	Leave User or Group as default (Domain Admins)


Since we are unable to test our GPOs using packet tracer computers, create at least two Windows client machines (VMs recommended) with network connectivity to the DC.

### Configure the client machine’s network & hostname

On the client VM (before joining domain):
#### Set the computer name to match the AD computer account (HR-001):
* Settings → System → About → Rename this PC 
#### Set IP configuration so that DNS points to the AD server:
* IP: Within range of DC network (e.g. 192.168.43.100)
* DNS primary: IP_of_DC (e.g. 192.168.43.50).
#### Confirm name resolution:
•	nslookup mydomain.local
•	ping mydomain.local
#### Join the client to the domain
* Settings → System → About → Join a domain (or Control Panel → System → Change settings).

* Enter domain mydomain.local; provide domain admin credentials when prompted.
* *After join, restart the client.*

