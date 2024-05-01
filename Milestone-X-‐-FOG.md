### Note: This is an older lab we are bringing back this time around that used to be implemented after Milestone 4. Since we finished with a strong pace, I’m bringing this lab back towards the end to ease the landing towards the end. This should be pretty easy for you compared to recent labs, and also only has pre-req of Milestone 4. 

### Prep: 

1. Download minimum rocky 8 linux iso: https://rockylinux.org/download/ 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/4655b0ca-95bd-47b8-bef8-f32d97d38dcb)

Once downloaded upload the file to our datastore via ESXi

2. Create a new VM, 2 CPU, 2GB RAM, and add a 2nd hard disk drive in the VM options *(this disk is important for this milestone!): 


![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/99d0a548-d07f-44e6-b00a-eef721f9813e)

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/62f65027-10e9-4183-9a84-4bebb1407444)

3. Install OpenSSH Server, disable IPv6

[Source](https://www.linuxcapable.com/how-to-install-ssh-on-rocky-linux/)

Commands run on rocky8 VM: 

```
sudo dnf upgrade --refresh
rpm -qa | grep openssh-server
sudo dnf install openssh-server
sudo systemctl enable sshd
sudo systemctl start sshd
sudo systemctl status sshd
```


4. Power down, detach ISO, snapshot for FOG Base

5. Using your PowerCLI scripts and TechJournal you built for Milestones 4.2 & 4.3, create a new linked clone from your Rocky Base and name it “FOG”


### Fog Installation Tasks

1. create a fog sudo user:

2. name the host (fog):

3. static IP of 10.0.17.5 (can use another if this is taken in your environment):

4. Add A and PTR records for your fog server:

5. Configure the second disk (see demo):

6. Adjust SELinux - permissive or off, and allow FOG needed services through firewall:

7. Install FOG (this may take some time, fog installer is slow, be patient!):


#### Image Capture Tasks: 
```
*From ~3m - Xm of the video, Devin will overview some PowerCLI basics, we’ve already done this so you can skip around as needed after the first 3 minutes
*~18:25m in the video, Devin powers off too early when capturing, don’t make this mistake if you’re following step-by-step!
*At the end, Devin notes that we will do this with another OS (other than xubuntu), that’s not the case, do this lab with xubuntu as the capture target and deployed OS.
```

1. Configure options 66 & 67 for DHCP on your DC1 (not your Blue DC, remember this was originally done before any of the Blue network was created)
2. From your xubuntu base image, Create a linked image of xubuntu-base called xubuntu-capture-target
3. Deploy your image to xubuntu-deploy

#### Deliverables 1-3
