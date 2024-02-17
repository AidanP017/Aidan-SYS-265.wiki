**Overview**

In this lab, we configured the docker01 workstation and installed Docker tools to configure containerization mechanisms.

**How to Configure an IP Address on docker01**

To configure an IP address on docker01, take the following steps:

* As root or a named sudo user, edit the configuration file in **/etc/netplan/00-installer-config.yaml** like so.
__________________________________________________________________________________
network:
  ethernets:
    ens160:
      dhcp4: no
      addresses: [10.0.5.12/24]
      gateway4: 10.0.5.2
      nameservers:
          addresses: [10.0.5.5]
  version: 2
__________________________________________________________________________________
* 