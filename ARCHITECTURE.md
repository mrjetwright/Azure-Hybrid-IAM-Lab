# Hybrid Identity & Access Management Lab

**Architecture documentation · Jackson Wright**

A Microsoft Azure–hosted enterprise identity lab integrating Active Directory Domain Services (AD DS) and Microsoft Entra ID using Microsoft Entra Connect Sync. It models an on-premises directory in Azure and demonstrates hybrid identity provisioning, authentication, access policy enforcement, group management and password recovery.

> **Scope:** This document describes the established lab configuration and intended security controls, not a production deployment or a certification of completed testing. IP addresses, subnet ranges, resource sizes and unverified test results are intentionally omitted.

## System architecture

![Hybrid IAM architecture: DC01 and ENTRA01 inside an Azure VNet connected to Microsoft Entra ID](hybrid-identity-architecture.png)

The Azure VNet contains two Windows Server virtual machines. DC01 is the authoritative directory for synchronized employee identities. ENTRA01 is a domain-joined synchronization server. Microsoft Entra ID is a separate cloud service outside the VNet.

| Component | Role |
|---|---|
| DC01 | AD DS, DNS, employee accounts and groups, domain authentication and password policy |
| ENTRA01 | Microsoft Entra Connect Sync: AD DS connector, synchronization engine, cloud connector, PHS and password writeback |
| AD domain | `iamlab.local` |
| Entra tenant domain | `WrightIAMLab.onmicrosoft.com` |
| Azure VNet | Private communications between lab servers |
| Azure NSG | Restrict inbound administrative RDP to a trusted source IP (/32); validate implemented rules |
| Microsoft Entra ID | Cloud identities, MFA, Conditional Access, SSPR, sign-in and audit logs |
| Admin workstation | AD management through RDP and cloud administration through Entra admin center |
| Pilot user | Sarah Chen (`schen`), registered/tested according to the lab phases |

## Network topology

```mermaid
flowchart TB
    Admin["Administrator workstation<br/>Trusted public IP /32"]
    User["Pilot user<br/>Browser + Authenticator"]
    subgraph Azure["Microsoft Azure — simulated on-premises"]
        NSG["NSG · restricted TCP 3389"]
        subgraph VNet["Azure Virtual Network"]
            DC["DC01<br/>AD DS + DNS<br/>iamlab.local"]
            Sync["ENTRA01<br/>Entra Connect Sync<br/>Domain joined"]
            Sync <-->|Private AD and DNS traffic| DC
        end
        NSG --> DC
        NSG --> Sync
    end
    Cloud["Microsoft Entra ID<br/>WrightIAMLab.onmicrosoft.com"]
    Admin --> NSG
    Sync -->|"Outbound HTTPS / directory sync and PHS"| Cloud
    Cloud -.->|"Password writeback over connector-established channel"| Sync
    User -->|"Modern sign-in / SSPR"| Cloud
```

- ENTRA01 uses DC01's private address for DNS resolution and domain service discovery.
- Relevant private AD protocols include DNS (TCP/UDP 53), Kerberos (TCP/UDP 88), LDAP (TCP/UDP 389), SMB (TCP 445), RPC endpoint mapper (TCP 135), required dynamic RPC and Global Catalog ports as applicable. These are not public ingress requirements.
- The Entra Connect service needs outbound HTTPS (TCP 443) and required Microsoft endpoints; consult the vendor prerequisites for the exact environment.
- Password writeback does not require an inbound public listener on ENTRA01.
- Administrative RDP is designed to be restricted to a trusted public source IP. Verify actual NSG rules and associations before claiming that the restriction is enforced.
- No VNet CIDR, subnet, region, IP address, VM SKU, resource group or OS version is assumed. Confirm these from the Azure deployment.

## Directory and identity model

| Attribute | Example / design |
|---|---|
| AD forest/domain | `iamlab.local` |
| Corporate user OU | `OU=Users,OU=Corporate,DC=iamlab,DC=local` |
| Alternative UPN suffix | `WrightIAMLab.onmicrosoft.com` |
| Test user | Sarah Chen |
| AD account | `IAMLAB\schen` |
| Cloud UPN | `schen@WrightIAMLab.onmicrosoft.com` |
| MFA/SSPR pilot group | `SG-MFA-Pilot` (lab design; verify membership) |
| Lifecycle test objects | James Carter (`jcarter`), `SG-IT-Support-Test` (proposed Phase 10 objects) |
| AD DS connector account | Existing delegated connector account; typically MSOL_ prefix after Express setup, verify actual identity |

