**Overview**

In this lab, we built a server environment consisting of a routed network as well as introduced the systems required for their management.

**Setting Up fw01**

The fw01 interface represents the firewall of the network and combines it with a pfSense router and the default gateway. These will need to be configured firsthand so that traffic can be routed accordingly between the private and public network. Make sure that before starting to configure fw01, access the settings and add a LAN network adapter for local connectivity. If needed, reference the "Environment Setup" lab from SYS-255 for steps on configuring fw01: https://github.com/AidanP017/Aidan-SYS-255/wiki/Lab-01-%E2%80%90-Environment-Setup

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

**Setting Up wks01**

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

**Setting Up ad01**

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
* After the installations complete and the system reboots, enter the command _whoami_ to verify that you are the domain account of your domain.