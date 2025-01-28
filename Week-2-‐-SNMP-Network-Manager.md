# Lab: SNMP Setup for Network Management

## Overview
This lab focused on configuring SNMP services across multiple systems (`fw01`, `web01`, and `ad01`) and setting up a network monitoring server (`nmon01`). The goal was to enable SNMP-based monitoring and explore how SNMP can provide insights into system status and network activity.

---

## Prerequisites
- `web01` configured with:
  - IP: `10.0.5.200/24`
  - Hostname: `web01-yourname`
  - No Active Directory membership.
- `fw01` configured with SNMP services and community string bound to the LAN interface.
- DNS resolving correctly across all systems.
- `nmon01` configured with:
  - IP: `10.0.5.11/24`
  - Domain search suffix and proper hostname (`nmon01-yourname`).
  - Disabled root SSH access, using a sudo-named user for management.

---

## Configuration Steps

### 1. SNMP on `fw01`
- Enabled SNMP services on `fw01`:
  - Configured community string.
  - Bound SNMP to the LAN interface.
  - Restarted SNMP service.

### 2. `nmon01` Setup
- Installed and tested SNMP client on `nmon01`.
- Used `snmpwalk` to query `fw01` for SNMP values.
- Verified connectivity via SSH using PuTTY.

### 3. SNMP on `web01`
- Installed SNMP daemon (`snmpd`) on `web01`.
- Configured `/etc/snmp/snmpd.conf` with minimal required settings:
- Enabled SNMP service and allowed `UDP 161` through the firewall.

### 4. SNMP on `ad01`
- Installed SNMP services via Server Manager on `MGMT01`.
- Configured SNMP properties:
- Added community string.
- Restricted queries to `nmon01`.
- Enabled "Remote Event Log Management" via PowerShell to fix remote management issues.
- Verified SNMP responses using `snmpwalk`.

### 5. Network Traffic Capture
- On `web01`, used `tcpdump` to capture SNMP traffic on port `161`.
- Verified that the community string appeared in clear text during the packet capture.

---

## New Commands

1. `snmpwalk` more specifically `snmpwalk -Os -c SYS265 -v2c ad01-aidan system`
    - Used to retrieve SNMP data from `fw01`. The output included system uptime and network statistics. Verified hostname with `nslookup`.

2. `tcpdump -i eth0 port 161 -c 10 -A`

    - Used to capture SNMP traffic: