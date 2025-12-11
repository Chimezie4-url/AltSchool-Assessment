Q1. Network Segmentation and Access Control

- OSI Layer Mapping & Network Segmentation Contribution

| Device | OSI Layer | Contribution to Compliance |
| --- | --- | --- |
| Router | Layer 3 (Network) | Enforces inter-VLAN routing rules, ACLs for traffic control, and segmentation |
| Switch | Layer 2 (Data Link) | Segments traffic into VLANs (Admin, Staff, Guest), applies port security |
| Hub | Layer 1 (Physical) | Extends connectivity (no intelligence; no segmentation contribution) |

- Basic Network Segmentation Plan
- VLAN 10 (Admin): 10.0.1.0/24 – Management & IT staff
- VLAN 20 (Staff): 10.0.2.0/24 – Employee workstations
- VLAN 30 (Guest): 10.0.3.0/24 – Guest Wi-Fi & visitors

- Missing Component in Access Control Policy
- Password Rules: Require strong passwords (e.g., 12+ chars, complexity, rotation every 90 days).
- Update Policy Excerpt: "All users must use passwords meeting complexity standards and change them quarterly."





Q2. Penetration Testing and Intellectual Property

- nmap Command: nmap -sV -p- 192.168.50.10
- Ethical Hacking Finding: Directory listing is enabled, suspicious external IP accessing /admin
- Intellectual Property/Copyright Violation: Users' copyrighted PDFs are publicly accessible without login
- Recommended Fixes:
1. Disable directory indexing and enforce authentication for sensitive areas.
2. Implement access controls and ensure DMCA compliance for copyrighted content.





Q3. Network Redesign and Subnetting

- IPv4 Subnetting:
- Medical devices: 10.10.0.0/26 (64 addresses)
- Staff: 10.10.0.64/25 (128 addresses)
- Guests: 10.10.1.0/27 (32 addresses)
- IPv6 Address: 2001:DB8:ACAD::1
- ISC²/ISACA Frameworks: CIS controls, COBIT, and security governance can support compliance and network redesign.
