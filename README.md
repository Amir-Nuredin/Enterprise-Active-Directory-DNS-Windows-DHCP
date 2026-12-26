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

### Part 4: DNS Cache and secure updates

My last DNS-related work this week focused on DNS caches and secure updates. 

1. **DNS CACHING:** Similar to an ARP cache, DNS has its own kind of cache where it stores recent DNS lookups and queries. I wanted to practice creating one and see how they work. I created a temporary test A record with the Ubuntu server IP address. I set the TTL to two minutes in the cache properties (IM11). I then went to my Windows Client A and flushed its DNS cache. After that, I queried the test records domain name, and it returned its IP address (IM12).
2. **INSPECTING DNS DYNAMIC REGISTRATION:** Lastly, I wanted to check if DNS was correctly registered on my Windows Clients. I went to they advance IPv4 settings; then under DNS, I checked the option that it was registered only with the internal adapter, and it was (IM13).

<img width="399" height="449" alt="Screenshot 2026-12-22 072352" src="https://github.com/user-attachments/assets/915eb599-c204-4ac7-af2f-bb9156c460a9" />

IM11: Creating a Temporary A Record to test DNS Cache

<img width="784" height="359" alt="Screenshot 2026-12-22 072832" src="https://github.com/user-attachments/assets/c5fd07a6-2ebb-4537-81c7-14d71887dec5" />

IM12: Confirming on the Client Machine that Cache is working as Intended

<img width="751" height="675" alt="Screenshot 2026-12-22 074155" src="https://github.com/user-attachments/assets/03590288-54c8-43a7-80ff-c856a09226f1" />

IM13: Confirming that DNS is registered on the Windows Client with the correct Adapter

### Part 5: Installing and Staging Windows DHCP on Windows Server

This was the main work for this week's lab/project. The three main parts of configuring DHCP for this week were installing the service, configuring a DHCP relay between my CLIENTS and SERVERS networks, and then finally migrating the Windows Clients to Windows Server DHCP. 

1. **INSTALLING WINDOWS DHCP:** This was the first step for configuring DHCP. It was a similar process to installing the DNS service: under Manage in Server Manager, then Add roles and Features. I went through the installation wizard and waited for the installation to finish (IM14). After that finished, I verified the installation in PowerShell as well (IM15).
2. **CREATING DHCP SCOPE FOR CLIENTS.** Next, I need to create a DHCP scope of IP addresses that would be available to the Windows clients. Up until now, the Windows Clients were getting their IP addresses from the DHCP service in OPNsense. I planned on giving them the same scope of IP addresses they had in OPNsense to simplify management. They still have the same default gateway and everything else; the only change is their DHCP server (and of course DNS server, as they are domain-joined from a couple of weeks ago). To create the scope, I right-clicked DC01 in the DHCP console and selected IPv4, then New Scope. I configured the name, IP address length, and subnet mask (IM16&17). I also left the scope as inactive for now until the DHCP relay was fully configured.
3. **CREATING A DHCP RESERVATION FOR CLIENT A:** I also created a reservation for one of my Windows clients. How this works is that when the Windows client renew's is DHCP lease, it will always have this IP address reserved for it. I went under my scope, then to the reservation folder, right-clicked it, then clicked create a reservation. I named it, gave it the IP address and also its MAC address, as it would need to know the specific device that I'm making the reservation for, and set it to DHCP, not BOOTP (IM18). Again, this reservation would not technically be active until I configured everything else. 

<img width="787" height="557" alt="Screenshot 2026-12-22 094252" src="https://github.com/user-attachments/assets/dea306e3-65f4-4cc9-8003-d062f757fe30" />

IM14: Installing DHCP Service on Windows Server

<img width="909" height="247" alt="Screenshot 2026-12-22 095211" src="https://github.com/user-attachments/assets/a9eef514-0ef8-4c01-8e96-9446ab7188f8" />

IM15: Confirming DHCP was Correctly Installed in PowerShell

