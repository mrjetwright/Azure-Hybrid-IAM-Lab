# Azure Hybrid Identity & Access Management (IAM) Lab

## Project Overview

Designed and deployed an enterprise-style Hybrid Identity and Access Management (IAM) environment integrating Windows Server Active Directory Domain Services (AD DS) with Microsoft Entra ID through Microsoft Entra Connect Sync.

This project simulates how organizations manage employee identities, authentication, access permissions, and account recovery across traditional on-premises and cloud-based environments.

The lab incorporates multifactor authentication (MFA), Conditional Access, Password Hash Synchronization (PHS), Self-Service Password Reset (SSPR), hybrid password writeback, and employee identity lifecycle management.

The infrastructure is hosted in Microsoft Azure and incorporates principles of Zero Trust, least privilege, defense in depth, and centralized identity administration.

---

## Architecture Overview

![Hybrid IAM Architecture](Diagrams/hybrid-identity-architecture.png)

### Architecture Documentation

- [Detailed Architecture Documentation](ARCHITECTURE.md)
- [Architecture Documentation PDF](Documentaion/Hybrid-IAM-Architecture.pdf)
- [Additional Architecture Screenshots](Screenshots/11-Architecture/)

### Infrastructure Components

| Component | Configuration |
|---|---|
| Cloud Platform | Microsoft Azure |
| Domain Controller | DC01 |
| Synchronization Server | ENTRA01 |
| Operating System | Windows Server |
| Active Directory Domain | iamlab.local |
| Microsoft Entra Domain | WrightIAMLab.onmicrosoft.com |
| Synchronization Service | Microsoft Entra Connect Sync |
| Authentication | Password Hash Synchronization |
| Multifactor Authentication | Microsoft Authenticator |
| Access Management | Conditional Access |
| Password Recovery | SSPR with Password Writeback |

---

## Project Objectives

- Deploy Windows Server infrastructure in Microsoft Azure.
- Establish an Active Directory domain.
- Configure organizational units, users, and security groups.
- Restrict administrative network access.
- Integrate Active Directory with Microsoft Entra ID.
- Configure Password Hash Synchronization.
- Implement multifactor authentication.
- Implement Conditional Access policies.
- Configure Self-Service Password Reset and hybrid password writeback.
- Simulate employee onboarding and offboarding.
- Validate security controls through authentication and audit logs.

---

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud infrastructure hosting |
| Azure Virtual Machines | Windows Server deployment |
| Azure Virtual Network | Private network communication |
| Network Security Groups | Network access restrictions |
| Windows Server | Enterprise identity infrastructure |
| Active Directory | User and group administration |
| Group Policy | Centralized Windows configuration |
| DNS | Domain name resolution |
| Microsoft Entra ID | Cloud identity management |
| Microsoft Entra Connect Sync | Hybrid identity synchronization |
| Microsoft Authenticator | Multifactor authentication |
| Conditional Access | Policy-based access management |
| Self-Service Password Reset | Account recovery |
| PowerShell | Administration and automation |
| Synchronization Service Manager | Synchronization monitoring |
| Microsoft Entra Sign-in Logs | Authentication auditing |
| Microsoft Entra Audit Logs | Identity activity monitoring |

---

## Project Implementation

| Phase | Implementation | Screenshot Documentation |
|---|---|---|
| 01 | Azure Setup | [View Screenshots](Screenshots/01-Azure-Setup/) |
| 02 | Windows Server | [View Screenshots](Screenshots/02-Windows-Server/) |
| 03 | Active Directory | [View Screenshots](Screenshots/03-Active%20Directory/) |
| 04 | Users and Groups | [View Screenshots](Screenshots/04-Users-and-Groups/) |
| 05 | Group Policy | [View Screenshots](Screenshots/05-Group-Policy/) |
| 06 | Entra Connect and Hybrid Identity Synchronization | [View Screenshots](Screenshots/06-Entra-Connect/) |
| 07 | Multifactor Authentication | [View Screenshots](Screenshots/07-MFA/) |
| 08 | Conditional Access | [View Screenshots](Screenshots/08-Conditional-Access/) |
| 09 | Self-Service Password Reset | [View Screenshots](Screenshots/09-SSPR/) |
| 10 | End-to-End Testing | [View Screenshots](Screenshots/10-Testing/) |
| 11 | Architecture | [View Screenshots](Screenshots/11-Architecture/) |

---

## Phase 1 — Azure Infrastructure Deployment

Deployed the infrastructure required to support a hybrid identity environment.

### Implementation

- Deployed DC01 and ENTRA01 virtual machines.
- Configured Azure virtual networking.
- Configured Network Security Groups.
- Established private communication between virtual machines.
- Configured administrative RDP access with trusted source IP restrictions.
- Established the network foundation for Active Directory and Microsoft Entra Connect.

