
# Computer and User GPOs
## Create Computers GPOs

* Go to Tools
* Select Group Policy Management 
* Click Forest: mydomain.local
* Click domains
* Select mydomain.local
* Select HR
* Right Click Computers
Select  create a GPO in this domain, and Link it here... and give a name
* Then Right click on the GPO you just created and click Edit

### Samples GPOs for HR Computers
* Tighter firewall Policy
* Allow RDP only inward
* Block USB storage
* Disallow software installation
* Disable guest account

### Sample GPOs for IT Support Computers
* Allow Remote Desktop
* Allow PowerShell
* Allow Command Prompt
* Allow Computer management
* Allow Event Viewer
* Allow MMC Controls 
* Allow Registry editor
* Allow Installing drivers
* Firewall rules permitting remote admin
### Sample GPOs for Staff Computers
•	Enable firewall
•	Allow RDP only inward
•	Block USB storage
•	Disallow software installation
•	Disable guest account


## Create User GPOs
* Go to Tools
* Select Group Policy Management 
* Click Forest: mydomain.local
* Click domains
* Select mydomain.local
* Select HR
* Right Click Users
Select  create a GPO in this domain, and Link it here... and give a name
* Then Right click on the GPO you just created and click Edit

### Samples GPOs for HR Users
* Deny access to control panel
* Restrict Registry editor
*  Map HR-Only shared drives

### Samples GPOs for IT Support Users
* Unrestricted Control panel
* Local Administrator rights
* Unrestricted Device manager

### Samples GPOs for Staff Users
* Hide Control Panel
* Restrict Registry tools
* Prevent PowerShell and CMD access
* Remove admin tools menu
* Restrict software installation
* Map shared drives

