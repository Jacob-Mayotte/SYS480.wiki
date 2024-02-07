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

- `wget https://tinyurl.com/480sysprep -OutFile windows-prep.ps1`

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/cbf2a6f5-2f73-4b19-bdd6-b0a9077b8da4)

- `notepad .\windows-prep.ps1` // opens up the file so we can (un)comment out the following lines: 

- Commented: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/a8b87019-7b6a-4492-9279-56419baa3bb3)


- Uncommented: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/00f4ce48-c870-4112-80e9-9dcb376b754f)

Now save that file! As the lab states: `You’ll have to unblock the file and change execution policy to be able to run!` So we must do this with the following: 
- `Unblock-File .\windows-prep.ps1`
- `Set-ExecutionPolicy RemoteSigned`

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/bf4e8c5d-1eda-4543-a625-2301efba7234)

- Now run it with: `.\windows-prep.ps1` // set password when prompted! 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/a5c35734-e406-425f-9685-81d497b81982)

- Note! Sysprep is going to come back and say: Hey! Another copy of me if already running, that's fine, just reboot the machine! 
- Once the machine is fully restarted we can go back to our script and copy the following line: `` and run it in admin powershell: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/d89e7dce-f3f2-4964-b2bf-1637eeec50a4)

- The machine si going to shut itself off, when its completely off return to ESXI and go to the dc1 VMs settings to remove the ISO file from CD slot & set the network adapter to: `480-WAN`, save it: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/4a18fd30-3ae3-4a14-95d7-7e023f8e042b)

- Now go back into the VM to take a snapshot / Just name the snapshot Base since we will be using this later in the semester: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/767accee-a27f-42e9-98a8-795025158a9b)
---
#### Network the machine:
 
As stated in the lab: 
```
Using your new baseline (make sure you have that Base snapshot), start it up and
Add the Administrative user password // This will prompt at the start of the VM
Change the segment to 480-WAN give it an ip of 10.0.17.4/24 and a hostname of dc1, you will want DNS and Gateway pointing to vyos: 10.0.17.2 initially
Do remember to rename the computer before installing the forest if you didn't set it already. // just enter settings and rename the PC to `dc1-jacob`
```
Network Configuration:

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/4602b37c-b0fa-4367-a576-776f0a14c05a)

- Once these steps are finished reboot the VM! We can proceed to: 

```
Complete configuration using powershell/ssh from xubuntu-wan as deployer
Document all commands in your tech journal!
install adds (yourname.local)
install dns
create A and PTR entries for 
vcenter.yourname.local at 10.0.17.3
480-fw as 10.0.17.2
xubuntu-wan at 10.0.17.100
dc1 (just PTR needs to be added) at 10.0.17.4
```

- `ssh deployer@10.0.17.4`

