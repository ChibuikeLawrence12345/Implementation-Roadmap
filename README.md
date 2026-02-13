# TechCorp IAM Implementation Roadmap

## 12-Month Phased Execution Plan

---

## Timeline Overview

Month: 1 2 3 4 5 6 7 8 9 10 11 12

Phase 1: [██████████████████]

Phase 2: [████████████████████]

Phase 3: [██████████████]

---

## Phase 1: Foundation (Months 1–3)
**Theme:** "Stop the Bleeding" – Establish core controls and authoritative sources.

### Milestones

| Month | Milestone | Deliverable | Owner | Dependencies |
|-------|----------|------------|-------|--------------|
| M1 | HR Connector Integration | Workday → IGA real-time sync live | IAM Engineer | HR IT API access |
| M1 | Privileged Account Discovery | 100% privileged accounts inventoried | PAM Engineer | Network scan approval |
| M2 | SSO for Top 20 Apps | Federation enabled, MFA enforced | IAM Architect | App owner engagement |
| M2 | PAM Vault Deployment | Admin credentials rotated into vault | PAM Engineer | Privileged account list |
| M3 | Self-Service Password Reset | SSPR available to all employees | IAM Engineer | Identity store ready |
| M3 | Joiner Automation Pilot | HR-triggered provisioning for 3 pilot apps | Integration Lead | HR feed validated |

### Resource Plan
- IAM Architect: 1 FTE
- IGA Engineer: 2 FTE
- PAM Engineer: 1 FTE
- HR IT Lead: 0.5 FTE
- App Owners: 3 (part-time)

### Success Criteria
✅ Joiner provisioning < 1 hour  
✅ 100% privileged accounts vaulted  
✅ MFA adoption > 95%  
✅ SSPR available enterprise-wide  

---

## Phase 2: Scale & Automate (Months 4–7)
**Theme:** "Industrialize" – Expand coverage, automate workflows, reduce friction.

### Milestones

| Month | Milestone | Deliverable | Owner | Dependencies |
|-------|----------|------------|-------|--------------|
| M4 | SCIM Provisioning Expansion | 50 apps automated (target: 80% by M7) | IAM Engineer | App SCIM readiness |
| M4 | Role Mining Workshop | RBAC model for top 5 job families | IAM Architect | HR job codes, app entitlements |
| M5 | Automated Access Certifications | Continuous campaigns live | IGA Admin | RBAC model v1 |
| M5 | JIT for Servers | Zero standing privileges for Windows/Linux | PAM Engineer | Server agent deployment |
| M6 | Passwordless Pilot | FIDO2 deployed to 500 executives/IT | IAM Engineer | Hardware tokens procured |
| M7 | JIT for Cloud Consoles | AWS/Azure elevation via PAM | Cloud IAM Eng | Cloud subscriptions onboarded |

### Resource Plan
- IAM Engineers: 2 FTE
- App Owners: 10+ (rotational)
- Security Architects: 1 FTE
- Cloud IAM Specialist: 1 FTE (M6+)

### Success Criteria
✅ SSO coverage > 80%  
✅ Certification cycle time reduced by 50%  
✅ Passwordless pilot completed  
✅ JIT enforced for all servers  

---

## Phase 3: Optimize & Govern (Months 8–12)
**Theme:** "Intelligent IAM" – Embed risk, extend to cloud/partners, enable AI.

### Milestones

| Month | Milestone | Deliverable | Owner | Dependencies |
|-------|----------|------------|-------|--------------|
| M8 | Full RBAC Rollout | 95%+ job functions covered | IAM Architect | Role mining complete |
| M8 | Adaptive MFA | Risk-based policies (location, device, behavior) | IAM Engineer | MFA vendor configured |
| M9 | Cloud Entitlement Governance | AWS/Azure/GCP dashboards live | Cloud IAM Eng | CIEM tool deployed |
| M10 | Partner IAM Portal | SSO for external partners | IAM Engineer | Legal review, federation |
| M11 | AI Role Mining Pilot | ML-suggested access patterns | Data Scientist | Clean entitlement data |
| M12 | Anomaly Detection Pilot | Behavioral baseline + alerts | Data Scientist | 6+ months auth logs |

### Resource Plan
- Cloud IAM Specialist: 1 FTE
- Integration Developer: 1 FTE
- Compliance Lead: 0.5 FTE
- Data Scientist: 0.5 FTE (M11+)
- Partner Managers: 2 (part-time)

### Success Criteria
✅ RBAC coverage > 95%  
✅ Cloud governance dashboards operational  
✅ Partner SSO launched  
✅ AI pilots initiated  

---

## Critical Path Dependencies

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
HR API Access ──► Joiner Automation ──► SCIM Expansion ──► Full Lifecycle Automation
│
└─────────► Role Mining ──► RBAC ──► Automated Certs

Privileged Account Discovery ──► PAM Vault ──► JIT Servers ──► JIT Cloud
│
└─► Zero Standing Privileges
│                                                         │
└─────────────────────────────────────────────────────────┘
```


---

## Risk Register

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|------------|
| HR data quality poor | Medium | High | Data cleansing sprint prior to Phase 1 |
| App owners unresponsive | High | High | Executive mandate; tiered onboarding |
| Cloud entitlement sprawl | High | High | Deploy CIEM in Phase 2 |
| Legacy system incompatibility | Medium | Medium | PAM connectors; federation proxies |
| Scope creep | Medium | Medium | Strict change control; MVP definition |

---

## Governance Structure

- **Steering Committee:** Monthly (CIO, CISO, HR VP, Program Lead)  
- **Working Group:** Weekly (IAM Lead, App Reps, Integration Lead) 
- **Decision Escalation:** 48-hour SLA for critical path items
- **Reporting:** Real-time Power BI dashboard for executive view

