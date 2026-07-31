# AI for SOC — Detection & Automation Guide

## Purpose

Operational guide for integrating AI and machine learning into Security Operations Center workflows.

## AI-Powered Detection Categories

### 1. User & Entity Behavior Analytics (UEBA)

| Signal | Detection |
|--------|-----------|
| Login from new geography | Impossible travel |
| Off-hours privileged access | Insider threat / compromised account |
| Data download spike | Exfiltration precursor |
| Failed auth burst | Brute force / credential stuffing |

### 2. Network Anomaly Detection

- Baseline normal traffic patterns per segment
- Alert on DNS tunneling, beaconing, unusual port usage
- ML models trained on NetFlow, firewall, and proxy logs

### 3. Email & Phishing ML

- Natural language analysis of email body and headers
- URL reputation and attachment sandbox scoring
- Integration with email gateway and SOC ticketing

### 4. Fraud & Transaction ML

- Real-time scoring of payment and account transactions
- Features: amount, velocity, device, geolocation, merchant category
- Alert SOC and fraud team above risk threshold

## LLM Use Cases in SOC (Internal Only)

| Use Case | Guardrails |
|----------|------------|
| Alert summarization | No raw PII in prompts to external LLMs |
| Playbook suggestion | Human analyst confirms before action |
| Log query generation | Review query before execution in production SIEM |
| Incident report drafting | Sanitize before external sharing |

## SOAR + AI Workflow Example

1. SIEM alert fires (e.g., multiple failed logins + success)
2. AI scores alert severity and clusters related events
3. SOAR enriches with threat intel, asset owner, user role
4. Auto-actions (pre-approved): disable account, block IP
5. Analyst reviews AI summary and confirms or reverses

## Data Requirements

| AI Capability | Minimum Data Sources |
|---------------|---------------------|
| UEBA | AD/auth logs, VPN, proxy, EDR |
| Network anomaly | NetFlow, firewall, DNS logs |
| Phishing ML | Email gateway logs, user report feedback |
| Fraud ML | Transaction logs, account history, device fingerprint |

## Tuning & Validation

- Review AI-generated alerts weekly for false positive rate
- Retrain models quarterly or after major infrastructure change
- Purple team exercises to validate AI detects simulated TTPs
- Document model version in alert metadata for audit trail

## Integration with Existing SOC Stack

| Tool | AI Integration |
|------|----------------|
| Wazuh / Splunk | Built-in ML, UEBA apps, custom models |
| FortiSIEM | Behavioral analytics modules |
| Microsoft Sentinel | UEBA, ML fusion, Copilot for Security |
| SOAR (Cortex, Swimlane) | AI decision nodes, LLM plugins |
