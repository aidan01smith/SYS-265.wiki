# Overview

This week focused heavily on learning to use **Git for version control** and implementing **SSH hardening** on Linux systems. The lab involved creating and managing repositories, configuring SSH key-based authentication, and utilizing various Git commands to push, pull, and manage code within repositories.

# Part 1: Git Operations

## Installation
To install Git on your Linux machine (docker01):

```
sudo apt update
sudo apt install git
```

## Cloning Repositories
To clone a repository to your local machine (docker01):

```
git clone https://github.com/your-username/your-repo.git
```

Replace `your-username` and `your-repo` with your actual repository details.

## Creating a Directory Structure

Within your local repository, create directories to organize your files. Example:

```
mkdir -p SYS265/linux/centos7
```

## Adding, Committing, and Pushing Files

After adding files, use the following commands to track and push them:

```
git add .
git commit -m "Initial commit"
git push
```

## Recovering Deleted Files
If you accidentally delete a file, you can use:

```
git checkout -- <filename>
```

## Creating and Pushing a README.md File
On your Windows machine (mgmt01):

```
echo "Some content" > README.md
git add README.md
git commit -m "Adding README file"
git push
```

If you mistakenly entered incorrect content and need to correct it:

```
echo "Corrected content" > README.md
git commit -am "oops"
git push
```

## Pulling Changes from Remote Repositories
When your local repository is out of sync:

```
git pull
```

---

# Part 2: Hardening SSH

## Creating a Secure SSH Script
The `secure-ssh.sh` script is designed to create a user and allow them to log in only via RSA private key authentication.

### Script Creation
Create a file named `secure-ssh.sh` in your repository:

```bash
#!/bin/bash

# This script creates a new SSH user and configures key-based authentication.

if [ "$#" -ne 1 ]; then
    echo "Usage: ./secure-ssh.sh <username>"
    exit 1
fi

USER=$1

# Create user
sudo useradd -m -s /bin/bash $USER

# Create SSH directory for the user
sudo mkdir -p /home/$USER/.ssh

# Set permissions for the .ssh directory
sudo chmod 700 /home/$USER/.ssh

# Create authorized_keys file
sudo touch /home/$USER/.ssh/authorized_keys

# Set permissions for the authorized_keys file
sudo chmod 600 /home/$USER/.ssh/authorized_keys

# Change ownership of the .ssh directory to the user
sudo chown -R $USER:$USER /home/$USER/.ssh

echo "User $USER created and configured for key-based SSH authentication."
```

## Pushing the Script to GitHub

```
git add secure-ssh.sh
git commit -m "Added secure-ssh.sh script"
git push
```

The script is now available on your GitHub repository [[Here](https://github.com/aidan01smith/private-tech-journal/blob/main/SYS265/linux/centos7/secure-ssh.sh)](https://github.com/aidan01smith/private-tech-journal/blob/main/SYS265/linux/centos7/secure-ssh.sh).

---

# Part 3: Setting Up SSH Key Authentication

## Generating an RSA Keypair
On `web01`, generate an RSA keypair:

```
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

This will produce two files:
- `id_rsa` (Private Key)
- `id_rsa.pub` (Public Key)

Move the `id_rsa.pub` to your repository:

```
cp ~/.ssh/id_rsa.pub ~/your-repo/SYS265/linux/centos7/
```

Commit and push the public key:

```
git add id_rsa.pub
git commit -m "Added public key"
git push
```

## Testing SSH Login
To test your passwordless login:

```
ssh -i ~/.ssh/id_rsa user@docker01
```

If successful, this will log you into `docker01` without a password.

---