Okay now on ubuntu mgmt I created the following script using this [source](https://malwaremily.medium.com/install-ad-ds-dns-and-dhcp-using-powershell-on-windows-server-2016-ac331e5988a7) & [source](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-) & [scourse](https://learn.microsoft.com/en-us/powershell/module/addsdeployment/install-addsforest?view=windowsserver2022-ps)

Script Name: `script1-milestone2AD.ps1`

Script: 

```
# Install Active Directory Domain Services (ADDS)
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "jacob.local"
# NOTE: It will reboot automatically after this part

# Create and add admin user to Domain Admins group
New-ADUser -Name "jacob-adm" -AccountPassword (Read-Host -Prompt 'Enter a Password for the admin user' -AsSecureString) -Passwordneverexpires $true -Enabled $true
Add-ADGroupMember -Identity "Domain Admins" -Members "jacob-adm"

# Install DNS windows featurwe 
Install-WindowsFeature DNS

# Configure DNS
Add-DnsServerPrimaryZone -NetworkID "10.0.17.0/24" -ZoneFile "10.0.17.4.in-addr.arpa.dns"

# Create A and PTR records
Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "jacob.local" -IPv4Address "10.0.17.3"
Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "jacob.local" -IPv4Address "10.0.17.2"
Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "jacob.local" -IPv4Address "10.0.17.100"
Add-DnsServerResourceRecordPtr -Name "100" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "xubuntu-wan.jacob.local"
Add-DnsServerResourceRecordPtr -Name "4" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "dc1-jacob.jacob.local"
Add-DnsServerResourceRecordPtr -Name "3" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "vcenter.jacob.local"
Add-DnsServerResourceRecordPtr -Name "2" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "480-fw.jacob.local"

# Display completion message
Write-Host "DNS configuration completed successfully."
```

I used scp to get the file over from xubuntu to the windows server: `scp /home/jacob/Downloads/script1-milestone2AD.ps1 deployer@10.0.17.4:/C:/Users/deployer/Desktop` [Source](https://stackoverflow.com/questions/10235778/scp-from-linux-to-windows)

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/49136fc0-c92e-4756-b1e2-b4e286b11e50)

Now I ran the file: `.\script1-milestone2AD` // was promoted for safe mode admin password, then asked if this was okay pressed yes, went through the install! You may encounter some errors, I did with the admin user add. To double check what worked and what did not I used the Server manager GUI, and DNS tool. I then just added a new admin user then added it the domain named admin group. My pointers did show up!
---
Now we can move onto enabling remote desktop via powershell [source](https://pureinfotech.com/enable-remote-desktop-powershell-windows-10/)// to do this I leveraged Remmina, a tool introduced to me last semester in eth: 

First, run the following in dc1 in ps: 
- `Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0`
- `Enable-NetFirewallRule -DisplayGroup "Remote Desktop"`

Then on xubuuntu management I ran: `sudo snap install remmina` // when you initially open remmina form the GUI you will receive an error, just copy the commands provided and run them. Remmina now functions! 

Connection: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/f2b1b11b-7213-4a05-830e-56ab36d5f81e)

---
### Install DHCP!: Used the following resources: [Source](https://malwaremily.medium.com/install-ad-ds-dns-and-dhcp-using-powershell-on-windows-server-2016-ac331e5988a7) & [Source](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-deploy-wps)


- `Install-WindowsFeature DHCP -IncludeManagementTools`
- `netsh dhcp add securitygroups`
- `Restart-Service dhcpserver` // will say warning but should pass through!
- `Add-DhcpServerv4Scope -Name "jacob.local" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active` // adds dhcp server scope
- `Set-DhcpServerv4Scope -ScopeId 10.0.17.0 -LeaseDuration 1.00:00:00` // sets dhcp lease
- `Set-DhcpServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain "jacob.local" -DnsServer 10.0.17.4 -Router 10.0.17.2` // Sets option vals
- `Add-DhcpServerInDC -DnsName "jacob.local" -IpAddress 10.0.17.4` // sets DC
- Now just go to xubuntu mgmt and make sure the adapter is 480-wan. PLEASE NOTE! I COULD NOT RESOLVE `nslookup 480-fw.jacob.local` at first!!! Slammed my head for awhile. Delete the network config entirely. Disconnect it once or twice, the xubuntu network adapter has a tendency to get, 'sticky'
- Also had a small shcp issue: `dhclient -r` fixed this


To see if your mgmt box is domain joined: https://serverfault.com/questions/701184/find-if-linux-machine-is-domain-joined 


Testing: 
FROM xubuntu: 
- `ip a`
- `nslookup jacob.local`
- `ping -c 1 480-fw`
- `nslookup 10.0.17.3`
- `nslookup dc1-jacob`
Now SSH into the domain admin: `ssh jacob-adm@dc1(10.0.17.4)`
`whoami`
- `Get-DnsServerResourceRecord -ZoneName jacob.local -RRType A | Format-Table`
- `Get-DnsServerResourceRecord -ZoneName 17.0.10.in.arpa -RRType PTR | Format-Table`
- `Get-DhcpServerv4Scope`
Now RDP into your dc1 w domain named admin via remmina