💡In a previous milestone, we installed PowerShell and powercli and accessed vsphere both interactively through commands such as Get-VM as well as through a .ps1 script of your own making.  In this module, we will make a powershell module that we will build upon over the semester.Powershell/PowerCLI is the mechanism we use to deploy and configure the virtual machine and its hardware.  We can also do some interesting things through the VMWare Tools guest integration.
---
### License vCenter & vSphere: 
- Followed: [Licensing Inst. ](https://docs.google.com/document/d/1avQsHJE68A-znwjsP7YhQ_WI_Q9WXnDYJt_2qUdjw8g/edit?usp=sharing) Provided by Ryan in this lab. 
- Received the keys via email then applied through the GUI on xubuntu-mgmt. 
--- 
### Install vscode on xubuntu-mgmt as well as the PowerShell extension: 
- https://github.com/Jacob-Mayotte/SYS480/wiki/Milestone-4-%E2%80%90-VCenter-AD-Integration,-PowerCLI-and-Linked-Clones-%E2%80%90-JM#milestone-42 Installed vscode here in this lab
- Install the PS extension via VSCode's GUI, enter the Extensions tab, and search `PowerShell`. 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/4b1b6d59-b47b-403a-9bad-f32ef42783fb)
---
#### Setup GitHub Connection: [Source](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
- I followed GitHubs documentation to create a new SSH key. 

- `ssh-keygen -t ed25519` // Creates a new key-pair
- `ssh-add ~/.ssh/id_ed25519`

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/914eb805-3970-42cf-8b7e-d1485ee88bf5)

- To add the key to my GitHub I followed [Source](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account). 
- Then I logged into my github and cloned the repo: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/636a1dc2-35d9-48ee-bbe9-76a7474268b3)

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/764b0390-e3af-4c94-8bc1-7fe660b0be98)
- [This is always nice to remind yourself about, GitHub Repo CLI Explained.](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)

### Build a Module Skeleton: 
- Followed Devins video. 

- VSCode was installed in the last lab but for reference: 
`sudo snap install code --classic`

Things done throughout the video: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/4df4a488-74d1-4c20-a960-6f0e9a408180)

1. Set up directories: 

`mkdir modules`

`mkdir 480-utils`

2. Module-Manifest Command + Files Created: 

`New-ModuleManifest -Path .\480-utils.psd1 -Author 'Jacob-Mayotte' -CompanyName 'SYS480' -RootModule '480-utils.psm1' -Description 'vsphere automation module for DevOps-480'`

`touch 480-utils.psm1`

3. `code .` // opens VSCode within standing directory. 

4. VSCode Open 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/29c753ee-5c55-4b11-93e8-8c41ff671ec4)

5. First Function in our `.psm` file: 
```
function 480Banner() 
{
    Write-Host "Hello SYS480-Devops"
}
```

6. Changed the VSCode `$profile` with: `code $profile`
 
![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/7039a9c8-e57e-4bf8-a941-6fe412f12448)

This command was run in the terminal in VS, when it was initially executed VSCode asked if it could open a file, and allow it. I then added the `= $env:PSModulePath + ":/home/jacob/SYS480/modules` to the line, seen in the screenshot above. 

NOTE!! This can be checked at any time with: `$env:PSModulePath`

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/41db3608-b3d9-43cf-8f2e-a62c02b5457e)

7. Imported the 480-utils mod: `Import-Module '480-utils' -Force` & executed the function 480Banner: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/b1d0a4dd-a5cf-4eb4-bcd2-b36eab7d5535)

8. Added new function 480Connect and executed it: 
```
User
function 480Connect([string] $server)
{
    $connection = $global:DefaultVIServer
    # Questions if we are connected or not: 
    if ($connection){
        $msg = "Already Connected to: {0}" -f $connection

        Write-Host -ForegroundColor Green $msg
    }else {
        $connection = Connect-VIServer -Server $server 
    }
}
```
- After adding this function to the `480-utils.psm1` file I made sure to press `CTRL + S` to save the file locally, then I ran in the terminal: `Import-Module '480-Utils' -Force`: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/a2d146ad-8ceb-4f61-b83d-430161ad633f)

9. 480driver.ps1 creation via terminal: 
- Create a new powershell file: `touch 480driver.ps1`

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/632f245a-b1bc-42d5-95a7-99b0e5ecd285)

- Add the above, ctrl + s and then test it in the terminal: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/b1390944-c46d-4ff6-a52c-ba241f9de726)

