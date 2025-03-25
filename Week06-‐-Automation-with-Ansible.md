# Overview

This lab focused on **using Ansible to automate system administration tasks** across Linux and Windows environments. The primary goal was to install and configure Ansible on a Linux controller, prepare Linux and Windows hosts for automation, and utilize playbooks to deploy software and configurations to these hosts.

---

# Part 1: Setting Up the Ansible Controller

## Installing Ansible
On the Linux controller (`controller`), Ansible was installed using the following command:

```
sudo apt install ansible sshpass python3-paramiko
```

- `ansible`: The automation tool itself.
- `sshpass`: Provides SSH password authentication (if needed).
- `python3-paramiko`: Required for SSH communication with Linux hosts.

To verify the installation:

```
ansible --version
```

If successful, the Ansible version details will be displayed.

---

# Part 2: Preparing Linux Hosts for Automation

## Creating User Accounts
Create a `deployer` user on both `ansible1` and `ansible2` with sudo privileges:

```bash
sudo useradd -m -s /bin/bash deployer
sudo passwd deployer
sudo usermod -aG sudo deployer
```

## Configuring Passwordless SSH Authentication
On `controller`, generate an RSA keypair:

```
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

Add the public key to the `deployer` user on the target machines (`ansible1` and `ansible2`):

```
ssh-copy-id deployer@ansible1
ssh-copy-id deployer@ansible2
```

Test passwordless SSH:

```
ssh deployer@ansible1
ssh deployer@ansible2
```

The above commands should not prompt for a password.

## Setting Up Inventory Files
On the `controller`, create the following file structure:

```
.
├── ansible.cfg
├── inventory.ini
├── roles
```

### Sample `inventory.ini` file:

```ini
[linux]
ansible1 ansible_host=10.0.5.91 ansible_user=deployer
ansible2 ansible_host=10.0.5.92 ansible_user=deployer
```

### Configuring `ansible.cfg`

```ini
[defaults]
inventory = ./inventory.ini
host_key_checking = False
```

## Testing Ansible Connectivity

```
ansible all -m ping
```

The output should confirm successful communication between the controller and the hosts.

---

# Part 3: Deploying Roles and Playbooks

## Installing Webmin via Playbook
Ansible Galaxy was used to install the Webmin role on `ansible2`:

### Creating a Playbook (`webmin.yml`):

```yaml
- name: Install Webmin
  hosts: webmin
  become: yes
  tasks:
    - name: Install EPEL repository
      yum:
        name: epel-release
        state: present
    - name: Install Webmin
      yum:
        name: webmin
        state: present
```

Running the Playbook:

```
ansible-playbook roles/webmin.yml
```

---

# Part 4: Windows Automation with Ansible

## Preparing `mgmt01` for Automation
Enable OpenSSH Server on `mgmt01`:

```powershell

# this command doesn't work on mgmt01 because that's just how it's configured. you HAVE to update the registry keys and then install openssh server that way instead and it's a huge pain in the ass

Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0 
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
```

Set PowerShell as the default shell for SSH:

```powershell
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

## Configuring Windows Inventory
Add the Windows host (`mgmt01`) to the inventory file:

```ini
[windows]
mgmt01 ansible_host=10.0.5.93 ansible_user=deployer ansible_connection=ssh ansible_shell_type=powershell
```

## Testing Windows Connectivity

```
ansible -i inventory.ini windows -m win_ping
```

A successful response indicates a properly configured connection.

---

# Part 5: Deploying Software via `win_chocolatey`

Create a playbook (`windows_software.yml`) to install software via Chocolatey:

```yaml
- name: Install Windows Software
  hosts: windows
  tasks:
    - name: Install Chocolatey
      win_chocolatey:
        name: chocolatey
        state: present
    - name: Install 7zip
      win_chocolatey:
        name: 7zip
        state: present
    - name: Install Notepad++
      win_chocolatey:
        name: notepadplusplus
        state: present
```

Run the playbook:

```
ansible-playbook windows_software.yml
```

Verification:

```
ansible windows -m win_command -a "choco list --local-only"
```

