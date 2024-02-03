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
