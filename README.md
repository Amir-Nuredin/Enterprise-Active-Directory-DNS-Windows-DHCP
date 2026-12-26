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

## Current Lab Environment Architecture/Setup

Below is a screenshot of my current lab architecture (IM1). The main infrastructure change this week was deploying a DHCP Server within Windows Server to provide DHCP services to my Windows Clients. 

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/413fced9-6cce-4ed2-83a0-4e66d2eb9f4c" />

IM1: Current Lab Environment/Architecture

## Steps/Procedure: 

### Part 1: Pre-lab Prep

Before starting the lab/project, I needed to make sure that all my VMs and networks were working. I checked every Windows VM for its adapter information (ipconfig /all) and confirmed that they could resolve the Windows Server domain name. All these tests succeeded, and I was ready to start the main lab work. 

### Part 2: Inspecting Active Directory DNS

The first half of my work this week was with DNS, and it started with investigating the current DNS configurations and DNS zones. 

1. **INSPECTING DNS MANAGER:** I first inspected my main domain, corp.example.test. The domain was running; it was integrated with Active Directory, and its dynamic updates setting was set to secure only (IM2). That last setting is particularly important because if set to non-secure, DNS updates through AD could be accepted from any untrusted sources. I also inspected the SRV (DNS/AD records for locating network services) and Kerberos (AD Authentication) records within DNS under forward lookup zones as well (IM3).

<img width="1324" height="732" alt="Screenshot 2026-12-21 110919" src="https://github.com/user-attachments/assets/b0e4cc3c-7553-46be-91bf-ac27a19d971f" />

IM2: Inspecting AD Domain DNS Properties

<img width="400" height="452" alt="Screenshot 2026-12-21 111054" src="https://github.com/user-attachments/assets/556b688d-48c4-46ea-ab6d-40a6b9cc6407" />

IM3: Inspecting Different SRV Records (Example: Kerberos)

### Part 3: Building Forward and Reverse DNS Records

Next, I wanted to practice creating some basic DNS records. 

1. **CREATING REVERSE LOOKUP ZONES:** Reverse Lookup zones are the reverse of normal DNS lookups. They map an IP address to a specific domain name. They are known as PTR records. To create one, I went to the DNS Manager in Server Manager; then under my machine (DC01), I went to the Reverse Lookup Zones folder. I went through the wizard to create one (IM4). I was creating a reverse lookup zone for my Windows server machine. I then created one for my client's network so I could troubleshoot any possible DNS issues in the future. My client's network is 10.10.30, so the reverse lookup would have the 30.10.10 address (IM5). I also went into PowerShell to inspect any reverse records that I had as well (IM6).
2. **CREATING A CNAME RECORD:** I also created a CNAME record for my Ubuntu server machine. A CNAME record is essentially an Alias for a DNS record. You can use that as well to point to a DNS record. I right-clicked my domain in DNS Manager, then selected New CNAME. Before this, I first had to create the normal A record for the Ubuntu server (IM7), as well as its automatic PTR record as well (IM8). I then verified the records in PowerShell (IM9). After completing this, I then created the CNAME record with the alias name "linux-server (IM10)." Now that name could be used as well to point to the Ubuntu Server.

<img width="915" height="425" alt="Screenshot 2026-12-21 165249" src="https://github.com/user-attachments/assets/aa7730c1-f890-44fc-8c2a-9f768279d7d6" />

IM4: Creating a Reverse Lookup Zone for Windows Server

<img width="655" height="65" alt="Screenshot 2026-12-21 165443" src="https://github.com/user-attachments/assets/be3a360e-1a78-4b6f-8a27-6e6323894a73" />
<img width="1229" height="424" alt="Screenshot 2026-12-21 165600" src="https://github.com/user-attachments/assets/0b88cc8c-f140-472f-b9fe-04df3e999551" />

IM5&6: Verifying Current DNS Reverse Lookup Zones in AD and PowerShell

<img width="343" height="351" alt="Screenshot 2026-12-21 170234" src="https://github.com/user-attachments/assets/2fb703ed-945e-40d6-8982-a72c244a821a" />
<img width="786" height="221" alt="Screenshot 2026-12-21 170523" src="https://github.com/user-attachments/assets/c049e81f-1328-41a2-b841-8e3d91578788" />
<img width="825" height="350" alt="Screenshot 2026-12-21 170809" src="https://github.com/user-attachments/assets/64931488-8ed4-4f4a-93d4-353896f6a211" />

IM7-9: Creating DNS Records for Ubuntu Server

<img width="396" height="307" alt="Screenshot 2026-12-21 171606" src="https://github.com/user-attachments/assets/e05a9293-0926-4b43-9d6b-b50ba46335fe" />

IM10: Creating a CNAME Alias record for Ubuntu Server




























































