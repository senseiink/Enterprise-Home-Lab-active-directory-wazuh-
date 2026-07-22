\# Internal Email Server Configuration (`MAIL-01`)



\## Overview

This document outlines the deployment and configuration of `MAIL-01`, the internal messaging and mail routing server operating within the `corp.project-x-dc.com` infrastructure. This server facilitates internal communications and serves as the primary simulation vector for inbound phishing and social engineering scenarios.



\---



\## Architecture \& Network Parameters



\* \*\*Hostname:\*\* `MAIL-01`

\* \*\*IP Address:\*\* `10.0.0.15` (Static)

\* \*\*Domain:\*\* `corp.project-x-dc.com`

\* \*\*Role:\*\* Internal Mail Transfer Agent (MTA) \& Messaging Server

\* \*\*Operating System:\*\* Linux / Windows Server Mail Services (Domain Integrated)



\---



\## Deployment \& Configuration Steps



\### 1. Network \& Domain Integration

\* Configured static IP addressing with DNS resolution pointing to the Primary Domain Controller (`10.0.0.5`).

\* Joined the server to the `corp.project-x-dc.com` domain to validate sender identities and manage mailbox access control lists.

\* Configured local firewall rules to restrict inbound and outbound mail traffic strictly to internal subnet ranges and authorized simulation paths.



\### 2. Mail Services \& Routing Setup

\* Configured SMTP and IMAP/POP3 services to handle internal correspondence.

\* Established designated user mailboxes mirroring real-world enterprise departments (`hr@corp.project-x-dc.com`, `finance@corp.project-x-dc.com`, `admin@corp.project-x-dc.com`).

\* Implemented basic message tracking and log retention policies to record connection metadata, sender/recipient addresses, and delivery status.



\---



\## Attack Simulation \& Phishing Integration



`MAIL-01` acts as the staging ground for \*\*Scenario 01 (Phishing \& Lateral Movement)\*\*:

\* \*\*Vector Execution:\*\* Utilized to dispatch customized, lure-based email messages containing simulated malicious payloads or credential-harvesting links to target workstations.

\* \*\*Telemetry Collection:\*\* Monitored inbound mail queues, attachment execution attempts, and user interaction logs to evaluate detection readiness.



\---



\## Telemetry \& Monitoring Integration



\* \*\*Wazuh Agent Deployment:\*\* Deployed the Wazuh agent on `MAIL-01` to capture system logs, authentication attempts, and mail server transaction logs.

\* \*\*Custom Log Parsing:\*\* Configured custom Wazuh rules to ingest mail transaction logs, enabling real-time alerting on anomalous message volumes, failed authentication spikes, or suspicious attachment names.



\---



\## Verification \& Health Checks



Validated messaging service availability and port responsiveness post-deployment:



```bash

\# Verify SMTP service responsiveness

nc -zv 10.0.0.15 25



\# Check mail server log output for active connections and routing status

tail -n 50 /var/log/mail.log

