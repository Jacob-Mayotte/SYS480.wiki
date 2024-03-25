### 💡In this module, we will be deploying 5 linux servers directly to a DHCP enabled BlueX LAN:
(3 Rocky Linux and 2 Ubuntu).  Network configuration on FW-Blue1 will be adjusted similarly to the way we provision vyos.  We will then adjust the networking configuration on 5 linux hosts.

For Part 1, make sure to complete:

#### Milestone 7.1 - Create a Rocky Linux Base VM

1. Retrieved ISO from: [Rocky Linux ](https://dl.rockylinux.org/vault/rocky/9.1/isos/x86_64/) THE FOURTH ONE DOWN! 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/595babff-0280-4bf8-ace0-bc266e2f8527)

2. Add the ISO to our ISO folder in ESXI datastore1: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/938cfa71-7100-4086-ba6a-19379f5a0417)

^ Tis uploading!

3. Once  ISO uploaded to Datastore1 we can create a new VM: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/74edd422-2dc6-407b-adc1-aaee38d0ca62)

- Name: `Rocky.base`

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/5b3b294a-31ca-4de5-b075-16467b83f6b9)

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/e7f9ea06-2b36-44c7-b1eb-2b9f20ab56d3)

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/538d2005-1989-487f-aff7-a7620cc64454)

4. Create the VM - go through install wizard: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/aad33354-0679-4d64-ba5f-1326c3596efa)

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/42e5935c-645f-4150-a7db-679c45ece1c7)

5. Configure the new rocky.base VM: 

- login to root and add named admin user to wheel group: `usermod -aG wheel Jacob`
- Switch to named user and install `sudo yum install wget`
- Retrieve the provided script w/ wget: `sudo wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh`
- Now switch to root: `sudo su`
- Execute: `/bin/bash rhel-sealer.sh` this will run the script we just received. 


#### Milestone 7.2 :

Set static route on 480-FW to route traffic to the blue-lan (10.0.5.0.24)
Create and run an ansible playbook to set up a DHCP server on fw-blue1 to provide DHCP addresses for the Blue LAN (10.0.5.0/24)
Use your 480-utils to launch 3 Rocky VM linked clones from your base VM that acquire DHCP address from your fw-blue1

