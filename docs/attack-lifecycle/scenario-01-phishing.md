# Attack Lifecycle — Scenario 01: Phishing & Lateral Movement 🎣

## Overview

Scenario 01 simulates a realistic phishing-based intrusion, starting with initial access via a lure email and progressing through lateral movement to a simulated breach. The scenario is executed against the `corp.project-x-dc.com` environment and observed from both the attacker and the defender perspective.

## Scenario Objectives

* Validate the effectiveness of simulated phishing against domain-joined workstations.
* Exercise lateral movement techniques within the internal network.
* Evaluate detection coverage provided by the Wazuh SIEM and Security Onion NSM.
* Document the full cyber-attack lifecycle from initial access to breach.

## Attack Chain

| Phase | Technique | Target | Telemetry Source |
| --- | --- | --- | --- |
| Initial Access | Phishing (lure email dispatched from `MAIL-01`) | Domain-joined workstation | Mail transaction logs, Wazuh agent |
| Execution | Simulated payload / credential-harvesting link | Workstation | Process execution & PowerShell logs |
| Credential Access | Harvested credentials | Domain accounts | Authentication events (SIEM) |
| Lateral Movement | SMB / RDP movement with harvested credentials | Corporate servers, other workstations | SMB logs, NSM flow data |
| Impact | Simulated unauthorized data access | File shares on `corp-svr` | File auditing events (SIEM) |

## Execution & Staging

* Dispatched customized lure emails from `MAIL-01` to target workstations, containing simulated malicious payloads or credential-harvesting links.
* Monitored inbound mail queues, attachment execution attempts, and user interaction logs to evaluate detection readiness.
* Captured full packet data with Security Onion for network-level analysis of the movement phase.

## Detection & Response

* Custom Wazuh rules alerted on anomalous message volumes, failed authentication spikes, and suspicious process activity (e.g., abnormal PowerShell execution).
* Correlated host-level (Wazuh) and network-level (Security Onion) alerts to reconstruct an incident timeline.
* Documented detection coverage gaps and follow-up tuning actions.

## Key Takeaways

* Overlapping telemetry (endpoint, mail, and network) provides visibility across the full kill chain.
* Phishing remains a realistic initial-access vector; user interaction and execution logging are the critical detection points.
