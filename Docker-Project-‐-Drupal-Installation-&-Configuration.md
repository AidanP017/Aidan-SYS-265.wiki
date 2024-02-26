**Purpose**

This lab will cover how to install and configure Drupal, an open-source platform used to build and maintain websites, online directories, and other types of digital content. Official documentation and some external resources were the primary form of information collected and analyzed, but some community threads were referenced that addressed common troubleshooting procedures needed to complete the installation process. By the end of this lab, you will have a configured Drupal interface fully installed on your docker01 workstation and accessible on your wks01 or mgmt01 workstation. You will also create a basic page on the Drupal dashboard to verify proper establishment.

**Overview**

* Updated and upgraded system packages to their most recent, stable versions.
* Installed and configured Apache.
* Installed and configured MariaDB.
* Installed and configured PHP.
* Created the Drupal database using MariaDB.
* Installed and configured Drupal.
* Verified connectivity to Drupal in a browser on a separate workstation.

**References**

* https://www.arubacloud.com/tutorial/how-to-install-drupal-8-ubuntu-20.aspx
* https://askubuntu.com/questions/726418/apache-2-4-12-using-virtual-host-on-var-www-drupal
* https://www.drupal.org/forum/support/installing-drupal/2016-02-17/all-pages-getting-404-error
* https://httpd.apache.org/docs/2.0/mod/mod_rewrite.html
* https://www.drupal.org/docs/7/configuring-clean-urls/enable-clean-urls#enabling

**Build Documentation**

* docker01 is configured correctly:
* * IP address
* * Hostname
* * User configuration
* * Grant sudo privileges
* * DNS
* * Domain
* * SSH configuration
* * Docker and Docker Compose installation
* * Firewall configuration
* DNS records are configured properly in Server Manager on mgmt01.
* wks01 is up and running to verify connectivity to Drupal in a browser.

**Updating Packages**

It is highly recommended that you update and upgrade the system packages to their most recent, stable versions before installing Drupal itself. You can use the _apt-get_ command to update and upgrade the packages.

**Installing Apache**

First we will install Apache, which will be used to host and access our Drupal interface.

Run the command _apt install apache2 -y_ to install Apache. Then enable, start, and verify its status.

![docker project final reference screenshot 1](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/7e0c3029-9d58-4642-a478-4cc8212dba85)

To verify that Apache is running, access it in a browser on wks01 by typing **http://server_IP** into the search bar.

![docker project final screenshot 1](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/cc768e67-3794-412c-8f1b-fe737e3f193e)

