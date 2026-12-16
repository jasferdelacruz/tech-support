# IT Support Home Lab

A hands-on practice environment for learning and showing common **IT support, technical support, and helpdesk** tasks: managing user accounts, resetting passwords, setting up network services, and troubleshooting login, connectivity, and system issues.

The lab copies a small business network: a Windows Server domain controller, with Windows and Linux client computers joined to it.

> **Author:** Jasfer Dela Cruz
> **Portfolio:** [jasferdelacruz.com](https://jasferdelacruz.com) | **LinkedIn:** [linkedin.com/in/jasferdelacruz](https://www.linkedin.com/in/jasferdelacruz/)

---

## Table of Contents

- [Lab Overview](#lab-overview)
- [Lab Environment](#lab-environment)
- [Skills Demonstrated](#skills-demonstrated)
- [What I Built](#what-i-built)
- [PowerShell Automation](#powershell-automation)
- [Troubleshooting Scenarios](#troubleshooting-scenarios)
- [Repository Structure](#repository-structure)
- [Roadmap](#roadmap)
- [Screenshots](#screenshots)

---

## Lab Overview

| Item | Details |
|---|---|
| **Purpose** | Practice everyday IT support and helpdesk tasks in a safe environment |
| **Hypervisor** | VMware Workstation |
| **Server** | Windows Server (Active Directory, DNS, DHCP, Group Policy) |
| **Clients** | Windows 10/11 and Linux (Ubuntu), joined to the domain |
| **Automation** | PowerShell scripts for common account tasks |
| **Documentation** | Step-by-step notes and screenshots for every part of the build |

---

## Lab Environment

```
                 ┌──────────────────────────────┐
                 │      Windows Server (DC)     │
                 │  AD DS  •  DNS  •  DHCP  •  GPO │
                 └──────────────┬───────────────┘
                                │
                     Lab network (VMware)
                                │
              ┌─────────────────┴─────────────────┐
              │                                   │
     ┌────────┴────────┐                 ┌────────┴────────┐
     │ Windows 10/11   │                 │  Linux (Ubuntu) │
     │ Domain client   │                 │  Domain client  │
     └─────────────────┘                 └─────────────────┘
```

| Machine | OS | Role |
|---|---|---|
| `DC01` | Windows Server | Domain controller, DNS, DHCP, Group Policy |
| `WIN-CLIENT01` | Windows 10/11 | End-user workstation |
| `LNX-CLIENT01` | Ubuntu | Linux end-user workstation |

> Replace the machine names above with the ones in your lab.

---

## Skills Demonstrated

- **User account management:** creating, disabling, and unlocking accounts; resetting passwords; managing group membership
- **Active Directory:** organizational units (OUs), users, groups, and joining computers to the domain
- **Network services:** setting up DNS and DHCP and checking that clients get the right IP settings
- **Group Policy:** applying settings to users and computers across the domain
- **Troubleshooting:** login failures, network and connectivity problems, and DNS issues
- **Scripting:** automating repetitive account tasks with PowerShell
- **Documentation:** writing clear, step-by-step notes that another technician could follow

---

## What I Built

### 1. Windows Server and Active Directory
- Installed Windows Server and promoted it to a domain controller
- Created an OU structure for departments, users, and computers
- Added test users and security groups

### 2. DNS and DHCP
- Set up DNS for the domain so clients can find the domain controller
- Set up a DHCP scope so clients get IP addresses automatically
- Confirmed clients received the correct IP, gateway, and DNS settings

### 3. Client Computers
- Joined Windows and Linux clients to the domain
- Tested logging in with domain user accounts

### 4. Group Policy
- Created and linked Group Policy Objects (GPOs) to OUs
- Checked that policies applied with `gpupdate /force` and `gpresult /r`

---

## PowerShell Automation

Scripts are in the [`/scripts`](./scripts) folder. They automate the account tasks helpdesk teams handle most often.

| Script | What it does |
|---|---|
| `New-LabUser.ps1` | Creates a new user account and puts it in the right OU and groups |
| `Reset-LabPassword.ps1` | Resets a user's password and makes them change it at next login |
| `Set-GroupMembership.ps1` | Adds or removes a user from security groups |

**Example: reset a password and unlock the account**

```powershell
Import-Module ActiveDirectory

$user = Read-Host "Enter username"
$newPassword = Read-Host "Enter temporary password" -AsSecureString

Set-ADAccountPassword -Identity $user -NewPassword $newPassword -Reset
Set-ADUser -Identity $user -ChangePasswordAtLogon $true
Unlock-ADAccount -Identity $user

Write-Host "Password reset for $user. They must change it at next login."
```

---

## Troubleshooting Scenarios

Each scenario follows the same steps a helpdesk technician would use: **issue → checks → cause → fix → confirm**.

### Scenario 1: User can't log in
| Step | Details |
|---|---|
| **Issue** | User gets "The referenced account is currently locked out" |
| **Checks** | Checked the account status in Active Directory Users and Computers |
| **Cause** | Too many failed login attempts locked the account |
| **Fix** | Unlocked the account and reset the password |
| **Confirm** | User logged in successfully and set a new password |

### Scenario 2: Client has no network access
| Step | Details |
|---|---|
| **Issue** | Client can't reach the domain or the internet |
| **Checks** | `ipconfig /all`, `ping`, checked the DHCP scope |
| **Cause** | Client got a 169.254.x.x (APIPA) address because it couldn't reach DHCP |
| **Fix** | Fixed the client's network adapter setting, then ran `ipconfig /release` and `ipconfig /renew` |
| **Confirm** | Client received a valid IP and could reach the domain controller |

### Scenario 3: Computer can't join the domain
| Step | Details |
|---|---|
| **Issue** | "An Active Directory Domain Controller could not be contacted" |
| **Checks** | `nslookup <domain>`, checked the client's DNS server setting |
| **Cause** | Client was using a public DNS server instead of the domain controller |
| **Fix** | Pointed the client's DNS to the domain controller's IP |
| **Confirm** | Computer joined the domain and restarted successfully |

> Replace or add scenarios with the issues you actually worked through in your lab.

---

## Repository Structure

```
tech-support/
├── README.md
├── docs/            # Step-by-step build notes
├── scripts/         # PowerShell automation scripts
├── troubleshooting/ # Write-ups of issues and fixes
└── screenshots/     # Images used in the docs
```

---

## Roadmap

Planned additions to make the lab closer to a real helpdesk:

- [ ] Jira ticketing with 10–15 realistic support tickets
- [ ] Asset tracking for lab hardware and software
- [ ] Remote support scenario using AnyDesk
- [ ] Patch management with WSUS
- [ ] Backup and restore test
- [ ] Knowledge base articles and SOPs (onboarding, password resets, printer and network troubleshooting)

---

## Screenshots

| | |
|---|---|
| ![Active Directory Users and Computers](screenshots/ad-users.png) | ![DHCP scope](screenshots/dhcp-scope.png) |
| *Active Directory OU structure* | *DHCP scope and leases* |
| ![Domain join](screenshots/domain-join.png) | ![PowerShell password reset](screenshots/powershell-reset.png) |
| *Client joined to the domain* | *Password reset script output* |

---

*This lab is for learning purposes only. All accounts and data are test values.*
