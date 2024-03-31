### 💡In the demonstrations shown below, the instructor is using Splunk Enterprise as the Server and Splunk Forwarder + TA for LInux and Unix as the agent. I decided to use Wazuh. I collaborated with [Dave Thomsen](https://github.com/dthomsen116), [Miles C](https://github.com/squatchulator), [Miles C](https://github.com/soup-hacker), and [Max Berry](https://github.com/Berrym-tech). 

#### CentOS Install: 

1. Install CentOS ISO from following link: http://mirrors.greenmountainaccess.net/centos/7.9.2009/isos/x86_64/ 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/9d3b4e84-d174-40bb-8d5e-b9e9d3bfc019)

2. Create a new centos.base VM via ESXi: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/a98d3ffe-87a3-4e69-a241-aa3f163cffef)

- Make sure this is thin provisioned! 
- Set the CD /DVD to the centos ISO! 
- hostname: `centos.base`
- Named user: `jacob`
- used nmtui to edit network adapter, everything was kept as default except for the DNS server, I used CLoudflare's: `1.1.1.1`
- updated VM: `sudo yum update`
- This is just going to be a centos base VM, create a linked centos clone from here. 
- Ensure this is on the blue network adapter. 
 
3. Create the new centos.wazuh linked clone from the centos.base VM: This new `centos.server` will be the Wazuh Manager! 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/60a1e821-c317-419b-8d4e-fb939cbd43c7)

#### Ansible Time for CentOS server 

1. Using the `xubnutu-mgmt` VM create 



Output of `history 100` on `centos.server`: // Just taking note for troubleshooting. 
```
[jacob@centos ~]$ history 100
    1  ip a
    2  nmtui
    3  hostname
    4  cd /etc/wazuh-indexer/
    5  sudo cd /etc/wazuh-indexer/
    6  sudo systemctl enable wazuh-indexer-performance-analyzer.service
    7  sudo systemctl start wazuh-indexer-performance-analyzer.service
    8  sudo systemctl status wazuh-indexer-performance-analyzer.service
    9  systemctl status wazuh-d
   10  firewallcmd --list-all
   11  sudo firewallcmd --list-all
   12  sudo firewall-cmd --list-all
   13  sudo systemctl status wazuh-indexer-performance-analyzer.service
   14  reboot
```