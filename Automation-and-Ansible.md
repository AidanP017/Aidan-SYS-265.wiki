**Overview**

For this assignment, we operated with automation practices as well as executed an ansible playbook in order to install the Webmin interface and monitor our ansible VMs plus other roles.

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

**Creating an Ansible Playbook on controller**

* Create a directory called **ansible/roles**.
* * _mkdir -p ansible/roles_
* Navigate to the new directory.
* * _cd ansible/_
* Create a file called **inventory.txt** that includes the hostname of a host.
* Run a command on the playbook to test connectivity. Here are some examples:
* * _ansible all -m ping -i inventory.txt_
* * _ansible all -a id -i inventory.txt_
* * _ansible all -a "systemctl status firewalld" -i inventory.txt_
* If desired, you can also update the inventory file to categorize a certain host by type; something like this:

![ansible webmin](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/c1bfd3f3-dbe7-4050-a6c3-f91fa9b19220)

**Installing and Configuring Ansible Galaxy on controller**

* On the controller VM, run the following command to install Ansible Galaxy which is similar to Docker Hub and contains a number of Ansible scripts:
* * _ansible-galaxy install semuadmin.webmin -p roles/_
* Verify the installation.
* * _ls roles/_
* In the **inventory.txt** file, make sure that the appropriate VM is added to the Webmin group.
* Create a file called **webmin.yml** in the **/ansible/roles** directory and add the following:

![webmin yml reference](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/0c1fef3b-8d4f-42b0-9e91-12379ba0229f)

* If needed, edit the **ansible_os_family** definition in the **webmin.yml** file located in **/ansible/roles/semuadmin.webmin/tasks** to match the operating system associated with your VM that you are installing Webmin on. As an example;

![rocky reference](https://github.com/AidanP017/Aidan-SYS-265/assets/112411033/c4611112-295f-490e-81e4-2d72afb8c1ed)

* Make sure that the appropriate VM allows the port 10000 for access to the website and restart it.
* Back on the controller VM, navigate to the **/ansible** directory and run the command _ansible-playbook -i inventory.txt roles/webmin.yml_ to execute the playbook and install Webmin.
* If everything was configured correctly, the playbook should execute successfully and install Webmin.
* In a browser on the mgmt01 workstation, navigate to "name of VM with Webmin.name of domain:10000" and you should be able to access the Webmin dashboard.

**How to Install the OpenSSH Server on mgmt01**

To install the OpenSSH server on mgmt01, take the following steps:

* Click on the Start icon and type in **Services**.
* In the Services settings, locate and enable **Windows Update**. Then restart the VM.
* Open up an administrative PowerShell prompt and enter the following command to install the OpenSSH server:
* * _Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0_
* Enable the service.
* * _Start-Service sshd_
* Set it to start up automatically on the VM.
* * _Set-Service -Name sshd -StartupType 'Automatic'_

**How to Set PowerShell as the Default Shell for SSH on mgmt01**

To set PowerShell as the default shell for SSH on mgmt01, take the following steps:

* In a PowerShell prompt, run the following commands:
* * _Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true_
* * _New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force_

**