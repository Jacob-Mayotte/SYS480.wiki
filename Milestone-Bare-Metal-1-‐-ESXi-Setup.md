Welcome to the SYS480 wiki!

Goal of the assignment: 

💡You have been assigned your own physical server, located in a fully functional but tiny data center in Joyce. You will be assigned either the odd or even rack depending on your section.  Your job will be to access and install ESXi 8x on this server and deploy basic services such as networking, firewall and a management virtual machine.
---
Steps Taken: 

1. Connected to the IPMI address: `192.168.7.66` via google 
2. Plugged in USB with ESXI installed into my server (24)
3. Was able to reutrn to my server virtually: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/8a42672e-e993-4852-b3ea-38a42b930c86)

4. Reset the server from the GUI

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/20fa2d76-a51b-4dc4-8a56-b08a0088349d)

5. Navigated to Remote Control and selected: iKVM/HTML5

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/260d1752-c9ae-4659-95b9-63a2c7b86fdf)

6. Once I entered KVM shell I was able to select the USB as my installer, which prompted the ESXI installation
7. I went through the install and let it download:

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/aa5141cf-541c-46c0-93c2-659717e995eb)

8. Selected, `ATA` as the drive to improve
9. Skipped through the error/accepted it
10. Selected intstall which prompted a new installation: 
![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/ed686c31-e8cf-4269-82cc-0a5f1c6fe254)

11. Install finished with ESXI . Can connect through: 192.168.7.66