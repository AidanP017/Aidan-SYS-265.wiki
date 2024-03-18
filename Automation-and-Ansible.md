**Overview**

For this assignment, we TBD...

**How to Install Ansible on controller VM**

To install Ansible on the controller VM, take the following steps:

* Run the command _sudo apt install ansible sshpass python3-paramiko_ to install Ansible.
* Run the command _ansible --version_ to verify that Ansible has been installed.

**How to Create a File that Elevates a User to Sudo Without a Password**

To create a file that elevates a user to sudo without a password, take the following steps:

* In the **/etc/sudoers.d** directory, create a new text file using Vim or Nano.
* In the text file, type something similar to the following:
* * _deployer       ALL=(ALL)       NOPASSWD: ALL_
* Save the file.

**How to Create an RSA Key for Passwordless SSH Login Through controller**

To create an RSA key for passwordless SSH login through controller, take the following steps:

* Generate a new key pair.
* * _ssh-keygen -t ed25519 -C controller-aidan_
* * Press the ENTER key three times, then the key will be created. Enter a passphrase.
* Add the new key to the ssh-agent.
* * _eval "$(ssh-agent -s)"_
* * _ssh-add ~/.ssh/"name for private key file"_
* 