# Microsoft Copilot & AI Assistant Security Guide

## Purpose

Security governance for Microsoft Copilot, GitHub Copilot, M365 Copilot, and similar embedded AI assistants in enterprise environments.

## Copilot Deployment Models

| Product | Data Boundary | Key Risk |
|---------|---------------|----------|
| Microsoft 365 Copilot | Tenant data via Microsoft Graph | Over-permissioned data access |
| GitHub Copilot | Code context | Secret leakage in suggestions |
| Copilot for Security | Sentinel, Defender, Intune data | Sensitive incident data in prompts |
| Windows Copilot | OS and app context | Local data exposure |

## Pre-Deployment Checklist

- [ ] Review Microsoft data processing terms and opt-out settings
- [ ] Complete DPIA if Copilot accesses personal or confidential data
- [ ] Audit Microsoft Graph permissions and sensitivity labels
- [ ] Define which user groups receive Copilot licenses
- [ ] Configure DLP policies for Copilot interactions where available
- [ ] Update Acceptable Use Policy for Copilot-specific rules
- [ ] Train users on verification of AI-generated output

## Data Access Controls

### Microsoft 365 Copilot

| Control | Action |
|---------|--------|
| Sensitivity labels | Ensure classified docs enforce Copilot restrictions |
| SharePoint permissions | Copilot respects existing ACLs — fix over-sharing first |
| Conditional Access | Require compliant device + MFA for Copilot users |
| eDiscovery | Include Copilot interactions in legal hold scope if required |

### GitHub Copilot

| Control | Action |
|---------|--------|
| Secret scanning | Enable push protection; block commits with secrets |
| Copilot for Business | Enterprise policy: no training on org code |
| Code review | Require human review of AI-generated code before merge |
| License scope | Limit to approved repos; exclude sensitive projects |

### Copilot for Security

| Control | Action |
|---------|--------|
| Role-based access | Limit to SOC/IR staff with need |
| Prompt hygiene | Do not paste unrestricted PII into prompts |
| Audit logging | Enable Unified Audit Log for Copilot activities |
| Output handling | Sanitize incident summaries before external sharing |

## Threat Scenarios

| Threat | Mitigation |
|--------|------------|
| Data exfil via Copilot query | Graph permission audit; sensitivity labels |
| Hallucinated security advice | Analyst verification before action |
| Prompt injection in shared docs | RAG document sanitization; user training |
| Code vulnerability in Copilot output | SAST/DAST in CI/CD pipeline |
| Over-reliance on AI triage | Human approval for containment actions |

## Monitoring & Audit

- Review Copilot usage reports monthly (who, frequency)
- SIEM integration: forward audit logs where supported
- Sample review of high-risk Copilot queries (DLP alerts)
- Incident response: disable Copilot license if account compromised

## User Guidelines

1. Verify Copilot output before acting on security or financial decisions
2. Do not ask Copilot to bypass security controls or generate exploits
3. Report incorrect or sensitive data in Copilot responses
4. Use Copilot for Security only on approved workstations
5. Treat Copilot-generated code as untrusted until reviewed and tested

## Vendor & Compliance

- Document Copilot as sub-processor in ROPA (GDPR)
- Align with EU AI Act if Copilot supports high-risk decisions
- Annual review of Microsoft AI terms and tenant configuration
