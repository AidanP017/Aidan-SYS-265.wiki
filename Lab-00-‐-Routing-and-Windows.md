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