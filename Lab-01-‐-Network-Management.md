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

* [DNS & ADDS Role](https://github.com/AidanP017/Aidan-SYS-255/wiki/Lab-02-%E2%80%90-DNS-&-ADDS-Role)
* [Linux](https://github.com/AidanP017/Aidan-SYS-255/wiki/Lab-03-%E2%80%90-Linux)
* [Securing SSH](https://github.com/AidanP017/Aidan-SYS-255/wiki/Securing-SSH)
* [Apache](https://github.com/AidanP017/Aidan-SYS-255/wiki/Apache-Lab)

Once done, make sure that you can use PuTTY or PowerShell to ssh into your nmon01 account from a remote workstation (say mgmt01). Then, run the following command to install the SNMP client: _sudo yum install net-snmp-utils_

Then, run the following commands to output some of the SNMP values from fw01:

* _nslookup "IP of firewall"_
* _snmpwalk -Os -c "nane of community string" -v2c "fw01-yourfirstname" system_
* * Exclude the quotation marks in the commands.

**Install SNMPD on web01**

Next, we will install SNMPD on web01. But first, we will create a backup of the snmpd.conf file since the original file no longer suits its purpose. To do this, take the following steps:

* Using the _tar_ command, create a backup archive for the snmpd.conf file that will move the file to that location.
* * _tar -cvf backup.tar /etc/snmp/snmpd.conf_
* Using the _cd_ command, navigate to the /etc/snmp directory.
* * _cd /etc/snmp_
* Using the _vim_ or _nano_ command, edit the snmpd.conf file in the /etc/snmp directory.
* * _vim snmpd.conf_
* * _nano snmpd.conf_
* Edit the file to contain only these four lines of text. Exclude any quotation marks:

**com2sec myNetwork "network IP" "name of community string"**

**group myROGroup v2c myNetwork**

**view all included .1 80**

**access myROGroup "" any noauth exact all none none**

* Now, we will start the SNMPD service and verify that it is active.
* * _systemctl start snmpd_
* * _systemctl status snmpd_
* Add port 161/udp to the firewall for SNMPD and reload it.
* * _firewall-cmd --zone=public --add-port=161/udp --permanent_
* * _firewall-cmd --reload_

From nmon01, query web01 in a manner similar to how you did with fw01.

**How to Install the SNMP Service on ad01 Using Server Manager on mgmt01**

To install the SNMP service on ad01 using Server Manager on mgmt01, take the following steps:

* On mgmt01, open Server Manager.
* Click on **Manage > Add Roles and Features**.
* Select ad01 as the server in the **Server Selection** tab.
* Select SNMP Service in the **Features** tab.
* Install the service.

**How to Install SNMP Tools on mgmt01**

To install SNMP tools on mgmt01, take the following steps:

* In Server Manager, go to **Manage > Add Roles and Features**.
* Select mgmt01 as the server in the **Server Selection** tab.
* Select SNMP Tools within **Remote Server Administration Tools > Feature Administration Tools**.
* Install the tools.

**How to Enable Remote Management on ad01**

To enable remote management on ad01, take the following steps:

* Start an interactive session on ad01 using mgmt01.
* * _Enter-PSSession "name of server"_
* * * Exclude the quotation marks in the name.
* Run the following command in the Documents folder of your admin user's directory:
* * _Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True_

Now, adjust the security properties in the Computer Management settings for ad01 through Server Manager to add your community string and limit queries to users on nmon01.

* Go to **Services and Applications > Services**.
* In the Services tab, right-click on SNMP Service and go to Properties.
* Go to the Security tab and add your community string and add your nmon01 workstation to the box below.
* Apply your changes and restart the service.

From nmon01, query ad01 in a manner similar to how you did with fw01 and web01.

**How to Capture Packets from nmon01 to web01**

To capture packets from nmon01 to web01, take the following steps:

* SSH into web01 from PowerShell in nmon01.
* Run the following command:
* * _sudo tcpdump -i ens192 port 161 -c10 -AAA_

**Topics**

Simple Network Management Protocol (SNMP) - According to manageengine.com, the Simple Network Management Protocol (SNMP) is a protocol that exists in the application layer and is part of the TCP/IP suite that exchanges management information between network devices. SNMP contains a manager and an agent that communicate about implemented network devices and collect management information from the database respectively. Most professional-grade network tools usually come bundled with SNMP, namely the agent programs.

* [Source](https://www.manageengine.com/network-monitoring/what-is-snmp.html)

Community String - According to dnsstuff.com, a community string is an important component of SNMP security that allows key information about network devices to be accessed. It also allows statistics stored within a router or other devices to be accessed as well as contains user credentials that are delivered alongside a GET request. There are three types of community strings---Read-only, Read-write, and SNMP trap---which determine how data is extracted from devices as well as how configurations of said devices are altered.

* [Source](https://www.dnsstuff.com/snmp-community-string)

_tcpdump_ - According to ibm.com, the _tcpdump_ command refers to a network analyzer tool that prints the headers of packets on an interface that correspond to the boolean expression. By dumping the traffic on a network, the command will return packets that are "received by filter" or counted regardless of whether or not they matched the filter expression, as well as "dropped by kernel" or dropped due to limited buffer space.

* [Source](https://www.ibm.com/docs/en/aix/7.2?topic=t-tcpdump-command)