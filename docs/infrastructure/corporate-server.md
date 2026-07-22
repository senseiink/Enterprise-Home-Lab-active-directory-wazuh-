\# Corporate Server Deployment \& Configuration 🗄️



\## 📌 Overview \& Architecture

This document details the deployment, configuration, and domain integration of the internal corporate server (`CORP-01`) within the `corp.project-x-dc.com` environment. This server acts as a central resource node for internal business operations, hosting shared storage and intranet services.



\- \*\*Hostname:\*\* `corp-svr`

\- \*\*Domain:\*\* `corp.project-x-dc.com`

\- \*\*Static IP Address:\*\* `10.0.0.8`

\- \*\*Operating System:\*\* Ubuntu Desktop 22.04

\- \*\*Primary Roles \& Services:\*\* 

&#x20; - Central File Sharing (SMB / NFS)

&#x20; - Internal Web / Intranet portal hosting

&#x20; - Business application backend



\---



\## 🛠️ Deployment \& Configuration Steps



\### 1. Initial Provisioning \& Domain Join

\- Configured a static IP address pointing to the internal network gateway and assigned primary DNS to the Active Directory Domain Controller (`DC-01`).

\- Renamed the server hostname to `corp-svr`.

\- Joined the server to the \*\*`corp.project-x-dc.com`\*\* domain using an administrative account.

\-- Install Docker and configure it for the server



\### 2. File Sharing \& Storage Setup

\- Created dedicated storage volumes for corporate departments (e.g., HR, Finance, IT).

\- Configured \*\*SMB File Shares\*\* with granular Access Control Lists (ACLs):

&#x20; - Restricted share access strictly to corresponding Active Directory security groups (e.g., `SG-Finance-Users`).

&#x20; - Disabled inheritance where necessary to enforce strict least-privilege permissions.



\### 3. Network \& Firewall Hardening

\- Restricted incoming administrative traffic (RDP/SSH) to management subnets only.

\- Configured local firewall rules to allow required internal protocols (SMB Port 445, HTTP/HTTPS for intranet services).



\---  



\## 🔒 Security \& Monitoring Integration

\- Enabled advanced object access auditing on sensitive file shares to track file creation, modification, and deletion events.

\- Configured log forwarding (via agent) to the central SIEM for proactive monitoring of unauthorized access attempts.



\---



\## 🔍 Verification \& Testing

\- Logged into a domain-joined client workstation as a standard user to verify that shared drives map correctly based on group memberships.

\- Confirmed that unauthorized user accounts are properly blocked from accessing restricted departmental folders.

