# Azure-Hybrid-IAM-Lab-Scripts
Active Directory domain synchronized to Microsoft Entra ID, with Conditional Access, MFA, and user lifecycle management

## Link to YouTube video : 

## Agenda 
* Deploy a Windows Server VM
* Install Active Directory Domain Services
* Build Domain Structure
* Connect to Entra ID with Entra Connect
* Configure Conditional Access and MFA

## Create Test Users via PowerShell
 ```powershell
# Create 10 test users in the Corporate\Users OU
# Run in an elevated PowerShell session on DC01. The ActiveDirectory
# module is installed automatically with the AD DS role.
Import-Module ActiveDirectory

$ouPath   = "OU=Users,OU=Corporate,DC=iamlab,DC=local"

# Lab-only password. Never use a shared password like this outside a lab.
$password = ConvertTo-SecureString "P@ssw0rd2026!" -AsPlainText -Force

$users = @(
  @{ First = "Sarah";   Last = "Chen";     Title = "IAM Analyst" },
  @{ First = "James";   Last = "Wilson";   Title = "Security Engineer" },
  @{ First = "Priya";   Last = "Sharma";   Title = "Cloud Admin" },
  @{ First = "Michael"; Last = "Johnson";  Title = "IT Manager" },
  @{ First = "Fatima";  Last = "Ali";      Title = "Helpdesk Analyst" },
  @{ First = "David";   Last = "Lee";      Title = "Network Engineer" },
  @{ First = "Emma";    Last = "Martinez"; Title = "Compliance Officer" },
  @{ First = "Ahmed";   Last = "Hassan";   Title = "DevOps Engineer" },
  @{ First = "Lisa";    Last = "Thompson"; Title = "SOC Analyst" },
  @{ First = "Raj";     Last = "Patel";    Title = "IAM Architect" }
)

foreach ($u in $users) {
  # Username = first initial + last name, e.g. Sarah Chen -> schen
  $sam = ($u.First.Substring(0, 1) + $u.Last).ToLower()

  # Splatting keeps the parameters readable (no backtick line continuations)
  $params = @{
    Name                  = "$($u.First) $($u.Last)"
    DisplayName           = "$($u.First) $($u.Last)"
    GivenName             = $u.First
    Surname               = $u.Last
    SamAccountName        = $sam
    UserPrincipalName     = "$sam@iamlab.local"
    Title                 = $u.Title
    Path                  = $ouPath
    AccountPassword       = $password
    ChangePasswordAtLogon = $false
    Enabled               = $true
  }

  New-ADUser @params
  Write-Host "Created: $sam" -ForegroundColor Green
}
```
## Create Security Groups
 ```powershell
# Create security groups in the Corporate\Groups OU
$groupOU = "OU=Groups,OU=Corporate,DC=iamlab,DC=local"
$groups  = "SG-IAM-Admins", "SG-Cloud-Admins", "SG-Helpdesk",
           "SG-VPN-Users", "SG-MFA-Enforced"

foreach ($g in $groups) {
  New-ADGroup -Name $g -GroupScope Global -GroupCategory Security -Path $groupOU
  Write-Host "Created: $g" -ForegroundColor Cyan
}

# Add members (usernames come from the user script above)
Add-ADGroupMember -Identity "SG-IAM-Admins"   -Members "rpatel", "schen"
Add-ADGroupMember -Identity "SG-Cloud-Admins" -Members "psharma", "dlee"
 ```
