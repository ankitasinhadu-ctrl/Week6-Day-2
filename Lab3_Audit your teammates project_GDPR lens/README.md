# AutoVolt Support Intelligence Agent — GDPR Peer Audit

**Lab:** Audit your teammate's project — GDPR lens (paired with the GDPR
self-audit)
**Auditor:** Ankita Sinha
**Project audited:** AutoVolt Support Intelligence Agent — a synthetic
proof-of-concept email support agent built by **Yeon Dullin**.

This repository contains an independent GDPR compliance review of a system the
auditor did not build. The review was conducted independently; the builder's own
self-audit findings were not seen before the review was complete.

## File map

| File | Purpose | Lab phase |
|---|---|---|
| `gdpr-audit-report-autovolt-agent.md` | The structured GDPR audit report — system summary, data and role map, ten compliance findings, obligations checklist, and overall recommendation. | Phase 4 |
| `clarifying-questions-log.md` | Clarifying questions for the builder, the GDPR obligation each affects, and the provisional assumption made absent an answer. | Phase 3 |
| `debrief-reflection.md` | The auditor's fuller reflection on GDPR self-assessment gaps — the reasoning the joint closing note is distilled from. | Phase 5 |
| `joint-closing-note.md` | The joint reflection written with the builder after the debrief. **Draft included; to be finalised in Phase 5.** | Phase 5 |

## Summary of conclusions

- **Controller / processors:** AutoVolt is the data controller. Anthropic (Claude
  API), Google/Gmail, and the n8n host are processors — each needs an Article 28
  DPA; none is evidenced.
- **Overall recommendation:** Proceed with conditions for the synthetic PoC; do
  not proceed to real deployment until the blocking findings are resolved.
- **Blocking findings:** no lawful basis documented (Art. 6); no Data Processing
  Agreements with processors (Art. 28).
- **Significant findings:** undocumented international transfer mechanism for the
  Claude API; no retention/deletion policy; data subject rights not
  operationalised; privacy notice does not cover AI processing; incidental
  special-category data in free-text email; accuracy of warranty/eligibility data
  propagated into customer drafts.

## Sources used

This audit relied on three documents supplied by the builder — the project
README, the architecture/workflow diagram set, and the project presentation deck
— together with the builder's written answers to an earlier round of clarifying
questions. No standalone data processing brief or Article 30 record of
processing was available; that absence is itself documented in the questions log
and the report.

## Disclaimer

This audit is not a legal opinion, not a DPIA, and not a certification of
compliance. The client should obtain qualified legal review before relying on
this assessment or processing real personal data.
