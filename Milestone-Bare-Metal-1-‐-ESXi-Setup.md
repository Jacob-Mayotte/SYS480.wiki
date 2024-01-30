Welcome to the SYS480 wiki!

Goal of the assignment: 

#### 💡You have been assigned your own physical server, located in a fully functional but tiny data center in Joyce. You will be assigned either the odd or even rack depending on your section.  Your job will be to access and install ESXi 8x on this server and deploy basic services such as networking, firewall and a management virtual machine.
---
### Install Steps: 

1. Connected to the IPMI address: `192.168.7.66` via google 
2. Plugged-in USB with ESXI installed into my server (24) actual hardware here!
3. Was able to return to my server virtually: Note credentials were obtained from an email that I received. 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/8a42672e-e993-4852-b3ea-38a42b930c86)

4. Reset the server from the GUI

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/20fa2d76-a51b-4dc4-8a56-b08a0088349d)

5. Navigated to Remote Control and selected: iKVM/HTML5

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/260d1752-c9ae-4659-95b9-63a2c7b86fdf)

6. Enter the KVM shell, and select the USB, which has ESXi & Rufus installations.
7. I went through the install and let it download (f11 while the system boots up will enter the boot menu):

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/aa5141cf-541c-46c0-93c2-659717e995eb)

8. select UEFI Drive, the installer will load, scan for the largest drive available, and select, `ATA` as the drive to improve // set a password you will remember! 
9. Skipped through the error/accepted it
10. Selected install which prompted a new installation: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/ed686c31-e8cf-4269-82cc-0a5f1c6fe254)

11. Expected:  Can connect through: 192.168.7.66

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/0c01c793-a77b-4806-9e55-6325bdbf492a)

(Must set the IP's and move the ethernet cable to a new interface)

### Configuration Steps // Accessing the ESXi web interface: 
1. Reboot the machine after removing the boot media (USB), press f2 & use the credentials that were set during the install! username will be `root`
2. Meander into `Configure mgmt network`, then `network adapters`, should see: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/74392c04-c29b-4af5-a0f6-25f3779a5970)

3. De-select the `vmnic0` adapter (space bar) & select the connected adapter, `vmnic1`:

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/f4154267-4b62-4479-bc64-cad2b2f9362e)

4. Press enter (this is: ok) then press escape, then `y` to restart the network. Expected results: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/05b82e93-febc-4195-9b04-8b50a41eba79)

5. Unplug the IPMI interface if you want. 

6. Now reenter `Configure mgmt network` & `DNS config` and select the following: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/67ee9f00-8399-4b64-82e8-43b29492ea39)

7. Now reenter `Configure mgmt network` & `IPv4 Config` then set it staticly using the `ESXi address`: `192.168.7.34` this is assigned in the network assignments!

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/7fffa5e3-47e2-4aff-a577-f2aab7678356)

8. Expected results: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/044244f5-ef21-4ada-97f3-5d8a9ec0b089)

9. Navigate to the static ESXi interface now:

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/2ba4f032-1fbb-47e2-898f-70d3cd2b9471)

!!! Use the creds that we set, username: `root`
---
### Remove the IPMI interface connection & Configure any secondary datastores available
- To be honest I didn't remove the IPMI interface after hearing peers say they as well did not. I also did not see this done in any of the videos. 
- I did not have any secondary datastores available: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/7a3a109a-56c1-465a-9464-1870c018662a)

### ISOs Pulled and Database config:
- Selected datastore, then went to actions, change the name to: `datastore1-super24`

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/d44475b3-a3fb-4575-b62b-121bb8831da4)

- Note: Created a directory named: `isos`

- Okay to retrieve the ISOs is easy... depending on location: 
1. If in the lab, you can simply press upload from the ESXi interface under storage, then navigate to the following file path and select the pfSense and Xubuntu ISOs to upload: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/68ebbb3c-72de-44b9-af31-d4c4c0cbc115)

