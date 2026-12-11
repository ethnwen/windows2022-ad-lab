# Windows IT Administration Lab: Active Directory on Windows Server 2022

A home lab that simulates a small company's identity and access setup. I built a Windows Server 2022 domain controller in Oracle VirtualBox, created the `corp.example` domain with integrated DNS, organized staff into departmental OUs and security groups, and restricted shared folders with SMB and NTFS permissions. A Group Policy Object is applied to the Employees OU, and most of the setup and troubleshooting was done in PowerShell.

**Tools:** Oracle VirtualBox, Windows Server 2022, Active Directory Domain Services, DNS, PowerShell, Group Policy, SMB and NTFS permissions

## What I built

- Windows Server 2022 domain controller (`DC01`) running in Oracle VirtualBox
- Active Directory domain `corp.example` with integrated DNS
- Isolated VirtualBox NAT Network (`10.0.5.0/24`) with a static IPv4 address, default gateway and self-referencing DNS on the server
- OU structure under Employees for IT, HR and Finance
- User accounts provisioned with PowerShell (`New-ADUser`)
- Departmental security groups: `IT-Staff`, `HR-Staff`, `Finance-Staff`
- SMB shares with NTFS permissions: inheritance removed, Modify for the department group, Full Control for Domain Admins
- Group Policy Object "Employee Restrictions" linked to the Employees OU

## Powershell Scripting

# Create a security group in the department OU and add a member
New-ADGroup -Name "IT-Staff" -GroupScope Global -GroupCategory Security -Path "OU=IT,OU=Employees,DC=corp,DC=example"
Add-ADGroupMember -Identity "IT-Staff" -Members "amorgan"

# Share a folder, then lock down the NTFS permissions
New-SmbShare -Name "IT" -Path "C:\Shares\IT" -FullAccess "CORP\IT-Staff"
icacls C:\Shares\IT /inheritance:r
icacls C:\Shares\IT /grant "CORP\Domain Admins:(OI)(CI)F"
icacls C:\Shares\IT /grant "CORP\IT-Staff:(OI)(CI)M"


## What I learned

- Access is granted to groups, not individual users, so permissions follow the role
- SMB share permissions and NTFS permissions both apply, and the stricter one wins
- A domain controller depends on a static IP address and working DNS
- Lab networking: why plain NAT cannot connect two VMs, and how a NAT Network with static addressing fixes it

## Next steps

- Join a Windows 11 Pro client to `corp.example` and test access as a standard user
