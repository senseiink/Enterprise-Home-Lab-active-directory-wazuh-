```markdown

\# Security Information, Event Management \& XDR (`siem-xdr.md`)



\## Overview

This document outlines the architecture, deployment, and operational configuration of the security monitoring and incident detection layer hosted on `sec-box`. This core security node integrates a centralized SIEM (Wazuh v4.14.6) alongside Security Onion Network Security Monitoring (NSM) to deliver full-stack visibility, threat hunting, and automated alert triage across the `corp.project-x-dc.com` environment.



\---



\## Architecture \& Node Parameters



\* \*\*Hostname:\*\* `sec-box`

\* \*\*Operating System:\*\* Ubuntu 22.04 LTS (Hardened Virtual Machine)

\* \*\*IP Address:\*\* `10.0.0.100` (Static)

\* \*\*Core Security Stack:\*\* 

&#x20; \* Wazuh SIEM (Indexer, Server, Dashboard)

&#x20; \* Security Onion (NSM, Packet Capture, Intrusion Detection)



\---



\## Deployment \& Configuration Steps



\### 1. Hardening \& Host Preparation

\* Configured static IP routing and secondary DNS resolution pointing to the Domain Controller (`10.0.0.5`).

\* Disabled unnecessary local services and hardened firewall rules, ensuring only authorized ports (such as HTTPS `443` for the Wazuh Dashboard and agent communication ports `1514`/`1515`) remain accessible.



\### 2. Wazuh SIEM Orchestration

Deployed Wazuh via the automated installation assistant, managing multi-node component integration on the single security box:

\* \*\*Wazuh Indexer:\*\* Configured cluster nodes to index and securely store high-volume security telemetry.

\* \*\*Wazuh Server:\*\* Managed rule engines, decoders, and agent communication channels.

\* \*\*Wazuh Dashboard:\*\* Provisioned the web interface on port `443` with TLS encryption for real-time visualization, security analytics, and incident triage.



\### 3. Security Onion NSM Integration

\* Deployed Security Onion alongside the Wazuh stack to capture full packet capture (PCAP) data, network flow logs, and Suricata IDS alerts.

\* Correlated network-layer intrusion alerts with host-level Wazuh telemetry to establish a unified XDR monitoring pipeline.



\### 4. Custom Detection Rules \& Tuning

\* Developed and deployed custom XML rules within Wazuh to detect simulated adversary behavior, such as abnormal PowerShell executions, lateral movement via SMB, and unauthorized account modifications.



\---



\## Verification \& Health Checks



Validated service health, cluster status, and agent connectivity post-deployment:



```bash

\# Verify Wazuh manager and cluster service status

sudo systemctl status wazuh-manager



\# Check active listening ports for Wazuh components and dashboard

sudo ss -tunlp | grep -E '1514|1515|55000|443'



```



```



```

