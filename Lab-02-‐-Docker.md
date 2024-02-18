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

**How to Add a New User and Change its Password in docker01**

To add a new user in docker01, use the _useradd_ command followed by the name for the new user. To change its password, use the _passwd_ command followed by the name of the new user.

**How to Grant Sudo Privileges to a User in docker01**

To grant sudo privileges to a user in docker01, take the following steps:

* Run the command _usermod aG_ followed by the name of the user.
* Locate the **sudoers** file in the **/etc** directory and edit it.
* At the bottom of the file, add the user and their privileges in a manner similar to this.

![sudoers](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/8a2121a3-572d-4852-be1c-b00df60818cf)

* Save the file and log in as the new user, then type _sudo -i_. If configured successfully, the new user should have sudo privileges.

**How to Join docker01 to the Domain**

To join docker01 to the domain, take the following steps:

* Run the command _sudo do-release-upgrade_ to make sure that the packages are up to date.
* Run the command _sudo apt-get update_.
* Run the command _sudo apt install -y realmd libnss-sss libpam-sss sssd sssd-tools sssd-ad adcli samba-common-bin oddjob oddjob-mkhomedir packagekit_ to install the necessary packages.
* Disable and stop the running resolve configuration.
* * _sudo systemctl disable systemd-resolved.service_
* * _sudo systemctl stop systemd-resolved.service_
* Edit the resolve configuration file and edit the nameserver to match the IP address of the DNS.
* * _sudo vi /etc/resolv.conf_
* Make sure the system can discover the domain.
* * _sudo realm discover "domain name"_
* Join docker01 to the domain and enter the password of the administrative domain user.
* * _sudo realm join -U "name of administrative domain user" "domain name"_
* Verify that docker01 has been joined to the domain.
* * _realm list_

**How to Enable the Creation of Home Directories for SSH into docker01**

To enable the creation of home directories for SSH into docker01, take the following steps:

* NOTE: IT IS HIGHLY ADVISED THAT YOU TAKE A SCREENSHOT BEFORE DOING THIS SINCE ERRORS IN THIS CONFIGURATION WILL BE DIFFICULT TO FIX!
* Open the **mkhomedir** configuration file in a text editor.
* * _sudo vi /usr/share/pam-configs/mkhomedir_
* Edit the file like so and save your changes.

![pam](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/cd488cb7-d13e-4295-8538-c670c4d04e15)

* Restart **Pam**.
* * _sudo pam-auth-update_
* * Press the SPACEBAR key to check off **Create home directory on login**
* * Press the ENTER key to finish the update.
* Restart **SSSD**.
* * _sudo systemctl restart sssd_
* Permit all users to access docker01.
* * _sudo realm permit --all_
* Create a new file in this location to allow domain administrators to have Sudo privileges on docker01.
* * _sudo vi /etc/sudoers.d/"name of new file"_
* * Include this line of text at the top of the file and save it.

![admins](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/dca405e8-85b6-4e0a-8da7-af9b5bfb60b6)

* You should now be able to successfully log in remotely to docker01 from another machine with Sudo privileges.

**How to Install Docker on docker01**

To install Docker on docker01, take the following steps:

* Update the packages list.
* * _sudo apt update_
* Install the packages that will allow **apt** to use packages over HTTPS.
* * _sudo apt install apt-transport-https ca-certificates curl software-properties-common_
* Add the GPG key for the official Docker repository to the system.
* * _curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -_
* Add the Docker repository to the APT sources.
* * _sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"_
* Verify that the installation will be linked to the Docker repository instead of the default Ubuntu repository.
* * _apt-cache policy docker-ce_
* * The output should look similar to this.

![docker-ce](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/7749b4ac-e98a-4257-b53a-b769cb9c7e55)

* Install **Docker**.
* * _sudo apt install docker-ce_
* Verify that Docker is running.
* * _sudo systemctl status docker_

**How to Install Docker Compose on docker01**

To install Docker Compose on docker01, take the following steps:

* Run the command _sudo apt-get update_.
* Install **Docker Compose**.
* * _sudo apt-get install docker-compose-plugin_
* Verify the version of the plugin by running the command _docker compose version_.

**How to Add a Port to the Firewall in docker01**

To add a port to the firewall in docker01, take the following steps:

* Run the command _sudo ufw allow "port #"/"protocol_.
* * For example, _sudo ufw allow 24/tcp_
* Enable the firewall.
* * _sudo ufw enable_
* Check the status of the firewall and verify that the port has been added.
* * _sudo ufw status verbose_

**How to Install WordPress on docker01**

To install WordPress on docker01, take the following steps:

* Create a new directory in the home folder.
* * _mkdir ~/wordpress-mysql_
* Move into the new directory.
* * _cd ~/wordpress-mysql_
* Set up an application folder for the WordPress environment.
* * _mkdir app_
* Create a new file called **index.html** and edit it like so.
* * _vi app/index.html_

![wordpress index](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/20346925-70dc-4f6e-96cf-6ce90c52526b)

* Save your edits to the file.
* Create another file called **docker-compose.yml** that will be used to identify the attributes of the WordPress installation including the operating system, software, and database dependencies. Edit the file like so.
* * _vi docker-compose.yml_

![docker-compose yml](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/f5cf9c2f-08ae-4de4-bb63-efe4c64a2985)

* Save your edits to the file.
* Run **Docker Compose** to bring up the WordPress environment.
* * _docker compose up -d_
* Verify that the containers are running and the ports have been mapped correctly.
* * _docker ps_
* Navigate to **http://"hostname of Docker VM":80** in a browser to access WordPress. If configured successfully, you should see a page that asks you to set the language.
* Proceed through the installation and create a username and password.
* When the installation completes, log in with your created credentials. You should now be able to view your dashboard.