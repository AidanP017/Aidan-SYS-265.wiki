**Overview**

In this lab, we configured the docker01 workstation and installed Docker tools to configure containerization mechanisms.

**How to Configure Network Information on docker01**

To configure an IP address on docker01, take the following steps:

* As root or a named sudo user, edit the configuration file in **/etc/netplan/00-installer-config.yaml** like so.

![netplan config](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/8c9d0396-2e73-478d-9a6e-a41cfb03800b)

* Save the changes made to the file.
* Run the command _sudo netplan try_ to test the IP address changes before they are applied.
* Apply the changes and run the command _ip addr_ to verify that the changes were made successfully.

**How to Change the Hostname on docker01**

To change the hostname on docker01, take the following steps:

* As root or a named sudo user, edit the file in **/etc/hostname** and type your desired hostname in place of whatever hostname is already entered within the file.
* Edit the file in **/etc/hosts** and replace any occurrences of the old hostname with the new hostname.
* Reboot the system and the hostname should be changed successfully.