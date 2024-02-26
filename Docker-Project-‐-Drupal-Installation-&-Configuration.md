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