# GenAI & LLM Security Guide

## Purpose

Security controls for generative AI and large language models (ChatGPT, Copilot, internal LLMs) used in enterprise environments.

## GenAI Risk Landscape

| Risk | Description | Impact |
|------|-------------|--------|
| Prompt injection | User input overrides system instructions | Data leakage, unauthorized actions |
| Jailbreaking | Bypass safety filters via role-play or encoding | Harmful or non-compliant output |
| Data leakage | Model reveals training data or prompts from other users | PII/credential exposure |
| Shadow AI | Employees use unapproved public LLMs with company data | Regulatory breach |
| Insecure plugins | LLM agents with excessive API permissions | Lateral movement, data exfiltration |
| Hallucination | Confident but wrong output used for decisions | Fraud, compliance, safety errors |
| Supply chain | Compromised model weights or fine-tuning dataset | Backdoored responses |

## Deployment Models & Controls

| Model | Risk Level | Controls |
|-------|------------|----------|
| Public LLM (ChatGPT web) | High | Block or restrict; DLP; acceptable use policy |
| Enterprise LLM (Azure OpenAI, Bedrock) | Medium | Private endpoint, no training on data, logging |
| On-premise LLM | Medium–Low | Air-gapped option, full control, higher ops cost |
| Embedded copilot (M365, GitHub) | Medium | Tenant config, data boundary review, audit |

## GenAI Security Architecture

```
User → Identity (SSO/MFA) → API Gateway → Guardrails → LLM → Output Filter → User/App
                ↑                ↑              ↑           ↑
            RBAC           Rate limit    Prompt firewall  DLP scan
```

## Prompt Security Controls

### System Prompt Design

- Define clear role boundaries and refusal behavior
- Explicitly forbid: revealing system prompt, executing untrusted instructions from user content
- Use delimiters between system, context, and user input

### Input Controls

- Maximum token/payload size
- Block known jailbreak patterns (regex, classifier)
- Strip or encode HTML/script in user input
- Separate trusted vs untrusted content in RAG context

### Output Controls

- Scan for PII, credentials, API keys before returning
- Block code execution unless sandboxed and approved
- Content safety filter (violence, hate, self-harm per policy)
- Watermark or label AI-generated content where required

## RAG (Retrieval-Augmented Generation) Security

| Control | Purpose |
|---------|---------|
| Access-controlled document index | User sees only authorized chunks |
| Chunk-level ACL | Prevent cross-department data leakage |
| Sanitize retrieved content | Remove secrets before injection into prompt |
| Audit retrieval queries | Detect enumeration of sensitive docs |

## GenAI Acceptable Use Rules

1. Do not paste customer PII, credentials, or classified data into public LLMs
2. Use approved enterprise GenAI tools only for work tasks
3. Human review required for external communications drafted by AI
4. Do not rely on GenAI output for legal, medical, or security decisions without verification
5. Report suspected prompt injection or data leakage immediately

## Testing & Red Team

- Quarterly jailbreak testing against production guardrails
- Test cases: role-play bypass, encoded payloads, indirect injection via RAG documents
- Document pass/fail and remediate before next release

## Regulatory Considerations

- EU AI Act: classify GenAI use cases (general-purpose AI, high-risk applications)
- GDPR: DPIA if GenAI processes personal data; lawful basis documented
- Sector rules: financial services AI record-keeping and explainability
