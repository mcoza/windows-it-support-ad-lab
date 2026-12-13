# Windows IT Support & Active Directory Lab

A self-directed Windows IT lab built in VMware Workstation to demonstrate the lifecycle of a small domain environment: deployment, identity administration, employee onboarding, workstation configuration, incident support, maintenance and offboarding.

The portfolio distinguishes completed hands-on work from planned exercises.

## Environment

| System | OS | Role |
|---|---|---|
| Domain Controller | Windows Server 2019 | AD DS, DNS, DHCP, RRAS/NAT |
| CLIENT1 | Windows 10 | Domain-joined workstation |
| MBR-SRV01 | Windows Server 2022 | Domain-joined member server |

### Network

```text
Internet
   |
VMware NAT
   |
Windows Server 2019 DC
AD DS / DNS / DHCP / RRAS NAT
Internal: 172.16.0.1/24
   |
VMware LAN Segment
   |----------------------|
 CLIENT1              MBR-SRV01
```

- Internal subnet: `172.16.0.0/24`
- DHCP scope: `172.16.0.100`–`172.16.0.200`
- Client DNS server and default gateway: `172.16.0.1`
- Lab domain: `domian.local` (original lab naming retained)
- Isolated training environment; Windows 10 is retained from the original build.

## Operational lifecycle

| Stage | Lab | Scope | Status |
|---|---|---|---|
| 01 Build | [Environment Build](labs/01-environment-build.md) | Domain, DNS/DHCP, NAT, domain joins and connectivity verification | Completed |
| 02 Organize | [User & OU Management](labs/02-user-and-ou-management.md) | Account provisioning, PowerShell, OUs, contractor expiration and LDAP | Completed |
| 03 Onboard | [Employee Onboarding & Access](labs/03-onboarding-and-access.md) | Approved access, security groups, SMB/NTFS permissions | Planned |
| 04 Configure | [Workstation Provisioning & Configuration](labs/04-workstation-configuration.md) | Asset inventory, software, Group Policy, remote support | Planned |
| 05 Support | [Incident Troubleshooting & Service Desk](labs/05-incident-support.md) | Authentication, networking, access, policy, applications, peripherals, tickets and escalation | Planned |
| 06 Maintain & recover | [Routine Maintenance & Recovery](labs/06-maintenance-and-recovery.md) | Health checks, controlled maintenance, file backup and restore | Planned |
| 07 Offboard | [Employee Offboarding](labs/07-offboarding.md) | Access revocation, asset return, retention and verification | Planned |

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
