**Overview**

In this assignment, we installed and configured Git for the purposes of storing our GitHub tech journals in a different iterative form.

**How to Clone a GitHub Repository Using Git on docker01**

To clone a GitHub repository using Git on docker01, take the following steps:

* As a named sudo user, verify that your hostname is correct and that you are in the **/home/yourfirstname** directory.
* * _hostname_
* * _pwd_
* Clone the GitHub repository in a manner similar to this, replacing "gmcyber" and "tech-journal-private" with the username for your GitHub account and the name of your repository, respectively:
* * _git clone https://github.com/gmcyber/tech-journal-private_
* Navigate to the directory of the repository to confirm that it has been cloned, replacing "tech-journal-private" with the name of your repository.
* * _cd ./tech-journal-private_

**How to Create a SSH Key for GitHub Authentication**

When you attempt to run the _git push_ command to add new content to the cloned repository, you may receive an authentication failure error. This is due to the process of using your GitHub account password to add content being outdated, so we will need to create an SSH key to get around this authentication issue.

First, generate a new SSH key by entering the following command on docker01:

* _ssh-keygen -t ed25519 -C "your_email@example.com"_
* * Press the ENTER key three times, then the key will be created. You do not have to enter a passphrase.

Next, add your new key to the ssh-agent using the following commands:

* _eval "$(ssh-agent -s)"_
* * This will return a pid ID.
* _ssh-add ~/.ssh/"name for private key file"_

Using the _cat_ command like so, display the contents of the key file and copy them.

* _cat ~/.ssh/"name for private key file".pub_

Now, go to your GitHub account on a virtual machine with browser access to add the key that you created.

* Go to Settings
* Go to Access > SSH and GPG Keys
* Click on New SSH Key
* Title the key.
* Paste the contents of the key file.
* Click on Add SSH Key

Back on docker01, rerun the following commands:

* _eval "$(ssh-agent -s)"_
* _ssh-add ~/.ssh/"name for private key file"_

Lastly, verify the SSH connectivity using the following command:

* _ssh -T git@github.com_

**How to Add, Commit, and Push Content for the Cloned GitHub Repository on docker01**

To add, commit, and push content for the cloned GitHub repository on docker01, take the following steps:

* Navigate to the directory of your cloned GitHub repository.
* Create a file in a similar manner to be added to the repository.
* * _echo "docker01 configuration" >> README.md_
* Add the file to the repository.
* * _git add ._
* Check that the file has been added to the repository.
* * _git status_
* Configure your GitHub email address and username associated with your account.
* * _git config user.email "your email address"_
* * _git config user.name "your username"_
* Commit the content and add a note.
* * _git commit -m "added a README"_
* Ensure that SSH is being used instead of HTTPS to connect to GitHub.
* * _git remote set-url origin git@github.com:"username"/"name of repository".git_
* Push the content.
* * _git push_

In a browser, navigate to the Code page for your GitHub repository to verify that the new content has been added successfully.

Also, in the event that you delete files locally, you can recover them by running the command _git checkout ._

**How to Install Git and Clone the GitHub Repository With Content on web01**

To install Git on web01, run the following command as a sudo user:

* _yum install git_

Now, clone the GitHub repository using the _git clone_ command like before. Then, inside of the directory, create two directories using the following command:

* _mkdir -p linux/{public-keys,centos7}_

Navigate to the **linux/** directory and create a file within the **centos7/** directory called **secure-ssh.sh**. Then added the following text into the file, replacing "gmcyber" with your GitHub username.
_____________________________________________________________________________________
#secure-ssh.sh

#author gmcyber

#creates a new ssh user using $1 parameter

#adds a public key from the local repo or curled from the remote repo

#removes roots ability to ssh in

echo "ALL YOUR CODE GOES HERE"
_____________________________________________________________________________________

Now change the permissions for the file so that way it can be executed. Then push it.

* _chmod +x centos7/secure-ssh.sh_

Then, add the keypair to your GitHub account and make sure that SSH is being used for connectivity.

* _git remote set-url origin git@github.com:"username"/"name of repository".git_

Add, commit, and push the content. And it should be visible on your GitHub page.

**How to Create a User That can Only Login Using the RSA Keypair on docker01**

To create a user that can only login using the RSA keypair on docker01, take the following steps:

* Create the new user.
* * _sudo useradd -m -d /home/sys265 -s /bin/bash sys265_
* Create this directory.
* * _sudo mkdir /home/sys265/.ssh_
* Copy the RSA keypair from web01 into this new directory.
* * _sudo cp SYS265/linux/public-keys/id_rsa.pub /home/sys265/.ssh/authorized_keys_
* Change the permissions for the new directory.
* * _sudo chmod 700 /home/sys265/.ssh_
* * _sudo chmod 600 /home/sys265/.ssh/authorized_keys_
* * _sudo chown -R sys265:sys265 /home/sys265/.ssh_

Now, back on web01, run this command to log in as the new user.

* _ssh sys265@"hostname for docker01"_
