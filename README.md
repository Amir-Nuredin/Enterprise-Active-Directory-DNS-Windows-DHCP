# Enterprise Active Directory DNS & Windows DHCP Project

## Objective

This lab/project aims to develop practical skills in Active Directory-integrated DNS, centralized Windows DHCP administration, cross-subnet DHCP relay, firewall policy enforcement, and enterprise network troubleshooting. Building on my existing segmented VirtualBox homelab, I used Windows Server 2025, OPNsense, and Windows 11 domain-joined clients to configure and validate enterprise DNS and DHCP services.

To gain hands-on experience with enterprise infrastructure, I administered forward and reverse DNS lookup zones, configured A, PTR, and CNAME records, examined Active Directory SRV records, and explored secure dynamic DNS updates and DNS forwarding. I also deployed and authorized Windows DHCP, configured scopes, exclusions, reservations, and DHCP options, and migrated both Windows clients from OPNsense DHCP to centralized Windows DHCP using an OPNsense DHCP relay.

Additionally, I analyzed DHCP DORA exchanges and relay traffic, validated firewall policies, and troubleshot DNS failures and APIPA addressing issues using Wireshark, PowerShell, and Windows logs. Finally, I updated my network diagrams and infrastructure documentation. This project strengthened my understanding of centralized network services, Active Directory dependencies, and enterprise infrastructure troubleshooting.

### Skills Learned

This project provided hands-on experience with the following Active Directory DNS, Windows DHCP, enterprise networking, and infrastructure troubleshooting skills:

- Active Directory-integrated DNS administration, including forward and reverse lookup zones, A, PTR, CNAME, and SRV records, secure dynamic updates, caching, and TTL.
- Enterprise DNS resolution and forwarding, including internal name resolution, domain controller discovery, and external DNS resolution through OPNsense.
- Windows DHCP administration, including Active Directory authorization, scopes, exclusions, reservations, lease management, and DHCP options.
- Cross-subnet DHCP relay configuration, including centralized IP address allocation, broadcast forwarding, and migration from OPNsense DHCP to Windows DHCP.
- DHCP packet analysis using Wireshark and OPNsense to examine DORA exchanges, relay traffic, server identifiers, and lease renewals.
- Firewall policy configuration and validation, including DHCP, DNS, Active Directory communication, and network segmentation enforcement.
- Enterprise network troubleshooting, including APIPA addressing, DHCP failures, and DNS misconfigurations using PowerShell, Windows Event Viewer, and DHCP audit logs.
- Infrastructure validation and recovery planning, including domain connectivity testing, secure channel verification, and DHCP rollback procedures.
- Network documentation and IPAM, including maintaining network diagrams, DNS inventories, DHCP worksheets, and firewall policy matrices.

### Tools Used

- Oracle VirtualBox
- Windows Server 2025 (DC01)
- Windows 11 (Client A, Client B, and Firewall GUI)
- OPNsense Firewall
- Wireshark
- Active Directory Domain Services (AD DS)
- Active Directory Users and Computers (ADUC)
- Windows DNS Manager
- Windows DHCP Manager
- Windows Server Manager
- Windows Event Viewer and DHCP audit logs
- Windows PowerShell and Command Prompt





