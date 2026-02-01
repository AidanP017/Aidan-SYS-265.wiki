**Overview**

In this lab, we built a server environment consisting of a routed network as well as introduced the systems required for their management.

**Setting Up FW01**

The fw01 interface represents the firewall of the network and combines it with a pfSense router and the default gateway. These will need to be configured firsthand so that traffic can be routed accordingly between the private and public network. Make sure that before starting to configure fw01, access the settings and add a LAN network adapter for local connectivity. If needed, reference the [Environment Setup lab](https://github.com/AidanP017/Aidan-SYS-255/wiki/Lab-01-%E2%80%90-Environment-Setup) from SYS-255 for steps on configuring fw01.

When booting up fw01, the first step is to assign the WAN and LAN interfaces to em0 and em1 respectively. This is achieved by performing the following:

* Type _1_ in the "Enter an option" field.
* Type _n_ to not set up VLANs.
* Type _em0_ to assign it as the WAN interface.
* Type _em1_ to assign it as the LAN interface.
* Type _y_ when prompted to proceed.
* * After each step, make sure you press ENTER.
* If done correctly, the WAN and LAN interfaces should now be assigned to em0 and em1 respectively.

The next step is to assign IP addresses to the interfaces. This is achieved by performing the following:

* Type _2_ in the "Enter an option" field.
* Type _1_ to configure the WAN interface.
* Type _n_ to not configure the WAN interface via DHCP.
* Enter the appropriate IPv4 address.
* Enter the appropriate subnet mask.
* Enter the appropriate upstream gateway address.
* Type _n_ to not configure DHCP6.
* Press ENTER to skip configuration of the WAN IPv6 address.
* Type _n_ to not revert to HTTP.
* If done correctly, the IP addresses for the WAN interface should be configured.

Now, perform the same steps for the LAN interface.

* Type _2_ in the "Enter an option" field.
* Type _2_ to configure the LAN interface.
* Enter the appropriate IPv4 address.
* Enter the appropriate subnet mask.
* Press ENTER to not configure an upstream gateway address.
* Press ENTER to not configure an IPv6 address.
* Type _n_ to not configure the DHCP server.
* Type _n_ to not revert to HTTP.
* If done correctly, the IP addresses for both interfaces should be configured.

Before moving on, type _8_ in the "Enter an option" field and ping google.com. If the ping performs successfully, then the connectivity has been established correctly.

**Setting Up WKS01**

Next, we will configure wks01 by setting up a local named administrator account and assigning IP information.

To set up a new local named administrator, take the following steps:

* Click the Start icon and type _lusrmgr.msc_.
* In the Users folder, right-click and select **New User...**
* Give the user a name and password.
* Right-click on the new user and select **Properties**.
* Navigate to **Member Of > Add...**
* Enter the location followed by _Administrators_ in the box below and click OK.
* Apply changes.

Now, when signed into the new user, we will configure the IP information.

* Click the Start icon and type _control panel_.
* Click on **Network and Internet**.
* Click on **Connect to a network**.
* Click on **Network & Internet settings**.
* Click on **Status**.
* Click on **Change adapter options**.
* Right-click on the network and select **Properties**.
* Highlight IPv4 and select **Properties**.
* Assign the appropriate IP and DNS information. Then click OK.

Next, change the hostname of the system.

* Click the Start icon and type _this pc_.
* * Right-click on it and select **Properties**.
* Under "Computer name, domain, and workgroup settings", click on **Change settings**.
* Click on **Change**.
* Enter the new hostname, click OK, and apply changes.

Finally, we will access our firewall from a browser to finish its configuration.

* Enter the link associated with your firewall and login.
* Complete the setup process.
* Enter in the information for your hostname, domain, and primary DNS server.
* Make sure the box to block RFC1918 private networks is unchecked.

Once done, if you are able to ping your default gateway, then connectivity has been established correctly.

**Setting Up AD01**

First, we will configure the IP, DNS, and user information for the workstation.

* Enter the command _sconfig_.
* Type _8_ to change the network settings.
* Select the network adapter by specifying the number from the list.
* Type _1_ to edit the network adapter address.
* Type _S_ to configure a static IP address.
* Enter the desired IP, subnet mask, and default gateway.
* Type _2_ to edit the DNS server settings.
* Enter the desired DNS server.
* Ignore configuring an alternate DNS server.
* Type _4_ to return to the main menu.
* Type _2_ to change the computer name.
* Enter the desired computer name and restart the workstation to apply changes.

Next, we will install the active directory (AD) using Powershell.

* In the command line, type _powershell_.
* Type _Install-WindowsFeature AD-Domain-Services -IncludeManagementTools_ to install AD.
* Then, create a new forest associated with your domain name using the following command: Install-ADDSForest -DomainName "name of your domain"_
* Input and confirm your password.
* Type _A_ for Yes to All prompts.

After the installations complete and the system reboots, enter the command _whoami_ to verify that you are the domain account of your domain.

**Setting Up MGMT01**

Now, we will configure the IP, DNS, and user information for the mgmt01 workstation.

* In the command line, type _sconfig_.
* Edit the IP, DNS, and user information in a similar manner that you did on ad01.
* In the Server Configuration menu, type _1_ to change the domain/workgroup settings.
* Type _D_ to join the workstation to a domain.
* Enter the domain.
* Restart the system to apply changes.

* In Server Manager, go to **Manage > Add Roles and Features**.
* Proceed through the wizard until you reach the Features tab.
* Install the following features under **Remote Server Administration Tools**:
* * Role Administration Tools
* * * AD DS and AD LDS Tools
* * * DHCP Server Tools
* * * DNS Server Tools
* * * File Services Tools
* Go to **Manage > Add Servers**.
* Under DNS, search for the ad01 workstation by its hostname and add it to the list of managed servers.
* * Make sure the ad01 workstation has already been joined to the domain.

To add new named users, take the following steps:

* In Server Manager, go to **Tools > Active Directory Users and Computers**.
* Go to **"name of your domain > Users**.
* Right-click and select **New > User**.
* Enter the user information and password.

To add the user to a group, take the following steps:

* In the same location, right-click and select **Add to a group...**
* Enter the name of the group in the box below.

To create DNS records, take the following steps:

* Go to **Tools > DNS**.
* Under **Reverse Lookup Zones**, add a new primary IPv4 zone.
* Assign 10.0.5 as the network ID.
* Finish the wizard.
* Under **Forward Lookup Zones > "name of your domain**, right-click and select **New Host (A or AAAA)...**
* * Enter the appropriate host IP and name.
* * Check off **Create associated pointer (PTR) record**.

**Other Relevant Commands**

* _Get-ADComputer -Filter *_ --> Outputs the active directory records including DNS information.
* _Get-ADUser -filter 'Name -like "your name*"' -Properties MemberOf_ --> Outputs the active directory users associated with the domain and displays related information.
* _Get-DnsClientServerAddress_ --> Outputs the network adapters associated with DNS records and displays appropriate addresses.
* _Get-DnsServerResourceRecord -ZoneName "name of your domain" -ComputerName "name of your AD server" --RRType A_ --> Outputs the type A records under DNS including hostnames, timestamps, time-to-live, and other relevant record data.
* _Test-NetConnection champlain.edu -TraceRoute -Hops 3_ --> Tests the network connection over 3 hops to champlain.edu and shows the trace route information.
* _tracert -h 3 champlain.edu_ --> Traces the route over 3 hops to champlain.edu.
* _Get-DnsServerResourceRecord -ZoneName "name of reverse lookup zone" -ComputerName "name of your AD server" --RRType Ptr_ --> Outputs the PTR records under DNS including hostnames, timestamps, time-to-live, and other relevant record data.

**Terms**

Server Core - According to linkedin.com, Server Core is a installation option for Windows servers that only installs the minimal, essential components needed to run certain server roles and features. Unlike Server with Desktop Experience, Server Core does not include Server Manager or a graphical user interface (GUI), meaning that it can only be managed through the command line or PowerShell. Server Core requires less disk space and is more efficient as well as is more secure and has a reduced attack surface than Server with Desktop Experience, however its limited usability and greater need for management do cause drawbacks.

* [Source](https://www.linkedin.com/advice/1/what-benefits-drawbacks-using-server#:~:text=Server%20Core%20is%20a%20minimal,%2C%20PowerShell%2C%20or%20remote%20tools.)

_sconfig_ - According to learn.microsoft.com, the _sconfig_ command refers to a server configuration tool that is used to configure and manage a Windows server. Namely, the command allows the user to configure network, active directory, domain, and other operating system information. This command is useful when needing to configure or troubleshoot a single server. However, it may not be as reliable when configuring or troubleshooting on a larger scale.

* [Source](https://learn.microsoft.com/en-us/windows-server/administration/server-core/server-core-sconfig)

SCSI Controller - According to techtarget.com, the Small Computer System Interface (SCSI) controller is a set of electronic interfaces that enables personal computers to communicate with peripheral devices. These devices may include CD-ROMs, disk drives, printers, scanners, and tape drives. SCSI controllers are very useful in the sense that they are generally backwards-compatible and can transfer up to 640 megabytes per second. They have, however, been mostly replaced by Universal Serial Bus (USB) but are still common in several parts of the enterprise.

* [Source](https://www.techtarget.com/searchstorage/definition/SCSI)