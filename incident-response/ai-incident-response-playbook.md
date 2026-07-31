# AI Incident Response Playbook

## AI-Specific Incident Types

| Type | Example | Severity |
|------|---------|----------|
| Prompt injection success | Attacker extracts system prompt or bypasses controls | High |
| Data leakage | LLM outputs PII or confidential data in response | Critical |
| Model poisoning | Detected backdoor or bias in production model | Critical |
| Unauthorized access | API key compromise; inference endpoint exposed | High |
| Model denial of service | Sustained abuse causing service degradation | Medium |
| Harmful output | LLM generates dangerous instructions or discriminatory content | High |

## Response Steps

### 1. Detect & Triage

- Monitor: prompt logs, output filters, user reports, anomaly alerts
- Classify severity; involve AI Security Lead and DPO if personal data involved

### 2. Contain

| Action | When |
|--------|------|
| Disable affected model/endpoint | Active data leakage or exploitation |
| Rotate API keys | Credential compromise |
| Enable stricter output filtering | Harmful content generation |
| Block abusive IP/user | DoS or repeated injection attempts |

### 3. Investigate

- Preserve prompt logs, model version, configuration snapshot
- Determine root cause: prompt design, training data, plugin, config
- Assess scope: data exposed, users affected, duration

### 4. Eradicate & Recover

- Patch prompt, update guardrails, or rollback to previous model version
- Retrain or replace model if poisoning confirmed
- Re-enable service after validation testing

### 5. Notify & Report

- DPO for personal data breaches (72-hour regulator timeline)
- Executive briefing for High/Critical incidents
- Update AI risk register and governance committee

## Model Rollback Procedure

1. Identify last known-good model version in registry
2. Deploy previous version to inference endpoint
3. Validate with test prompts (including prior attack vectors)
4. Monitor for 24 hours before closing incident
