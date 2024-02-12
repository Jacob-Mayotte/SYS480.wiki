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

