# Hi, I'm Chad Sisk

I'm transitioning into IT with a focus on network operations, systems administration, and infrastructure security. I bring over eight years of background in healthcare supply chain operations, regulatory compliance, and secure access management to building reliable, well-documented technical systems.

### Current Certifications
<p align="left">
  <a href="https://www.credly.com/badges/0f54cd1a-cd27-4cd1-b893-5cb6231d8562/public_url" target="_blank" rel="noopener noreferrer">
    <img src="https://images.credly.com/size/220x220/images/683783d8-eaac-4c37-a14d-11bd8a36321d/ccna_600.png" alt="Cisco CCNA" width="110" />
  </a>
  <a href="https://www.credly.com/badges/b9e7aeae-c747-4ed5-9a91-372d45424d0b/public_url" target="_blank" rel="noopener noreferrer">
    <img src="https://images.credly.com/size/220x220/images/80d8a06a-c384-42bf-ad36-db81bce5adce/blob" alt="CompTIA Security+" width="110" />
  </a>
  <a href="https://www.credly.com/badges/01979266-6f1d-4308-8f2a-afd879806122/public_url" target="_blank" rel="noopener noreferrer">
    <img src="https://images.credly.com/size/220x220/images/c70ba73e-3c8a-46fa-9d60-4a9af94ad662/blob" alt="CompTIA Network+" width="110" />
  </a>
  <a href="https://www.credly.com/badges/33dc7479-1e80-49ea-8f7f-ac472603dc49/public_url" target="_blank" rel="noopener noreferrer">
    <img src="https://images.credly.com/size/220x220/images/f6d62c5d-1e1d-4de6-92ee-8dc8c80b1c7b/blob" alt="CompTIA A+" width="110" />
  </a>
</p>

### Core Technical Focus
- **Networking & Infrastructure:** Network Troubleshooting, Routing and Switching (OSPF, VLANs, STP, EtherChannel, Inter-VLAN Routing), Subnetting and ACLs, TCP/IP, IPv4/IPv6, DNS, DHCP, NAT/PAT, Wireless and WLC fundamentals
- **Security & Identity Management:** Identity and Access Management (IAM), User Provisioning and Credential Lifecycle, Role-Based Access Control (RBAC), Network Security, Firewall Configuration, Vulnerability Assessment, Risk and Regulatory Compliance, Physical Access Control, Auditing and Security Policy Adherence
- **Cloud & Systems Administration:** Microsoft Azure, Microsoft Entra ID (Azure AD), Windows Server & Active Directory, Windows 10/11, Linux Fundamentals, VMware Workstation, Virtualization
- **Scripting & Automation:** Python, Java, JavaScript, Git/GitHub, Bash / PowerShell, Network Automation Fundamentals
- **IT Operations & Support:** Hardware & Software Troubleshooting, Endpoint Configuration, Incident & Ticket Management, System Documentation, Cross-Functional Stakeholder Communication, SOP Development

### Current Lab Focus

- **Enterprise Network Topologies (Cisco Modeling Labs):** Building and troubleshooting multi-router/switch labs covering OSPF neighbor adjacencies, inter-VLAN routing, port-channel aggregation, and standard/extended ACLs.
- **Hybrid Identity & Endpoint Administration:** Configuring local Active Directory domain services, group policies, and Entra ID / Microsoft 365 user lifecycle workflows.

```mermaid
flowchart LR
    subgraph OnPrem["On-Premises & CML Lab Environment"]
        direction TB
        Core["Core L3 Switch<br/>(OSPF / Inter-VLAN / ACLs)"]
        Access["Access Switches<br/>(VLANs / STP / EtherChannel)"]
        AD["Windows Server<br/>(Active Directory & GPOs)"]
        Endpoints["Windows / Linux Endpoints"]

        Core <-->|Port-Channel Trunk| Access
        Access --- AD
        Access --- Endpoints
    end

    subgraph Cloud["Cloud & Automation"]
        direction TB
        Entra["Microsoft Entra ID<br/>& M365 Tenant"]
        Scripts["Python & PowerShell<br/>Automation Scripts"]
    end

    AD <-->|Hybrid Identity Sync| Entra
    Scripts -.->|SSH / API / WinRM| Core
    Scripts -.->|User Lifecycle| AD
```


### Background
Before moving into IT, I spent over eight years in healthcare supply chain roles managing $4M+ in medical inventory, maintaining HIPAA/FDA audit readiness, securing restricted surgical storage, and managing vendor access controls. I currently work in high-volume customer-facing retail, reinforcing clear communication, incident de-escalation, and PCI DSS payment security every day.

### Connect
- **LinkedIn:** [linkedin.com/in/chadwyck242](https://www.linkedin.com/in/chadwyck242)
- **Certifications:** [credly.com/users/chadwyck242](https://www.credly.com/users/chadwyck242)
- **Repositories:** [github.com/chadwyck242](https://github.com/chadwyck242?tab=repositories)
