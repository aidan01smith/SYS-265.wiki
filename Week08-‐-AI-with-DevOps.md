# AI with DevOps - Playbooks

## Windows Authentication Playbook

This playbook configures various Windows authentication policies, including lockout thresholds and disabling Ctrl-Alt-Delete at login.

Playbook Link: [[Windows Authentication Settings](https://github.com/aidan01smith/devop_with_ai/blob/main/Windows_Authentication_Settings.yml)](https://github.com/aidan01smith/devop_with_ai/blob/main/Windows_Authentication_Settings.yml)

---

## Basic Windows Hardening

This playbook applies basic hardening to `ad01` by configuring Windows Update settings and enabling the firewall.

Playbook Link: [[Basic Windows Hardening](https://github.com/aidan01smith/devop_with_ai/blob/main/Basic_Windows_Hardening.yml)](https://github.com/aidan01smith/devop_with_ai/blob/main/Basic_Windows_Hardening.yml)

---

## Rocky Security Controls

This playbook focuses on enforcing security policies on Rocky Linux systems, particularly around password policies and firewall configuration.

Playbook Link: [[Rocky Security Controls](https://github.com/aidan01smith/devop_with_ai/blob/main/Rocky_Security_Controls.yml)](https://github.com/aidan01smith/devop_with_ai/blob/main/Rocky_Security_Controls.yml)

---

## Password Quality Package Installation (Rocky Linux)

This task involves installing the `libpwquality` package to enforce password quality rules on Rocky Linux systems.

### Playbook Example:
```yaml
- name: Install Password Quality Package
  hosts: rocky
  become: yes
  tasks:
    - name: Install libpwquality
      yum:
        name: libpwquality
        state: present
```

---

## Enforcing Strong Passwords (Rocky Linux)

This task enforces strong password policies by modifying PAM configuration files.

### Playbook Example:
```yaml
- name: Enforce Strong Password Policy
  hosts: rocky
  become: yes
  tasks:
    - name: Configure PAM to enforce password complexity
      lineinfile:
        path: /etc/security/pwquality.conf
        regexp: '^minlen='
        line: 'minlen=14'
        state: present

    - name: Set password complexity requirements
      lineinfile:
        path: /etc/security/pwquality.conf
        regexp: '^minclass='
        line: 'minclass=4'
        state: present
```

---

## Firewall Configuration (Windows & Linux)

The Windows firewall is configured via the `Basic Windows Hardening` playbook. On Rocky Linux systems, the firewall is configured via the `Rocky Security Controls` playbook.

### Playbook Example (Rocky Linux):
```yaml
- name: Enable and Start Firewall
  hosts: rocky
  become: yes
  tasks:
    - name: Enable firewalld
      service:
        name: firewalld
        state: started
        enabled: yes

    - name: Allow SSH through the firewall
      firewalld:
        service: ssh
        permanent: true
        state: enabled
```

### Playbook Example (Windows):
```yaml
- name: Enable Windows Firewall
  hosts: windows
  tasks:
    - name: Ensure Windows Firewall is enabled
      win_feature:
        name: Windows-Defender-Features
        state: present
```

---

## Lockout Threshold Policy Configuration (Windows)

This playbook is configured within the `Windows Authentication Settings` playbook to set lockout thresholds for accounts.

### Playbook Example:
```yaml
- name: Configure Lockout Threshold
  hosts: windows
  tasks:
    - name: Set Account Lockout Threshold
      win_security_policy:
        name: LockoutThreshold
        setting: 3
```

---

## Disable Ctrl-Alt-Delete at Login (Windows)

This configuration is handled by the `[Windows Authentication Settings](https://github.com/aidan01smith/devop_with_ai/blob/main/Windows_Authentication_Settings.yml)` playbook to disable Ctrl-Alt-Delete at login.

### Playbook Example:
```yaml
- name: Disable Ctrl-Alt-Delete Requirement for Login
  hosts: windows
  tasks:
    - name: Disable CAD
      win_regedit:
        path: HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System
        name: DisableCAD
        value: 1
        type: dword
```

---

# Playbook References
- [Windows Authentication Settings](https://github.com/aidan01smith/devop_with_ai/blob/main/Windows_Authentication_Settings.yml)
- [[Basic Windows Hardening](https://github.com/aidan01smith/devop_with_ai/blob/main/Basic_Windows_Hardening.yml)](https://github.com/aidan01smith/devop_with_ai/blob/main/Basic_Windows_Hardening.yml)
- [[Rocky Security Controls](https://github.com/aidan01smith/devop_with_ai/blob/main/Rocky_Security_Controls.yml)](https://github.com/aidan01smith/devop_with_ai/blob/main/Rocky_Security_Controls.yml)