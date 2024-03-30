**Overview**

For this assignment, we configured Group Policy Objects (GPOs) within Active Directory (AD) on mgmt01 as well as extended file shares.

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

**How to Add a File Share for mgmt01**

To add a file share for mgmt01, take the following steps:

* In Server Manager, add the following features if not added already.
* * Go to **Select Manage > Add Roles and Features**.
* * Navigate to the Features tab within the wizard.
* * Locate the following directory: Remote Server Administration Tools > Role Administration Tools > File Services Tools > File Server Resource Manager Tools.
* * * Make sure each of the parts of the directory are checked off or selected.
* * Navigate to the Confirmation tab and install these services.
* Next, navigate to the **File and Storage Services > Shares** tab.
* Right-click in the Shares box and select "New Share..."
* In the File share profile box, select the "SMB Share - Quick" option.
* Select mgmt01 as the share location, also making sure that "Select by volume" remains selected.
* Specify the path for the share.
* Name the share as desired.
* Confirm the configurations and finish the wizard.
* To authorize certain users to access the share, right-click on your share and select **Properties**.
* * In the Permissions tab, select **Customize permissions...**
* * In the Share tab, select **Add** to add a new user to the share.
* * Click on **Select a principal** and enter the username in the box below.
* * Click on **Check Names** to verify the username and click on **OK**.
* * Check off the permissions that you wish to apply to the user and click **OK**.
* * Apply your changes and exit out of the Permissions tab.
* * Apply your changes and exit out of the Properties tab.
* To verify that the share is visible on mgmt01 or another Windows workstation like wks01 when logged in as the authorized users, open File Explorer and enter the remote path for the share in the search bar in the Network tab. If the share is visible, then the configurations were completed successfully.

**How to View and Search for Entries in the Event Viewer System Logs on wks01**

To view entries in the Event Viewer System logs on wks01, you can perform the following:

* Open the Event Viewer GUI.
* Expand the directories on the left side until you locate the System logs.
* * **Event Viewer (Local) > Windows Logs > System**

Another way to view entries in the Event Viewer System logs is by opening PowerShell, entering the command _Get-EventLog_, and typing in the name of the log that you would like to view---in this case **System**.

To search for entries in the Event Viewer System logs, you can perform the following:

* Open PowerShell.
* Enter the command _Get-EventLog -LogName System -InstanceID "# of ID"_
* * This command will display the contents of the System log in Event Viewer that correspond to the Interface ID that you provide. Here is an example of a potential output:

![AD lab log](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/144da4bb-322a-4185-bf7c-a55862199405)

Alternatively, you can search for entries in the Event Viewer GUI by selecting the **Find** option in the Actions pane on the right side and specifying the terms associated with what you would like to find.