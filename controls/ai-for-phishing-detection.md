# AI for Phishing Detection — Strategy & Implementation

## Purpose

Guide for deploying AI and machine learning to detect, classify, and block phishing emails, smishing, and business email compromise (BEC) before they reach users.

## Phishing Types & AI Detection

| Type | Characteristics | AI Approach |
|------|-----------------|-------------|
| Mass phishing | Generic lure, many recipients | NLP classification, URL reputation |
| Spear phishing | Targeted, personalized content | Behavioral + sender anomaly |
| BEC / CEO fraud | Impersonation, urgent wire transfer | Sender graph, language style analysis |
| Smishing | SMS with malicious links | Short-text NLP + URL analysis |
| Quishing | QR code in email/document | OCR + URL destination analysis |
| AI-generated phishing | LLM-written, no grammar errors | Multi-signal: metadata, URL, behavioral |

## Detection Pipeline

```
Inbound Email → Pre-filter (SPF/DKIM/DMARC) → AI Classifier → URL/Attachment Sandbox → Quarantine/Allow → User Report Feedback
                                                      ↓
                                              SOC Alert (High confidence)
```

## AI Feature Categories

### Content (NLP)

- Urgency language score ("act now", "account suspended")
- Financial request keywords (wire, invoice, payment)
- Grammar/style anomaly vs sender baseline
- Embedded link count and mismatch (display text vs href)
- LLM-generated text probability score

### Sender & Header

- Display name vs email address mismatch
- First-time sender to recipient
- Reply-to different from from-address
- Domain age and look-alike similarity (homoglyph detection)
- SPF/DKIM/DMARC fail or soft fail

### URL & Attachment

- URL reputation and redirect chain depth
- Newly registered domain (< 30 days)
- Attachment macro or executable flag
- Sandbox detonation verdict

### Behavioral (UEBA)

- Unusual send time for claimed sender
- Mass BCC to internal users
- Sender account recently compromised (auth anomaly correlation)

## Model Types

| Model | Use Case |
|-------|----------|
| BERT / transformer classifier | Email body + subject classification |
| Random Forest / XGBoost | Structured header + URL features |
| Graph neural network | BEC: sender-recipient relationship anomaly |
| Ensemble | Combine NLP + header + URL scores |

## Decision Thresholds

| Score | Action |
|-------|--------|
| 0–20 | Deliver |
| 21–50 | Deliver with external sender banner |
| 51–80 | Quarantine; user release requires MFA |
| 81–100 | Block; alert SOC; notify recipient admin |

## Integration with SOC

| Event | SOC Action |
|-------|------------|
| Campaign detected (same URL, multiple users) | Block URL globally; hunt for clicks |
| BEC attempt on executive | Immediate alert; verify with sender offline |
| User reports phishing (AI missed) | Feed to retraining; tune model |
| AI block confirmed TP | Update threat intel; block sender domain |

## User Reporting Loop

1. User clicks "Report Phishing" in mail client
2. Report feeds labeled dataset (TP phishing)
3. Weekly retraining incorporates new samples
4. Share IOCs (URLs, hashes) with SIEM and firewall

## KPIs

| Metric | Target |
|--------|--------|
| Phishing catch rate | > 95% (before user click) |
| False positive rate | < 0.1% of legitimate email |
| Mean time to block campaign | < 15 minutes |
| User click-through rate | < 2% (with AI + awareness) |

## Tools

| Category | Examples |
|----------|----------|
| Email gateway AI | Microsoft Defender for O365, Proofpoint, Mimecast |
| Open source ML | SpamAssassin ML plugins, custom Python pipelines |
| Threat intel | URLhaus, VirusTotal, MISP integration |
| Simulation | GoPhish for awareness + model validation |

## Regulatory & Privacy

- Scan email content under lawful basis (security interest)
- Do not use employee personal email content for non-security ML without policy
- Retain quarantined samples per retention policy for investigation
