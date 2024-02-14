💡In this milestone we are going to begin using an Active Directory login to vcenter.  We will also install powershell and powercli on xubuntu-wan and hand extract the base VMs from dc1, xubuntu and vyos
---
### Milestone 4.1: 
- Initially signed onto xubuntu mgmt through remote chrome desktop to SSH from there into DC1
1. Set up AD Certificate Authority via Powershell:
- `Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools` //
- `Install-AdcsCertificationAuthority -Credential (Get-Credential) -CAType EnterpriseRootCa -CryptoProviderName "RSA#Microsoft Software Key 
Storage Provider" -KeyLength 2048 -HashAlgorithmName SHA512 -CACommonName "jacob-local-CA"` // Please note that `ErrorId = 0 ` means that it was successfully installed

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/cc0edf70-1c4f-461f-93fb-6ee5cbd629aa)

- Ensure that you have a named-adm domain user: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/9df6d602-3c49-4178-8a14-887bd3b3863e)

- In Active Directory Users and Computers create a new OU named, `Accounts`. Then in this folder create a new ou named service accounts. Now move your domain named admin user into the new `accounts`. 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/172acdd4-53be-4fa4-bc06-bb191d683b74)

- Please make the following two users: 
![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/a17cfb70-c76e-46bd-a3a7-c7d020ffdba2)


- ``
1.2   Requires DC1 reboot:
1.3   Research this command and it’s parameters and include a description breakdown in your techjournal:
---
Sources: 
- https://mikefrobbins.com/2014/11/20/use-powershell-to-install-active-directory-certificate-services/ // ErrorID explained'
- 
### Milestone 4.2: 
---
### Milestone 4.3: 