[View Azure Infrastructure Screenshots](Screenshots/01-Azure-Setup/)

---

## Phase 2 — Windows Server Configuration

Prepared the Windows Server virtual machines for directory services and hybrid identity synchronization.

- DC01: dedicated Active Directory and DNS infrastructure.
- ENTRA01: domain-joined Microsoft Entra Connect Sync server.
- Configured server networking and DNS for private domain communication.

[View Windows Server Screenshots](Screenshots/02-Windows-Server/)

---

## Phase 3 — Active Directory Configuration

Configured Active Directory Domain Services to establish a centralized identity management environment.

### Implementation

- Installed Active Directory Domain Services.
- Promoted DC01 to a domain controller.
- Established the iamlab.local domain.
- Configured DNS services.
- Created organizational units.
- Verified domain functionality.
- Joined the Microsoft Entra Connect server to the domain.

### Active Directory Structure

```text
iamlab.local
├── Corporate
│   ├── Users
│   └── Groups
└── Domain Controllers
    └── DC01
```

[View Active Directory Screenshots](Screenshots/03-Active%20Directory/)

---

## Phase 4 — Users and Security Groups

Created a simulated corporate directory containing employee identities and role-based security groups.

### Implementation

- Created employee accounts using PowerShell.
- Configured user attributes and organizational information.
- Created security groups.
- Assigned employees to appropriate groups.
- Organized directory objects within organizational units.
- Reviewed account status and group memberships.

### Identity Management Principles

- Centralized identity administration.
- Group-based access management.
- Least privilege.
- Separation of administrative responsibilities.
- Consistent user naming conventions.

[View Users and Security Groups Screenshots](Screenshots/04-Users-and-Groups/)

---

## Phase 5 — Group Policy

Group Policy provides centralized configuration management for domain-joined Windows systems. The accompanying screenshot folder documents the Group Policy portion of the lab.

[View Group Policy Screenshots](Screenshots/05-Group-Policy/)

---

## Phase 6 — Microsoft Entra Connect and Hybrid Identity Synchronization

Configured Microsoft Entra ID as the cloud identity provider for the hybrid environment and deployed Microsoft Entra Connect Sync on ENTRA01.

### Tenant Configuration

- Established the Microsoft Entra tenant.
- Configured cloud administrator accounts.
- Configured the tenant's identity namespace.
- Established an alternative Active Directory UPN suffix.
- Updated employee UPNs to support cloud authentication.
- Reviewed identity security and licensing requirements.

| Component | Domain |
|---|---|
| Active Directory | iamlab.local |
| Microsoft Entra ID | WrightIAMLab.onmicrosoft.com |
| Alternative UPN Suffix | WrightIAMLab.onmicrosoft.com |

### Entra Connect Deployment

- Installed Microsoft Entra Connect Sync.
- Established the Active Directory connector.
- Established the Microsoft Entra connector.
- Configured Password Hash Synchronization.
- Configured directory synchronization.
- Reviewed synchronization service operations.

### Synchronization Architecture

```mermaid
flowchart LR
    A["DC01 - Active Directory"] --> B["ENTRA01 - Entra Connect Sync"]
    B --> C["Microsoft Entra ID"]
```

### Identity Synchronization

- Synchronized Active Directory users to Microsoft Entra ID.
- Configured cloud-compatible user principal names.
- Reviewed synchronized identity attributes.
- Configured Password Hash Synchronization.
- Performed directory synchronization operations.
- Reviewed synchronization results.

Execute on the Microsoft Entra Connect server:

```powershell
Start-ADSyncSyncCycle -PolicyType Delta
```

### Password Hash Synchronization

Password Hash Synchronization allows users to authenticate to Microsoft Entra ID using the same password associated with their Active Directory account.

Further-derived password hashes are synchronized to Microsoft Entra ID. Plaintext passwords are not transferred.

[View Microsoft Entra Connect and Identity Synchronization Screenshots](Screenshots/06-Entra-Connect/)

---

## Phase 7 — Multifactor Authentication (MFA)

Configured Microsoft Authenticator to strengthen identity verification and reduce the risk of unauthorized account access.

### Implementation

- Configured Microsoft Authenticator authentication methods.
- Established an MFA pilot security group.
- Configured push authentication.
- Configured additional authentication request context.
- Registered test user authentication methods.
- Reviewed MFA registration information.

### Authentication Security Features

- Microsoft Authenticator push notifications.
- Number matching.
- Application name information.
- Geographic location information.
- Group-based policy targeting.

[View MFA Configuration Screenshots](Screenshots/07-MFA/)

---

## Phase 8 — Conditional Access

Designed Conditional Access policies to enforce authentication requirements and reduce exposure to legacy authentication.

### Policy 1 — Require Multifactor Authentication

