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

* https://www.digitalocean.com/community/tutorials/how-to-install-drupal-with-docker-compose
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
* wks01 and/or mgmt01 is up and running to verify connectivity to Drupal in a browser.

**Updating Packages**

It is highly recommended that you update and upgrade the system packages to their most recent, stable versions before installing Drupal itself. You can use the _apt-get_ command to update and upgrade the packages.

**Installing Apache**

First we will install Apache, which will be used to host and access our Drupal interface.

Run the command _apt install apache2 -y_ to install Apache. Then enable, start, and verify the status of the service.

![docker project final reference screenshot 1](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/7e0c3029-9d58-4642-a478-4cc8212dba85)

To verify that Apache is running, access it in a browser on wks01 by typing **http://server_IP** into the search bar.

![docker project final screenshot 1](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/cc768e67-3794-412c-8f1b-fe737e3f193e)

**Installing and Configuring MariaDB**

Next we will install and configure MariaDB, which will be used to later set up our Drupal interface as well as the user credentials associated with it.

Run the command _apt-get install mariadb-server mariadb-client -y_ to install MariaDB. Then enable, start, and verify the status of the service.

![docker project final reference screenshot 2](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/41fdf49e-5605-4aa0-8677-948ff5dd0796)

Now, run the command _mysql_secure_installation_ to configure the MariaDB service. Specify the following information:

* Enter your root password.
* Type **No (n)** for switching to unix socket authentication.
* Type **Yes (y)** for changing the root password.
* * Change your root password.
* Type **Yes (y)** for removing anonymous users.
* Type **Yes (y)** for disallowing root login remotely.
* Type **Yes (y)** for removing the test database and access to it.
* Type **Yes (y)** for reloading the privilege tables.

![docker project final reference screenshot 3](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/8b05275d-256b-41e7-8020-d5ed43765516)

![docker project final reference screenshot 4](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/4faa003d-ca6c-4e55-957e-9d2a5a661eda)

Once you have configured the MariaDB service, achieve the outputs of the following commands.

![docker project final screenshot 2](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/0f122186-db18-4547-bddf-b46f9c64b4dd)

**Installing PHP**

Before creating the Drupal database, we will install and configure PHP. First, add and update the necessary repositories by running the following commands.

* _apt-get install software-properties-common -y_
* _add-apt-repository ppa:ondrej/php_
* _apt update_

Now, install PHP and its related contents.

* _apt install php7.2 libapache2-mod-php7.2 php7.2-common php7.2-mbstring php7.2-xmlrpc php7.2-soap php7.2-gd php7.2-xml php7.2-intl php7.2-mysql php7.2-cli php7.2-zip php7.2-curl -y_

Once the installation completes, restart all of the services. Select each service using the SPACEBAR key and press the ENTER key to restart them.

Then, use a text editor to edit the following contents of the **php.ini** file located in the **/etc/php/7.2/apache2** directory.

![docker project final reference screenshot 5](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/189599f3-fc43-4882-be09-0796bc4bf8cd)

![docker project final reference screenshot 6](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/8d84c4a5-0054-4b70-8324-e8e36d0c7e45)

![docker project final reference screenshot 7](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/71983c94-6da6-4404-8f81-571c9606751f)

![docker project final reference screenshot 8](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/f76732d6-7691-4598-86a4-03c581b271b9)

![docker project final reference screenshot 9](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/992a22b9-4f96-4328-a823-668e04bb4acd)

![docker project final reference screenshot 10](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/d3767a69-ff88-4187-943b-ad8c108e77e4)

Lastly, create a file in the Apache root directory---**/var/www/html**---called **phpinfo.php** and type the following statement:

![phpinfo](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/11733b9f-7787-4c1c-b22c-c0dcfd01ec33)

Lastly, verify that PHP has been installed and configured correctly by pulling up the created file in a browser.

![docker project final screenshot 3](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/da7ddb10-71f2-4864-afb5-7147919538de)

**Creating the Drupal Database**

We will now use MariaDB to create the Drupal database and its user credentials. Running the command _mysql -u root -p_, enter the following commands into the terminal:

![docker project final reference screenshot 11](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/9638234b-057a-430f-a638-2a21843cd797)

![docker project final reference screenshot 12](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/4317dd52-4800-4a7f-a43c-08d6f603a69d)

![docker project final reference screenshot 13](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/a277229a-6ab0-4d7b-b92d-a32e9b58ee39)

