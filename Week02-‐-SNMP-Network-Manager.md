# Lab: SNMP Setup for Network Management

## Overview
This lab focused on configuring SNMP services across multiple systems (`fw01`, `web01`, and `ad01`) and setting up a network monitoring server (`nmon01`). The goal was to enable SNMP-based monitoring and explore how SNMP can provide insights into system status and network activity.

What is SNMP
-

Simply put (kek) SNMP stands for [Simple Network Management Protocol](https://www.thousandeyes.com/learning/techtorials/snmp-simple-network-management-protocol#:~:text=What%20is%20SNMP%3F,devices%20in%20Internet%20Protocol%20networks.) which is a service that can continuously monitor a system/domain/network. It is able to alert anyone with the right credentials when something like a CPU is hitting its threshold or whenever a login attempt failed. 

This is amazing for keeping tabs on your hardware when it comes to various system health issues like too much storage space being taken up or if something is just generally malfunctioning (like temps as well).

Other systems like `Sensu` are used as a form of network management as well. There are plenty of other services out there that are free and open source as well. 

SNMP also utilizes:

- port 161/UDP to listen and port 161/UDP to respond to events that it is looking out for (using traps)
- `community strings` act as a password for SNMP which is read in clear text and is automatically public. In this lab (and in may other cases), we use it to access READ-ONLY data.
---

## Prerequisites
Before starting the lab:
- `web01` configured with:
  - IP: `10.0.5.200/24`
  - Hostname: `web01-yourname`
  - Not joined to Active Directory (yet).
- `fw01` with SNMP enabled and community strings configured.
- `nmon01` configured with:
  - IP: `10.0.5.11/24`
  - DNS settings and search suffix for the domain.
  - SSH configured to disable root access, managed via a named sudo user.

---

## Configuration Steps

### Step 1: Configuring SNMP on `fw01`
1. **Enable SNMP**:
   - Navigate to the pfSense web interface (`https://10.0.5.2`).
   - Go to **Services > SNMP** and configure the following:
     - **Enable SNMP Daemon**.
     - Community string: Set a secure string (e.g., `yourname-community`).
     - Bind SNMP to the LAN interface only.
     - System Contact: Your name. 
![image](https://github.com/user-attachments/assets/7b447614-d231-438b-b581-2553d8b02b89)

2. **Restart SNMP Service**:
   - After saving changes, restart the SNMP service from the pfSense interface or CLI.

![image](https://github.com/user-attachments/assets/c6912fc4-69ae-42a9-9dfd-0a94a1c90709)

`Click the red arrow highlighted in the red box to restart the services. This is located at the top of the page`


---

### Step 2: Setting up `nmon01`
1. **Install SNMP Client**:
   - Log in to `nmon01` using SSH either through PuTTY or PowerShell (you should be able to do this by now) and download the necessary packages:

```bash
sudo yum install net-snmp-utils
```

2. **Setting Up web01 and nmon01 in AD**
- For smooth sailing from here on out, we are going to want to add web01 as well as nmon01 to the Forward and Reverse Lookup Zones.
    - Within the `AD01` server on your `Mgmt01` box, create new A records of both web01 and nmon01 making sure to add pointers.

![image](https://github.com/user-attachments/assets/74c5257c-5d81-45e5-affe-6a86a7ae58a0)

3. **Verify SNMP Connectivity**:
   - Use `snmpwalk` to query `fw01`:
     ```bash
     snmpwalk -Os -c SYS265 -v2c fw01-yourname system
     ```
   - Confirm the output includes system uptime and other SNMP data.

---

### Step 3: Configuring SNMP on `web01`
1. **Install SNMP Daemon**:
   - SSH into `web01` (using a named user) and run:
     ```bash
     sudo apt install net-snmpd-utils net-snmp
     ```
2. **Edit Configuration File**:
   - Backup the default configuration:
     ```bash
     sudo cp /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.bak
     ```
   - Remake the original configuration file (and delete everything from it):
     ```bash
     sudo vi /etc/snmp/snmpd.conf
     ```
        - while in `vi` you can type `gg` and then `dG` to clear the text from an entire file. `gg` puts you at the very top of the file and then `dG` deletes everything that comes after it. 
   - Add the following lines:
    ```
    com2sec myNetwork 10.0.5.0/24 SYS265
    group myROGroup v2c myNetwork
    view all included .1 80
    access myROGroup "" any noauth exact all none none
    ```
3. **Enable and Test SNMP**:
   - Start and enable SNMP service:
     ```bash
     sudo systemctl enable snmpd
     sudo systemctl start snmpd
     ```
   - Allow UDP port 161 through the firewall:
     ```bash
     sudo firewall-cmd --add-port=161/udp --permanent
     sudo firewall-cmd --add-port=162/udp --permanent
     sudo firewall-cmd --reload
     ```
   - Query `web01` from `nmon01` to verify:
     ```bash
     nslookup 10.0.5.200
     ```

     ```bash
     snmpwalk -Os -c SYS265 -v2c web01-yourname system
     ```

---

### Step 4: Configuring SNMP on `ad01`
1. **Install SNMP Service**:
   - Log in to `MGMT01` and open Server Manager.

![image](https://github.com/user-attachments/assets/f721e01a-1c5a-4343-af3b-052836692862)

   - Install the SNMP Service and SNMP Tools on `ad01` via the features wizard under "features".

2. **Configure SNMP Properties**:

- Go to the Computer Management application for AD01 and locate Services and Applications, then click on services and find SNMP Service within the list of services. 
   - In the SNMP services properties on `ad01`, set the following:
     - Community String: `SYS265`.
     - Allow SNMP queries only from `nmon01-yourname`.
     - Don't forget to hit apply to change the settings and restart the service when you exit the window. 

![image](https://github.com/user-attachments/assets/90af3f49-465f-4e7e-9de6-4596a510117b)

`side note, but you should probably enable these services on MGMT01 as well :)`

3. **Enable Remote Management**:
   - Use PowerShell on `MGMT01` to adjust the firewall on `ad01`:
     
     ```powershell
     Enter-PSSession -ComputerName ad01-yourname -Credential yourname\administrator
     Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True
     Exit
     ```
4. **Test SNMP**:
   - From `nmon01`, query `ad01`:
     ```bash
     snmpwalk -v2c -c yourname-community ad01-yourname system
     ```

---

### Step 5: Traffic Capture on `web01`
1. **Run `tcpdump` on `web01`**:
   - Start a packet capture on `web01`:
     ```bash
     sudo tcpdump -i eth192 port 161 -c10 -AAA
     ```
2. **Query `web01` from `nmon01`**:
   - Execute the SNMP query:
     ```bash
     snmpwalk -v2c -c yourname-community web01-yourname system
     ```
   - Review the `tcpdump` output for clear-text community strings.

---

## Research and Learning

### SNMP Security
- SNMPv2 transmits community strings in clear text, making it susceptible to interception.
- SNMPv3 offers secure communication via encryption and authentication, which should be used in production environments.

### SNMP Use Cases
- SNMP is widely used for monitoring system uptime, CPU usage, memory utilization, and network statistics.
- The modularity of SNMP allows integration with tools like Zabbix, Nagios, and custom scripts for comprehensive monitoring.

### Traffic Analysis with `tcpdump`
- The `tcpdump` tool provides real-time packet capture and analysis, helping identify vulnerabilities such as exposed credentials or unencrypted data.
- Capturing SNMP traffic highlighted the importance of securing communication channels.

---

## Summary
This lab demonstrated the configuration and usage of SNMP for network management. By enabling SNMP on key systems and integrating a monitoring server, we established a foundation for managing and analyzing networked devices. The hands-on use of tools like `snmpwalk` and `tcpdump` underscored the significance of secure configurations to protect sensitive data.


## New Commands

1. `snmpwalk` more specifically `snmpwalk -Os -c SYS265 -v2c ad01-aidan system`
    - Used to retrieve SNMP data from `fw01`. The output included system uptime and network statistics. Verified hostname with `nslookup`.

2. `tcpdump -i eth192 port 161 -c10 -AAA`

    - Used to capture SNMP traffic: