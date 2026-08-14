# Workstation Deployment & Configuration 💻

## Overview & Architecture

This document details the deployment and domain integration of the Windows 11 client workstations used throughout the Project-X enterprise network. These machines act as the primary user endpoints and serve as the initial targets for the simulated attack scenarios.

* **Operating System:** Windows 11
* **Domain:** `corp.project-x-dc.com`
* **IP Assignment:** DHCP (provided by the domain controller)
* **Key Roles:** Standard user endpoints, Active Directory clients, attack surface for the phishing & lateral movement scenario

---

## Deployment & Configuration Steps

### 1. Initial Provisioning

* Installed Windows 11 on each workstation.
* Configured the network interface to obtain an address from the internal DHCP service and pointed primary DNS to the domain controller at `10.0.0.5`.

### 2. Domain Join

* Joined each workstation to the `corp.project-x-dc.com` domain using a standard user account.
* Confirmed the computer objects appear under the `OU=Workstations` organizational unit.
* Verified group policies (password, audit, and lockout policies) apply successfully after the first domain login.

### 3. Endpoint Monitoring & Hardening

* Deployed the Wazuh agent to each workstation to forward authentication, process, and endpoint telemetry to the central SIEM on `sec-box`.
* Enabled relevant Windows event logging (account logon, process creation, PowerShell) to support detection engineering.

---

## Verification & Testing

* Logged in with standard domain accounts and confirmed that departmental shared drives map correctly based on Active Directory group memberships.
* Confirmed DNS resolution for the domain and access to SYSVOL from the workstation.
* Validated Wazuh agent connectivity by confirming active agents and heartbeats in the Wazuh Dashboard.
