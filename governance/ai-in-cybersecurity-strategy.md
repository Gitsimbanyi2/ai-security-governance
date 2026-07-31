# AI in Cyber Security — Strategic Use Cases

## Purpose

Define how artificial intelligence strengthens enterprise cyber security programs — from SOC automation to fraud detection — while managing the risks of AI adoption.

## AI Applications in Cyber Security

| Domain | AI Use Case | Benefit |
|--------|-------------|---------|
| SOC | Alert triage & correlation | Reduce analyst fatigue; prioritize true threats |
| Threat Detection | UEBA / behavioral analytics | Detect insider threat and account compromise |
| Threat Intelligence | NLP on dark web / reports | Faster IOC extraction and campaign tracking |
| Phishing Defense | ML email classification | Block sophisticated phishing before delivery |
| Fraud | Transaction anomaly detection | Real-time payment and account fraud prevention |
| Vulnerability Mgmt | ML prioritization of CVEs | Focus patching on exploitable, critical assets |
| IR | Automated playbook execution | Faster containment (SOAR + AI decision support) |
| Threat Hunting | LLM-assisted query generation | Accelerate hypothesis testing in SIEM |

## SOC + AI Integration Model

```
Logs & Alerts → SIEM → AI/ML Analytics Layer → Prioritized Alerts → SOC Analyst → SOAR Response
                              ↑
                    Threat Intel, UEBA, LLM enrichment
```

### Tier 1 AI Assist

- Auto-close known false positives
- Cluster related alerts into single incidents
- Enrich alerts with threat intel and asset context

### Tier 2 AI Assist

- Suggest investigation paths based on similar past incidents
- Generate Sigma/KQL queries from natural language hunt hypotheses
- Summarize long log timelines for analyst review

### Tier 3 / Threat Hunting

- LLM-assisted ATT&CK mapping for observed behaviors
- Anomaly detection on network and endpoint baselines
- Predictive risk scoring for users and assets

## AI in Cyber Security vs Securing AI

| Focus | Question | Repository |
|-------|----------|------------|
| AI **in** cyber security | How do we use AI to defend the organization? | This repo — strategy & governance |
| Security **of** AI/ML systems | How do we protect models, data, and pipelines? | ai-ml-security-operations |

## Implementation Roadmap

| Phase | Activities |
|-------|------------|
| 1. Foundation | Deploy UEBA; tune SIEM ML modules; establish AI acceptable use policy |
| 2. Automation | SOAR + AI triage; phishing ML gateway; fraud detection models |
| 3. Advanced | LLM SOC copilot (internal); threat hunt assistant; purple team AI validation |
| 4. Governance | AI risk assessments; audit AI decisions; EU AI Act / NIST AI RMF compliance |

## Risk Controls When Using AI in Security

- Human approval for automated containment actions
- Explainability requirements for fraud and access decisions
- No training on production PII without DPO approval
- Fallback to manual process if AI service unavailable
- Regular bias and false-positive testing on security AI models

## Metrics

| Metric | Target |
|--------|--------|
| Alert triage time reduction | > 30% vs baseline |
| False positive rate (AI-triaged) | < 25% |
| MTTD improvement | Measurable year-over-year |
| Analyst satisfaction with AI tools | Survey score > 4/5 |
