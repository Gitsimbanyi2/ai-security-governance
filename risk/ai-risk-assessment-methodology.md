# AI Risk Assessment Methodology

## Assessment Steps

1. **Identify use case** — Business purpose, users, data involved
2. **Classify risk tier** — Low / Medium / High / Prohibited
3. **Map threats** — OWASP LLM Top 10, MITRE ATLAS, privacy risks
4. **Assess controls** — Existing and required mitigations
5. **Residual risk** — Accept, mitigate, transfer, or reject
6. **Approve** — Governance committee sign-off for Medium+

## Risk Scoring Matrix

| Factor | Score 1 (Low) | Score 3 (Medium) | Score 5 (High) |
|--------|---------------|------------------|----------------|
| Data sensitivity | No PII | Internal business data | PII, financial, health |
| Autonomy | Human-only output | Recommendations | Automated decisions |
| Exposure | Internal users | Authenticated customers | Public / unauthenticated |
| Reversibility | Easily corrected | Moderate impact | Irreversible harm |

**Total Score:** 4–8 Low | 9–14 Medium | 15–20 High

## Vendor AI Assessment Checklist

- [ ] Where is data processed and stored (jurisdiction)?
- [ ] Is data used for model training? Opt-out available?
- [ ] SOC 2 / ISO 27001 / ISO 42001 certification?
- [ ] API security (auth, encryption, rate limits)?
- [ ] Incident notification SLA?
- [ ] Data Processing Agreement signed?
- [ ] Model transparency and bias documentation?

## Integration with DPIA

- Any AI processing personal data requires DPIA
- Document automated decision-making (Art. 22 GDPR) if applicable
- Right to explanation and human review for high-risk decisions

## Review Triggers

- New model version deployment
- Change in data sources or user population
- Security incident involving AI system
- Regulatory change (EU AI Act classification update)
