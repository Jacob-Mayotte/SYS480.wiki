ESXI address: 192.168.7.34
Use RCD for xubuntu Jacob!

### Goal of the Assignment: 💡Milestone 1 should be completed, we are going to augment our architecture further by deploying Windows Domain Controller. and vCenter.  Additionally, we will begin managing our Hypervisor from xubuntu-wan.

- Please take a snapshot of xubunutu mgmt at this point

### Upload the ISO: 
- Navigate to the x drive and add the server eval & vmcenter isos to the iso DB. 


Config of Windows Server: 
- Pulled ISO from the X:Drive and popped it into the data store

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/f86576d7-a4d8-4bd2-b6c6-acb53a794bad)

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/e4d2a379-0e0a-40b8-9764-256fba0241ee)

- Select start and select the CD-rom to start fropm since our ISO is there
- Go through install wizard, select: `Windows Server 2019 Standard (Desktop Experience)`
- Select: `Custom Windows Install (Advanced)`
- Select drive 0 and select install. Windows will now install on tbhe machine on drive 0. 
--- 
- Once the machine starts you will be prompted for a admin password = DO NOT SET A PASSWORD!!!! sysprep may open, DO NOT CLOSE IT!!!!! Instead press: CTRL + SHIFT + F3
- This will enter audit mode. Once we are in this mode change open up windows powershell via admin and enter: `sconfig`
1. Date & Time --> US EAST
2. Set Win Update
3. Search for Windows updates and install them! Do this twice! 
---
- Now since the updates are installed we can install VMware tools: 
1. Go to ESXI and right click the box like so: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/66ccad83-24a2-47ac-9600-23977a2872fa)

(Right clicked on the box and went to console then added VMRC)

2. Restart the box and navigate to file manager
3. Go to the D: drive and select `setup64` and lkewt it run. Choose typical as download type and let it install! 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/a25630ff-fdc7-4fac-90bf-4866ef1b6fcf)

4. Once the install is finished the wizard will ask if you want to restart the machine say: `yes`! 
5. Now you have VMware configured
---
1. Ran a wget to retrieve the script provided in the lab:  

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/5b1286ec-3454-47c1-bf83-133b836374a1)

`wget https://tinyurl.com/480sysprep -OutFile windows-prep.ps1`

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/cbf2a6f5-2f73-4b19-bdd6-b0a9077b8da4)

`notepad .\windows-prep.ps1` // opens up the file so we can comment out the following lines: 

Commented: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/a8b87019-7b6a-4492-9279-56419baa3bb3)


