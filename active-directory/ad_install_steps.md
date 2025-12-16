      
# Installing AD DS ,DNS and DHCP Server 

## Active Directory Domain Services + DNS
### Add AD DS Role
#### 1.	Open Server Manager
#### 2.	Click Manage → Add Roles and Features
#### 3.	Choose Role-based
#### 4.	Select your server
#### 5.	Tick:
* Active Directory Domain Services
* DNS Server
Click Next → Install.
Promote to Domain Controller

*After installation:*
1.	Click the yellow flag in Server Manager
2.	Choose Promote this server to a domain controller
3.	Select:
•	Add a new forest
•	Domain name: mydomain.local
4.	Set DSRM password
5.	Keep defaults → Install → Restart


## Install DHCP Server and Configure DHCP scopes

### Install DHCP Role
Server Manager → Add roles
1.	Enable DHCP Server
2.	Install → Complete installation → Authorize DHCP

If you face any challenges when trying to authorise DHCP, make sure you user has administrator privileges by following the steps outlined below:
* Open AD Users and Computers 
* Go to Users
* Find Domain admins and double click 
* Click members 
* Click add User: (your user name here) 
* OK  , Apply then OK.
* Logout from server.
* Log back as (your username).