AD is authoritative for synced user objects and supported attributes. Entra ID manages cloud security policies, authentication methods and SSPR. The alternate UPN suffix supports a cloud-compatible sign-in name without renaming the AD domain. Cloud-only administrator accounts are separate from AD identities.

## Hybrid synchronization

```mermaid
flowchart LR
    A["AD DS<br/>Users, groups, attributes"] --> B["AD DS connector"]
    B --> C["Synchronization engine<br/>Import / sync / export"]
    C --> D["Entra connector"]
    D --> E["Microsoft Entra ID"]
    A -->|"Password hash processing (PHS)"| C
```

Directory synchronization exports eligible objects and attributes to Entra ID. Delta cycles are normally scheduled every 30 minutes by default; administrators can initiate a cycle from ENTRA01:

```powershell
Start-ADSyncSyncCycle -PolicyType Delta
```

A successful command indicates initiation, not completion. Inspect import, synchronization and export runs in Synchronization Service Manager and verify changes in the target directory.

Password Hash Synchronization (PHS) sends further-derived password hashes to Entra; it does not transfer plaintext passwords. Cloud password authentication does not need a live domain-controller query for every sign-in. PHS is separate from the object synchronization schedule.

## Identity security controls

| Control | Architecture design | Validation |
|---|---|---|
| Microsoft Authenticator | Push MFA scoped to pilot users; number matching; configure application and location context | Registered methods and actual successful MFA |
| CA001 – Require MFA for All Users | Initially pilot group, all resources, require MFA, exclude emergency account, report-only before enforcement | Report-only evaluation; enforced sign-in success when enabled |
| CA002 – Block Legacy Authentication | All users except emergency account; all resources; Exchange ActiveSync and Other clients; Block access; report-only before enforcement | Modern sign-in not applied; What If legacy-client test or actual block |
| Emergency access | Independent cloud-only emergency administrator, targeted exclusion from custom policies; test and monitor | Verified recovery access |
| Least privilege | Delegated connector permissions; separate service accounts and administrator roles | Connector identity and delegated ACL inspection |
| Network access | Trusted source /32 for RDP; AD services private | NSG configuration evidence |
| SSPR | Selected pilot group, two eligible recovery methods, password writeback using Connect Sync | Successful cloud reset and AD-side change |

MFA registration alone does not require MFA on every sign-in. An enabled Conditional Access policy evaluates applicable signals and requirements; existing MFA claims may satisfy the requirement. Review policy impact, confirm emergency access, and verify applicable licensing (Entra ID P1/P2 or equivalent entitlements). If transitioning from security defaults, establish equivalent replacement protections. Push MFA is not phishing-resistant.

## Self-service password reset and password writeback

```mermaid
flowchart TD
    U["Synced employee"] --> R["Entra SSPR"]
    R --> V["Verify two registered recovery methods"]
    V --> W["Password writeback service"]
    W --> S["ENTRA01<br/>AD DS connector"]
    S --> D["DC01<br/>Validate AD password policy and reset"]
    D --> N["Verify new AD and cloud credentials"]
```

For synced users, SSPR relies on enabled password writeback and appropriate licensing. The target design uses Microsoft Authenticator plus an eligible secondary method (such as recovery email or SMS). The AD connector needs narrowly delegated rights, including reset password, change password, write lockoutTime and pwdLastSet, and Unexpire Password as applicable. Do not grant Domain Admin or Enterprise Admin merely for routine writeback.

The lab conversation showed the writeback client was up and running and Connect Sync was set up. That is configuration evidence, not proof that a reset has propagated. To verify, record the test user's password timestamp before and after a cloud reset:

```powershell
Get-ADUser -Identity schen -Properties PasswordLastSet |
    Select-Object Name, SamAccountName, PasswordLastSet
```