<img width="517" height="420" alt="Screenshot 2026-12-22 100202" src="https://github.com/user-attachments/assets/c852a4c3-f77a-4b70-83cc-a97555db7e4e" />
<img width="239" height="162" alt="Screenshot 2026-12-22 100712" src="https://github.com/user-attachments/assets/ed0703bc-76b8-446f-8c12-d9b2886b0ac6" />

IM16&17: Creating DHCP Scope for CLIENTS Network

<img width="340" height="337" alt="Screenshot 2026-12-22 101746" src="https://github.com/user-attachments/assets/901ffd5b-aebf-4436-a8ff-d78e7aba2a1b" />

IM18: Creating DHCP Reservation for Client-A 

### Part 6: Configuring DHCP Relay

This was the most important part of the Project. Because the client's network and server network are obviously separated and segmented, and my firewall is very restricted when it comes to inter-subnet communication, the Windows clients wouldn't be able to send out a broadcast to request an IP address from DHCP on the Windows server because they're on different subnets. Because of this, I needed to configure a DHCP relay on my OPNsense firewall, which would take the broadcast from the Windows client and relay it to the Windows server on the server's network and then send that IP address back to the client. 

1. **CONFIGURING DHCP RELAY ON OPNSENSE:** To configure the DHCP relay, I went to my OPNsense firewall and then went to services, then DHCP relay, then configuration (IM19). The two things I need to configure were first the destination, so where this relay was going to, which is going to be my Windows server IP. And the actual relay itself. For the destination, I configured it with the Windows server IP address (IM20). Then, for the actual relay, I configured the interface to be the client's because that's where we need it from (IM21), and the destination, using the destination that we just configured for the Windows server. Also, in the general DHCP settings, I took off the client's interface from the different interfaces using DHCP so that it wouldn't interfere with Windows Server DHCP (IM22).
2. **CREATING DHCP FIREWALL RULES TO ALLOW COMMUNICATION BETWEEN CLIENTS AND SERVERS:** As I said earlier, since my firewall is pretty restrictive when it comes to inter-subnet communication, I need to create a couple of firewall rules that allow the client's network to communicate with the server's network only using DHCP. Specifically, I created two firewall rules, one that allowed the DHCP broadcasts or discoveries from the client's network to the server's network (IM23). The second rule I created was a general DHCP rule that allowed all DHCP communication between the client's network and specifically my Windows server, not the whole server's network (IM24). These rules would later be tested to confirm DHCP communication.

<img width="800" height="350" alt="Screenshot 2026-12-23 133807" src="https://github.com/user-attachments/assets/a6032ebe-7ea3-4a01-aa01-2555045ca4c2" />

IM19: DHCrelay Configuration Page

<img width="668" height="191" alt="Screenshot 2026-12-23 135720" src="https://github.com/user-attachments/assets/385bbeda-7454-4cc6-8afd-971242a80701" />
<img width="670" height="259" alt="Screenshot 2026-12-23 140123" src="https://github.com/user-attachments/assets/516ef511-88b6-460a-966b-3c2dc90dc551" />

IM20&21: Configuring DHCP Relay

<img width="657" height="353" alt="Screenshot 2026-12-23 135828" src="https://github.com/user-attachments/assets/8a4b6038-6ce7-4268-a02f-67068b5fdcee" />

IM22: Disabling DHCP on CLIENTS Interface in OPNsense

<img width="515" height="615" alt="Screenshot 2026-12-23 142342" src="https://github.com/user-attachments/assets/21b78de1-3cd5-4247-bb55-0b63aac9023e" />
<img width="515" height="550" alt="Screenshot 2026-12-23 152422" src="https://github.com/user-attachments/assets/69736ea7-52e5-4a73-8d77-7c63885315f3" />

IM23&24: Configuring DHCP Firewall rules

### Part 7: Activating DHCP Scope and Migrating Clients

