# Secure AI Deployment Checklist

## Pre-Deployment

- [ ] AI use case classified (Low / Medium / High / Prohibited)
- [ ] AI risk assessment completed and approved
- [ ] DPIA completed if personal data processed
- [ ] Vendor security assessment (if third-party AI)
- [ ] Data Processing Agreement signed
- [ ] Acceptable Use Policy acknowledged by users

## Architecture & Access

- [ ] AI service deployed in approved network zone
- [ ] API authentication (OAuth, API keys in vault)
- [ ] Rate limiting and abuse detection enabled
- [ ] No direct internet access from internal AI to sensitive systems
- [ ] RBAC: least privilege for model admin vs consumer roles
- [ ] Separate dev/staging/production environments

## Input & Output Security

- [ ] Input validation and size limits configured
- [ ] Prompt injection defenses (system prompt, guardrails)
- [ ] Output filtering for PII, secrets, harmful content
- [ ] Treat LLM output as untrusted in downstream systems
- [ ] Logging of prompts and responses (PII redacted where required)

## Data Protection

- [ ] Training/fine-tuning data scanned for PII
- [ ] Opt-out confirmed: vendor does not train on org data
- [ ] Data residency requirements met (jurisdiction)
- [ ] Retention policy for AI logs defined

## Monitoring & Incident Response

- [ ] Model performance and error rate monitored
- [ ] Anomaly alerts for unusual query patterns
- [ ] AI incident response playbook assigned owner
- [ ] Model rollback procedure tested
- [ ] Audit logs forwarded to SIEM

## Compliance

- [ ] EU AI Act classification documented (if applicable)
- [ ] NIST AI RMF Govern/Map/Measure/Manage addressed
- [ ] Human review for high-impact automated decisions
- [ ] Model card / documentation published internally

## Post-Deployment

- [ ] Red team / jailbreak test before go-live
- [ ] User training on safe AI usage
- [ ] Quarterly control review scheduled
- [ ] Model version registered in AI asset inventory