Then validate the new credentials against both AD and Entra. Do not store passwords, QR codes, recovery codes or active verification codes in portfolio evidence.

## Identity lifecycle (Joiner–Mover–Leaver)

| Stage | Workflow | Source of truth |
|---|---|---|
| Joiner | Create user, populate attributes, assign applicable security groups, synchronize and verify cloud account | Active Directory |
| Mover | Modify group membership/attributes, synchronize and verify target membership | Active Directory |
| Leaver | Disable account, remove unnecessary memberships, synchronize, verify cloud disabled state, revoke sessions, test new sign-in | AD for account state; Entra for session revocation |

Disabling an AD account is not instantaneous cloud-wide session termination. New sign-ins should be denied after synchronization; existing access tokens and application-managed sessions may remain valid for a period. Group membership synchronization alone does not prove application access was granted or removed unless a resource is assigned to that group.

## Operations, monitoring and validation

- **Synchronization Service Manager:** inspect imports, synchronization and exports.
- **PowerShell / AD DS:** verify account enabled status, group membership, UPN and password timestamp.
- **Entra sign-in logs:** inspect authentication methods, MFA outcome and Conditional Access / Report-only results.
- **Entra audit logs:** review user, group, policy and password recovery events.
- **What If:** simulate policy targeting without claiming a real blocked login.
- **Windows Event Viewer:** investigate server and synchronization service errors.

### Test evidence register

No actual Phase 10 pass/fail results were supplied. Mark tests as passed only when the corresponding evidence exists.

| Test | Expected outcome | Screenshot | Status |
|---|---|---:|---|
| TC-001 Onboarding | New AD identity appears in Entra | 52 | Unverified |
| TC-002 Offboarding | Cloud account disabled; fresh sign-in blocked | 53 | Unverified |
| TC-003 Group management | Add/remove group membership reflected in Entra | 54 | Unverified |
| TC-004 MFA | Successful protected cloud sign-in | 55 | Unverified |
| TC-005 Conditional Access | Expected policy evaluation in sign-in logs | 56 | Unverified |
| TC-006 Password reset | SSPR succeeds and AD password updates if writeback configured | 57 | Unverified |

Previously observed configuration evidence: Sarah Chen was visible as an enabled member in Entra with the tenant UPN; the on-premises password writeback client was reported running. The actual scope, assigned licenses, production-like emergency access setup, final state of CA policies and end-to-end test outcomes require verification.

Store evidence under `10-Testing/`. Redact sensitive identifiers, personal contact information, public IPs, recovery details and any authentication secrets before publishing.

## Architecture decisions

| Decision | Rationale / trade-off |
|---|---|
| Separate DC01 and ENTRA01 | Separate roles and easier troubleshooting; more infrastructure |
| AD as authoritative identity source | Mirrors a hybrid enterprise directory |
| Alternate UPN suffix | Enables a cloud-compatible username without renaming the AD domain |
| Entra Connect Sync + PHS | Enables cloud authentication independent of live AD password checks |
| Password writeback | Enables cloud recovery while maintaining AD password policy |
| Pilot deployment, report-only CA | Assess impact and reduce risk of lockout |
| Restricted private-directory traffic | Minimize exposed services |
| Delegated permissions | Grant only necessary directory operations |

## Limitations and future enhancements

This is a single-instance lab, not a production high-availability design. Add a redundant domain controller and Entra Connect staging server for resilience. Replace restricted public RDP with Azure Bastion or private administrative connectivity. Future iterations can include phishing-resistant passkeys, Privileged Identity Management (PIM), access reviews, entitlement management, Intune device compliance, Microsoft Sentinel, and automated lifecycle workflows.

## Repository placement

Place this file and `hybrid-identity-architecture.png` together in the repository root, or update the image link if moving it into `diagrams/`. Keep screenshot evidence separate from architecture documentation.

## Microsoft Learn references

- [Password hash synchronization](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-password-hash-synchronization)
- [Enable password writeback](https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-sspr-writeback)
- [Require multifactor authentication](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-all-users-mfa)
- [Block legacy authentication](https://learn.microsoft.com/en-us/entra/identity/conditional-access/block-legacy-authentication)
