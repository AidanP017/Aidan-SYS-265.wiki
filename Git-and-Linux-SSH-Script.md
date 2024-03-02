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

Now, go to your GitHub account to add the key that you created.
