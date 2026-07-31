# AI for Fraud Detection — Strategy & Controls

## Purpose

Guide for deploying AI and machine learning to detect payment fraud, account takeover, and transaction abuse in financial and digital commerce environments.

## Fraud Types & AI Approach

| Fraud Type | AI Technique | Key Signals |
|------------|--------------|-------------|
| Payment fraud | Supervised ML (XGBoost) | Amount, merchant, velocity, device, geo |
| Account takeover (ATO) | Behavioral + rules | Login anomaly, password change, new payee |
| Synthetic identity | Graph + ML | Linked accounts, shared devices, address patterns |
| Mobile money abuse | Real-time scoring | Failed transactions, agent patterns, SIM swap flags |
| Insider fraud | UEBA | Privileged actions, after-hours access, bulk queries |
| Chargeback fraud | Classification | Transaction history, dispute patterns |

## Real-Time Scoring Architecture

```
Transaction Event → Feature Store → ML Model → Risk Score → Decision Engine
                                        ↓
                              Block / Step-up MFA / Allow / SOC Alert
```

## Feature Categories

### Transaction Features

- Amount vs user baseline (z-score)
- Transactions per hour/day
- New beneficiary flag
- Cross-border indicator
- Round amount flag (e.g., exact 1,000,000)

### Device & Session

- Device fingerprint match/mismatch
- New device + high value = elevated risk
- VPN/Tor/proxy usage
- Session age and authentication method

### Account & Identity

- Account age, KYC status
- Recent password/email/phone change
- Failed login count (24h)
- Linked accounts with fraud history

### Network & Geo

- Impossible travel (login vs transaction location)
- High-risk country list
- IP reputation score

## Decision Thresholds

| Score Range | Action | SLA |
|-------------|--------|-----|
| 0–30 | Allow | Automatic |
| 31–60 | Step-up authentication | < 3 seconds |
| 61–85 | Hold for review | Fraud analyst queue |
| 86–100 | Block + alert SOC | Immediate |

## Model Governance

- Retrain monthly or after fraud campaign detected
- Champion/challenger model testing before promotion
- Explain top features for blocked transactions (SHAP/LIME) for analyst review
- Bias testing: false block rate across customer segments
- Model version logged on every decision for audit

## Integration with SOC & CSIRT

| Event | Escalation |
|-------|------------|
| Coordinated fraud burst across accounts | SOC + fraud team |
| Fraud model evasion pattern detected | Blue team hunt |
| Confirmed ATO at scale | CSIRT activation |
| Insider fraud ML alert | HR + Legal + DPO |

## KPIs

| Metric | Target |
|--------|--------|
| Fraud detection rate | > 90% (confirmed fraud caught) |
| False positive rate | < 5% of legitimate transactions blocked |
| Mean decision latency | < 200ms |
| Fraud loss reduction | Year-over-year improvement |

## Regulatory Alignment

- PCI DSS: protect cardholder data in fraud ML pipelines
- AML/CFT: integrate with transaction monitoring where required
- GDPR: lawful basis for behavioral profiling; DPIA for high-risk scoring
