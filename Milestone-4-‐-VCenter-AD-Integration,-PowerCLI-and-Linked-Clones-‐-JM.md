💡In this milestone we are going to begin using an Active Directory login to vcenter.  We will also install powershell and powercli on xubuntu-wan and hand extract the base VMs from dc1, xubuntu and vyos
---
### Milestone 4.1: 
- Initially signed onto xubuntu mgmt through remote chrome desktop to SSH from there into DC1
1. Set up AD Certificate Authority via Powershell:
- `Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools` // `Install-WindowsFeature` = install windows server feature. // `ADCS-Cert-Authority` = ADCS is installed // `-IncludeManagementTools`  includes the management tools associated with the specified role or feature.
- `Install-AdcsCertificationAuthority -Credential (Get-Credential) -CAType EnterpriseRootCa -CryptoProviderName "RSA#Microsoft Software Key 
Storage Provider" -KeyLength 2048 -HashAlgorithmName SHA512 -CACommonName "jacob-local-CA"` // Please note that `ErrorId = 0 ` means that it was successfully installed // Install-AdcsCertificationAuthority: This cmdlet is used to install the Certification Authority role on a Windows Server. // 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/cc0edf70-1c4f-461f-93fb-6ee5cbd629aa)

- Ensure that you have a named-adm domain user: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/9df6d602-3c49-4178-8a14-887bd3b3863e)

- In Active Directory Users and Computers create a new OU named, `Accounts`. Then in this folder create a new ou named service accounts. Now move your domain named admin user into the new `accounts`. 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/172acdd4-53be-4fa4-bc06-bb191d683b74)

- Please make the following two users: // Create vcenterldap service account // Create vcenter-admin AD group (add your -adm useer)

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/a17cfb70-c76e-46bd-a3a7-c7d020ffdba2)

- ``
1.2   Requires DC1 reboot: // Join vcenter to Domain
- Reboot vcenter appliance (this is not just power on/off VM!)
- Conducted through `vcenter.jacob.local` Go to SSO: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/e95e8f3c-d4c3-4082-a118-69eacfb3dbb3)

- Right click the machine and press `Restart Node`

- Add new SSO Provider via vCenter (AD over LDAP)


NOTE! To retrieve the cert: 

- `openssl s_client -connect dc1-jacob.jacob.local:636 -showcerts`

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/51db79ef-cd63-4d33-a29e-bea369d6f0e7)

!  THIS FAILED AT FIRST. I  navigated to dc1 and logged out of deployer and into my named admin user! This fixe3d it somehow providing: 

- Ran the same command after doing the login to the named admin user. Retrieve the cert: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/547ffa17-217d-41c0-a6cf-2854aef8b9a0)

- Now go to xubuntu mgmt and right click on the desktop to create a new text file, change the extension to: `.cert` so the file was: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/502734ee-58b3-45a0-91ed-f800b830b311)

- Now follow the following steps: The autofill that occurred on vCenter since we constructed the relationship. 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/34045db4-0294-4ff1-9e9f-ecf2b806df15)

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/6c885ffc-23bb-430e-a28f-d67bc196c748)

Edit the administrators group in SSO with Administrators & vcenter-admins:

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/2a8992cc-4f90-450c-abe1-d1f937318625)

Now we can login with the domain user: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/2c9359fa-f156-4031-9045-2f05fbb912af)

Sources: 
- https://mikefrobbins.com/2014/11/20/use-powershell-to-install-active-directory-certificate-services/ // ErrorID explained when initial install occurs
---
### Milestone 4.2:
---

#### First I installed the required dependencies for Ansible on mgmt: [SOURCE](https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies/)
```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```
Followed by: 
```
cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```

#### Installed the PowerCLI dependencies on mgmt still!: 
```
sudo snap install powershell --classic
pwsh
// Once you enter PS session run: 
Write-Host $PSVersionTable
```

For example: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/19045caf-d88e-4e7d-b9b7-cae4c0c7381a)

Now I had to install the PowerCLI Libraries: 
```
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```
![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/98c7495f-d777-4c33-b687-6041760c21e1)

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/9ee08021-bde3-4900-ad0c-34f5d8b612e7)

Above screenshots for future reference, just reply yes to this `Y`

Leave the PS session and return to ubuntu CLI: `sudo apt install remmina onboard` & `sudo snap install code --classic`

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/39fdf206-1bc9-46aa-8c36-82dfc63dec0b)

OKAY Test time: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/02f42181-faec-4e47-a114-3e19ffddfcb9)

So now I had to create some linked clones to create base VMs for our current VMs... I followed Devins video for DC1: [Video](https://drive.google.com/file/d/1QI9hFYprjYJ2Zrel1_W3v6BT-6fhaXV8/view)

Then I used my own script which was heavily inspired by the video/ [Devins Script](https://greenmountaincyber.com/docs/topics/vmware/powercli/extracting-snapshots/). Please see the script: https://github.com/Jacob-Mayotte/SYS480/blob/main/cloner.ps1 

I ran the script for both 480-fw & xubuntumgmt
---
### Milestone 4.3: 

Completed this milestone by following: [Devins Guide](https://greenmountaincyber.com/docs/topics/vmware/base-vms/ubuntu-server/)

Retrieved the LTS version of Ubuntu-server download here: https://mu.releases.ubuntu.com/22.04.1/

For reference: 
![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/03cd99a4-bf40-4494-a60e-abeff53a1967)

Config of machine: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/a36518d1-94de-431d-8637-4811f897f64e)

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/1482cd67-2203-471b-9e64-e35ff1e90124)

User: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/3ef2c205-b00e-41d0-a412-fea4af6e4f8c)

NOTE! ISO!!!!!! I just created a new VM via the GUI as seen above, then I pressed start and went thru the install wizard. The network adapter was moved to 480-WAN and immediately received a DCHPv4 addr. 

Final: 
- Hostname: `xubuntu-server`
- Username: `rangeuser`
- Network Config: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/87062782-d345-4f84-b510-2f3ac63df6a7)
