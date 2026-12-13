# Windows IT Support & Active Directory Lab

## Project overview

I built this lab to develop practical experience supporting a Windows business environment. Knowing how to configure individual services is useful, but understanding how those services work together is just as important when an employee cannot sign in, access a resource or perform their daily work.

The project is organized around normal IT operations, from establishing the environment and onboarding employees to supporting their workstations, maintaining services and revoking access when they leave. Using the same environment throughout allows me to build on previous work and understand how changes to one service affect others.

My goal is to demonstrate the practical responsibilities of IT support and junior systems administration, with an emphasis on diagnosing problems, making appropriate changes, verifying results and documenting the work.

This is a self-directed lab built in VMware Workstation. Completed work and planned exercises are identified separately.

## Environment

**Domain Controller (Windows Server 2019)**  
AD DS, DNS, DHCP and RRAS/NAT.

**CLIENT1 (Windows 10)**  
Domain-joined workstation.

**MBR-SRV01 (Windows Server 2022)**  
Domain-joined member server.

### Network

The domain controller connects to the internet through its external NIC on VMware NAT. Its internal NIC (`172.16.0.1/24`) connects to the VMware LAN Segment shared by CLIENT1 and MBR-SRV01. The domain controller provides AD DS, DNS, DHCP and RRAS/NAT to the internal network.

- Internal subnet: `172.16.0.0/24`
- DHCP scope: `172.16.0.100` to `172.16.0.200`
- Client DNS server and default gateway: `172.16.0.1`
- Lab domain: `domian.local` (original lab naming retained)
- Isolated training environment; Windows 10 is retained from the original build.

## Operational lifecycle

### Completed

**01. [Environment Build](labs/01-environment-build.md)**

Domain, DNS/DHCP, NAT, domain joins and connectivity verification.

**02. [User & OU Management](labs/02-user-and-ou-management.md)**

Account provisioning, PowerShell, OUs, contractor expiration and LDAP.

### Planned

**03. [Employee Onboarding & Access](labs/03-onboarding-and-access.md)**

Approved access, security groups, SMB and NTFS permissions.

**04. [Workstation Provisioning & Configuration](labs/04-workstation-configuration.md)**

Asset inventory, software, Group Policy and remote support.

**05. [Incident Troubleshooting & Service Desk](labs/05-incident-support.md)**

Authentication, networking, access, policy, applications, peripherals, tickets and escalation.

**06. [Routine Maintenance & Recovery](labs/06-maintenance-and-recovery.md)**

Health checks, controlled maintenance, file backup and restore.

**07. [Employee Offboarding](labs/07-offboarding.md)**

Access revocation, asset return, retention and verification.

Supporting evidence for completed work is in [Screenshots/](Screenshots). Planned labs contain assignments and completion criteria, not completed results.

## Skills demonstrated to date

- Windows Server administration and Active Directory Domain Services
- DNS, DHCP, RRAS/NAT, IPv4 addressing and virtual networking
- Windows domain joins and computer accounts
- Active Directory user and OU management
- PowerShell-based bulk user provisioning
- Account attributes, contractor expiration and LDAP filtering
- Connectivity, DNS resolution and domain membership verification

## Scope and evidence standards

The core portfolio targets IT support and junior Windows systems administration, using the existing lab rather than expanding into infrastructure engineering. Each planned exercise requires a real observation, a documented action and a verification of the outcome; simulated requests and incidents are labeled accordingly. Ticketing, troubleshooting, authorization, security and verification apply throughout the lifecycle.

Microsoft 365, Entra ID and Intune are a complementary modern-workplace extension when an appropriate training tenant is available. They are not part of the completed on-premises environment. VPN client and physical hardware support may also be practiced separately where the available equipment permits.

The original build used the domain name `domian.local` due to a typo. It is retained to match the original environment and evidence.
