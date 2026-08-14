# Active Directory (AD) Deployment & Configuration 🏢

## 📌 Overview & Architecture

This document outlines the deployment and configuration of the Active Directory Domain Services (AD DS) environment for the Project-X enterprise network.

- **Domain Name:** `corp.project-x-dc.com`

- **Domain Controller (DC) Hostname:** `WIN-RHLD1TVUDFQ`

- **Static IP Address:** `10.0.0.5`

- **Operating System:** Windows Server 2025

- **Primary Roles:** AD DS, DNS Server, DHCP Server

---

## 🛠️ Deployment Steps

1. **Pre-requisites:**

   - Configured static IP address on the server interface.

   - Set a secure administrator password and changed the computer name to `WIN-RHLD1TVUDFQ`.

2. **Role Installation:**

   - Installed **Active Directory Domain Services (AD DS)** and **DNS Server** roles via Server Manager.

3. **Forest Promotion:**

   - Promoted the server to a domain controller, creating a new forest named `corp.project-x-dc.com`.

   - Configured Directory Services Restore Mode (DSRM) password.

---

## 👥 User & Organizational Unit (OU) Structure

To simulate a real business environment, user accounts and computers are organized into logical OUs:

- **`OU=Corporate,DC=corp,DC=project-x-dc,DC=com`**

  - **Departments:** HR, Finance, IT, Operations

  - **Users:** Sample employee accounts created for testing authentication and group policies.

- **`OU=Workstations,DC=corp,DC=project-x-dc,DC=com`**

  - Joined client machines (Windows 11 workstations).

- **`OU=Service Accounts,DC=corp,DC=project-x-dc,DC=com`**

  - Dedicated accounts for internal services or administrative tasks.

---

## 🔒 Initial Hardening & Policies (GPOs)

- Enforced password complexity and account lockout thresholds.

- Configured audit policies to log authentication events for SIEM ingestion.

---

## 🔍 Verification & Testing

- Verified DNS resolution for the domain from a client workstation.

- Successfully joined a test Windows 11 workstation to the `corp.project-x-dc.com` domain using a standard user account.

- Confirmed SYSVOL and NETLOGON shares are active and replicating properly.
