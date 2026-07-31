# AI Acceptable Use Policy — Template

## Purpose

Define approved and prohibited uses of AI and GenAI tools within the organization.

## Scope

Applies to all employees, contractors, and third parties using AI tools for business activities.

## Approved Uses

- Drafting internal documents (with human review before external sharing)
- Code assistance in approved development environments
- SOC alert summarization via internal/enterprise LLM only
- Fraud and security analytics using approved ML platforms
- Training and security awareness content development

## Prohibited Uses

- Entering customer PII, financial data, credentials, or trade secrets into public LLMs
- Using AI output as sole basis for hiring, firing, credit, or legal decisions without human review
- Bypassing security controls or generating malware/exploit code
- Impersonating individuals or generating deceptive deepfake content
- Processing personal data in unapproved AI tools without DPO sign-off

## Data Classification & AI

| Data Class | Public LLM | Enterprise LLM | On-Premise LLM |
|------------|------------|----------------|----------------|
| Public | Allowed | Allowed | Allowed |
| Internal | Prohibited | Allowed with config | Allowed |
| Confidential | Prohibited | Allowed with approval | Preferred |
| Restricted/PII | Prohibited | DPO approval required | Required |

## Roles & Responsibilities

| Role | Responsibility |
|------|----------------|
| All staff | Follow this policy; complete AI awareness training |
| Managers | Ensure team uses approved tools only |
| IT / Security | Maintain approved tool list; monitor shadow AI |
| DPO | Approve AI use involving personal data |
| AI Governance Committee | Review high-risk use cases |

## Violations

Policy violations may result in disciplinary action, access revocation, and regulatory notification if data breach occurs.

## Review

This policy is reviewed annually or upon significant change in AI capabilities or regulation.

## Author

Gitsimbanyi Prosper — Senior Manager | Cyber Security | AI Governance