Now that everything's DHCP was configured from the firewall side, all I need to do now is activate the DHCP scope to do this, I went back into the DHCP console, right-clicked my scope, and then selected activate. I waited a little bit for that to confirm, and I went into PowerShell to confirm that the scope was active, and it was (IM25). After that, on both client A and B, I released their current DHCP configuration, then renewed it. After that, I tested connectivity by resolving their DNS names to Windows Server as well as testing basic inter- and intra-IP connectivity. Everything worked as intended, and both my Windows clients were connected to DHCP from Windows Server. Created a reservation for client B after testing dynamic DHCP configuration. 

<img width="944" height="183" alt="Screenshot 2026-12-23 154551" src="https://github.com/user-attachments/assets/95144392-1c01-499e-8322-3c70651e700a" />

IM25: Confirming DHCP Scope was Activated

### part 8: Extra Practice/Work

The main part of the project was done, but I want to do a little bit of extra practice relating to DHCP. The two main things were inspecting DHCP within Wireshark and checking Event Viewer on the Windows clients

1. **INSPECTING DHCP IN WIRESHARK.** I opened Wireshark on client A and selected the internal adapter that was being used by client A. I wanted to inspect the DHCP DORA process that is used to retrieve IP addresses from a DHCP server. So I released the IP address on client A and then renewed it. Then I put in the specific filter within Wireshark to only show DHCP events. And five main ones came up. The first one was the release. The next four were the whole DORA process: discover, offer, request, and acknowledge (IM26). I then inspected the specific DHCP options under one of the DHCP packets. In there, you could see the subnet mask, the DNS server that was being used, and the DHCP server that was being used, among other things (IM27). They all lined up exactly with my current network configuration.
2. **INSPECTING DHCP EVENTS IN EVENT VIEWER.** Also has some particularly interesting events and logs when it comes to DHCP. I inspected the DHCP events on both the client and the server (IM29&29). To go there, I went under application logs, then Microsoft, then Windows-specific logs, and then to DHCP server. Inside the events, you could see different things, like when the scope was configured, if a client failed to obtain an IP address, and many other events which are very helpful for troubleshooting and during any incidents.

<img width="1689" height="903" alt="Screenshot 2026-12-23 155027" src="https://github.com/user-attachments/assets/c2f34382-f62d-44d1-83e8-aa2a8242ba7a" />
<img width="470" height="355" alt="Screenshot 2026-12-23 155323" src="https://github.com/user-attachments/assets/c1ea49ee-026b-4126-a3c4-58168663f9a9" />

IM26&27: Inspecting DHCP Packets in Wireshark

<img width="1700" height="700" alt="Screenshot 2026-12-24 131342" src="https://github.com/user-attachments/assets/d81628b8-01dd-4267-ba38-5a0ac84ac85e" />
<img width="1700" height="700" alt="Screenshot 2026-12-24 131653" src="https://github.com/user-attachments/assets/e627a409-0ac0-4b84-89ae-b42e66dc8156" />

IM28&29: Inspecting DHCP Events in Event Viewer on both Server and Client

## Conclusion: 

This lab successfully demonstrated the core concepts of Active Directory-integrated DNS, centralized Windows DHCP, cross-subnet DHCP relay, firewall policy enforcement, and enterprise network troubleshooting. Throughout the project, I configured and validated DNS zones, resource records, dynamic updates, and DNS forwarding within my segmented VirtualBox homelab. I also deployed Windows DHCP, configured scopes and reservations, and successfully migrated both Windows 11 domain-joined clients from OPNsense DHCP to centralized Windows DHCP using DHCP relay. Additionally, I analyzed DHCP DORA exchanges and relay traffic using Wireshark and OPNsense packet captures, validated firewall policies, and investigated DNS resolution failures and APIPA addressing issues.

Overall, this project strengthened my understanding of centralized network services, Active Directory dependencies, cross-subnet communication, and enterprise infrastructure administration. I also gained practical experience troubleshooting DNS and DHCP failures, validating network connectivity, and maintaining network diagrams, IPAM documentation, and firewall policy matrices. The technical skills and hands-on experience gained from this lab provide a strong foundation for future work in enterprise network administration, Windows Server management, infrastructure security, and cybersecurity.























































