| Setting | Configuration |
|---|---|
| Policy Name | CA001 - Require MFA for All Users |
| User Scope | Initial pilot group |
| Exclusions | Emergency access account |
| Target Resources | All cloud resources |
| Grant Control | Require multifactor authentication |
| Initial Policy State | Report-only |

### Policy 2 — Block Legacy Authentication

| Setting | Configuration |
|---|---|
| Policy Name | CA002 - Block Legacy Authentication |
| User Scope | All users |
| Exclusions | Emergency access account |
| Target Resources | All cloud resources |
| Client Conditions | Legacy authentication clients |
| Grant Control | Block access |
| Initial Policy State | Report-only |

### Policy Documentation

![Conditional Access Policies](Screenshots/08-Conditional-Access/Conditional-Access-Policies-Overview.png)

### Validation Approach

- Evaluate policy impact using Report-only mode.
- Simulate authentication scenarios using the What If tool.
- Review Conditional Access results in sign-in logs.
- Verify emergency access exclusions before enforcement.
- Validate protected sign-ins after enabling applicable policies.

[View Conditional Access Screenshots](Screenshots/08-Conditional-Access/)

---

## Phase 9 — Self-Service Password Reset (SSPR)

Configured Self-Service Password Reset and hybrid password writeback to support secure account recovery.

### Implementation

- Configured SSPR user scope.
- Configured recovery authentication requirements.
- Configured recovery method registration.
- Identified the Active Directory connector service account.
- Reviewed required delegated Active Directory permissions.
- Enabled password writeback in Microsoft Entra Connect.
- Configured on-premises password reset integration.

### Password Writeback Architecture

```mermaid
flowchart TD
    A["User Initiates Password Reset"]
    B["Microsoft Entra SSPR"]
    C["Identity Verification"]
    D["Microsoft Entra Connect Sync"]
    E["Active Directory Password Update"]

    A --> B --> C --> D --> E
```

### Password Writeback Configuration

![Password Writeback Configuration](Screenshots/09-SSPR/SSPR48c-SSPR-On-Premises-Integration.png)

### Verification Command

Execute on the domain controller:

```powershell
Get-ADUser -Identity schen -Properties PasswordLastSet |
Select-Object Name, SamAccountName, PasswordLastSet
```

This command allows administrators to compare Active Directory password timestamps before and after a cloud-initiated password reset.

[View SSPR Screenshots](Screenshots/09-SSPR/)

---

## Phase 10 — End-to-End Testing

The environment is evaluated through identity lifecycle, authentication, access management, and account recovery scenarios.

### Test Results

| Test | Expected Outcome | Result |
|---|---|---|
| Employee Onboarding | New AD user synchronizes to Entra ID | Pending Verification |
| Employee Offboarding | Disabled account state synchronizes to Entra ID | Pending Verification |
| Security Group Management | Group membership additions and removals synchronize | Pending Verification |
| MFA | User successfully completes protected authentication | Pending Verification |
| Conditional Access | Expected policy evaluation appears in sign-in logs | Pending Verification |
| SSPR | User successfully resets their password | Pending Verification |
| Password Writeback | Cloud password reset updates Active Directory | Pending Verification |

### Testing Tools

- Active Directory PowerShell.
- Microsoft Entra admin center.
- Synchronization Service Manager.
- Microsoft Entra sign-in logs.
- Microsoft Entra audit logs.
- Conditional Access What If tool.

[View End-to-End Testing Screenshots](Screenshots/10-Testing/)

---

## Phase 11 — Architecture Documentation

The architecture documentation describes infrastructure topology, identity synchronization, security controls, password writeback, design decisions, and limitations.

- [View Architecture Screenshots](Screenshots/11-Architecture/)
- [Detailed Architecture Documentation](ARCHITECTURE.md)
- [Architecture Documentation PDF](Documentaion/Hybrid-IAM-Architecture.pdf)
- [Standalone Architecture Diagram](Diagrams/hybrid-identity-architecture.png)

---

## Identity Lifecycle Management

The project incorporates the Joiner-Mover-Leaver (JML) identity lifecycle model used within enterprise identity management.

### Joiner — Employee Onboarding

- Create an Active Directory account.
- Configure employee attributes.
- Assign appropriate security groups.
- Synchronize the employee identity to Microsoft Entra ID.
- Configure authentication methods.

### Mover — Access Modification

- Modify employee attributes.
- Add or remove security group memberships.
- Synchronize updated permissions.
- Verify cloud directory membership.

### Leaver — Employee Offboarding

- Disable the Active Directory account.
- Remove unnecessary group memberships.
- Synchronize the disabled account state.
- Verify that new cloud authentication attempts are blocked.
- Revoke existing cloud sessions.

Disabling an account does not necessarily terminate every existing cloud session immediately. Session revocation and token behavior must be considered separately.

