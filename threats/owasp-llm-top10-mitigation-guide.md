# OWASP LLM Top 10 — Threat & Mitigation Guide

## Threat Summary

| # | Threat | Description | Mitigation |
|---|--------|-------------|------------|
| LLM01 | Prompt Injection | Manipulate LLM via crafted input | Input validation, privilege separation, output filtering |
| LLM02 | Insecure Output Handling | XSS, SSRF via LLM output | Treat output as untrusted; encode/sanitize before rendering |
| LLM03 | Training Data Poisoning | Corrupt model via malicious training data | Data provenance, anomaly detection, curated datasets |
| LLM04 | Model Denial of Service | Resource exhaustion via complex queries | Rate limiting, input size limits, timeout controls |
| LLM05 | Supply Chain Vulnerabilities | Compromised models, plugins, datasets | Model signing, vendor assessment, SBOM for ML |
| LLM06 | Sensitive Info Disclosure | LLM reveals PII, secrets in responses | DLP on outputs, redact training data, access control |
| LLM07 | Insecure Plugin Design | Excessive plugin permissions | Least privilege, human approval for sensitive actions |
| LLM08 | Excessive Agency | LLM granted too much autonomy | Scope limits, confirmation for irreversible actions |
| LLM09 | Overreliance | Users trust LLM output without verification | Disclaimers, human-in-the-loop for critical decisions |
| LLM10 | Model Theft | Extract or steal model weights | API rate limits, watermarking, access logging |

## Prompt Injection Defenses

1. **System prompt hardening** — Clear boundaries; refuse override attempts
2. **Input/output separation** — Delimiters between user input and instructions
3. **Privilege separation** — LLM cannot directly access sensitive systems; use constrained APIs
4. **Guardrails** — Content safety filters (NeMo, Azure Content Safety)
5. **Monitoring** — Log prompts; alert on jailbreak patterns

## Testing

- Red team LLM applications quarterly
- Test known jailbreak prompts (DAN, role-play bypass)
- Validate that confidential data does not appear in responses
- Document findings and remediate before production release
