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
* * _eval $(ssh-agent)_
* * _ssh-add ~/.ssh/"name for private key file"_
* Set the lifetime of the key to 14400 seconds.
* * _ssh-add -t 14400_
* * Enter the passphrase that you created with the key.
* Copy the public key to the other machines.
* * _ssh-copy-id -i ~/.ssh/"name for public key file" -f user@host_

Now using PuTTY or PowerShell, ssh into the users on the different hosts and verify that they can be logged into and elevated without passwords.