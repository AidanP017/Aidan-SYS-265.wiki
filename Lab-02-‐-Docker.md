**Overview**

In this lab, we configured the docker01 workstation and installed Docker tools to configure containerization mechanisms.

**How to Configure an IP Address on docker01**

To configure an IP address on docker01, take the following steps:

* As root or a named sudo user, edit the configuration file in **/etc/netplan/00-installer-config.yaml** like so.

![netplan config](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/8c9d0396-2e73-478d-9a6e-a41cfb03800b)

* Save the changes made to the file.
* Run the command _sudo netplan try_ to test the IP address changes before they are applied.