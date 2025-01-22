# Overview

In this lab, we focused on building a foundational network architecture that incorporates routing and Windows systems, specifically leveraging Server 2019 Desktop and Core. The goal was to configure a realistic server environment consisting of a routed network (LAN and WAN) while preparing for subsequent tasks in future labs.

Key objectives included configuring a pfSense firewall, setting up Windows 10 and Server 2019 systems, and establishing Active Directory. By the end of this lab, we successfully verified our configurations and demonstrated essential networking and Windows administration skills.

# Lab Architecture

![image](https://github.com/user-attachments/assets/3e8016b7-24a6-4735-a5c4-ed3c5351d708)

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

---

### 2. Configure WKS01 (Windows 10 Workstation)
- Created a new local administrator account.
- Assigned a static IP of `10.0.5.100`, subnet mask `255.255.255.0`, gateway `10.0.5.2`, and DNS `10.0.5.2`.
- Verified connectivity by pinging `10.0.5.2` and resolving external domains.

---

### 3. Configure AD01 (Server Core)
- Set the IP address to `10.0.5.5`, subnet mask `255.255.255.0`, gateway `10.0.5.2`, and DNS `10.0.5.2`.
- Renamed the computer to `ad01-yourname` and installed Active Directory using PowerShell:
  ```powershell
  Install-ADDSForest -DomainName "yourfirstname.local"

---

### 4. Management Server (MGMT01)

- **Configured Server 2019 with GUI**:
  - IP: `10.0.5.10`
  - Gateway: `10.0.5.2`
  - DNS: `10.0.5.2`
  - Hostname: `mgmt01-yourname`.
- **Domain Integration**:
  - Joined the domain and added `ad01` to the list of managed servers via Server Manager.
- **Remote Management**:
  - Installed features to enable remote management of other servers.

---

### 5. Domain and DNS Configuration

- **Created Domain Users**:
  - `first.lastname`
  - `first.lastname-adm` (added to Domain Admins group).
- **DNS Configuration**:
  - Added a reverse lookup zone for `10.0.5.x`.
  - Created the following DNS records:
    - **A Records**:
      - `fw01`
      - `ad01`
      - `mgmt01`
    - **PTR Records**:
      - Associated `fw01`, `ad01`, and `mgmt01` with their respective IP addresses.


# New Commands Used

```powershell
Get-ADComputer -Filter * 

- This command lists all computers joined to the domain.


Get-ADUser -Filter * | Select-Object Name 

- Retrieves user objects from Active Directory.


 Get-DnsServerResourceRecord -ZoneName "yourfirstname.local" 

- Retrieves DNS resource records from a specified DNS zone on a DNS server


Get-DnsServerResourceRecord -ZoneName "10.in-addr.arpa" -Node "5" 

- Retrieves DNS resource records from a specific DNS zone or node.
```

## Further Research

### Containerization
Containers package software and applications to run consistently across different machines without including their own operating system. Instead, they use the host machine's OS kernel, making them lightweight, portable, and efficient. Containers provide isolated environments ideal for testing and deployment. Popular container platforms include Docker and Kubernetes.

**Source**: [IBM on Containerization](https://www.ibm.com/topics/containerization)

---

### DevOps
DevOps integrates "development" and "operations" to enhance collaboration, efficiency, and automation within IT teams. This approach often employs continuous integration and deployment to automate repetitive tasks, such as provisioning virtual machines. DevOps also focuses on automating monitoring processes, like setting up alerts for security events.

**Source**: [TechTarget on DevOps](https://www.techtarget.com/searchitoperations/definition/DevOps)

---

### Windows Server Core
Windows Server Core is a streamlined, CLI-only version of Windows Server designed for efficiency. It reduces resource usage by omitting the GUI, as most interactions occur remotely via tools like PowerShell, RSAT, or SSH. This approach minimizes memory and performance overhead while maintaining essential server functionality.

**Source**: [Microsoft Documentation on Server Core](https://learn.microsoft.com/en-us/windows-server/administration/server-core/what-is-server-core)
