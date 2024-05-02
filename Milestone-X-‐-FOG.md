### Note: This is an older lab we are bringing back this time around that used to be implemented after Milestone 4. Since we finished with a strong pace, I’m bringing this lab back towards the end to ease the landing towards the end. This should be pretty easy for you compared to recent labs, and also only has pre-req of Milestone 4. 

### Prep: 

1. Download minimum rocky 8 linux iso: https://rockylinux.org/download/ 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/4655b0ca-95bd-47b8-bef8-f32d97d38dcb)

Once downloaded upload the file to our datastore via ESXi

2. Create a new VM, 2 CPU, 2GB RAM, and add a 2nd hard disk drive in the VM options *(this disk is important for this milestone!): 


![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/99d0a548-d07f-44e6-b00a-eef721f9813e)

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/62f65027-10e9-4183-9a84-4bebb1407444)

When you finally boot up activate the connection in `nmtui`: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/254b27b7-bf11-438f-ae0b-a855c96c9bab)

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

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/2c13c033-8ea3-44f3-bebf-c3bcb64cb19e)

4. Power down, detach ISO, snapshot for FOG Base

- Use edit settings to detach the ISO 
- SNapshot named Base: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/47786907-9a0f-43d6-9663-a4ba87a35573)

5. Using your PowerCLI scripts and TechJournal you built for Milestones 4.2 & 4.3, create a new linked clone from your Rocky Base and name it “FOG”

Use your ./480driver script or the /.linkedcloner.ps1 script to complete this step, name it `FOG`

### Fog Installation Tasks

1. create a fog sudo user:

```
sudo useradd fog
sudo passed fog 
sudo usermod -aG wheel fog
su - fog
```
2. name the host (fog):

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/32368820-e850-46ef-892d-6c53837e3cc7)

3. static IP of 10.0.17.5 (can use another if this is taken in your environment):

- Use `nmtui` to set the network address on FOG: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/102df9d4-5b9b-415c-a513-7bd1b2b279bd)

4. Add A and PTR records for your fog server:

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/7ceffb5e-1a3d-4319-88de-8484b1d9bed3)

5. Configure the second disk (see demo):

Cmds from Devin: 
```
fdisk /dev/sdb
fdisk -l
mkfs.ext4 /dev/sdb1
```
- add this line the /etc/fstab file: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/d2607bc2-39d9-4c2c-aab5-2ff0c78b1e6d)

- `mount -a`

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/6acf4b72-e4f2-495c-80c2-b108019e455c)

-- 

- Install git: `sudo yum install git`

- Pull FOG github: sudo git clone https://github.com/FOGproject/fogproject.git

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/c1f417e3-55a6-4f2a-8004-0f8d5c4aeb4c)

```
6. Adjust SELinux - permissive or off, and allow FOG needed services through firewall:
7. Install FOG (this may take some time, fog installer is slow, be patient!):
```
- Two steps above are completed by watching/running the fog installer, watch devy dogs video!

#### Image Capture Tasks: 
```
*From ~3m - Xm of the video, Devin will overview some PowerCLI basics, we’ve already done this so you can skip around as needed after the first 3 minutes
*~18:25m in the video, Devin powers off too early when capturing, don’t make this mistake if you’re following step-by-step!
*At the end, Devin notes that we will do this with another OS (other than xubuntu), that’s not the case, do this lab with xubuntu as the capture target and deployed OS.
```

1. Configure options 66 & 67 for DHCP on your DC1 (not your Blue DC, remember this was originally done before any of the Blue network was created)

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/af1bf868-2dc4-4d2c-ad07-344df0538f3e)
- on dc1 not blue-dc

2. From your xubuntu base image, Create a linked image of xubuntu-base called xubuntu-capture-target

Use xubuntu mgmt and the linked cloner script 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/1577b2db-582f-4301-abb0-aca641e802e8)

Firmware settings: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/fd943c98-373b-4891-bfaf-44a487afa5be)

3. Deploy your image to xubuntu-deploy

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/a805bf76-1d4a-4643-a7f6-2248daf1c870)


![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/5d36e606-96b8-404e-bf0e-1ddbdf6b4a32)

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/843b3f32-e8b1-4a8c-ad71-cb61df469b9d)

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/dba71d08-d6af-4044-adfc-dd040aae8529)

Once we create the task renboot the capture target and it should start capturing the image of the VM. 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/3cf0733f-5fe7-459d-b8a1-062e24997285)

- Vm was captured! 

#### Deliverables 1-3