10. json file creation: touch `480.json` via terminal
- Similiar to last step but with `480.json`: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/f980a29c-0af0-49af-b774-ac31373a78b8)

- `CTRL = S` // save that thang locally. 

11. New function in `480-utils.psm1`

```
function Get-480Config([string]$config_path) 
{
    Write-Host "Reading " $config_path
    $conf=$null
    if(Test-Path $config_path)
    {
        $conf= (Get-Content -Path $config_path -Raw | ConvertFrom-Json)
        $msg = "Using Configuration at {0}" -f $config_path
        Write-Host -ForegroundColor Green $msg
    } else
    {
        Write-Host "No configuration found at $config_path" -ForegroundColor Yellow
    }
    return $conf
}
```

- `CTRL + S` 
- Perform the following: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/cc4ef448-9039-40a1-9e21-5dc49f302cfa)

- Fortunately, this worked. Copy that path that is seen under the most recent pwd, this will assist in the next step. 

12. Navigate to `480drivers.ps1` to add recent changes: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/2b8204a5-6d5d-4b6f-a5a5-27e1d1891877)

- Test this after ripping a good ol' local save : `./480drivers.ps1`

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/7bcbafb3-bf49-4543-8dc6-795a368947c9)
---
### SelectVM Function: 
- In `480-utils.psm1` add the following function: 

```
Function Select-VM([string] $folder)
{
    $selected_vm=$null
    try 
    {
        $vms = Get-VM -Location $folder
        $index = 1
        foreach($vm in $vms)
        {
            Write-Host [$index] $vm.name
            $index+=1
        }
        $pick_index = Read-Host "Which index number [x] do you wish to pick?"
        # 480-TODO Need to deal with an invalid index (consider making this check a function)
        $selected_vm = $vms[$pick_index -1]
        Write-Host "You picked " $selected_vm.Name
        # note this is a full on vm object that we can interract with!
        return $selected_vm    
    }
    catch 
    {
        Write-Host "Invalid Folder: $folder" -ForegroundColor Red    <#Do this if a terminating exception happens#>
    }
        
}
```

- Okay once finished adding the function rip a local save. Now in the terminal import the module and test the function: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/1ee5ce19-33d3-4a7a-a1e4-d47f23aa873c)

- This fortunately works so we added a variable to 480.json:

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/57100e2b-71c8-47e4-8643-0da185c34794)

- Then added the command into 480driver.ps1: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/96000b07-ef66-4dee-9219-8c37ad5cba0f)
 

### Chugged away on the remaining requirements/functions: 
- Scripts:  
1. https://github.com/Jacob-Mayotte/SYS480/tree/main/modules/480-utils
Sources: 
1. [Bible](https://developer.vmware.com/docs/powercli/latest/products/vmwarevsphereandvsan/commands-index/)
2. [Error AHndling Expl.](https://thinkpowershell.com/powershell-error-handling-techniques/)
3. [User Guide kinda like the Bible](https://vdc-download.vmware.com/vmwb-repository/dcr-public/e7a986e5-aeab-4854-8da2-712be08635db/3baf9154-331c-4f0b-be99-b3514f0b9858/vmware-powercli-115-user-guide.pdf)
4. [Comparison Operators Explained:](https://subscription.packtpub.com/book/cloud-and-networking/9781782170167/1/ch01lvl1sec12/retrieving-a-list-of-all-of-your-virtual-machines)
5. [snapshots expl.](https://developer.vmware.com/docs/powercli/latest/vmware.vimautomation.core/commands/get-snapshot/#Default)
6. Explanation of crazy RegEx string ChatGPT provided me for input validation in functions: `'^\d+$'` 
- [FreeCodeCamp Expl. Metacharacters - /d specifically](https://www.freecodecamp.org/news/what-does-d-mean-in-regex/)
- [RegEx Tester](https://regex101.com/) This source broke down each character in the string: 

![image](https://github.com/Jacob-Mayotte/SYS480/assets/71035380/ad3c87a9-353c-4069-b70b-1ea07beeaa59)
```
^\d+$ is a regular expression pattern.
^ asserts the start of the string.
\d+ matches one or more digits (0-9).
$ asserts the end of the string.
So, this part checks if $pick_index is composed entirely of one or more digits.
```

7. [Example PowerCLI Scripts](https://github.com/WahlNetwork/powershell-scripts/blob/master/VMware%20vSphere/Clone-VM.ps1)
8. [Comparison Operators](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_comparison_operators?view=powershell-7.4) 