![docker project final reference screenshot 14](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/5478f0a8-ff39-41b1-9290-63fd6cac24c8)

**NOTE:** Make sure you do not include the **<** and **>** marks when inputting your own information in the terminal.

**Installing and Configuring Drupal**

With the database created, we will now install the Drupal software. Download and extract Drupal into the appropriate directory.

* _cd /tmp && wget https://ftp.drupal.org/files/projects/drupal-8.9.1.tar.gz_
* _tar -zxvf drupal*.gz_
* _mv drupal-8.9.1 /var/www/html/drupal_

Then, set the appropriate permissions for the software to function properly.

* _chown -R www-data:www-data /var/www/html/drupal/_
* _chmod -R 755 /var/www/html/drupal/_

Now, create a configuration file called **drupal.conf** in the **/etc/apache2/sites-available** directory to specify which users will be able to access the software. Add the following lines of text.

![docker project final reference screenshot 15](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/14ecf12e-57ec-4586-a6ae-1437b1197c5b)

After doing so, enable the new configuration file so Apache can read it at the next restart.

* _a2ensite drupal.conf_
* _a2enmod rewrite_
* _a2enmod env_
* _a2enmod dir_
* _a2enmod mime_

Finally, restart Apache and navigate to **http://server_IP/drupal** in a browser on wks01. If configured successfully, you should be able to access the interactive installer for Drupal.

![Drupal1](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/0c366e14-b322-416b-835f-47ef428ed51e)

Now, complete the interactive installer, specifying the standard installation profile and implementing the user credentials that you established when setting up the database. Once you have done so and completed the installation, you should be able to see the dashboard for Drupal.

![docker project final screenshot 4](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/7d75de48-d0c9-45c7-994b-8785656e0a47)

**Configuring Configurations**

When you have reached this point, you may find yourself unable to fully access the site, including other pages as well as adding and managing content. In this case, you may be receiving 404 errors upon loading other pages. In order to troubleshoot this, we will need to make some changes to the configuration files.

To start, navigate to the **/etc/apache2** directory and open up the **apache2.conf** file in a text editor. Then, look for the information about the directories and make sure that _AllowOverride All_ is specified for the **/var/www/html/drupal** directory. If something like below can not be found in the file, create a section for this directory. Make sure to save your changes.

![image](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/0cb9f95a-a438-4cb1-8163-62265220af4c)

Next, we will access the **.htaccess** file for Apache, PHP, and Drupal located in the **/var/www/html/drupal** directory. This file will likely be hidden when you run the _ls_ command in the directory, so use the _ls -a_ command to verify that the file is there by showing all files, including hidden files, in the directory. Once you have verified this, open the file in a text editor and check for four things.

* Is the mod_rewrite module enabled? This should be identifiable around line 57 in the file. Make sure it matches the image below.
* Is RewriteEngine set to on? This should be visible around line 63 in the file. Make sure this also matches the image below. Remember to save all of your changes.

![image](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/bd3b1607-8e27-4da2-8ea3-a5a784497bc7)

* Is the RewriteBase set to **/drupal**? This should be found on around line 112 in the file. Also, make sure that the line is uncommented so this is fully recognized.
* Are the Drupal directives properly defined? Look for lines 129-132 which should match what is shown in the image below. Make sure to save all of your changes.

![image](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/045a2820-f57c-420b-a191-addf4c33dbdc)

Finally, verify that the rewrite_module module is visible when running _apachectl -M_.

* If the module is visible, proceed beyond this part.
* If the module is not visible, make sure to load it.
* * _LoadModule rewrite_module modules/mod_rewrite.so AddModule mod_rewrite.c_
* * Then rerun the command _a2enmod rewrite_
* * Rerun the _apachectl -M_ command and verify that the module is now there.

![image](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/c69e4c95-8a7b-42b3-b1f6-4229dbe5b25b)

Restart Apache and go back to the Drupal dashboard. Refresh the tab and try to add content. If you have configured everything correctly, you should be able to successfully navigate to the page to add content as well as the other pages on the site.

![image](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/0ecb4979-0b1e-42f8-b8bd-510fdb24bf64)

Now, let's create a basic page. Click on **Add Content** and select to create a basic page. Once you have done so, save your work and make sure it outputs in a similar manner to the image below.

![image](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/6a058385-3b69-4b4e-b86f-6509b60f943f)