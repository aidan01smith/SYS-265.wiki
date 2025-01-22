# Overview

In this lab, we focused on building a foundational network architecture that incorporates routing and Windows systems, specifically leveraging Server 2019 Desktop and Core. The goal was to configure a realistic server environment consisting of a routed network (LAN and WAN) while preparing for subsequent tasks in future labs.

Key objectives included configuring a pfSense firewall, setting up Windows 10 and Server 2019 systems, and establishing Active Directory. By the end of this lab, we successfully verified our configurations and demonstrated essential networking and Windows administration skills.

# Lab Architecture

The lab environment included the following components:
- **FW01 (pfSense Firewall)**: Routing traffic between the LAN and WAN.
- **WKS01 (Windows 10)**: A workstation configured with a static IP and connected to the LAN.
- **AD01 (Server Core)**: Configured as an Active Directory server with a new domain.
- **MGMT01 (Server 2019 with GUI)**: Remotely managed Server Core systems and managed Active Directory.

The final architecture included appropriate IP configurations and ensured connectivity across all systems.

# Lab Steps and Configurations

### 1. Configure pfSense Firewall (FW01)
- Assigned WAN interface to the public IP (`10.0.17.119`) and LAN interface to `10.0.5.2/24`.
- Set the WAN gateway to `10.0.17.2` and verified internet connectivity using `ping google.com`.
- Accessed the pfSense web interface and configured:
  - Hostname: `fw01-yourfirstname`
  - Primary DNS: `8.8.8.8`
  - Domain: `yourfirstname.local`
  - Unchecked "Block RFC1918 Private Networks."

### 2. Configure WKS01 (Windows 10 Workstation)
- Created a new local administrator account.
- Assigned a static IP of `10.0.5.100`, subnet mask `255.255.255.0`, gateway `10.0.5.2`, and DNS `10.0.5.2`.
- Verified connectivity by pinging `10.0.5.2` and resolving external domains.

### 3. Configure AD01 (Server Core)
- Set the IP address to `10.0.5.5`, subnet mask `255.255.255.0`, gateway `10.0.5.2`, and DNS `10.0.5.2`.
- Renamed the computer to `ad01-yourname` and installed Active Directory using PowerShell:
  ```powershell
  Install-ADDSForest -DomainName "yourfirstname.local"


# New Commands Used

1. ` Get-ADComputer -Filter * `

- This command lists all computers joined to the domain.

2. ` Get-ADUser -Filter * | Select-Object Name `

- Retrieves user objects from Active Directory.

3. ` Get-DnsServerResourceRecord -ZoneName "yourfirstname.local" `

- Retrieves DNS resource records from a specified DNS zone on a DNS server

4. ` Get-DnsServerResourceRecord -ZoneName "10.in-addr.arpa" -Node "5" `

- Retrieves DNS resource records from a specific DNS zone or node.