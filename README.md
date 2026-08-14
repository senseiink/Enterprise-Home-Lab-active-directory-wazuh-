# Enterprise IT & Security Lab (Project-X) 🏢🛡️

This repository documents the deployment, administration, and defense of a fully functional enterprise home lab network simulating a real-world business environment — Active Directory, internal services, and a centralized security monitoring stack (Wazuh SIEM + Security Onion), covered end-to-end from deployment through simulated attack and defense.

## 🌐 Lab Architecture & Components

- **Core Infrastructure:** Windows/Linux workstations, Active Directory user identities, and corporate servers.
- **Mail & Services:** Dedicated internal email and utility servers.
- **Security & Monitoring:** Centralized SIEM, XDR solutions, and a dedicated security sandbox.
- **Cyber-Attack Lifecycle:** Documented phases tracking simulated attacks from initial access to full breach.
- **Defensive Controls:** Hardening policies, detection engineering, and incident response implementation.

## 🗺️ Network Map

| Node | Hostname | IP Address | Role |
| --- | --- | --- | --- |
| Domain Controller | `WIN-RHLD1TVUDFQ` | `10.0.0.5` | AD DS, DNS, DHCP |
| Corporate Server | `corp-svr` | `10.0.0.8` | SMB/NFS file shares, intranet portal |
| Mail Server | `MAIL-01` | `10.0.0.15` | Internal mail, phishing scenario staging |
| Workstations | — | DHCP | Windows 11 domain clients |
| Security Box | `sec-box` | `10.0.0.100` | Wazuh SIEM, Security Onion NSM |

## 📂 Repository Structure

- [Infrastructure & Servers (AD, Mail, Workstations)](docs/infrastructure/)
- [Security Monitoring & SIEM/XDR](docs/security-monitoring/)
- [Attack Lifecycle & Scenarios](docs/attack-lifecycle/)

## ✨ Highlights

- Active Directory forest deployment with departmental OUs, GPO hardening, and audit policy configuration.
- SMB file shares with least-privilege ACLs tied to Active Directory security groups.
- Wazuh SIEM + Security Onion for full-stack visibility, custom detection rules, and XDR correlation.
- Documented phishing & lateral movement scenario with endpoint, mail, and network telemetry.

---

*A portfolio-ready project demonstrating practical skills in enterprise IT, networking, and cybersecurity operations.*
