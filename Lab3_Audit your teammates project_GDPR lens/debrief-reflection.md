# Debrief Reflection — GDPR Self-Assessment Gaps

**Auditor:** Ankita Sinha
**Project audited:** AutoVolt Support Intelligence Agent
**Builder:** Yeon Dullin

This is the auditor's fuller reflection coming out of the Phase 5 debrief. The
short, jointly written deliverable is in `joint-closing-note.md`; this document
records the reasoning that note is distilled from.

---

## What the debrief reveals about GDPR self-assessment gaps

The hardest gaps to catch in your own work fall into three patterns, all visible
in this project.

**1. Gaps that hide because you designed the system for something else.** The
AutoVolt agent was designed to process battery service and sales data. The GDPR
risk assessment in `project_planning` correctly flags that real deployment would
require GDPR review — but when you are building, you are thinking about the data
you intended to collect. The data you did not intend to collect —
special-category content in freeform email, stale account fields that persist
because there is no deletion logic — is invisible until someone asks "what if a
customer sends us something we didn't expect?"

**2. Gaps in derived data.** The agent creates new personal data that does not
exist in the input: a customer's email gets classified, scored, and annotated
with `agent_notes.sources_used`. This derived record is personal data — it is
linked to the sender — but it is easy to miss in a data map because it does not
feel like you are collecting it the way a form field does. The Sofia Rossi
stale-deadline finding (report §8.2) is an Article 5(1)(d) accuracy-principle
issue in disguise: the system stores `Extended warranty eligible: Yes` and
propagates it without checking the governing date. That is exactly the kind of
accuracy failure GDPR requires you to design against.

**3. Gaps in third-party processor chains.** When you are thinking about the
agent, you think "Python calls Claude, Claude returns a draft." It is easy to
forget that n8n sits in the middle and holds a copy of the raw email — and if
n8n Cloud is the deployment, that is a data transfer to a US entity under a DPA
that must be signed before go-live. The architecture diagram makes this
invisible because n8n is drawn as "orchestration" rather than as a data
processor.

## The common thread

Self-assessment optimises for the happy path. You review whether the system does
what you built it to do. GDPR gaps live in the unhappy paths — what arrives that
you did not invite, what gets retained that you did not notice, and what flows to
third parties that you thought of as infrastructure.
