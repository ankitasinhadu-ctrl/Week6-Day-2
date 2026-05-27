# GDPR Audit Pack - Ankita Sinha

## Overview

This repository contains a complete GDPR audit of a workplace emotion-monitoring system (Case 1: Emotion Monitoring) from the EU AI Act lab, now analyzed through a privacy/GDPR lens.

## Contents

**GDPR_Audit_Pack_AnkitaSinha.md** — Complete GDPR audit containing:

1. **Transition Note** — Explains why this case was chosen (Prohibited under AI Act) and how it now feeds into GDPR analysis

2. **Fact Pattern** — 5-8 sentence description of the scenario:
   - Client: MidSize Logistics Corp (500 employees, 5 warehouse sites, 2,000+ employees total)
   - What: Real-time emotion-recognition system during mandatory safety briefings
   - Data: Facial expressions, eye movements, micro-expressions → emotion inference
   - System output: Per-employee fatigue/stress/engagement scores sent to managers
   - Challenge: No lawful basis, no consent, no human review, coercive participation

3. **Section A: Data Map** (7 rows)
   - Categories of personal data: facial expressions, eye movements, emotion scores, shift data
   - Sources: Live webcam feeds during mandatory briefings
   - Purposes: Break scheduling, monitoring, performance evaluation
   - Lawful basis: UNLAWFUL (no valid basis for emotion surveillance for evaluation)
   - Retention: Not specified (major gap); should be 12 months max for aggregates
   - Recipients: Warehouse managers, HR, potentially external consultants
   - International transfers: YES — US-based vendor; needs SCCs/Data Privacy Framework

4. **Section B: Risk & Rights** (6 detailed questions)
   - **Article 9 (Special Category):** Biometric data + inferred health data require explicit consent (Article 9 condition). Original system has NO consent.
   - **Article 22 (Automated Decisions):** Per-employee emotion scores used in employment decisions require human review option. Original system provides NONE.
   - **DPIA Required:** YES, mandatory. Criteria met: biometric data, large-scale, systematic monitoring, innovative technology.
   - **Data Subject Friction:** Employees cannot exercise access, erasure, objection rights (no process exists).
   - **Controller/Processor:** Logistics Corp is controller (liable); US vendor is processor (must sign DPA).
   - **DPA Required:** YES, critical and currently MISSING. Using vendor without DPA is standalone violation.

5. **Section C: Law Stacking** (3 checks)
   - **AI Act:** Original design = Prohibited (Article 5). Redesign = Minimal Risk.
   - **ePrivacy:** Check if cookies used (likely no); if yes, separate consent required.
   - **Data Act:** Not applicable (no connected products/IoT).

6. **Client Recommendation Memo** (300-400 words)
   - **Bottom line:** Original design STOP (unlawful). Redesigned system GO WITH CONDITIONS.
   - **Why:** 4 independent GDPR violations + AI Act prohibition.
   - **Top 3 Actions:** (1) Redesign for lawfulness (voluntary, aggregated, non-biometric), (2) Conduct DPIA, (3) Sign DPA with vendors.
   - **Residual Risks:** Scope creep, consent withdrawal complexity, US transfer vulnerability.

7. **Peer Feedback Section** — done

8. **Debrief Comparison** — done

## Key Findings

### Compliance Status: **VIOLATION**

**Original design violates GDPR on multiple grounds:**

1. **Article 6 (Lawful Basis):** No valid lawful basis. Legitimate interests fails proportionality test. Consent invalid due to coercion (mandatory participation).

2. **Article 9 (Special Category):** Biometric data (facial expressions) + inferred health data (stress, fatigue) require explicit consent. None obtained.

3. **Article 22 (Automated Decisions):** Emotion scores used in employment decisions require human review option. None provided.

4. **Article 28 (DPA):** Vendor use without Data Processing Agreement is standalone violation.

Additionally:
- **AI Act Article 5:** Emotion recognition in workplace = Prohibited (unacceptable risk).
- **GDPR Article 35:** DPIA is mandatory but not completed.
- **GDPR Article 32:** Security measures not documented.

### Redesign Path

**Lawful alternative achieves the same goal without violations:**
- Voluntary, opt-in participation (eliminates coercion)
- Self-report surveys + shift-pattern analysis (eliminates biometric data, Article 9 issue)
- Team-level aggregation only (eliminates per-employee decisions, Article 22 issue)
- Explicit written consent (establishes lawful basis, Article 9 condition)
- DPIA + DPA before go-live (establishes governance)

**Result:** Lawful system that still optimizes break scheduling and improves workplace safety.

## Audit Methodology

**Section A (Data Map):** Identifies all personal data categories, sources, purposes, lawful bases, retention, recipients, and international transfers.

**Section B (Risk & Rights):** Assesses GDPR-specific risks using six key questions:
- Special-category data (Article 9)?
- Automated decision-making (Article 22)?
- DPIA required (Article 35)?
- Data subject friction points?
- Controller/processor roles?
- DPA needed?

**Section C (Law Stacking):** Checks if other frameworks (AI Act, ePrivacy, Data Act) also apply and add obligations.

**Client Memo:** Provides bottom-line recommendation, 3 specific sequenced actions, and honest residual risks.



**For a client/lawyer:**
- Go directly to **Client Memo**
- Reference **Data Map** for technical details
- Use **Risk & Rights** to understand GDPR obligations

## Key Takeaways

1. **Purpose limitation is critical:** Just because you collect data doesn't mean you can use it for any purpose.

2. **Biometric data is high-risk:** Facial expressions, eye movements, and inferred emotions require explicit consent (Article 9).

3. **Coercion invalidates consent:** Mandatory participation with employment consequences is not freely given consent.

4. **Automated employment decisions need human review:** Per-employee emotion scores used in evaluations require a review option (Article 22).

5. **Law stacking is real:** AI Act prohibition + GDPR violations converge on the same conclusion for this system.

6. **DPA is non-negotiable:** Using a vendor without a signed Data Processing Agreement is a standalone compliance violation.

7. **Redesign can be lawful:** The underlying goal (fatigue detection, safety optimization) is achievable through a lawful approach that respects privacy.

## Questions?

Refer to the detailed audit in **GDPR_Audit_Pack_AnkitaSinha.md** for full explanations of each finding.

---

**Submitted by:** Ankita Sinha  
**Date:** May 27, 2026  
**Case:** Case 1 — Workplace Emotion Monitoring (from EU AI Act Lab)  
**Status:**  peer review done
