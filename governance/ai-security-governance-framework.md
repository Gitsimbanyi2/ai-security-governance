# AI Security Governance Framework

## Governance Structure

| Body | Role |
|------|------|
| AI Governance Committee | Executive oversight, risk appetite, use-case approval |
| AI Security Lead | Security requirements, threat modeling, incident response |
| DPO / Privacy | DPIA for AI processing personal data |
| Legal / Compliance | Regulatory alignment (EU AI Act, sector rules) |
| AI Engineering | Secure development, model deployment |

## AI Use-Case Classification

| Risk Tier | Examples | Approval Required |
|-----------|----------|-------------------|
| Low | Internal summarization (no PII), grammar tools | Team lead |
| Medium | Customer-facing chatbot, recommendation engine | AI Governance Committee |
| High | Credit scoring, hiring decisions, health diagnostics | Executive + DPO + DPIA |
| Prohibited | Social scoring, real-time biometric ID in public (per EU AI Act) | Not permitted |

## Policy Requirements

### Acceptable Use Policy

- Approved AI tools and platforms only
- No uploading confidential or personal data to public LLMs without approval
- Human review required for high-impact automated decisions
- Prompt and output logging for audit

### Secure Development Requirements

- Threat model for each AI use case (OWASP LLM Top 10)
- Input validation and output filtering
- Rate limiting and abuse detection on inference endpoints
- Model versioning and rollback capability

## NIST AI RMF Mapping

| Function | Activities |
|----------|------------|
| Govern | Policies, roles, culture of responsible AI |
| Map | Context, categorization, impact assessment |
| Measure | Testing, monitoring, bias and security metrics |
| Manage | Risk treatment, incident response, continuous improvement |
