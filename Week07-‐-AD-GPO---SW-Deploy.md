me when I do my tech journals :3

# Overview

This lab focused on **using Active Directory Group Policy Objects (GPOs) for software deployment and organizational unit (OU) management**. The goal was to create an OU, deploy software using GPOs, and verify the deployment through PowerShell and GUI methods.

---

# Part 1: Preparing Active Directory for GPO Deployment

## Creating and Deleting Organizational Units (OUs)

Using PowerShell on `AD01` via `MGMT01`, we created a new OU called **Software Deploy**, moved relevant users and computers into it, and deleted the previous **Test OU**.

### Creating the OU

```powershell
New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=domain,DC=local"
```

### Moving Objects to the OU

```powershell
Move-ADObject -Identity "CN=WKS01,OU=Computers,DC=domain,DC=local" -TargetPath "OU=Software Deploy,DC=domain,DC=local"
Move-ADObject -Identity "CN=YourUserName,OU=Users,DC=domain,DC=local" -TargetPath "OU=Software Deploy,DC=domain,DC=local"
```

### Deleting the Test OU

```powershell
Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=domain,DC=local" -Recursive
```

The `-Recursive` parameter ensures all child objects are deleted along with the OU.

---

# Part 2: Preparing Software Deployment

## Creating a Share for Software Installation

On `MGMT01`, a network share named `Software` was created, and the **PuTTY installer (`putty.msi`)** was placed inside this share.

To create the share:

1. Create a directory called `Software`.
2. Right-click the folder > Properties > Sharing tab > Share...
3. Set appropriate permissions and click Apply.

---

# Part 3: Creating and Deploying GPOs

## Creating the GPO

On `MGMT01`, **Group Policy Management** was used to create a new GPO named `Deploy SW` linked to the `Software Deploy` OU.

### Steps:
1. Open Group Policy Management (`gpmc.msc`).
2. Right-click the `Software Deploy` OU > Create a GPO in this domain, and link it here.
3. Name the GPO `Deploy SW`.

### Editing the GPO
1. Right-click the `Deploy SW` GPO > Edit.
2. Navigate to:
   - **Computer Configuration** > **Policies** > **Software Settings** > **Software Installation**.
3. Right-click > New > Package.
4. Browse to the network share (`\\MGMT01\Software\putty.msi`).
5. Select `Assigned` and click OK.

## Forcing GPO Update on Client

On `WKS01`, run the following command to force a GPO update:

```powershell
gpupdate /force
```

This command will prompt a restart if necessary.

---

# Part 4: Validating Deployment

## Checking Installation Status via GUI
1. Log into `WKS01` using a regular named account.
2. Open **Event Viewer** (`eventvwr.msc`).
3. Navigate to:
   - **Windows Logs** > **System**.
4. Check for an event with the message:
   - *“The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded.”*

## Checking Installation Status via PowerShell

```powershell
Get-WinEvent -LogName System -FilterXPath "*[System/Provider[@Name='Application Management Group Policy']]"
```

This command should display relevant event logs confirming the installation status.

---

