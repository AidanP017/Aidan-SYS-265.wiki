**Overview**

For this assignment, we configured Group Policy Objects (GPOs) within Active Directory (AD) on mgmt01 as well as deployed specific applications.

Before doing this assignment, it is necessary that OpenSSH services are installed and PowerShell is configured as the default shell for SSH on ad01.

* On ad01, type _PowerShell_ to enter the shell from the Windows command line.
* Verify that the OpenSSH client and server packages exist in the system.
* * _Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH*'_
* Install the OpenSSH server:
* * _Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0_
* Enable the service.
* * _Start-Service sshd_
* Set it to start up automatically on the VM.
* * _Set-Service -Name sshd -StartupType 'Automatic'_
* Run these commands to set PowerShell as the default shell for SSH:
* * _Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true_
* * _New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force_
* Add a firewall rule to allow port 22 for SSH access.
* * _netsh advfirewall firewall add rule name= "Open Port 22" dir=in action=allow protocol=TCP localport=22_
* Verify that the rule has been added.
* * _Show-NetFirewallRule_

**How to Manage Active Directory Contents on ad01**

To manage Active Directory contents on ad01, you can reference these steps:

* Run a command similar to this to add a new organizational unit:
* * _New-ADOrganizationalUnit -Name "name for new organizational unit"_
* Run a command similar to this to move objects to different organizational units or containers:
* * _Move-ADObject -Identity 'paste ObjectGUID here' -TargetPath 'OU=name of organizational unit to move to,DC=name of domain"_
* * Note: If your domain name includes periods or separated words, specify multiple DC definitions like the following:
* * * _"DC=harry,DC=local"_
* Run a command similar to this to delete an organizational unit:
* * _Remove-ADOrganizationalUnit -Identity "OU=name of organizational unit to delete,DC=domain name"_

**