2. If you are at home, connect via viewportal to Champlain's network, then using the following [spreadsheet](https://docs.google.com/spreadsheets/d/1LIROZoFmL74pJHYBMpmEhpIG-u4ZpFchdzq_AlZ0MOU/edit#gid=1298125678) to find a Joyce PC to RDP into. 

- Username: first.last@cyber.local
- password: `You wish pal!` // No but it is cyber.local pw

FINALLY, it should look like this: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/b93cdfd1-f90f-446f-adaf-349979e00a5f)
---
# Networking Config + Creating a virtual 480-WAN: 
1. Select `Networking` on the ESXi interface, `virtual switch` --> then press: `Add a standard virtual switch`: 
- Delete the uplink, VYOS FW will deal w that as Devin said. IN OUR CASE IT IS GOING TO BE PFSENSE!
- Rename to: 480-WAN
2. Create Port Group: Under `Networking`, go to port groups and add a new port group with the following config: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/fbc44050-e553-4c91-82c2-918d30fe5413)

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/d6a66b54-c45a-4a85-a65b-1c3caeef37b2)
---
### Creating + Configuring 480-fw: 
- Via ESXi interface navigate to `Virtual Machines` then press: `Create / Register a new VM`'
- The `New Virtual Machine` wizard should populate the screen. The following is my config: 

##### Select a name and guest OS: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/e055f545-042c-40fe-a069-57fe00b1d9b2)

##### Select Storage: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/ae76939f-7145-4fbf-806b-a69eb6a3addf)

##### Customize Settings: 

- PRESS: `Add Network Adapter` once, nothing will really happen but do it, then make the following changes: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/8720c2a7-ad1e-4194-9ac6-a0f2b70c7700)

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/581d8864-4ce0-43dd-ac9e-77df42a44f0c)

Select the `pFsense ` ISO we downloaded earlier! 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/6d0bbc7e-40d8-4847-b51d-c878cd77bf6b)

##### pFSense installer: 
- Start our new VM we just made and let it boot. Go through the pfSense installer, select UFS, then entire disk, and lastly select finish, then reboot the machine
- No to vlans. 
- Make the interfaces the following w/ addresses: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/8532a297-c5cd-4373-966f-514602030084)

- We will finish this later once xubuntu mgmt is configured because the web version of pFsense is amazing! 
---
### Creating + Configuring 480-WAN xubuntu VM: 

- Via ESXi interface navigate to `Virtual Machines` then press: `Create / Register a new VM`'
- The `New Virtual Machine` wizard should populate the screen. The following is my config: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/358bb0d0-ffa8-4a99-bf1a-1e25c0fdf618)

- Select thin provision! 

##### xubuntu Install: 
- For this install, I just did the minimal version. I erased the disk then installed + created a account. 
- Once on the computer I navigated to canvas and ran a `wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh` the xubuntu [Script](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh) that was provided - to run the script navigate to its location and: `./filename`
- Before running the script though navigate to the web version of pFsense: `https://10.0.17.2/`
- Go through the setup wizard, ideally your config will look something like this: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/b34c80aa-a3ab-4255-afe1-675eff7d9708)

---
Note! This script does download remote chrome desktop. Once the computer is configured set this up.
---
- I then shut the machine down and changed the adapter to 480-WAN if it is not on this adapter already

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/6debff18-028b-4825-b659-ca923c44af65)

- Once I started the VM I changed the hostname: `hostnamectl set-hostname xubuntu-mgmt`

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/49ea43f9-e8ad-4b1f-8fca-5623046ad9f9)

- Then I edited the wired connection: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/56a09b9f-b084-4566-9a25-61f97ad268a9)

- Note the search domain is what you set it on your fw.  
--- 
### Deliverables: 
- Tracepath: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/690ba9c5-2129-4281-8180-9e31f099a34d)

- IP Config: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/8b8e3dbf-57cb-43a7-9821-e02313eef322)

- Successful browse to champlain: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/ce0950dd-6ab4-4588-9c96-3747c3fb332a)
