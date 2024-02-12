💡Milestone 1 and 2 should be completed, we are going to augment our architecture further by deploying vCenter and adding our esxi host to it.
---
### Mount the ISO: 

So this step should be straightforward according to the video but I ran into an unexpected issue, the VM would not recognize the ISO file. I THOUGHT until I met with Ryan during office hours and received assistance on running the installer through the CLI: 
- `sudo mkdir /tmp/vcsaiso` // creates
- `Sudo mount -t iso9660 /dev/cdrom /tmp/vcsaiso` // mounts the ISO9660 file system, from the "/dev/cdrom" device to the "/tmp/vcsaiso" directory.
- `ls /tmp/vcsaiso/` // should show: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/7ab39b0b-c348-49f1-8de2-e0a645ac4021)

- `./installer` // run this from the `/tmp/vcsaiso/vsca-ui-installer/lin64` directory , executes centers GUI installer: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/b7736043-cb70-4971-b0b7-01f88a604881)
---
### vCenter install: 
1. Press `Deploy vCenter Server`
2. Accept the end-user license agreement
3. Server Deployment Target: IP will be your esxi address, port: `443`, with the creds you use to log into esxi

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/e605d375-1a1e-4365-a525-b1d833ff3d60)

4. Set up vCenter Server VM: 
- Vm name: vcenter
- set your password
5. Deployment Size: 
- Keep the defaults. 
6. Datastore: 
- select what ya got, since I only have one that is what I clicked
- Enable thin disk mode
7. Configure network settings: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/4a0d9c02-10e0-404f-aca1-7eab2e264457)

8. Run the installer. 
---
### vCenter set-up: Once the deployment of the vCenter server is finished we can proceed. 
--- 
1. Press continue
2. vCenter server Config: 
- Time sync mode: Sync with the NTP servers
- NTP servers: `pool.ntp.org`
- SSH stays deactivated 
3. SSO Configuration: 
- SSO Domain: `vsphere.local`
- SSO username: default
- SSO PW: set it 
4. Configure CEIP:
- Uncheck CEIP
5. Ready to complete:

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/21d04aa5-f1c5-43c9-b68a-374d56fa615d)

RUN IT!
---
- When the installer is finished it will provide a link, something like this: `http://vcenter.jacob.local` click on it and it will bring you to the web GUI of vCenter. 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/79330256-cfd9-41a1-b6b6-8cdf9be1dba2)

- Username: administrator@vsphere.local
- PW: You set this earlier! 
---
Datacenter creation: 
1. Right click the vcenter.jacob.local tab and select create new datacenter: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/e9b6d3e0-ea0a-40cb-b9b4-09f34914285b)

2. Now right click and select add new host: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/e257ffcc-8c93-4be2-ba11-57d06850404f)

- esxi IP used here
3. Okay just like in the video leave the rest of these settings as default: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/9062d847-b4db-4c48-8d4c-864ac711ad13)

4. WooHooooo!

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/0d82206c-74cf-4d6e-92d9-e97d04585c8c)

Deliverable video: https://drive.google.com/file/d/1stOdWXr8wM0yHDxR0Kd95o90QDxTcGxR/view?usp=sharing