---

## Security Controls

| Security Control | Purpose |
|---|---|
| Network Security Groups | Reduce unauthorized network access |
| Restricted RDP | Limit administrative access to trusted sources |
| Password Hash Synchronization | Support hybrid cloud authentication |
| Multifactor Authentication | Protect against compromised passwords |
| Conditional Access | Enforce authentication requirements |
| Legacy Authentication Blocking | Reduce exposure to insecure authentication |
| Security Groups | Support organized access management |
| Emergency Access Accounts | Reduce administrative lockout risk |
| Delegated Connector Permissions | Apply least privilege |
| Self-Service Password Reset | Provide secure account recovery |
| Password Writeback | Maintain consistent hybrid credentials |
| Sign-in and Audit Logs | Monitor authentication and identity activity |
| Session Revocation | Support secure employee offboarding |

---

## PowerShell Administration

PowerShell was utilized to support Active Directory administration, identity synchronization, and account validation.

### Verify Active Directory Users

```powershell
Get-ADUser -Filter * `
-SearchBase "OU=Users,OU=Corporate,DC=iamlab,DC=local" |
Select-Object Name, SamAccountName, UserPrincipalName, Enabled
```

### Create a Security Group

```powershell
New-ADGroup `
-Name "SG-IT-Support-Test" `
-GroupScope Global `
-GroupCategory Security `
-Path "OU=Groups,OU=Corporate,DC=iamlab,DC=local"
```

### Add a User to a Security Group

```powershell
Add-ADGroupMember `
-Identity "SG-IT-Support-Test" `
-Members jcarter
```

### Verify Group Membership

```powershell
Get-ADGroupMember -Identity "SG-IT-Support-Test"
```

### Remove a User from a Security Group

```powershell
Remove-ADGroupMember `
-Identity "SG-IT-Support-Test" `
-Members jcarter
```

### Disable a User Account

```powershell
Disable-ADAccount -Identity jcarter
```

### Initiate Delta Synchronization

```powershell
Start-ADSyncSyncCycle -PolicyType Delta
```

### Verify Password Writeback

```powershell
Get-ADUser -Identity schen -Properties PasswordLastSet |
Select-Object Name, SamAccountName, PasswordLastSet
```

---

## Skills Demonstrated

- Identity and Access Management (IAM)
- Microsoft Azure Administration
- Windows Server Administration
- Active Directory Administration
- Microsoft Entra ID Administration
- Hybrid Identity Architecture
- Identity Lifecycle Management
- PowerShell Automation
- Multifactor Authentication
- Conditional Access
- Password Hash Synchronization
- Password Writeback
- Account Recovery
- Security Group Management
- Network Security
- Security Auditing
- Authentication Troubleshooting
- Technical Documentation
- Security Control Validation

---

## Lessons Learned

- The importance of DNS configuration in Active Directory environments.
- The relationship between on-premises and cloud identity providers.
- The difference between directory synchronization and password writeback.
- The importance of staged Conditional Access deployment.
- The distinction between MFA registration and MFA enforcement.
- The importance of delegated service account permissions.
- The limitations of account disabling and cloud session termination.
- The value of authentication logs and audit logs when troubleshooting identity-related issues.
- The importance of validating security controls rather than relying solely on successful configuration.

---

## Future Enhancements

Potential enhancements to the lab include:

- Microsoft Entra Privileged Identity Management (PIM).
- Microsoft Entra ID Governance.
- Access Reviews.
- Entitlement Management.
- Automated identity lifecycle workflows.
- Microsoft Intune integration.
- Device compliance-based Conditional Access.
- Phishing-resistant MFA using FIDO2 security keys and passkeys.
- Microsoft Sentinel integration.
- Azure Bastion.
- Additional domain controller for redundancy.
- Microsoft Entra Connect staging server.
- Automated security monitoring and reporting.

---

## References

- [Microsoft Entra ID Documentation](https://learn.microsoft.com/en-us/entra/)
- [Microsoft Azure Documentation](https://learn.microsoft.com/en-us/azure/)
- [Active Directory Documentation](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/)
- [Microsoft Entra Connect Sync](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/)
- [Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/)
- [Microsoft Entra Authentication](https://learn.microsoft.com/en-us/entra/identity/authentication/)

---

## Author

**Jackson Wright**

B.S. in Cybersecurity — Kennesaw State University

CompTIA Security+ | CompTIA A+

Interests: Identity and Access Management, Cybersecurity, Cloud Security, and Enterprise IT Infrastructure.

GitHub: [mrjetwright](https://github.com/mrjetwright)

---

## Disclaimer

This project was developed for educational purposes in a controlled lab environment. All employee identities are simulated test accounts. Sensitive credentials and authentication secrets should be excluded from public documentation.
