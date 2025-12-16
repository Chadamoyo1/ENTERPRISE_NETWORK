
# Windows server and VirtualBox Setup
## Step 1. Download Windows Server 2022 ISO (Evaluation Version – Free for 180 days)
* Get it from Microsoft’s official site:
* Search for → “Windows Server 2022 Evaluation ISO download”
* Download Windows Server 2022 ISO.

## Step 2. Install Oracle VirtualBox 
* Search → “VirtualBox download”
* Install the latest version.
* Also download VirtualBox Extension Pack
* Inside Virtual Box go to Extensions  install to install the virtualbox extension pack.
## Step 3. Create a New Virtual Machine in VirtualBox
1.	Open VirtualBox.
2.	Click New.
3.	Name: Windows Server 2022
4.	Type: Microsoft Windows
5.	Version: Windows 2019 (64-bit)

**(No Windows Server 2022 preset — 2019 works perfectly.)**
* Click Next.

## Step 4. Assign Memory (RAM)
Choose:
* 4096 MB (4GB) minimum
* 8192 MB (8GB) recommended if your host PC has enough
* Click Next.

## Step 5. Create the Virtual Hard Disk
Choose:
* Create a virtual hard disk now → Next
* VDI (VirtualBox Disk Image) → Next
** Dynamically allocated → Next **
** Size: 60 GB (minimum 40 GB)**
Create.

## Step 6. Attach the Windows Server 2022 ISO
1.	Select the VM → click Settings → Storage.
2.	Under Controller: IDE, click Empty.
3.	On the right side, click the CD icon → Choose a disk file.
4.	Select your Windows Server 2022 ISO.

**Click OK.**

## Step 7. Start the VM and Install Windows Server
### 1. Click Start.
### 2.	Boot from ISO.
### 3.	Choose:
* Language
* Time and currency format
* Keyboard input method
### 4.	Click Install Now.
### 5.	When asked for edition, choose:
* 👉 Windows Server 2022 Standard (Desktop Experience)
* (Important: Includes GUI. The Standard Core version has no graphical interface.)
### 6.	Choose Custom installation.
### 7.	Select the disk → Next.
Installation begins.
## Step 8. Create the Administrator Password
* After installation, reboot.
* Enter a strong Administrator password, e.g.:
*P@ssw0rd123!*
