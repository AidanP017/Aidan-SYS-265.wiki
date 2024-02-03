**Overview**

In this lab, we configured a network monitoring system called nmon01 as well as configured SNMP services on the ad01, fw01, and web01 workstations.

**How to Configure fw01's SNMP Service**

To configure fw01's SNMP service, take the following steps:

* Go to your firewall (pfSense) from a browser.
* Click on the three lines in the top-right corner and go to **Services > SNMP**.
* Enable the service.
* Enter the appropriate system location, system contact, and community string.
* Select to bind the LAN interface.
* Save your configurations.
* At the top of the page to the right of **Services / SNMP**, click on the circular arrow symbol that says **Restart Service**.

**Setting Up nmon01**

Now, go ahead and configure nmon01 for IP information, DNS, hostname, joining the domain, creating a named sudo user, and creating the appropriate DNS records. Reference the following entries for guidance:

* https://github.com/AidanP017/Aidan-SYS-255/wiki/Lab-02-%E2%80%90-DNS-&-ADDS-Role
* https://github.com/AidanP017/Aidan-SYS-255/wiki/Lab-03-%E2%80%90-Linux
* https://github.com/AidanP017/Aidan-SYS-255/wiki/Securing-SSH
* https://github.com/AidanP017/Aidan-SYS-255/wiki/Apache-Lab

Once done, make sure that you can use PuTTY or PowerShell to ssh into your nmon01 account from a remote workstation (say mgmt01). Then, run the following command to install the SNMP client: _sudo yum install net-snmp-utils_

Then, run the following commands to output some of the SNMP values from fw01:

* _nslookup "IP of firewall"_
* _snmpwalk -Os -c "nane of community string" -v2c "fw01-yourfirstname" system_
* * Exclude the quotation marks in the commands.