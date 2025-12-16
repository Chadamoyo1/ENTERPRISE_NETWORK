
# Creating securiry groups and mapping share drives

## Create Security Groups for each department’s Users OU

Create security groups (Global Security Groups) in Active Directory and add users so you can later assign shared folder permissions and map drives via GPO.


* Open Active Directory Users and Computers 
* Navigate to the OU where you want to store the group ,e.g. HR
* Right-click Users OU
* Select New → Group.
* Enter:
•	Group name: e.g., HR Users
•	Group scope: Global
•	Group type: Security
* Then click OK.

### Add Users to Their Respective Groups
* Open Active Directory Users and Computers
* Go to the group you created → double-click it 
* Under Members tab,Select Add.
•	Type the usernames → click Check Names.
•	Then Click OK.
### Create a shared folder and assign appropriate share and NTFS permissions
On a file server, create a folder
* Right-click → Properties → Sharing → Advanced Sharing
* Tick “Share this folder”
* Give a name to the share
#### Give the group appropriate share permissions
* Click on share permissions
* nder Groups/users remove everyone and click add
* Type the Group name (Security group you created for HR users) → click Check Names
* Then click OK
#### Then set NTFS permissions (the real control)
* Depending on your situation, choose to allow or deny full control, change and read permissions for this group  
* Click Apply , then OK. 

* *Take note the Network Path (\\WINDOWSSERVER22\HR Share) under Settings -->Sharing tab.*


## Map drives using GPO

* Select Tools
* Select Group Policy Management
* Click Forest: mydomain.local
* Select domains
* Click mydomain.local
* Click HR
* Click Users 
* Right Click on the GPO and select Edit
*  User Configuration → Preferences → Windows Settings → Right click Drive Maps 
* Select →  Mapped Drive
and fill in the following:

** Action:               Update
** Location:           \\WINDOWSSERVER22\HR Share
**Drive Letter:         D:


