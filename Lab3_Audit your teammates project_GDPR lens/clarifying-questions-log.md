# GDPR Clarifying Questions Log — AutoVolt Peer Audit

**Auditor:** Ankita sinha
**System builder:** Yeon Dullin
**Questions sent:** 27-05-2026
**Responses received:** 27-05-2026

This log is a required Phase 3 deliverable.

**Source note:** No standalone data processing brief was exchanged for this lab.
This audit was conducted from the project README, the architecture/workflow
diagram set, the project presentation deck, and the builder's written answers to
an earlier round of clarifying questions. That substitution, and the absence of
a formal Article 30 record of processing, are logged below as Question 1.

---

## Question 1 — Record of processing activities

**What I need to know:** Does AutoVolt maintain a record of processing
activities (Art. 30) or a data processing brief setting out data categories,
purposes, recipients, retention, and transfers?

**Why it matters:** Article 30 requires controllers to maintain a record of
processing. Its absence is both a compliance gap and the reason this audit had
to rely on the README, diagrams, and deck as substitute source documents.

**Provisional assumption:** No formal record exists; the supplied documents are
treated as the de facto brief, and "no Article 30 record" is noted as a gap.

## Question 2 — Lawful basis for the processing

**What I need to know:** What lawful basis under Article 6 does AutoVolt rely on
for processing customer email — contract, legitimate interests, or another — and
is the basis the same for the service and sales purposes?

**Why it matters:** Article 6 — no processing is lawful without a basis. If
legitimate interests is relied on, a Legitimate Interests Assessment is required.

**Provisional assumption:** No basis is documented; treated as a blocking gap
(Finding 1).

## Question 3 — Anthropic API processing region and training use

**What I need to know:** In which region does the Claude API process the data
sent to it, and does the API tier or contract permit customer data to be used
for model training?

**Why it matters:** Chapter V — a transfer outside the EEA needs an adequacy
decision or Standard Contractual Clauses. Training use would be a separate
processing purpose needing its own lawful basis and disclosure.

**Provisional assumption:** Region and mechanism undocumented; treated as a
significant transfer gap that becomes blocking if data leaves the EEA without a
mechanism (Finding 3).

## Question 4 — Privacy notice and customer information

**What I need to know:** Is a privacy notice provided to customers, and does it
disclose the AI processing, the processors involved, the API transfer, and the
automated confirmation email sent on escalation?

**Why it matters:** Articles 13-14 — controllers must inform data subjects how
their data is processed and who receives it.

**Provisional assumption:** No privacy notice covering AI processing exists
(Findings 6 and 8).

## Question 5 — Data subject rights process

**What I need to know:** Is there a documented process to locate and action a
data subject's personal data across Gmail, the n8n runtime and logs, ChromaDB,
and the Anthropic API within the one-month statutory deadline?

**Why it matters:** Articles 15-22 — controllers must fulfil access and erasure
requests within statutory deadlines, across all storage locations.

**Provisional assumption:** No documented cross-location process exists
(Finding 5).
