# AI for Threat Intelligence — Automation Guide

## Purpose

Guide for using AI and machine learning to collect, process, analyze, and operationalize threat intelligence at scale.

## Threat Intel Lifecycle + AI

```
Collect → Process (AI/NLP) → Analyze → Disseminate → Feedback → Retrain
   ↑           ↑                ↑           ↑            ↑
 OSINT      STIX parse       IOC score   SIEM/EDR    Analyst labels
 feeds      Entity extract   Campaign    Firewall    MISP update
```

## AI Use Cases in Threat Intelligence

| Use Case | AI Technique | Output |
|----------|--------------|--------|
| Report summarization | LLM / extractive NLP | Executive brief from 50-page APT report |
| IOC extraction | NER, regex + ML | IPs, domains, hashes from unstructured text |
| Campaign clustering | Embedding similarity | Group related malware samples |
| Actor attribution assist | Graph + classification | Suggest APT group (human confirms) |
| Dark web monitoring | NLP on forums/markets | Alert on org mentions, credential dumps |
| STIX/TAXII enrichment | Automated correlation | Confidence score on IOCs |
| Phishing kit detection | CV + NLP | Identify new kit patterns |

## IOC Extraction Pipeline

1. **Ingest** — PDF reports, blogs, ISAC alerts, Twitter/X, RSS
2. **Parse** — OCR if needed; strip HTML
3. **Extract** — NER models for IP, domain, URL, hash, CVE, MITRE technique
4. **Validate** — Deduplicate; validate format; check false positive patterns
5. **Score** — Reputation + source reliability + recency
6. **Publish** — MISP event, STIX bundle, SIEM threat intel feed

## LLM for Threat Intel (Internal Enterprise LLM Only)

| Task | Prompt Pattern | Guardrail |
|------|----------------|-----------|
| Summarize APT report | "Summarize TTPs and IOCs from this report" | No external LLM for classified intel |
| Map to ATT&CK | "Map described behaviors to MITRE techniques" | Human analyst validates mapping |
| Generate hunt queries | "Generate KQL for these IOCs" | Review query before production execution |
| Translate report | "Translate to English" | Verify technical terms |

## ML for IOC Prioritization

### Features

- Source reliability score (ISAC > random blog)
- IOC age (fresh < 7 days weighted higher)
- Match count in internal telemetry (seen in logs = higher priority)
- VirusTotal / passive DNS enrichment score
- Associated CVE CVSS if applicable

### Output

- Priority queue for SOC: Critical / High / Medium / Low
- Auto-block threshold for Critical (known active C2 in environment)

## Integration Points

| System | Integration |
|--------|-------------|
| MISP | AI-extracted IOCs as events; confidence attribute |
| OpenCTI | STIX import; LLM enrichment notes |
| SIEM | Threat intel lookup tables; alert correlation |
| EDR | IOC push via API; hunt queries |
| Firewall / DNS | Auto-block high-confidence malicious domains |
| SOAR | Playbook triggers on intel match |

## Dark Web & OSINT Monitoring

| Source | AI Role |
|--------|---------|
| Paste sites | Monitor for org domain, email, credential mentions |
| Telegram/Discord | NLP on threat actor channels (legal/compliance review) |
| Certificate transparency | Anomaly detection for look-alike domains |
| GitHub | Secret scanning + repo monitoring for leaked keys |

**Legal note:** Ensure OSINT collection complies with local law and organizational policy.

## Quality Control

| Control | Frequency |
|---------|-----------|
| Analyst review of AI-extracted IOCs | Before auto-block |
| False positive rate on intel matches | Weekly |
| Source reliability re-scoring | Quarterly |
| LLM summary accuracy spot check | Monthly |
| Purple team validation of hunt queries | Per exercise |

## KPIs

| Metric | Target |
|--------|--------|
| Mean time to extract IOCs from report | < 30 minutes (vs hours manual) |
| IOC extraction precision | > 90% |
| Actionable intel items per week | Trend up |
| Intel-driven detections (true positive) | Track month-over-month |

## MITRE ATT&CK Integration

- Auto-tag extracted TTPs with technique IDs
- Update ATT&CK Navigator layer for coverage gaps
- Feed undetected techniques to purple team backlog
