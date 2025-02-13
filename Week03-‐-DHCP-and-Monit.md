# DHCP Configuration and Monit System Monitoring

## DHCP Configuration Lab

### Overview
This lab focused on setting up a DHCP (Dynamic Host Configuration Protocol) server to dynamically assign IP addresses to clients on the network. The two available methods for setting up DHCP services were:
- **Using PfSense’s LAN DHCP Server**
- **Using Windows DHCP on AD01**

For this lab, the Windows DHCP server on AD01 was used. The DHCP server assigns IP addresses from the scope `.150 - .175`, with a `/24` subnet mask. The router is set as the firewall’s LAN interface, and the DNS server points to where the DNS records currently reside.

### Configuring DHCP on AD01

1. **Open Server Manager**
2. **Install the DHCP role** if it is not already installed:
   ```powershell
   Install-WindowsFeature -Name DHCP -IncludeManagementTools
3. **Authorize the DHCP Server**
   ```powershell
   Add-DhcpServerInDC -DnsName AD01.yourdomain.local -IPAddress 10.0.5.5
4. **Create a new DHCP Scope**
   ```powershell
   Add-DhcpServerv4Scope -Name "SYS265 DHCP Scope" -StartRange 10.0.5.150 -EndRange 10.0.5.175 -SubnetMask 255.255.255.0 -State Active
5. **Set the Default Gateway and DNS Server**
   ```powershell
   Set-DhcpServerv4OptionValue -ScopeId 10.0.5.0 -OptionId 3 -Value 10.0.5.1
   Set-DhcpServerv4OptionValue -ScopeId 10.0.5.0 -OptionId 6 -Value 10.0.5.2
6. **Restart the DHCP Service**
   ```powershell
   Restart-Service dhcpserver

### Verifying DHCP Configuration

On WKS01, the network adapter was configured to automatically retrieve an IP address and DNS server settings from the DHCP server.

To verify, a PowerShell script dhcp_check.ps1 was used:
   ```powershell
   $dhcpInfo = Get-NetIPConfiguration | Where-Object { $_.IPv4DefaultGateway -ne $null }

   Write-Output "Named Domain User: $env:USERNAME"
   Write-Output "IPv4 Address: $($dhcpInfo.IPv4Address.IPAddress)"
   Write-Output "DHCP Server's IP: $($dhcpInfo.DhcpServer)
   Write-Output "Gateway's IP: $($dhcpInfo.IPv4DefaultGateway.NextHop)"
   Write-Output "DNS Server's IP: $($dhcpInfo.DNSServer.ServerAddresses)"
   ```

---

## Monit System Monitoring Project

### Overview

Monit is a lightweight and efficient system monitoring tool used for tracking processes, system services, and hardware resources on Unix-based systems. This project involved installing and configuring Monit on a server, setting up system monitoring for AD01, and implementing email alerts for critical failures.

### Installing Monit

Ensure the system is up to date before installing Monit:

```bash
sudo yum update -y
```

Install Monit and its dependencies:

```bash
sudo yum install epel-release -y
sudo yum install monit -y
```

Verify that Monit is installed:

```bash
monit -V
```

Locate the Monit configuration file:

```bash
sudo nano /etc/monitrc
```

### Configuring Monit Dashboard

Monit runs a web-based dashboard on port `2812`. To enable access:

```bash
sudo nano /etc/monitrc
```

Modify the following lines:

```
set httpd port 2812 and
    allow admin:monit
```

Restart Monit:

```bash
sudo systemctl restart monit
```

Allow firewall access:

```bash
sudo firewall-cmd --add-port=2812/tcp --permanent
sudo firewall-cmd --reload
```

Access the dashboard at `http://10.0.5.11:2812` with credentials (`admin:monit`).

### Monitoring AD01 with Monit

Modify the Monit configuration file:

```bash
sudo nano /etc/monitrc
```

Add the monitoring rule:

```
check host kerberos_ad_server with address 10.0.5.5
    if failed port 88 type UDP then alert
```

Reload Monit:

```bash
monit reload
```

Verify in the dashboard that AD01 is being monitored.

### Alerting When Two Hosts Go Down

Create a script:

```bash
sudo nano /etc/check_both_services.sh
```

Add the following code:

```bash
#!/bin/bash
if ! ping -c 1 10.0.5.5 > /dev/null 2>&1 && ! ping -c 1 10.0.5.6 > /dev/null 2>&1; then
    exit 1
fi
exit 0
```

Make it executable:

```bash
sudo chmod +x /etc/check_both_services.sh
```

Add to Monit:

```bash
check program ad01_and_web01_down with path "/etc/check_both_services.sh"
    if status != 0 then alert
```

Reload Monit:

```bash
monit reload
```

### Setting Up Email Alerts

Configure an SMTP server for email alerts:

```bash
sudo nano /etc/monitrc
```

Add:

```
set mailserver smtp.gmail.com port 587
    username "your-email@gmail.com" password "your-app-password"
    using tlsv1
set alert your-email@gmail.com
```

Allow SMTP traffic:

```bash
sudo firewall-cmd --add-port=587/tcp --permanent
sudo firewall-cmd --reload
```

Reload Monit:

```bash
monit reload
```

Trigger an alert to test the setup.

### Conclusion

Monit is a simple yet effective tool for system monitoring. While its functionality is excellent for lightweight setups, it may not be ideal for larger-scale deployments requiring detailed reporting and centralized management. For more robust monitoring, alternatives like Nagios or Zabbix may be more suitable.